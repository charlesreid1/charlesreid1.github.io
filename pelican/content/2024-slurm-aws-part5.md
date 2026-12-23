Title: Slurm on AWS: Part 5: Partitions, Instance Types, and Node Pools
Date: 2024-11-04 12:00
Category: Computer Science
Tags: slurm, aws, hpc, ec2
Status: draft

[TOC]

# Summary

This is the last post in a five-part series about running a
[Slurm](https://slurm.schedmd.com/) cluster on AWS, where the worker
nodes are EC2 instances that get created when jobs need them and
terminated when the jobs are done.

- [Part 1]({filename}2024-slurm-aws-part1.md) - how Slurm is made to think it lives in a data center
- [Part 2]({filename}2024-slurm-aws-part2.md) - storage: the login node, the shared filesystem, the scratch filesystem, and S3
- [Part 3]({filename}2024-slurm-aws-part3.md) - starting up the controller and the workers, the machine image, and instance types for many partitions
- [Part 4]({filename}2024-slurm-aws-part4.md) - the scripts that glue Slurm to the EC2 API
- Part 5 (this post) - the cluster itself: partitions, instance types, and node pools

The examples in the earlier posts had one or two partitions. The
cluster below has three partitions and five node pools, and each pool
is one EC2 instance type.

# Node Definitions

A `NodeName` line in slurm.conf defines a node pool: a range of
identically sized nodes, which in this cluster means one instance type.

```text
NodeName=highmem[001-016] CPUs=32 RealMemory=250000 State=CLOUD
```

`CPUs` and `RealMemory` (in megabytes) have to describe the instance
that slurm_scaling.py starts for the pool ([Part 3]({filename}2024-slurm-aws-part3.md)). On EC2, `CPUs`
counts vCPUs, and a vCPU is one hardware thread, so the 32 vCPUs of an
r7i.8xlarge are 16 cores with two threads each.

To get the numbers, start one instance of each type from the worker
machine image and run `slurmd -C` on the instance. `slurmd -C` prints a
`NodeName` line with the CPUs, sockets, cores, threads, and memory that
`slurmd` detects. Copy `CPUs` from that line, and set `RealMemory` a few
percent below the detected memory. Two instances of one type can report
slightly different amounts of memory, and `slurmctld` refuses to
schedule jobs on a node that registers with less memory than slurm.conf
promises.

# Partitions and Node Pools

A partition can hold more than one node pool. The example below has
three partitions and five pools:

```text
NodeName=batch-small[001-064]  CPUs=4  RealMemory=15000  Weight=1   State=CLOUD
NodeName=batch-medium[001-064] CPUs=16 RealMemory=60000  Weight=10  State=CLOUD
NodeName=batch-large[001-032]  CPUs=32 RealMemory=120000 Weight=100 State=CLOUD
NodeName=highmem[001-016]      CPUs=32 RealMemory=250000 State=CLOUD
NodeName=ondemand[001-016]     CPUs=16 RealMemory=60000  State=CLOUD

PartitionName=batch    Nodes=batch-small[001-064],batch-medium[001-064],batch-large[001-032] Default=YES State=UP
PartitionName=highmem  Nodes=highmem[001-016]  State=UP
PartitionName=ondemand Nodes=ondemand[001-016] State=UP
```

The instance type table in slurm_scaling.py ([Part 4]({filename}2024-slurm-aws-part4.md)) gets one entry
per pool:

```python
INSTANCE_TYPES = {
    # node name prefix -> (instance type, use spot)
    "batch-small": ("m7i.xlarge", True),
    "batch-medium": ("m7i.4xlarge", True),
    "batch-large": ("m7i.8xlarge", True),
    "highmem": ("r7i.8xlarge", True),
    "ondemand": ("m7i.4xlarge", False),
}
```

![The batch partition holds three node pools: batch-small (m7i.xlarge, Weight=1), batch-medium (m7i.4xlarge, Weight=10), and batch-large (m7i.8xlarge, Weight=100), all spot. The highmem partition holds the highmem pool (r7i.8xlarge, spot). The ondemand partition holds the ondemand pool (m7i.4xlarge, on-demand).](/images/slurm-aws-partitions.svg)

## Several Sizes in One Partition

The `batch` partition holds three sizes of instance, and `Weight` picks
among them. Slurm gives a job the lowest-weight nodes that satisfy the
job's request. A job asking for 2 CPUs and 4 GB lands on a
`batch-small` node, the smallest and cheapest instance that fits. A job
asking for 24 CPUs does not fit on a `batch-small` or `batch-medium`
node, so Slurm resumes a `batch-large` node. Users submit every job to
`batch`, and Slurm picks the instance size.

## Spot and On-Demand Partitions

Spot instances cost much less than on-demand instances, and AWS can
take a spot instance back with two minutes' warning. Jobs that can
start over from the beginning, or from a checkpoint, belong in spot
partitions. Jobs that cannot afford an interruption, such as a
multi-day job with no checkpoints, go to the `ondemand` partition with
`sbatch --partition=ondemand`. The `ondemand` pool is small on purpose,
because each of its instances costs full price.

## Partitions per Workload

A cluster shared by several teams can give each team's workload its own
partition: i4i instances for a workload that needs local NVMe disks, or
small instances for a workload of many small jobs. Each team can then
change its partition's instance types and limits without touching the
other teams' partitions.

# Limits

The size of each `NodeName` range is the hard cap on instances.
`batch-large[001-032]` can never start more than 32 instances, however
many jobs are waiting. The node ranges are the main cost control in the
cluster, so each range should be no bigger than the bill the pool is
allowed to run up. The partition setting `MaxNodes` sets a different
cap: the most nodes any one job in the partition can use.

Three more settings keep a single job from holding an instance longer,
or holding more of an instance, than the job needs:

```text
PartitionName=batch ... DefaultTime=04:00:00 MaxTime=2-00:00:00
DefMemPerCPU=3500
```

`DefaultTime` gives a job submitted without `--time` a four-hour limit,
and `MaxTime` stops any job in `batch` at two days. A job stuck in a
loop with no time limit keeps its instance running, and billed, until
someone notices.

`DefMemPerCPU` gives a job that asks for CPUs and no memory 3500 MB per
CPU. Without `DefMemPerCPU`, Slurm gives that job all of the node's
memory, and no other job fits on the node.

# Scheduling Settings

Five lines in slurm.conf set how jobs share instances and which jobs
start first:

```text
SchedulerType=sched/backfill
SelectType=select/cons_tres
SelectTypeParameters=CR_CPU_Memory
TaskPlugin=task/cgroup
ProctrackType=proctrack/cgroup
```

`select/cons_tres` with `CR_CPU_Memory` makes Slurm count CPUs and
memory as consumable resources, so several jobs share one instance
until the instance runs out of CPUs or memory. Without consumable
resources, Slurm gives each job whole nodes, and a 1-CPU job holds a
32-CPU instance.

`sched/backfill` lets Slurm start small jobs ahead of a large waiting
job, as long as the small jobs finish before the large job could start.
Backfill needs a time limit on every job, which is a second reason to
set `DefaultTime`.

The two cgroup plugins use Linux control groups (cgroups) to hold each
job to the CPUs and memory the job asked for. A job that uses more
memory than the job requested gets killed before the job starves the
other jobs on the instance. A cgroup.conf file next to slurm.conf turns
the limits on with `ConstrainCores=yes` and `ConstrainRAMSpace=yes`.

When jobs share an instance, `SuspendTime` ([Part 1]({filename}2024-slurm-aws-part1.md)) starts counting when
the last job on the instance ends.

# Changing a Pool's Instance Type

Moving a pool to a newer instance type takes four steps:

1. Drain the pool with `scontrol update NodeName=batch-medium[001-064] State=DRAIN`, so no new jobs start on the pool. Running jobs finish, Slurm suspends the idle nodes as usual, and `sinfo` shows the pool as `drained~` once every instance is gone.
2. Change the pool's entry in the instance type table in slurm_scaling.py.
3. Change `CPUs` and `RealMemory` on the pool's `NodeName` line to match the new instance type, and push the new slurm.conf ([Part 4]({filename}2024-slurm-aws-part4.md)).
4. Return the pool to service with `scontrol update NodeName=batch-medium[001-064] State=RESUME`.

The pool keeps its node names, so no partition line changes. A naming
convention that puts the instance type in the node name ([Part 3]({filename}2024-slurm-aws-part3.md))
makes this change larger: every node in the pool gets a new name, and
every partition line that lists the pool changes with the names.

# References

- [slurm.conf man page](https://slurm.schedmd.com/slurm.conf.html)
- [cgroup.conf man page](https://slurm.schedmd.com/cgroup.conf.html)
- [Slurm consumable resources](https://slurm.schedmd.com/cons_tres.html)
- [Slurm scheduling configuration guide](https://slurm.schedmd.com/sched_config.html)
- [EC2 instance types](https://aws.amazon.com/ec2/instance-types/)
