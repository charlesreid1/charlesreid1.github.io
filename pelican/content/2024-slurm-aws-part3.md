Title: Slurm on AWS: Part 3: Controllers and Workers
Date: 2024-10-21 12:00
Category: Computer Science
Tags: slurm, aws, hpc, ec2, bash
Status: draft

[TOC]

# Summary

This is the third post in a five-part series about running a
[Slurm](https://slurm.schedmd.com/) cluster on AWS, where the worker
nodes are EC2 instances that get created when jobs need them and
terminated when the jobs are done.

- [Part 1]({filename}2024-slurm-aws-part1.md) - how Slurm is made to think it lives in a data center
- [Part 2]({filename}2024-slurm-aws-part2.md) - storage: the login node, the shared filesystem, the scratch filesystem, and S3
- Part 3 (this post) - starting up the controller and the workers, the machine image, and instance types for many partitions
- [Part 4]({filename}2024-slurm-aws-part4.md) - the scripts that glue Slurm to the EC2 API
- [Part 5]({filename}2024-slurm-aws-part5.md) - the cluster itself: partitions, instance types, and node pools

[Part 1]({filename}2024-slurm-aws-part1.md) ended with a worker that boots, learns its Slurm node name from
its Name tag, starts `slurmd`, and tells the controller its address.
[Part 2]({filename}2024-slurm-aws-part2.md) laid out the login node and the filesystems. This post
covers everything else the controller and the workers need before Slurm
can run a job on them.

# Two Kinds of Machine

The cluster has one controller and many workers, and the two kinds of
machine are built for opposite lifetimes:

- **Controller:** one EC2 instance that runs for weeks or months. The controller runs `slurmctld` and the scripts from [Part 1]({filename}2024-slurm-aws-part1.md).
- **Workers:** EC2 instances that live for one job or a few hours of jobs. Each worker runs `slurmd`, which starts jobs and reports back to `slurmctld`.

Users work on neither kind of machine: users log in to the login node
from [Part 2]({filename}2024-slurm-aws-part2.md) and submit jobs from the login node with `sbatch`.

Everything a worker needs to join the cluster has to arrive in the few
minutes between `run_instances` and `ResumeTimeout`, and anything a
worker writes to its own disk is gone when the instance terminates.
Those two facts drive most of the choices below.

![Users submit jobs with sbatch on the login node, which sends the jobs to slurmctld on the controller instance. The controller runs slurmctld and the Part 1 scripts, and three worker instances run slurmd, which talks to slurmctld. The login node, the controller, and every worker get the same cluster configuration: slurm.conf, the MUNGE key, and the users.](/images/slurm-aws-architecture.svg)

# The Controller

The cluster in this series runs one controller. Slurm can also run a
backup controller, listed as a second `SlurmctldHost` line in
`slurm.conf`, which takes over when the primary controller stops
responding; this series keeps to one controller for simplicity.

With one controller, a dead controller instance means no new jobs start
and no nodes get resumed or suspended until a replacement controller is
running. The replacement controller has to pick up where the old
controller left off. `slurmctld` saves the job queue and node states to
the directory named by `StateSaveLocation` in `slurm.conf`. With that
directory on the shared filesystem from [Part 2]({filename}2024-slurm-aws-part2.md), a replacement controller
mounts the same directory and reads the saved state when `slurmctld` starts.

Every machine in the cluster finds the controller through `slurm.conf`:

```text
SlurmctldHost=controller(10.0.1.23)
```

A replacement controller gets a new private IP address. Either
`slurm.conf` names the controller by an address that survives a
replacement, such as a DNS name or a private IP address reserved for the
controller, or every node needs a new copy of `slurm.conf` with the new
address, by whatever route `slurm.conf` reaches the nodes.

# Setup on Every Machine

Four things have to match on the login node, the controller, and every
worker:

- **`slurm.conf`:** every Slurm daemon and command reads `slurm.conf` to find the controller and the list of nodes.
- **MUNGE key:** MUNGE, the authentication service Slurm daemons use to trust each other, accepts a message only if the sender and the receiver have the same key. A worker with a different key is a worker the controller ignores.
- **User IDs and group IDs:** `slurmd` runs each job as the numeric user ID of the user who submitted the job, and the shared filesystem records file owners as numeric IDs. A user whose ID differs between the login node and a worker gets a job that fails to start, or files the user cannot read.
- **Filesystems:** the shared and scratch filesystems from [Part 2]({filename}2024-slurm-aws-part2.md), mounted at the same paths on every machine that uses them, so a job finds its directory and files on any worker.

The cluster can deliver these four things by any route: baked into the
machine image, fetched at boot from object storage, or pushed by a
configuration management tool, and the users can come from a directory
service such as LDAP. Whatever the route, the MUNGE key stays out of the
user data script itself, because any process on the instance can read
the user data through the metadata service.

The login node needs `slurm.conf`, the MUNGE key, `munge`, and Slurm's
commands, so that `sbatch` on the login node can reach `slurmctld`.
The login node runs no Slurm daemon and never appears in the node list.

# Worker User Data

Workers boot from a prebuilt machine image (covered below) that already
has Slurm and MUNGE installed, so the worker user data only configures
the instance. In order, the worker user data:

1. Reads the instance's Name tag to learn its Slurm node name, and sets the hostname to that name ([Part 1]({filename}2024-slurm-aws-part1.md)).
2. Mounts the shared filesystem at `/shared` and the scratch filesystem at `/scratch`.
3. Creates the cluster's users and groups, with the same IDs as on every other machine.
4. Installs the cluster's MUNGE key and starts `munge`.
5. Installs the cluster's `slurm.conf`.
6. Starts `slurmd` and runs `scontrol update` to send the controller its address ([Part 1]({filename}2024-slurm-aws-part1.md)).

The controller's user data runs steps 3 through 5 as well, mounts the
shared filesystem, which holds the controller's state directory, then sets
the controller's hostname to the name in `SlurmctldHost`, starts
`slurmctld`, and installs the [Part 1]({filename}2024-slurm-aws-part1.md) scripts, the log file the scripts
write to, and the reaper's cron file.

# One Cluster per Environment

Teams that define their infrastructure as code usually deploy one copy
of the whole stack per environment: development, staging, and
production. For Slurm, one copy per environment means one complete
cluster per environment, each with its own login node and filesystems,
its own controller, its own
`slurm.conf` and partitions, its own state directory, its own worker
launch template, its own MUNGE key, and its own value of the Cluster
tag from [Part 1]({filename}2024-slurm-aws-part1.md). The clusters can share one AWS account, because the
Cluster tag keeps each cluster's scripts away from every other
cluster's instances.

Each cluster's pieces get wired together at different moments, on
different machines:

- **Controller deployment:** the controller's address goes into that cluster's `slurm.conf`, and the cluster's Cluster tag value and worker launch template name go into slurm_scaling.py on the controller.
- **Controller boot:** the controller mounts that cluster's state directory. Two controllers sharing one state directory would overwrite each other's job queues.
- **Worker launch:** slurm_scaling.py, on the controller, puts the Name and Cluster tags on the new instance.
- **Worker boot:** the worker user data, on the worker, reads the Name tag and installs that cluster's `slurm.conf` and MUNGE key.
- **Worker registration:** `scontrol update`, on the worker, sends the worker's address to that cluster's controller.

A mistake at any one of these moments, such as a development worker
launch template that hands workers the production cluster's
`slurm.conf`, produces a worker that boots but never registers with its
own controller.

# Machine Image

A worker boots from an AMI (Amazon Machine Image, the disk image an
instance starts from) that already has Slurm, MUNGE, and the software
jobs need. Installing all of that at boot would eat into the 15-minute
`ResumeTimeout`, and every boot would repeat the same installs. With a
prebuilt image, a worker goes from `run_instances` to a registered
`slurmd` in a few minutes.

Rebuilding the image, for operating system patches or new software,
means putting the new image ID in the `slurm-worker` launch template.
Workers started after the change boot the new image, and workers
already running keep the old image until they terminate.

The controller and the workers must run compatible Slurm versions.
`slurmd` may run an older Slurm release than `slurmctld`, within the
range the Slurm upgrade guide allows, and never a newer release than
`slurmctld`. A Slurm upgrade updates the controller first and the
worker image second.

# Instance Types for Many Partitions

In [Part 1]({filename}2024-slurm-aws-part1.md), the cluster had one partition, and `pick_instance` in
slurm_scaling.py returned one hardcoded instance type. A real cluster
has several partitions on different instance types, some on spot
instances and some on on-demand instances:

```text
NodeName=node[001-128] CPUs=32 RealMemory=250000 State=CLOUD
NodeName=small[001-064] CPUs=4 RealMemory=15000 State=CLOUD
PartitionName=batch Nodes=node[001-128] Default=YES State=UP
PartitionName=small Nodes=small[001-064] State=UP
```

Slurm still passes slurm_scaling.py nothing but node names, so the
mapping from node name to instance type has to live somewhere. The
simplest place is a table in slurm_scaling.py, keyed by the node name
with its digits removed:

```python
# node name prefix -> (instance type, use spot)
INSTANCE_TYPES = {
    "node": ("r7i.8xlarge", True),
    "small": ("m7i.xlarge", False),
}

def pick_instance(node_name):
    prefix = node_name.rstrip("0123456789")  # "small012" -> "small"
    return INSTANCE_TYPES[prefix]
```

The table repeats information from `slurm.conf`, so adding a partition
means editing both files. Two other places can hold the mapping:

- **Node features in `slurm.conf`:** a node definition can carry `Features=m7i.xlarge,ondemand`, and slurm_scaling.py reads the features with `scontrol show node small012`. The mapping then lives in `slurm.conf` alone.
- **The node name itself:** a naming convention such as `m7i_xlarge_small_[001-064]` lets slurm_scaling.py parse the instance type out of the name, at the cost of long node names.

Wherever the mapping lives, the `CPUs` and `RealMemory` values still
have to match the instance type by hand. An r7i.8xlarge has 32 vCPUs
and 256 GiB of memory, an m7i.xlarge has 4 vCPUs and 16 GiB, and the
`RealMemory` values above (in megabytes) leave some memory for the
operating system. [Part 5]({filename}2024-slurm-aws-part5.md) covers how to get those numbers for each
instance type.

# Next Up

[Part 4]({filename}2024-slurm-aws-part4.md) shows the full scripts from [Part 1]({filename}2024-slurm-aws-part1.md): slurm_resume.sh,
slurm_suspend.sh, slurm_scaling.py, the reaper, and keeping
`slurm.conf` the same on every node.

# References

- [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [EC2 launch templates](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-templates.html)
- [MUNGE](https://dun.github.io/munge/)
- [slurm.conf man page](https://slurm.schedmd.com/slurm.conf.html)
- [Slurm upgrade guide](https://slurm.schedmd.com/upgrades.html)
