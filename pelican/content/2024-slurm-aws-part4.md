Title: Slurm on AWS: Part 4: The Scaling Scripts
Date: 2024-10-28 12:00
Category: Computer Science
Tags: slurm, aws, hpc, ec2, python, bash

[TOC]

# Summary

This is the fourth post in a five-part series about running a
[Slurm](https://slurm.schedmd.com/) cluster on AWS, where the worker
nodes are EC2 instances that get created when jobs need them and
terminated when the jobs are done.

- [Part 1]({filename}2024-slurm-aws-part1.md) - how Slurm is made to think it lives in a data center
- [Part 2]({filename}2024-slurm-aws-part2.md) - storage: the login node, the shared filesystem, the scratch filesystem, and S3
- [Part 3]({filename}2024-slurm-aws-part3.md) - starting up the controller and the workers, the machine image, and instance types for many partitions
- Part 4 (this post) - the scripts that glue Slurm to the EC2 API
- [Part 5]({filename}2024-slurm-aws-part5.md) - the cluster itself: partitions, instance types, and node pools

[Part 1]({filename}2024-slurm-aws-part1.md) sketched four scripts with the error handling left out. This
post shows complete versions of the resume and suspend scripts, the
scaling script, and the reaper, then covers keeping slurm.conf the
same on every node.

# Script Locations and Permissions

All four scripts live in `/usr/sbin/` on the controller. None of the
scripts runs on a worker or on the login node.

- **slurm_resume.sh and slurm_suspend.sh:** run by `slurmctld` as the `slurm` user, the user named by `SlurmUser` in slurm.conf.
- **slurm_scaling.py:** run by slurm_resume.sh and slurm_suspend.sh, so slurm_scaling.py also runs as the `slurm` user.
- **slurm_reaper.py:** run by cron as root, because the reaper changes node states with `scontrol update`, which needs a Slurm administrator.

The two Python scripts call the EC2 API with credentials from the
controller's IAM (Identity and Access Management) role. The role
needs these permissions:

- `ec2:RunInstances` and `ec2:CreateTags`, to start workers with their Name and Cluster tags
- `ec2:DescribeInstances`, to find a node's instances by tag
- `ec2:TerminateInstances`, limited by a condition on the Cluster tag ([Part 1]({filename}2024-slurm-aws-part1.md))
- `iam:PassRole` on the worker's IAM role, because the launch template attaches the worker role to every worker the controller starts

# Resume and Suspend Scripts

The resume script from [Part 1]({filename}2024-slurm-aws-part1.md) is close to complete. The version below
also logs which nodes failed:

```bash
#!/bin/bash
# /usr/sbin/slurm_resume.sh, run by slurmctld on the controller
# as the slurm user, with one argument: a hostlist like node[001-003]
LOG=/var/log/slurm_scaling.log
for node_name in $(scontrol show hostnames "$1"); do
    echo "$(date '+%F %T') resume $node_name" >> $LOG
    /usr/sbin/slurm_scaling.py "$node_name" up >> $LOG 2>&1 \
        || echo "$(date '+%F %T') resume $node_name FAILED" >> $LOG
done
```

slurm_suspend.sh is the same script with `resume` changed to
`suspend` and `up` changed to `down`. Neither script stops at the
first failure, so one bad node does not keep the other nodes in the
hostlist from starting.

Nothing reports a failed resume back to `slurmctld`. A node whose
instance never starts stays in the powering-up state until
`ResumeTimeout` ([Part 1]({filename}2024-slurm-aws-part1.md)) runs out; then `slurmctld` marks the node down
and requeues the job, and the reaper (below) returns the node to the
powered-down pool. Every failure in slurm_scaling.py, from a typo in an
instance type to an AWS outage, ends up on that one path.

# The Scaling Script

slurm_scaling.py adds three things to the sketch from [Part 1]({filename}2024-slurm-aws-part1.md): settings
filled in for each cluster when the controller is deployed ([Part 3]({filename}2024-slurm-aws-part3.md)),
retries on throttled API calls, and a fallback from spot to on-demand
when AWS has no spot capacity for an instance type.

```python
#!/usr/bin/env python3
# /usr/sbin/slurm_scaling.py NODE_NAME up|down
# Run on the controller, as the slurm user, by slurm_resume.sh and slurm_suspend.sh.
import sys

import boto3
from botocore.config import Config
from botocore.exceptions import ClientError

# Filled in for each cluster when the controller is deployed
CLUSTER = "example"
REGION = "us-west-2"
LAUNCH_TEMPLATE = "slurm-worker"
INSTANCE_TYPES = {
    # node name prefix -> (instance type, use spot)
    "node": ("r7i.8xlarge", True),
    "small": ("m7i.xlarge", False),
}

# Retry throttled API calls a few times before giving up
ec2 = boto3.client("ec2", region_name=REGION,
                   config=Config(retries={"max_attempts": 5, "mode": "standard"}))


def pick_instance(node_name):
    prefix = node_name.rstrip("0123456789")  # "small012" -> "small"
    return INSTANCE_TYPES[prefix]


def instances_for(node_name, states):
    response = ec2.describe_instances(Filters=[
        {"Name": "tag:Name", "Values": [node_name]},
        {"Name": "tag:Cluster", "Values": [CLUSTER]},
        {"Name": "instance-state-name", "Values": states},
    ])
    return [i["InstanceId"] for r in response["Reservations"] for i in r["Instances"]]


def terminate(node_name, instance_ids):
    if instance_ids:
        ec2.terminate_instances(InstanceIds=instance_ids)
        print(f"{node_name}: terminated {' '.join(instance_ids)}")


def launch(node_name, instance_type, spot):
    tags = [{"Key": "Name", "Value": node_name},
            {"Key": "Cluster", "Value": CLUSTER}]
    request = dict(
        LaunchTemplate={"LaunchTemplateName": LAUNCH_TEMPLATE},
        InstanceType=instance_type,
        MinCount=1, MaxCount=1,
        TagSpecifications=[{"ResourceType": "instance", "Tags": tags}],
    )
    if spot:
        request["InstanceMarketOptions"] = {"MarketType": "spot"}
    instance = ec2.run_instances(**request)["Instances"][0]
    market = "spot" if spot else "on-demand"
    print(f"{node_name}: started {instance['InstanceId']} ({instance_type}, {market})")


def up(node_name):
    if instances_for(node_name, ["pending"]):
        print(f"{node_name}: an instance is already starting")
        return
    terminate(node_name, instances_for(node_name, ["running", "stopping", "stopped"]))
    instance_type, spot = pick_instance(node_name)
    try:
        launch(node_name, instance_type, spot)
    except ClientError as err:
        if not spot or err.response["Error"]["Code"] != "InsufficientInstanceCapacity":
            raise
        print(f"{node_name}: no spot capacity for {instance_type}, trying on-demand")
        launch(node_name, instance_type, spot=False)


def down(node_name):
    terminate(node_name, instances_for(node_name, ["pending", "running", "stopping", "stopped"]))


if __name__ == "__main__":
    node_name, command = sys.argv[1], sys.argv[2]
    if command == "up":
        up(node_name)
    elif command == "down":
        down(node_name)
    else:
        sys.exit(f"unknown command: {command}")
```

The flowchart below follows the decisions in `up`:

![A flowchart of slurm_scaling.py up. If an instance for the node is already pending, the script does nothing. Otherwise the script terminates any leftover instances with the same Name tag, looks up the instance type and market for the node, and calls run_instances. An on-demand request ends there. A spot request that fails with InsufficientInstanceCapacity gets one more run_instances call as on-demand.](/images/slurm-aws-scaling-up.svg)

The spot fallback trades money for time. A job in a spot partition can
end up on an on-demand instance at full price, but the job starts now,
and the node does not sit in the powering-up state until
`ResumeTimeout` runs out.

Any other error, such as a node name missing from `INSTANCE_TYPES` or
an exhausted on-demand limit, raises an exception. The exception's
message lands in `/var/log/slurm_scaling.log` on the controller, and
the node takes the `ResumeTimeout` path from the section above.

# The Reaper

The reaper compares Slurm's node list with the cluster's EC2 instances
and fixes the pairs that disagree. Each rule below covers one pairing
of an EC2 state and a Slurm state:

- **Instance running, no Slurm node named in the Name tag:** terminate the instance. Nothing in Slurm will ever use or stop the instance.
- **Instance running, node powered down:** terminate the instance. A suspend failed partway, and Slurm believes the machine is off.
- **Node down, with or without an instance:** hand the node back to Slurm with `scontrol update NodeName=... State=POWER_DOWN_FORCE`. Slurm cancels any job on the node, runs slurm_suspend.sh, which terminates any instance, and returns the node to the powered-down pool. A node ends up down when a worker boots but never registers, when `slurmd` dies, or when AWS reclaims a spot worker and `slurmctld` stops hearing from the worker.
- **Node drained:** leave the node and any instance alone. An administrator drained the node on purpose.
- **Anything else:** leave alone. A starting instance behind a powering-up node, a running instance behind an idle or busy node, and no instance behind a powered-down node are all healthy.

![A flowchart of the reaper. For each CLOUD node in scontrol show nodes, a drained node is left alone, a down node gets State=POWER_DOWN_FORCE, a powered-down node has the node's instances terminated, and any other node is left alone. Instances whose Name tag matches no Slurm node get terminated.](/images/slurm-aws-reaper.svg)

The reaper only looks at nodes whose state includes `CLOUD`, so an
ordinary node with a fixed address never gets touched.

```python
#!/usr/bin/env python3
# /usr/sbin/slurm_reaper.py
# Run on the controller, as root, by cron every 20 minutes.
import re
import subprocess

import boto3
from botocore.config import Config

CLUSTER = "example"
REGION = "us-west-2"

ec2 = boto3.client("ec2", region_name=REGION,
                   config=Config(retries={"max_attempts": 5, "mode": "standard"}))


def slurm_nodes():
    # CLOUD node name -> set of state words, like {"IDLE", "CLOUD", "POWERED_DOWN"}
    out = subprocess.run(["scontrol", "show", "nodes", "--oneliner"],
                         capture_output=True, text=True, check=True).stdout
    nodes = {}
    for line in out.splitlines():
        name = re.search(r"NodeName=(\S+)", line)
        state = re.search(r"State=(\S+)", line)
        if name and state:
            words = set(state.group(1).replace("*", "").split("+"))
            if "CLOUD" in words:
                nodes[name.group(1)] = words
    return nodes


def cluster_instances():
    # Name tag -> IDs of this cluster's pending and running instances
    instances = {}
    pages = ec2.get_paginator("describe_instances").paginate(Filters=[
        {"Name": "tag:Cluster", "Values": [CLUSTER]},
        {"Name": "instance-state-name", "Values": ["pending", "running"]},
    ])
    for page in pages:
        for reservation in page["Reservations"]:
            for i in reservation["Instances"]:
                tags = {t["Key"]: t["Value"] for t in i.get("Tags", [])}
                instances.setdefault(tags.get("Name", ""), []).append(i["InstanceId"])
    return instances


def terminate(name, instance_ids):
    if instance_ids:
        ec2.terminate_instances(InstanceIds=instance_ids)
        print(f"{name}: terminated {' '.join(instance_ids)}")


def power_down(name):
    subprocess.run(["scontrol", "update", f"NodeName={name}", "State=POWER_DOWN_FORCE"],
                   check=True)
    print(f"{name}: handed back to Slurm to power down")


def reap(nodes, instances):
    for name, state in nodes.items():
        instance_ids = instances.pop(name, [])
        if "DRAIN" in state:
            continue
        if "DOWN" in state:
            power_down(name)
        elif "POWERED_DOWN" in state:
            terminate(name, instance_ids)
    # Whatever is left has no Slurm node with that name
    for name, instance_ids in instances.items():
        terminate(name, instance_ids)


if __name__ == "__main__":
    instances = cluster_instances()  # EC2 first, then Slurm: see below
    reap(slurm_nodes(), instances)
```

The cron file from [Part 1]({filename}2024-slurm-aws-part1.md) gets one change, so the reaper's output lands
in a log on the controller:

```text
*/20 * * * * root /usr/sbin/slurm_reaper.py >> /var/log/slurm_reaper.log 2>&1
```

The reaper reads EC2 first and Slurm second. `slurmctld` marks a node
as powering up before running slurm_resume.sh, so by the time the
reaper reads Slurm's node list, every instance in the EC2 list belongs
to a node Slurm already counts as powering up or later. Reading in the
other order, the reaper could see a node as powered down, then see the
node's brand-new instance, and terminate the instance as a leftover.

# Keeping slurm.conf the Same on Every Node

slurm.conf changes whenever the cluster changes: a new partition, a
new instance type for a partition, or a new controller address
([Part 3]({filename}2024-slurm-aws-part3.md)). Every machine that runs a Slurm daemon or a Slurm command
reads slurm.conf, so every machine needs the new copy.

A change goes out in three steps:

1. Put the new slurm.conf wherever new machines get slurm.conf at boot ([Part 3]({filename}2024-slurm-aws-part3.md)), so workers that start later get the new copy.
2. Copy the new slurm.conf onto every running machine (the controller, the login nodes, and the workers that are up), with whatever remote command tool the cluster already uses: SSH, AWS Systems Manager's Run Command, or a configuration management tool.
3. Run `scontrol reconfigure` on the controller, which tells `slurmctld` and every running `slurmd` to reread slurm.conf. A few changes, which the slurm.conf man page lists, need the daemons restarted instead.

Slurm also has a configless mode, set with
`SlurmctldParameters=enable_configless`, where `slurmd` and the Slurm
commands fetch slurm.conf from `slurmctld` in place of a local copy.
In configless mode, the controller holds the only copy of slurm.conf,
and each `slurmd` needs only the controller's address when the
`slurmd` starts.

# Next Up

[Part 5]({filename}2024-slurm-aws-part5.md) covers the cluster itself: how to define partitions and node
pools, how to pick instance types and fill in `CPUs` and `RealMemory`
for each instance type, and the limits that keep a partition from
starting too many instances.

# References

- [Slurm Power Saving Guide](https://slurm.schedmd.com/power_save.html)
- [scontrol man page](https://slurm.schedmd.com/scontrol.html)
- [slurm.conf man page](https://slurm.schedmd.com/slurm.conf.html)
- [Slurm configless mode](https://slurm.schedmd.com/configless_slurm.html)
- [EC2 RunInstances API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_RunInstances.html)
- [boto3 retries](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/retries.html)
