Title: Slurm on AWS: Part 1: Faking a Data Center
Date: 2024-10-07 12:00
Category: Computer Science
Tags: slurm, aws, hpc, ec2, python, bash

[TOC]

# Summary

This is the first post in a five-part series about running a
[Slurm](https://slurm.schedmd.com/) cluster on AWS, where the worker
nodes are EC2 instances that get created when jobs need them and
terminated when the jobs are done. I ran a cluster built this way at a
previous job, and this series writes down how it worked.

The series is divided into four parts:

- Part 1 (this post) - how Slurm is made to think it lives in a data center
- [Part 2]({filename}2024-slurm-aws-part2.md) - storage: the login node, the shared filesystem, the scratch filesystem, and S3
- [Part 3]({filename}2024-slurm-aws-part3.md) - starting up the controller and the workers, the machine image, and instance types for many partitions
- [Part 4]({filename}2024-slurm-aws-part4.md) - the scripts that glue Slurm to the EC2 API
- [Part 5]({filename}2024-slurm-aws-part5.md) - the cluster itself: partitions, instance types, and node pools

The code in this post is short sketches of each script, with error
handling left out. [Part 4]({filename}2024-slurm-aws-part4.md) has the full scripts.

# The Problem

Slurm is a job scheduler for HPC (high-performance computing) clusters.
Users submit batch jobs with `sbatch`, and the Slurm controller daemon,
`slurmctld`, decides which machines run which jobs. Each worker machine
runs a Slurm daemon, `slurmd`, that launches jobs and reports back to the
controller.

Slurm was written for clusters in a server room. The configuration file
`slurm.conf`, which every machine in the cluster has a copy of, lists
every node by name, along with its CPU count and memory:

```text
NodeName=node[001-128] CPUs=32 RealMemory=250000
PartitionName=batch Nodes=node[001-128] Default=YES State=UP
```

A partition is Slurm's name for a queue: a named group of nodes that
jobs get submitted to.

Suppose the `batch` partition needs all 128 nodes during a large batch
run and almost none on a quiet weekend. In a server room, the 128
machines sit in the rack either way. On AWS, each EC2 instance is
billed for as long as the instance runs, whether or not the instance is
running a job, so the cluster should run 128 instances during the batch
run and close to zero on the weekend. Slurm has no built-in notion of a
cloud provider, so the fixed list of 128 node names in `slurm.conf` has
to line up with a changing set of EC2 instances.

# Power Saving

Slurm already has the feature we need. To save electricity in a data
center, Slurm can power off idle nodes and power them back on when jobs
show up. The [Slurm Power Saving Guide](https://slurm.schedmd.com/power_save.html)
covers the details. The parts that matter here are a handful of
settings in `slurm.conf`:

```text
ResumeProgram=/usr/sbin/slurm_resume.sh
SuspendProgram=/usr/sbin/slurm_suspend.sh
SuspendTime=300
SuspendTimeout=60
ResumeTimeout=900
SuspendExcParts=debug
```

When a pending job needs nodes that are powered down, `slurmctld` runs
`ResumeProgram`. When a node has sat idle for `SuspendTime` seconds,
`slurmctld` runs `SuspendProgram`. Both programs run on the controller
machine, as the user named by `SlurmUser` in `slurm.conf` (here,
`slurm`), and both receive one argument: the names of the nodes, written
as a Slurm hostlist expression like `node[001-003,007]`.

Slurm does not care what the two programs do. In a server room they
might send a wake-on-LAN packet or talk to a power distribution unit.
On AWS, the resume program creates EC2 instances and the suspend
program terminates them. Slurm hands over a list of names, then waits
for those nodes to check in.

# Cloud Nodes

The second piece is the node state `CLOUD`:

```text
NodeName=node[001-128] CPUs=32 RealMemory=250000 State=CLOUD
```

A `CLOUD` node starts out powered down, and the controller does not
know its network address. For an ordinary node, the address defaults to
the node name, which the server room's DNS resolves. On AWS, nothing
resolves `node001`, and each new instance gets a new private IP
address. Something has to tell the controller the address of each
worker after the worker boots; in this cluster, the worker does that
itself, with `scontrol update` (see Worker User Data below).

Put the two pieces together and the controller sees a rack of 128
powered-down machines named `node001` through `node128`, none of which
exist. When a job needs four of them, the controller runs
`ResumeProgram` with four names, and four EC2 instances need to show
up, boot, take those four names, and start `slurmd`.

# Controller and Worker Scripts

The cluster has two kinds of machines, the controller and the workers,
and the glue between Slurm and EC2 is split between them:

- **Controller**, one long-lived EC2 instance running `slurmctld`:
    - `slurm_resume.sh`, a Bash script that `slurmctld` runs as `ResumeProgram`
    - `slurm_suspend.sh`, a Bash script that `slurmctld` runs as `SuspendProgram`
    - `slurm_scaling.py`, a Python script that the two Bash scripts call once per node name, and the only script that creates or terminates instances
    - `slurm_reaper.py`, a Python script that cron runs every 20 minutes to clean up when Slurm's records and EC2's records disagree
- **Workers**, short-lived EC2 instances running `slurmd`:
    - the worker user data, a Bash script stored in the `slurm-worker` EC2 launch template, which runs once on each new worker at first boot

All four controller scripts live in `/usr/sbin/` on the controller.
Nothing on a worker calls the EC2 API to create or terminate
instances; a worker only reads its own tags.

![The controller instance holds the Slurm node list, slurmctld, slurm_resume.sh, slurm_suspend.sh, slurm_scaling.py, and slurm_reaper.py. slurmctld runs slurm_resume.sh when a pending job needs powered-down nodes and slurm_suspend.sh when a node is idle for SuspendTime. Both scripts call slurm_scaling.py with a node name and up or down, and slurm_scaling.py calls run_instances and terminate_instances on EC2. slurm_reaper.py, run by cron, reads the node list with scontrol show nodes and reads and terminates EC2 instances. EC2 starts the worker instance, tagged Name=node001, whose user data starts slurmd and registers with slurmctld.](/images/slurm-aws-concept.svg)

slurm_scaling.py tags each new instance with two tags: Name, set to
the Slurm node name, and Cluster, set to the cluster's name. The
instance for `node001` carries the tag Name=node001. The scripts keep no other
record of which instance belongs to which node:

- The worker user data reads the new instance's own Name tag to find out which Slurm node the instance is supposed to be.
- slurm_scaling.py looks up instances by Name and Cluster tags to find the instance to terminate.
- slurm_reaper.py matches Slurm nodes to instances by Name tag.

The Cluster tag lets several Slurm clusters share one AWS account.
Each cluster has its own controller and its own `slurm.conf`, and two
clusters can both have a node named `node001`; a Name tag alone would
let a development cluster's slurm_scaling.py terminate the production
cluster's `node001`. Every EC2 lookup in these scripts filters on
Cluster as well as Name, and the value is the same string as
`ClusterName` in that cluster's `slurm.conf`. The controller's IAM role
can enforce the same boundary with a condition on the Cluster tag, so
a bug in one cluster's scripts cannot terminate another cluster's
instances.

A suspend terminates the instance and never stops the instance. A
stopped instance keeps its disk and costs money for storage, and a node
that comes back from a stop brings back whatever state the last job
left behind. Every node in this cluster boots from the same machine
image and starts clean.

# Controller Scripts

## slurm_resume.sh and slurm_suspend.sh

`slurmctld` runs slurm_resume.sh on the controller, as the `slurm` user,
with one hostlist argument. The script expands the hostlist into node
names with `scontrol show hostnames` and calls slurm_scaling.py once per
node name:

```bash
#!/bin/bash
# /usr/sbin/slurm_resume.sh, run by slurmctld on the controller
LOG=/var/log/slurm_scaling.log
for node_name in $(scontrol show hostnames "$1"); do
    echo "$(date) resume $node_name" >> $LOG
    /usr/sbin/slurm_scaling.py "$node_name" up >> $LOG 2>&1
done
```

slurm_suspend.sh is the same script with `resume` changed to `suspend`
and `up` changed to `down`. `slurmctld` does not record the output of
either program, so both scripts append to `/var/log/slurm_scaling.log`
on the controller, including any EC2 API errors from slurm_scaling.py.
The controller's setup creates that log file and makes the `slurm` user
its owner. When a node never comes up, `/var/log/slurm_scaling.log` on
the controller is the first place to look.

## slurm_scaling.py

slurm_scaling.py takes a node name and the word `up` or `down`. The
sketch below uses boto3, the AWS SDK (software development kit) for
Python. boto3 gets its AWS credentials from the controller's IAM
(Identity and Access Management) instance role, which allows the EC2
calls below:

```python
#!/usr/bin/env python3
# /usr/sbin/slurm_scaling.py NODE_NAME up|down
import sys
import boto3

ec2 = boto3.client("ec2")
CLUSTER = "example"  # same as ClusterName in slurm.conf

def pick_instance(node_name):
    # Every node in the single batch partition is the same instance type
    return "r7i.8xlarge", True  # instance type, use spot

def instances_tagged(node_name):
    # Every instance for this node that is not terminated
    response = ec2.describe_instances(Filters=[
        {"Name": "tag:Name", "Values": [node_name]},
        {"Name": "tag:Cluster", "Values": [CLUSTER]},
        {"Name": "instance-state-name",
         "Values": ["pending", "running", "stopping", "stopped"]},
    ])
    return [i for r in response["Reservations"] for i in r["Instances"]]

def up(node_name):
    instances = instances_tagged(node_name)
    if any(i["State"]["Name"] == "pending" for i in instances):
        return  # an instance for this node is already starting
    for i in instances:
        # leftover instance from an earlier failure
        ec2.terminate_instances(InstanceIds=[i["InstanceId"]])
    instance_type, use_spot = pick_instance(node_name)
    tags = [{"Key": "Name", "Value": node_name},
            {"Key": "Cluster", "Value": CLUSTER}]
    request = dict(
        LaunchTemplate={"LaunchTemplateName": "slurm-worker"},
        InstanceType=instance_type,
        MinCount=1, MaxCount=1,
        TagSpecifications=[{"ResourceType": "instance", "Tags": tags}],
    )
    if use_spot:
        request["InstanceMarketOptions"] = {"MarketType": "spot"}
    ec2.run_instances(**request)

def down(node_name):
    for i in instances_tagged(node_name):
        ec2.terminate_instances(InstanceIds=[i["InstanceId"]])

node_name, command = sys.argv[1], sys.argv[2]
if command == "up":
    up(node_name)
elif command == "down":
    down(node_name)
```

`up` terminates any leftover instance for the node before starting a
new instance, so two instances never claim one Slurm node.

`pick_instance` is where the instance type gets chosen. Slurm passes
nothing but node names, so slurm_scaling.py has to decide which EC2
instance type each node becomes, and whether to request a spot instance
(spare EC2 capacity sold at a discount, which AWS can take back with
two minutes' warning) or an on-demand instance (full price, never taken
back). With one partition, one hardcoded line does the job. The `CPUs`
and `RealMemory` values in `slurm.conf` play no part in this choice:
Slurm uses those values to decide how many jobs fit on a node, AWS never
sees them, and keeping them in step with the instance type is the
cluster administrator's job. [Part 3]({filename}2024-slurm-aws-part3.md) covers picking instance types for
many partitions.

The `slurm-worker` launch template holds everything shared by all
workers: the machine image, network, security groups, disk, IAM role,
and the worker user data.

# Worker User Data

EC2 user data is a shell script, supplied by whoever launches the
instance, that runs as root when the instance first boots. The worker
user data is stored in the `slurm-worker` launch template, so every
worker that slurm_scaling.py starts runs the same script.

Slurm knows nothing about the instance until the worker user data
connects the instance to the controller. The sketch below is that part
of the script. The script asks the instance metadata service, an HTTP
endpoint at `169.254.169.254` that every EC2 instance can query for
facts about itself, for the instance ID, region, and private hostname;
the first `curl` call gets a session token, which the metadata service
requires on every later request. The script then reads the instance's
Name tag, which slurm_scaling.py set to the Slurm node name:

```bash
#!/bin/bash
# Worker user data, stored in the slurm-worker launch template.
# Runs as root on each new worker instance at first boot.
IMDS=http://169.254.169.254/latest
TOKEN=$(curl -s -X PUT $IMDS/api/token \
    -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
meta() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" $IMDS/meta-data/$1; }

INSTANCE_ID=$(meta instance-id)
REGION=$(meta placement/region)
NODE_NAME=$(aws ec2 describe-tags --region $REGION \
    --filters "Name=resource-id,Values=$INSTANCE_ID" "Name=key,Values=Name" \
    --query 'Tags[0].Value' --output text)

hostnamectl set-hostname "$NODE_NAME"

# Part 3: mount shared filesystems, create users,
# install the MUNGE key and slurm.conf

systemctl start slurmd
scontrol update NodeName="$NODE_NAME" NodeAddr="$(meta local-hostname)"
```

The `aws ec2 describe-tags` call needs the worker's IAM role to allow
`ec2:DescribeTags`.

The last line runs on the worker, as root, and sends a request over the
network to `slurmctld` on the controller. The request sets the
`NodeAddr` that the Cloud Nodes section says the controller lacks, and
from then on the controller can reach the worker's `slurmd` and send it
jobs. `scontrol` on the worker finds the controller through the
worker's copy of `slurm.conf`, and `slurmctld` trusts the request
because the worker has the cluster's MUNGE key (MUNGE is the shared-key
authentication service Slurm daemons use to trust each other). [Part 3]({filename}2024-slurm-aws-part3.md)
covers the rest of the worker user data, including where those two
files come from.

# The Reaper

Slurm's power saving assumes a powered-off machine stays in the rack
until Slurm turns the machine back on. On AWS, instances disappear and
misbehave on their own: AWS reclaims spot instances, an API call in
slurm_scaling.py fails partway through, or a worker boots and never
registers. Each of these leaves Slurm's picture of the cluster out of
step with what EC2 is running.

The reaper is a Python script on the controller,
`/usr/sbin/slurm_reaper.py`, which cron runs every 20 minutes, as root,
from this line in `/etc/cron.d/slurm_reaper` on the controller:

```text
*/20 * * * * root /usr/sbin/slurm_reaper.py
```

The reaper reads Slurm's node list with `scontrol show nodes` and EC2's
instance list with a `describe_instances` call filtered on the
Cluster tag, then matches the two lists by Name tag. The block below
gives the reaper's logic in pseudocode, and [Part 4]({filename}2024-slurm-aws-part4.md) has the real script:

```text
nodes = scontrol show nodes
instances = running EC2 instances with tag Cluster=example
for instance in instances:
    node = the Slurm node named by the instance's Name tag
    if there is no such node, or node is powered down:
        terminate(instance)       # costs money, does no work
for node in nodes:
    if node is down and no instance has its name:
        scontrol update: reset node to powered down
```

The two loops cover the two kinds of drift. An instance with no working
Slurm node behind it is wasted money. A Slurm node marked down with no
instance behind it is lost capacity, because the controller will not
schedule jobs onto a down node until someone resets it. Without the
reaper, both kinds of drift pile up, and over a few weeks partitions
lose nodes and the AWS bill grows.

# The Lifecycle of a Job

The sequence diagram below follows one job from `sbatch` to
termination:

![A sequence diagram with five participants: the user, slurmctld on the controller, the controller scripts slurm_resume.sh, slurm_suspend.sh, and slurm_scaling.py, EC2, and the worker instance. The user runs sbatch. slurmctld runs ResumeProgram with a hostlist. The controller scripts call run_instances with a Name tag per node. EC2 boots the worker from the launch template. The worker user data reads the instance's Name tag, sets the hostname, and starts slurmd, then runs scontrol update to send slurmctld the worker's address. slurmctld starts the job on the worker, and the worker reports the job finished. After the node sits idle for SuspendTime seconds, slurmctld runs SuspendProgram, and the controller scripts call terminate_instances.](/images/slurm-aws-job-lifecycle.svg)

From one node's point of view, the same lifecycle is a set of states.
The `sinfo` command shows them with a suffix on the state name: `~` for
powered down, `#` for powering up, and `%` for powering down.

![A state diagram for one node. A powered-down node (idle~) moves to powering up (alloc#) when a job needs the node. Powering up moves to allocated when slurmd registers, or to down when there is no registration within ResumeTimeout. Allocated moves to idle when the job finishes, and idle moves back to allocated for the next job. Idle moves to powering down (idle%) after SuspendTime, and powering down moves to powered down after SuspendTimeout. The reaper resets a down node to powered down.](/images/slurm-aws-node-states.svg)

# Timeouts

Three settings control the timing:

- `SuspendTime=300`: a node idle for five minutes gets terminated. A shorter time saves money between jobs; a longer time saves boot time when jobs arrive in waves.
- `SuspendTimeout=60`: after running slurm_suspend.sh, the controller waits a minute before treating the node as powered off and available to resume.
- `ResumeTimeout=900`: a resumed node has 15 minutes to register. EC2 needs a minute or two to start an instance, and the worker user data needs several more to mount filesystems and start `slurmd`.

If a node does not register within `ResumeTimeout`, the controller
marks the node down and requeues the job, which then waits for another
node. A `ResumeTimeout` that is too short turns every slow boot into a
down node for the reaper to clean up.

`SuspendExcParts=debug` keeps the `debug` partition from ever powering
down. The `debug` partition's one node is the controller itself, an
ordinary node with a fixed address and no `CLOUD` state, and without
the exclusion `slurmctld` would run slurm_suspend.sh on the controller's
own node name.

# Next Up

[Part 2]({filename}2024-slurm-aws-part2.md) covers storage: the login node
where users submit jobs, the shared and scratch filesystems
that the workers mount, and how data gets from S3 to the workers.

# References

- [Slurm Power Saving Guide](https://slurm.schedmd.com/power_save.html)
- [slurm.conf man page](https://slurm.schedmd.com/slurm.conf.html)
- [scontrol man page](https://slurm.schedmd.com/scontrol.html)
- [EC2 RunInstances API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_RunInstances.html)
- [EC2 spot instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)
