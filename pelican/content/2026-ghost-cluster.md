Title: Ghost Cluster: A Slurm-on-AWS Simulator
Date: 2026-12-26 12:00
Category: Computer Science
Tags: slurm, aws, hpc, ec2, javascript

[TOC]

# Summary

[Ghost Cluster](https://charlesreid1.github.io/ghost-cluster/) is a web
page that simulates the [Slurm](https://slurm.schedmd.com/) cluster from
the five-part Slurm on AWS series, where the worker nodes are EC2
(Amazon's virtual machine service) instances that get created when jobs
need them and terminated when the jobs are done:

- [Part 1]({filename}2024-slurm-aws-part1.md) - how Slurm is made to think it lives in a data center
- [Part 2]({filename}2024-slurm-aws-part2.md) - storage: the login node, the shared filesystem, the scratch filesystem, and S3
- [Part 3]({filename}2024-slurm-aws-part3.md) - starting up the controller and the workers, the machine image, and instance types for many partitions
- [Part 4]({filename}2024-slurm-aws-part4.md) - the scripts that glue Slurm to the EC2 API
- [Part 5]({filename}2024-slurm-aws-part5.md) - the cluster itself: partitions, instance types, and node pools

The simulator runs the Slurm controller daemon, slurmctld, with power
saving turned on, the four controller scripts from Part 4, and an EC2
that boots instances slowly, throttles API (application programming
interface) calls, runs out of spot capacity, and takes spot instances
back. A grid of 192 lights shows every node of the Part 5 cluster as
the controller sees the node, and five presets each replay one day of
trouble on AWS.

[![The Run and Node Lights panels at 12:30 on the calm day, with 27 of the 192 nodes running jobs and the rest powered down.](/images/ghost-cluster-calm-day.png)](https://charlesreid1.github.io/ghost-cluster/#bay=cluster&preset=calm&seed=CALM-DAY-1104&speed=600)

# The Simulated Cluster

The cluster is the layout from [Part 5, Partitions and Node
Pools]({filename}2024-slurm-aws-part5.md#partitions-and-node-pools):
three partitions and five node pools, with one EC2 instance type per
pool.

- **batch:** 64 batch-small nodes (m7i.xlarge), 64 batch-medium nodes (m7i.4xlarge), and 32 batch-large nodes (m7i.8xlarge), all spot
- **highmem:** 16 nodes (r7i.8xlarge, spot)
- **ondemand:** 16 nodes (m7i.4xlarge, on-demand)

The simulator models three parts of the cluster:

- **slurmctld:** power saving with ResumeTimeout, `SuspendTime`, and `SuspendTimeout` ([Part 1, Power Saving]({filename}2024-slurm-aws-part1.md#power-saving)), and a scheduler that starts jobs in submit order within each partition and gives each batch job the lowest-`Weight` nodes with enough free CPUs. The scheduler leaves out backfill and memory.
- **Controller scripts:** slurm_resume.sh and slurm_suspend.sh, which call slurm_scaling.py once per node name; slurm_scaling.py, with boto3 retries and the fallback from spot to on-demand; and slurm_reaper.py, run every 20 minutes, all from [Part 4]({filename}2024-slurm-aws-part4.md).
- **EC2:** a `run_instances` call starts a boot of eight steps: EC2 pending, the operating system boot, and the six worker user data steps of [Part 3, Worker User Data]({filename}2024-slurm-aws-part3.md#worker-user-data), which include mounting the filesystems of [Part 2, Mounts on Each Machine]({filename}2024-slurm-aws-part2.md#mounts-on-each-machine). Each step takes a random time. A set share of boots hangs in a user data step, a set share of API attempts gets throttled, spot requests fail at a set rate with `InsufficientInstanceCapacity`, and running spot instances disappear at a set rate.

The six lights are the node states that the sinfo command shows, from
the state diagram in [Part 1, The Lifecycle of a
Job]({filename}2024-slurm-aws-part1.md#the-lifecycle-of-a-job): Offline
is powered down (`idle~`), Initializing is powering up (`#`),
Terminating is powering down (`%`), Idle and Running are up without and
with a job, and Error is DOWN. A light shows what slurmctld believes,
so a node whose spot instance is gone stays green until slurmctld
stops hearing from the node's slurmd.

The page has six bays, switched with the number keys 1 to 6: the run and
the node lights, the EC2 settings, the Slurm settings, the workload, the
readouts, and the controller scripts with their logs. Each setting in the
EC2, Slurm, and workload bays shows a prediction computed from the
settings alone beside the value measured in the run. The scaling and
reaper log lines in the logs bay are the print statements of the Part 4
scripts, and the slurmctld log lines use a Slurm-like format made up
for the page.

The simulation is a discrete-event simulation: the clock jumps from one
event to the next, and every random draw comes from a generator seeded
with a name such as `CALM-DAY-1104`. A preset and a seed replay the same
day every time. The page's address holds the bay, the preset, the seed,
the speed, and every changed setting, so each link below opens the run
in the screenshots. The clock starts at midnight on 2024-11-04 with every
node powered down, and at speed 600 a simulated day takes 2.4 minutes.

# Calm Day

[Calm day preset](https://charlesreid1.github.io/ghost-cluster/#bay=readouts&preset=calm&seed=CALM-DAY-1104&speed=600)

On average, twenty batch jobs, two highmem jobs, and one ondemand job
arrive each hour. A job that needs a powered-down node waits for a boot,
about five minutes, and later jobs land on nodes still idle from earlier
jobs. One boot in a hundred hangs, and AWS takes back running spot
instances at 0.02 per instance-hour, so a few nodes go DOWN during the
day, and the reaper hands each DOWN node back to Slurm within 20
minutes.

The calm day is the day that [Part 1, The
Problem]({filename}2024-slurm-aws-part1.md#the-problem) describes. The
node states chart never shows more than 37 of the 192 nodes outside
Offline, and AWS bills only for the instances behind those nodes. At
midnight at the end of the day, the readouts bay shows 562 jobs
submitted and 544 finished, on 481.2 instance-hours:

![The Readouts bay at the end of the calm day: node states over time, throughput, and 481.2 instance-hours split by use.](/images/ghost-cluster-calm-day-readouts.png)

- Running jobs took 396.9 hours, 82 percent of the instance-hours.
- Booting took 31.6 hours, 7 percent of the instance-hours.
- Idling and suspending took 51.9 hours, 11 percent of the instance-hours.
- Stranded instances behind DOWN or powered-down nodes ran for 0.8 hours.

Most of the idle hours come from `SuspendTime=300`: the day has 451
suspends, and each suspend follows 300 seconds of idling, which adds up
to 37.6 of the 51.9 idle hours. A shorter `SuspendTime` saves money
between jobs, and a longer `SuspendTime` saves boot time when jobs
arrive in waves ([Part 1,
Timeouts]({filename}2024-slurm-aws-part1.md#timeouts)). The `SuspendTime` slider in the
Slurm bay shows the tradeoff on this day:

- [SuspendTime=60](https://charlesreid1.github.io/ghost-cluster/#bay=readouts&preset=calm&seed=CALM-DAY-1104&speed=600&suspendTime=60): 443.4 instance-hours, 16.8 of them idle, and 585 boots
- SuspendTime=300, the Part 1 value: 481.2 instance-hours, 51.9 of them idle, and 483 boots
- [SuspendTime=1800](https://charlesreid1.github.io/ghost-cluster/#bay=readouts&preset=calm&seed=CALM-DAY-1104&speed=600&suspendTime=1800): 614.8 instance-hours, 202.0 of them idle, and 278 boots

# Spot Capacity Crunch

[Spot capacity crunch preset](https://charlesreid1.github.io/ghost-cluster/#bay=scripts&preset=crunch&seed=SPOT-CRUNCH-0412&speed=600)

Spot instances are spare EC2 capacity sold at a discount, which AWS can
take back with two minutes' warning ([Part 5, Spot and On-Demand
Partitions]({filename}2024-slurm-aws-part5.md#spot-and-on-demand-partitions)).
In this preset, seven spot `run_instances` calls in ten fail with
`InsufficientInstanceCapacity`, AWS takes back running spot instances at
0.4 per instance-hour, for a mean spot lifetime of 2.5 hours, and batch
arrivals rise to 30 an hour.

slurm_scaling.py retries each failed spot call as on-demand, following
the flowchart in [Part 4, The Scaling
Script]({filename}2024-slurm-aws-part4.md#the-scaling-script). The
scaling log in the logs bay shows the fallback in the lines the Part 4
script prints:

![The Controller Logs panel at 08:59 on the spot capacity crunch day, with batch nodes falling back from spot to on-demand.](/images/ghost-cluster-spot-crunch-logs.png)

Over the day, 481 of 695 spot requests fall back to on-demand, and 482.7
of the day's 702.2 instance-hours, 69 percent, run at full price on
nodes meant for spot.

The cluster's scripts ignore the two-minute warning. A worker whose spot
instance disappears goes silent, and slurmctld waits `SlurmdTimeout`
(the slurm.conf setting for how long slurmctld waits to hear from a
slurmd, 300 seconds in the simulation), then sets the node DOWN and
requeues the node's jobs, which start over from the beginning. The
reaper hands the DOWN node back to Slurm at its next run ([Part 4, The
Reaper]({filename}2024-slurm-aws-part4.md#the-reaper)).

An on-demand instance is never taken back, so the fallback also shields
jobs from the reclaim rate. [Setting spot capacity failures to 0
percent](https://charlesreid1.github.io/ghost-cluster/#bay=readouts&preset=crunch&seed=SPOT-CRUNCH-0412&speed=600&icePct=0)
puts every batch and highmem node on spot, and the same 782 jobs see 404
reclaims in place of 52 and 483 requeues in place of 66. Every requeued
job starts over, so the jobs take 930.4 hours of running time in place
of 576.1, and the day's total climbs to 1,112.9 instance-hours. At
midnight, the mean wait for jobs started in the last hour is 17.9
minutes, against 6.8 minutes with the crunch.

# Slow Boots and a Short ResumeTimeout

[Slow boots, short ResumeTimeout preset](https://charlesreid1.github.io/ghost-cluster/#bay=slurm&preset=slowboot&seed=SLOW-BOOT-0900&speed=600)

ResumeTimeout is the time a resumed node has to register with
slurmctld, and Part 1 sets ResumeTimeout=900, 15 minutes. In this
preset, boots average seven minutes and ResumeTimeout is 480 seconds.
The Slurm bay draws the day's boot times against the deadline:

![Boot times against a 480-second ResumeTimeout on the slow boots day, with 19.2 percent of resumes ending DOWN.](/images/ghost-cluster-slow-boots.png)

The predicted boot time has a mean of 420 seconds and a 99th percentile
of 616 seconds, so the 480-second deadline cuts through the middle of
the spread. The prediction from the settings is that 19.5 percent of
resumes end DOWN: 18.7 percent from slow boots, 1.0 percent from hung
boots, and none from failed scripts. The run measures 19.2 percent.

A node that misses the deadline goes DOWN, and slurmctld requeues the
node's job onto another powered-down node, which starts another
seven-minute boot. The late instance keeps booting, and in this
simulation slurmctld keeps the node DOWN when the instance's slurmd
registers, so the instance runs stranded until the reaper's next run. By
midnight the reaper has handed back 121 nodes, after 9.6 minutes DOWN on
average (the prediction is 10 minutes, half the 20-minute cron interval),
and stranded instances have run for 18.2 hours, against 0.8 hours on the
calm day.

A ResumeTimeout that is too short turns every slow boot into a down
node for the reaper to clean up ([Part 1,
Timeouts]({filename}2024-slurm-aws-part1.md#timeouts)). [Moving the slider back to 900
seconds](https://charlesreid1.github.io/ghost-cluster/#bay=slurm&preset=slowboot&seed=SLOW-BOOT-0900&speed=600&resumeTimeout=900)
leaves 4 resume timeouts in 495 resumes and 0.4 stranded hours.
Shorter boots also cut the resume timeouts. The worker machine image
from [Part 3, Machine
Image]({filename}2024-slurm-aws-part3.md#machine-image) comes with
Slurm and the job software already installed, so a new worker registers
within a few minutes of `run_instances`.

# Flaky User Data

[Flaky user data preset](https://charlesreid1.github.io/ghost-cluster/#bay=cluster&preset=flaky&seed=FLAKY-BOOT-2187&speed=600)

The worker user data is the script that runs on each new worker at first
boot and joins the instance to the cluster in six steps ([Part 3, Worker
User Data]({filename}2024-slurm-aws-part3.md#worker-user-data)). In this
preset, one boot in five stalls in one of the six steps. EC2 reports the
instance running, slurm_scaling.log shows the `started` line, and no log
line marks the stall. The node sits in Initializing until
ResumeTimeout runs out, goes DOWN, and the hung instance keeps running
until the reaper hands the node back and slurm_suspend.sh terminates the
instance.

Clicking a light opens the node's history in the Node History panel. At
12:15, batch-small012 is on its third hung boot in a row:

![Fault counts and the node history of batch-small012 at 12:15, on its third hung boot in a row.](/images/ghost-cluster-flaky-user-data.png)

The node's second hung instance, started at 11:05, stalled in the
slurm.conf step. slurmctld set the node DOWN at 11:20 when
ResumeTimeout ran out, the reaper's 11:40 run handed the node back
with `State=POWER_DOWN_FORCE`, and the node was powered down by 11:41.
A job resumed the node at 12:00, and the third instance stalled in the
last step, which starts slurmd and runs scontrol update.

Nothing reports a failed resume back to slurmctld, so every failure ends
up on the ResumeTimeout path ([Part 4, Resume and Suspend
Scripts]({filename}2024-slurm-aws-part4.md#resume-and-suspend-scripts)).
Over the day, the
preset has 116 resume timeouts and 18.6 stranded instance-hours. A hung
boot holds an instance for the 15 minutes of ResumeTimeout, then until
the reaper's next run, and the reaper interval in the Slurm bay sets the
second wait ([Part 4, The
Reaper]({filename}2024-slurm-aws-part4.md#the-reaper)):

- [Every 5 minutes](https://charlesreid1.github.io/ghost-cluster/#bay=slurm&preset=flaky&seed=FLAKY-BOOT-2187&speed=600&reaperMin=5): 2.4 minutes DOWN on average and 4.5 stranded hours
- Every 20 minutes, the Part 4 cron line: 9.5 minutes DOWN on average and 18.6 stranded hours
- [Every 60 minutes](https://charlesreid1.github.io/ghost-cluster/#bay=slurm&preset=flaky&seed=FLAKY-BOOT-2187&speed=600&reaperMin=60): 31.4 minutes DOWN on average and 58.8 stranded hours

# Job Burst After a Quiet Night

[Job burst after a quiet night preset](https://charlesreid1.github.io/ghost-cluster/#bay=cluster&preset=burst&seed=QUIET-NIGHT-0700&speed=60)

About one job an hour arrives overnight, so by morning every node is
powered down. At 07:00 a user submits 160 four-CPU batch jobs, and EC2
throttles half of all API attempts. The preset opens at 06:55, with the
night already simulated. slurmctld runs slurm_resume.sh once, with the
names of 88 powered-down nodes in one hostlist, and slurm_resume.sh
calls slurm_scaling.py for the names one after another ([Part 4, Resume
and Suspend
Scripts]({filename}2024-slurm-aws-part4.md#resume-and-suspend-scripts)).
At 07:05 the scripts bay shows 58 names still waiting:

![The controller scripts mimic diagram at 07:05 on the job burst day, with 58 node names waiting for slurm_scaling.py.](/images/ghost-cluster-job-burst-scripts.png)

slurm_scaling.py makes three EC2 calls per name: two
`describe_instances` calls and one `run_instances` call. boto3, the AWS
SDK (software development kit) for Python, retries a throttled attempt
after a random backoff and gives up after the fifth throttled attempt,
the `max_attempts` setting in [Part 4, The Scaling
Script]({filename}2024-slurm-aws-part4.md#the-scaling-script). The EC2
bay predicts the cost of a 50 percent throttle rate:

![Predicted seconds per node name against the API throttle rate, set at 50 percent on the job burst day.](/images/ghost-cluster-job-burst-throttling.png)

Each name takes 7.68 seconds by the prediction and 7.49 seconds in the
run, so 88 names take about 11.3 minutes. One name in eleven (9.09
percent) fails outright when one of the name's three calls runs out of
attempts, and the failed name starts no instance.

ResumeTimeout counts from the resume request, so the names at the end
of the hostlist spend 11 of their 15 minutes waiting for
slurm_scaling.py to reach them, which leaves about four minutes for a
five-minute boot. At 07:15, 900 seconds after the request, 23 nodes go
DOWN together:

![The Node Lights panel at 07:16 on the job burst day, with 23 nodes DOWN after ResumeTimeout.](/images/ghost-cluster-job-burst-lights.png)

Eleven of the 23 DOWN nodes are names whose slurm_scaling.py gave up
and started no instance, scattered through batch-small. The other
twelve, eleven of them in batch-medium, come from the end of the
hostlist and had not registered by 07:15. The reaper's 07:20 run hands
all 23 nodes back to Slurm, and the waiting jobs start on other nodes.
The readouts bay at 08:00 shows a mean wait of 15.3 minutes for the jobs
that started in the last hour. [With the throttle rate at 2
percent](https://charlesreid1.github.io/ghost-cluster/#bay=cluster&preset=burst&seed=QUIET-NIGHT-0700&speed=60&apiPct=2),
the calm day's rate, the same burst loses no nodes to ResumeTimeout,
and the mean wait at 08:00 drops to 6.6 minutes.

# Code

The code is at
[github.com/charlesreid1/ghost-cluster](https://github.com/charlesreid1/ghost-cluster),
under the MIT license. The page is plain JavaScript with no build step,
and the page makes no network requests, because the fonts are embedded
in the stylesheet.

- **sim.js:** the discrete-event simulation of slurmctld, the four controller scripts, and EC2
- **cluster.js:** the Part 5 node pools and partitions, the workload, the boot steps, the settings, and the five presets
- **predict.js:** the predictions computed from the settings alone
- **app.js:** the six bays around one simulation

The tests run in Node with `node test/test.js` and check determinism (a
preset and a seed give the same event log twice), the node state
machine, the spot fallback and retries of slurm_scaling.py, and each
reaper rule of Part 4.

# References

- [Ghost Cluster](https://charlesreid1.github.io/ghost-cluster/)
- [Slurm Power Saving Guide](https://slurm.schedmd.com/power_save.html)
- [slurm.conf man page](https://slurm.schedmd.com/slurm.conf.html)
- [EC2 spot instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)
- [boto3 retries](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/retries.html)
