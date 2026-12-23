Title: Slurm on AWS: Part 2: Storage
Date: 2024-10-14 12:00
Category: Computer Science
Tags: slurm, aws, hpc, ec2
Status: draft

[TOC]

# Summary

This is the second post in a five-part series about running a
[Slurm](https://slurm.schedmd.com/) cluster on AWS, where the worker
nodes are EC2 instances that get created when jobs need them and
terminated when the jobs are done.

- [Part 1]({filename}2024-slurm-aws-part1.md) - how Slurm is made to think it lives in a data center
- Part 2 (this post) - storage: the login node, the shared filesystem, the scratch filesystem, and S3
- [Part 3]({filename}2024-slurm-aws-part3.md) - starting up the controller and the workers, the machine image, and instance types for many partitions
- [Part 4]({filename}2024-slurm-aws-part4.md) - the scripts that glue Slurm to the EC2 API
- [Part 5]({filename}2024-slurm-aws-part5.md) - the cluster itself: partitions, instance types, and node pools

Workers that come and go make storage harder than in a server room. A
job runs on a worker that did not exist when the user submitted the
job, and the worker's disks vanish a few minutes after the job ends.
This post covers where users work, where job files live, and how data
gets from S3 to the workers.

# Login Node

A cluster in a server room usually has a login node: a machine where
users log in, edit files, and submit jobs with `sbatch`, and which never
runs batch jobs itself. The login node and the compute nodes share a
filesystem, so a file a user writes on the login node is the same file
a job reads on a compute node.

A cluster on AWS needs the same arrangement: some machine that users
can log in to, which mounts the cluster's shared filesystem and can run
`sbatch`. The login machine can be a small instance used only to submit
jobs, a large instance that several users share as a workstation for
writing and testing code, or a group of always-on instances. The login
machine can also sit behind something more advanced, such as a
web-based service where users submit Slurm jobs from a browser, or a
custom job submission API that other programs call. Each login machine
has two requirements:

- the same shared filesystem the workers mount, at the same paths
- Slurm's commands, plus enough configuration for `sbatch` to reach `slurmctld` on the controller ([Part 3]({filename}2024-slurm-aws-part3.md))

A login node runs no `slurmd` and never appears in Slurm's node list.

# Shared Filesystem

A Slurm cluster needs one filesystem that the login node and every
worker mount at the same path. In this post, the shared filesystem is
mounted at `/shared`. On AWS, EFS (Elastic File System) is a managed
NFS server that any instance in the same network can mount. Users' home
directories can live on the shared filesystem, but Slurm does not
require home directories there: any shared directory works.

The workers need the shared filesystem because of how Slurm runs a
batch job. When a user runs `sbatch job.sh` in `/shared/alice/project`
on the login node, `sbatch` sends the job script to `slurmctld` and
records the directory the user submitted from. `slurmd` on the worker
starts the job in `/shared/alice/project`, so every relative path in
the job script points into that directory on the worker, and the job's
output file, `slurm-<job id>.out`, lands in that directory too. The
user reads the output on the login node, through the same filesystem.

A job submitted from a directory that exists only on the login node
goes wrong. The worker cannot enter the submit directory, so Slurm runs
the job in `/tmp` on the worker, the output file has no directory to
land in, and relative paths in the job script point at nothing.

The controller does not need the shared filesystem for jobs, because
`sbatch` hands the job script to `slurmctld` and the controller never
reads job files. A cluster can still keep the controller's state
directory on the shared filesystem, so a replacement controller can
pick up the job queue ([Part 3]({filename}2024-slurm-aws-part3.md)), and in that case the controller mounts
the shared filesystem too.

NFS records each file's owner as a numeric user ID. A user needs the
same numeric user ID on every machine that mounts the shared
filesystem, or the user's jobs cannot read the user's own files; [Part 3]({filename}2024-slurm-aws-part3.md)
covers keeping the IDs in step.

# Scratch Filesystem

The shared filesystem is the wrong place for a job's heavy reading and
writing. A few hundred workers reading large inputs from `/shared` at
once would slow `/shared` for every user on the login node, including
users who are only editing a file.

Job data goes on a second filesystem, mounted at `/scratch`, built for
throughput. On AWS, FSx for Lustre is a managed Lustre filesystem.
Lustre is a parallel filesystem: Lustre spreads each file across many
storage servers, so many workers can read and write at once without
waiting on one server.

The scratch filesystem is mounted on the login node and on every
worker. The controller never reads job data, so the controller does not
mount `/scratch`.

Scratch means temporary. Data gets copied onto `/scratch` for a batch
of jobs, and anything worth keeping gets copied off `/scratch` to S3
once the jobs finish.

# Data in S3

Datasets and results live long-term in S3 buckets. S3 holds objects,
not files in directories, so a program cannot open an S3 object the way
the program opens a file on `/scratch`; something has to copy the data
first.

Each job could copy its own inputs from S3 at the start of the job, but
the copy would run on the most expensive machine in the picture. A
worker is billed for every minute the worker waits on the network, a
hundred jobs that need the same reference data copy the data a hundred
times, and a spot worker that AWS reclaims partway through a copy throws
the copy away.

Users stage the data from the login node instead:

1. On the login node, copy the inputs from S3 to `/scratch`.
2. Write a job script in `/shared` and submit the jobs with `sbatch`.
3. On the workers, the jobs read inputs from `/scratch`, write results to `/scratch`, and write logs to the submit directory in `/shared`.
4. On the login node, copy the results from `/scratch` to S3.

With staging done on the login node, the workers spend their time on
computation, and the workers need no access to the S3 buckets that
hold job data.

# Worker Disks

Each worker also has disks of its own:

- **Root disk:** an EBS (Elastic Block Store) volume created with the instance and deleted when the instance terminates.
- **Local NVMe disks:** instance types with a "d" after the generation number (m6id, r6id) and the i4i storage-optimized types come with fast disks attached to the host, whose contents vanish when the instance stops or terminates.

A job can use a worker's own disks for temporary files during the job,
and the local NVMe disks are the fastest storage in the cluster. Anything
the job needs to keep has to land on `/scratch` or `/shared` before the
job ends. Once the node sits idle for `SuspendTime` ([Part 1]({filename}2024-slurm-aws-part1.md)), Slurm
terminates the instance, and the instance's disks are gone.

# Mounts on Each Machine

Putting the pieces together:

- **Login node:** `/shared` and `/scratch`, plus access to the S3 buckets for staging.
- **Controller:** `/shared`, only if Slurm's state directory lives on the shared filesystem.
- **Workers:** `/shared` and `/scratch`, plus each worker's own disks.

![Users log in to the login node with SSH. The login node and the workers mount EFS at /shared, and the controller mounts EFS only for Slurm's state directory. The login node and the workers mount FSx for Lustre at /scratch. Only the login node talks to the S3 buckets, copying inputs in and results out.](/images/slurm-aws-storage.svg)

# Next Up

[Part 3]({filename}2024-slurm-aws-part3.md) covers how the controller
and the workers start up: the configuration that has to match on every
machine, the worker user data, the machine image, and one cluster per
environment.

# References

- [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [Amazon FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html)
- [sbatch man page](https://slurm.schedmd.com/sbatch.html)
