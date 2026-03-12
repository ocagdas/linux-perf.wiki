# CPU Bound Systems, Investigation and Control

This section covers CPU related diagnostics and tuning for Linux systems. It focuses on how to identify CPU contention, how to interpret the main command outputs, how to detect intermittent spikes, how CPU percentages work across multiple cores, how to inspect and control CPU affinity, how Linux priorities and scheduling policies work, and how to deal with zombie processes.

The goal is to make this practical and interview ready.

## 1. What a CPU bound system means

A CPU bound system is one where computation is the limiting factor. The CPU cannot process work fast enough, so tasks start queueing for CPU time.

Typical symptoms are:

1. High CPU usage
2. Increasing load average
3. Rising latency under load
4. A growing run queue
5. One or more processes consistently consuming significant CPU time

Typical causes are:

1. Heavy computation
2. Inefficient algorithms
3. Lock contention
4. Busy loops
5. Too many runnable threads
6. Poor thread placement across CPUs

Useful first tools are:

1. uptime
2. top
3. ps
4. mpstat
5. vmstat

Later, after identifying the CPU heavy process, you move to:

1. perf

## 2. Understanding uptime

Example output:

$ uptime
22:41:18 up 3 days, 4:12, 2 users, load average: 4.11, 3.72, 2.89

### Fields explained

| Field | Meaning |
|---|---|
| 22:41:18 | Current system time |
| up 3 days, 4:12 | How long the system has been running since boot |
| 2 users | Number of logged in users |
| load average: 4.11, 3.72, 2.89 | Average system load over 1, 5, and 15 minutes |

### What the three load average values mean

The three values after load average are:

| Position | Time window |
|---|---|
| First | Last 1 minute |
| Second | Last 5 minutes |
| Third | Last 15 minutes |

These values represent the average number of tasks that are either:

1. Running on CPU
2. Ready to run and waiting for CPU
3. Stuck in uninterruptible sleep, which is usually IO wait

### How to interpret load average

A rough rule is:

load ~= number of CPU cores means the machine is fully occupied

Examples:

| Core count | Load | Interpretation |
|---|---|---|
| 4 | 1 | Plenty of spare CPU |
| 4 | 4 | Fully busy |
| 4 | 8 | Significant waiting and contention |

### How to spot spikes using load average

Example:

load average: 12.0, 4.0, 1.0

Interpretation:

1. The 1 minute load is much higher than the 5 and 15 minute values
2. That means a recent spike occurred
3. The system was much quieter before that

Another example:

load average: 2.0, 8.0, 10.0

Interpretation:

1. The system was heavily loaded in the past
2. The recent minute is quieter
3. The spike is likely fading

### Important limitation of uptime

uptime is good for trends, not precise diagnosis. It tells you there is pressure, but not which process is responsible. It also smooths values over time, so very short bursts may not be obvious.

## 3. Understanding top

Run:

top

### Main parts of the top screen

top usually has these main sections:

1. Summary header
2. Tasks line
3. CPU line
4. Memory lines
5. Process table

### Example summary lines

top - 22:50:32 up 3 days, 4:21, 2 users, load average: 4.52, 3.88, 2.93

Tasks: 245 total,   1 running, 243 sleeping,   0 stopped,   1 zombie

%Cpu(s): 78.3 us, 10.4 sy, 0.0 ni, 11.3 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st

MiB Mem :  32000.0 total,   1200.0 free,  18000.0 used,  12800.0 buff/cache

MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.  13000.0 avail Mem

### Tasks line explained

| Field | Meaning |
|---|---|
| 245 total | Total number of tasks known to the system |
| 1 running | Tasks currently executing on CPU |
| 243 sleeping | Tasks waiting for an event |
| 0 stopped | Tasks suspended |
| 1 zombie | Defunct tasks awaiting parent cleanup |

### CPU line explained

Example:

%Cpu(s): 78.3 us, 10.4 sy, 0.0 ni, 11.3 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st

| Field | Meaning |
|---|---|
| us | Time spent running user space code |
| sy | Time spent running kernel code |
| ni | Time spent on user processes with altered nice priority |
| id | Idle CPU time |
| wa | Time waiting for IO |
| hi | Time spent servicing hardware interrupts |
| si | Time spent servicing software interrupts |
| st | Stolen time, mostly relevant in virtual machines |

### Memory lines explained

| Field | Meaning |
|---|---|
| Mem total | Total RAM |
| free | Completely unused RAM |
| used | RAM in use |
| buff/cache | RAM used for buffers and cache |
| avail Mem | Estimated RAM available for new apps without heavy swapping |
| Swap total/free/used | Swap space status |

### Process table useful columns

| Column | Meaning |
|---|---|
| PID | Process ID |
| USER | Owner |
| PR | Scheduler priority |
| NI | Nice value |
| VIRT | Virtual memory |
| RES | Resident memory |
| %CPU | CPU usage |
| %MEM | Memory usage |
| TIME+ | Accumulated CPU time |
| COMMAND | Process name |

### Very important top tip

Press:

1

This toggles per CPU information. It shows separate usage lines for each CPU. This is extremely useful when one core is overloaded and the others are mostly idle.

Example:

%Cpu0  : 95.0 us, 4.0 sy, 1.0 id
%Cpu1  : 10.0 us, 2.0 sy, 88.0 id
%Cpu2  : 7.0 us, 1.0 sy, 92.0 id
%Cpu3  : 5.0 us, 1.0 sy, 94.0 id

Interpretation:

1. Core 0 is saturated
2. The workload is not balancing well
3. This may indicate a single threaded bottleneck or strong affinity pinning

## 4. How CPU percentages work across multiple cores

This is a common source of confusion.

Linux generally treats each CPU core as 100 percent capacity.

So total CPU capacity is:

| Number of cores | Maximum total CPU |
|---|---|
| 1 | 100% |
| 2 | 200% |
| 4 | 400% |
| 8 | 800% |

### What does 80 percent mean

If you see system CPU usage of 80 percent on a 2 core system, that means 80 percent of the total 200 percent capacity is being used. In other words, about 1.6 cores worth of work are active.

### What is the maximum CPU percentage for one process

A single threaded process can usually only use about one core at a time, so about 100 percent.

A multithreaded or multiprocess application can exceed 100 percent.

Example:

%CPU = 180

This means the process is using about 1.8 cores.

### Interview ready explanation

On Linux, CPU percentage is effectively additive across cores. One core gives 100 percent, two cores give 200 percent, and so on. So a process showing 180 percent is using the equivalent of 1.8 CPU cores.

## 5. Using ps to find CPU heavy processes

Run:

ps aux --sort=-%cpu | head

This sorts processes by CPU consumption.

Useful alternative:

ps -eo pid,ppid,psr,ni,pri,stat,%cpu,%mem,cmd --sort=-%cpu | head

### Useful columns here

| Column | Meaning |
|---|---|
| pid | Process ID |
| ppid | Parent process ID |
| psr | Last CPU the task ran on |
| ni | Nice value |
| pri | Kernel priority |
| stat | Process state |
| %cpu | CPU usage |
| %mem | Memory usage |
| cmd | Full command |

This is useful because it lets you see not just the heavy task, but also its parent, priority, and which CPU it recently used.

## 6. Understanding mpstat

Run:

mpstat -P ALL 1

This shows aggregate and per CPU statistics.

Example:

Average:     all    2.76    0.00    1.86    0.05    0.00    0.01    0.00    0.00    0.00   95.31
Average:       0    4.58    0.00    0.54    0.00    0.00    0.12    0.00    0.00    0.00   94.76

Typical columns are:

| Column | Meaning |
|---|---|
| %usr | CPU used by normal user processes |
| %nice | CPU used by user processes running with non default nice values |
| %sys | CPU used by kernel code |
| %iowait | Time CPU spends waiting for IO to complete |
| %irq | Time servicing hardware interrupts |
| %soft | Time servicing software interrupts |
| %steal | Time taken away by hypervisor, relevant in VMs |
| %guest | Time spent running guest virtual CPUs |
| %gnice | Time spent running niced guest tasks |
| %idle | Idle time |

### Your sample interpreted

Average:     all    2.76    0.00    1.86    0.05    0.00    0.01    0.00    0.00    0.00   95.31

Interpretation:

1. The system is mostly idle
2. About 2.76 percent is normal user work
3. About 1.86 percent is kernel work
4. IO wait is negligible
5. CPU idle time is about 95 percent

Average:       0    4.58    0.00    0.54    0.00    0.00    0.12    0.00    0.00    0.00   94.76

Interpretation:

1. CPU 0 did slightly more user work than the average
2. It is still mostly idle
3. No serious contention exists here

## 7. What nice and gnice mean

### nice

nice refers to user space processes whose scheduling priority has been adjusted.

Linux nice values range from:

-20 to 19

Where:

| Nice value | Meaning |
|---|---|
| -20 | Very high priority |
| 0 | Default |
| 19 | Very low priority |

A process with a higher nice value is treated more politely, meaning it yields more CPU time to others when there is contention.

### gnice

gnice refers to niced guest workloads, usually inside virtualized environments. On normal physical systems it is often zero and not very interesting.

## 8. How to set nice values manually

### Start a process with a lower priority

nice -n 10 ./my_program

This launches the program with a nice value of 10.

### Change the nice value of a running process

renice 10 -p 1234

### Increase priority

To set a negative nice value, you usually need elevated privileges:

sudo renice -5 -p 1234

### How nice affects performance

Important nuance:

1. Nice does not make a process faster in isolation
2. Nice only matters when there is CPU contention
3. If the machine is idle, changing nice often makes little difference
4. Under heavy contention, lower nice values get more CPU share

### Practical meaning

If you have a background batch job and an interactive latency sensitive service, you might run the batch job with a higher nice value so it backs off when the service needs CPU.

## 9. CPU scheduling basics and policies

Linux has several scheduler classes.

### SCHED_OTHER

This is the normal default scheduling class, handled by the Completely Fair Scheduler, usually called CFS.

Good for:

1. General applications
2. Servers
3. Most user programs

Goal:

1. Fair CPU sharing among runnable tasks

### SCHED_FIFO

Real time first in first out.

Good for:

1. Real time control loops
2. Very latency sensitive workloads

Behavior:

1. A task runs until it blocks, yields, or is preempted by a higher priority real time task
2. This is powerful but dangerous because a badly written task can starve the system

### SCHED_RR

Real time round robin.

Good for:

1. Real time tasks where peers at the same priority should take turns

Behavior:

1. Similar to FIFO
2. Same priority tasks get timeslices

### See a process scheduling policy

chrt -p 1234

### Run a process with a real time policy

sudo chrt -f 50 ./my_program

This uses FIFO priority 50.

### Warning

Real time scheduling can wreck a system if misused. A runaway real time task can starve normal tasks. Use with caution and only when the workload genuinely needs it.

### Interview ready explanation

Most normal Linux workloads run under the default CFS scheduler. Nice values influence relative fairness within that class. For specialized latency critical workloads, Linux also supports real time policies like FIFO and round robin, but these need careful use because they can starve other tasks.

## 10. CPU affinity and pinning

CPU affinity controls which CPU cores a process or thread is allowed to run on.

### Run a process on a specific CPU

taskset -c 2 ./my_program

This restricts the process to CPU 2.

### Run on multiple specific CPUs

taskset -c 1,3 ./my_program

### Change affinity of a running process

taskset -cp 0 1234

### Check affinity

taskset -cp 1234

### Why pin a process

Useful reasons include:

1. Reducing cache thrashing
2. Isolating noisy workloads
3. Reproducing performance behavior
4. Keeping latency sensitive work on a dedicated CPU

### What about multithreaded programs

If an application starts multiple threads, the Linux scheduler normally spreads those threads across allowed CPUs.

If you pin the whole process to one core, all its threads must compete for that single core.

If you pin the process to a set of CPUs, the scheduler can move its threads among those allowed CPUs.

### Important nuance

Affinity is a constraint, not a detailed schedule. Linux still decides exactly when each thread runs, but only within the allowed CPUs.

### Example for testing

To force a multithreaded app to a single core:

taskset -c 0 ./my_program

This is useful for exposing lock contention and single core bottlenecks.

## 11. Zombie processes, how to identify them, and what to do

A zombie process is a process that has already exited but still has an entry in the process table because its parent has not collected its exit status with wait().

### How to detect zombies

ps aux | awk '$8 ~ /Z/'

or

ps -el | awk '$2 == "Z"'

or simply notice the zombie count in top:

Tasks: 245 total, 1 running, 243 sleeping, 0 stopped, 1 zombie

### Useful process state letters

| State | Meaning |
|---|---|
| R | Running |
| S | Sleeping |
| D | Uninterruptible sleep |
| T | Stopped |
| Z | Zombie |

### Find a zombie's parent

Suppose zombie PID is 2341.

Get its PPID:

ps -o ppid= -p 2341

Inspect the parent:

ps -fp <PPID>

You can also inspect the whole chain:

pstree -p

### Should you kill the zombie

Usually, no. You cannot meaningfully kill a zombie because it is already dead. The real issue is the parent not reaping it.

### What to do instead

1. Inspect the parent process
2. Decide whether the parent is healthy or stuck
3. If appropriate, restart or terminate the parent so the zombie gets reparented and reaped

### Example workflow

1. Find zombie:
   ps aux | awk '$8 ~ /Z/'

2. Get parent:
   ps -o ppid= -p 2341

3. Inspect parent:
   ps -fp 1200

4. If the parent is clearly broken and safe to restart:
   kill -TERM 1200

5. If it refuses and you have decided it is safe:
   kill -KILL 1200

### Caution

Killing a parent process may have service impact. On a production system you first determine:

1. Is the parent a critical daemon
2. Is it supervised by systemd or another service manager
3. Should it be restarted cleanly instead of killed manually

## 12. A practical CPU investigation workflow

When a service becomes slow and you suspect CPU contention, a sensible first pass is:

### Step 1: Check general load trend

uptime

Look for:

1. Is load above core count
2. Are 1, 5, and 15 minute values rising or falling
3. Does this look like a current spike or an old one

### Step 2: Inspect current system view

top

Look for:

1. Tasks line, especially zombies
2. CPU line, especially us, sy, wa
3. Heavy processes in the process table

Press 1 to see per CPU usage.

### Step 3: Get per CPU breakdown

mpstat -P ALL 1

Look for:

1. Is one CPU much busier than others
2. Is work balanced
3. Is kernel time large
4. Is IO wait involved

### Step 4: Identify heavy processes clearly

ps -eo pid,ppid,psr,ni,pri,stat,%cpu,%mem,cmd --sort=-%cpu | head -20

Look for:

1. Which process is dominant
2. Which CPU it last ran on
3. What nice value it has
4. Whether it is a child of another service

### Step 5: Check historical spikes if the issue is intermittent

If the CPU spike is not currently happening, use historical monitoring tools if available.

Example:

sar -u 1 10

or review historic files:

sar -u -f /var/log/sysstat/saXX

This helps reveal episodes that have already passed.

### Step 6: Only then go deeper

Once you know which process is hot, move to profiling:

perf top

or

perf record -p <PID>
perf report

That is how you connect system level symptoms to actual hot functions.

## 13. What I would say and do in a real situation

If I suspect a CPU bound issue, I would first check uptime to understand whether the machine is overloaded and whether the spike is recent or sustained by comparing the 1, 5, and 15 minute load averages. Then I would use top to see the task counts, CPU breakdown, and the dominant processes. I would press 1 in top to see whether one CPU is overloaded or the load is spread evenly. After that I would run mpstat -P ALL 1 for a cleaner per CPU view, then ps sorted by CPU to identify the main process, its parent, its priority, and the last CPU it used. If the issue is intermittent and already gone, I would look for historical CPU data with sar. Once the hot process is confirmed, I would move to perf to identify the hot functions.

That is a proper systems workflow.

## 14. Hands on exercises

### Exercise 1: Observe a CPU heavy workload

Run:

openssl speed

Then in another terminal run:

uptime
top
mpstat -P ALL 1
ps -eo pid,ppid,psr,ni,pri,stat,%cpu,%mem,cmd --sort=-%cpu | head

Questions:

1. What happens to the 1 minute load average
2. Is one CPU busier than the rest
3. Which process consumes the most CPU
4. What are its nice and priority values

### Exercise 2: Test affinity

Run:

taskset -c 0 openssl speed

Observe with:

top

Press 1.

Questions:

1. Which CPU becomes active
2. Are the others mostly idle
3. How does this differ from running without affinity

### Exercise 3: Test nice

Run one workload normally and another with lower priority:

openssl speed
nice -n 10 openssl speed

Observe with:

top
ps -eo pid,ni,pri,%cpu,cmd --sort=-%cpu | head

Questions:

1. Under contention, does the niced process get relatively less CPU
2. Does changing nice matter much when the machine is otherwise idle

### Exercise 4: Create and inspect a zombie in a lab

Use a small parent child test program if you have one, or identify an existing zombie safely in a test environment.

Then run:

ps aux | awk '$8 ~ /Z/'
ps -o ppid= -p <ZOMBIE_PID>
ps -fp <PPID>
pstree -p

Questions:

1. Can you identify the parent
2. Is the parent healthy
3. Would restarting the parent be safer than killing it abruptly

## 15. Key takeaways

1. uptime gives trend level overload information
2. top gives a live system view, and pressing 1 shows per CPU information
3. CPU percentages scale across cores, so multi core systems can exceed 100 percent total
4. mpstat gives a cleaner per CPU breakdown and explains user, kernel, nice, interrupt, IO wait, steal, guest, and idle time
5. Nice affects CPU share only under contention
6. CPU affinity constrains where a task may run, but Linux still schedules threads within those constraints
7. Zombie processes are not fixed by killing the zombie itself, but by dealing with the parent appropriately
8. For intermittent spikes, use trend and historical tools, not just a single live snapshot
9. System level observation comes before profiling
10. Once the hot process is known, perf is the next move