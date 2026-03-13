# IO Bound Systems, Investigation and Control

This section covers IO related diagnostics and tuning for Linux systems. It focuses on how to identify disk and storage related bottlenecks, how to interpret the main command outputs, how to detect intermittent spikes, how to understand the key IO metrics, how to inspect which processes are driving IO, how Linux IO scheduling works, and how to think about fixes.

The goal is to make this practical and interview ready.

## 1. What an IO bound system means

An IO bound system is one where storage or data movement is the limiting factor. The CPU is often not the main bottleneck. Instead, processes spend time waiting for reads, writes, flushes, metadata operations, journaling, or underlying device latency.

Typical symptoms are:

1. Low or moderate CPU usage but poor performance
2. High IO wait
3. High disk utilization
4. Increasing request latency
5. Throughput flattening even though CPU still has spare capacity
6. Processes blocked in uninterruptible sleep

Typical causes are:

1. Synchronous disk access
2. Slow storage devices
3. Excessive logging
4. Too many small random reads or writes
5. Database checkpoint or flush storms
6. Metadata heavy workloads
7. Contention between multiple processes on the same device
8. Poor filesystem or application write patterns

Useful first tools are:

1. uptime
2. top
3. iostat
4. vmstat
5. pidstat
6. ps

Later, after identifying the IO heavy process or device, you may move to:

1. strace
2. perf
3. blktrace or bpf based tools depending on environment

## 2. Understanding IO symptoms at a high level

An IO bound system often looks deceptive. The machine can feel slow even though CPU usage is not high. The reason is that processes are spending time waiting on storage rather than executing instructions.

Classic clues include:

1. top shows high wa, which is IO wait
2. iostat shows high await or high utilization
3. vmstat shows blocked processes
4. application latency rises while CPU remains partly idle
5. process state may show D, meaning uninterruptible sleep, often waiting on IO

Important nuance:

Low CPU does not mean healthy system. It may mean the CPUs are sitting around waiting for storage, which is the computing equivalent of a traffic jam caused by one very sleepy forklift.

## 3. Understanding top for IO issues

Run:

top

### Main parts to care about for IO diagnosis

1. Tasks line
2. CPU line
3. Process table

### Example summary lines

top - 23:10:22 up 5 days, 2:13, 2 users, load average: 5.50, 4.90, 4.10
Tasks: 260 total, 1 running, 258 sleeping, 0 stopped, 1 zombie
%Cpu(s): 8.0 us, 4.0 sy, 0.0 ni, 60.0 id, 28.0 wa, 0.0 hi, 0.0 si, 0.0 st

### CPU line fields relevant to IO

| Field | Meaning |
|---|---|
| us | User space CPU time |
| sy | Kernel CPU time |
| id | Idle CPU time |
| wa | Time waiting for IO |

### How to read this

Example:

%Cpu(s): 8.0 us, 4.0 sy, 60.0 id, 28.0 wa

Interpretation:

1. User and kernel computation are low
2. A large amount of time is being spent waiting for IO
3. The machine is likely storage bound or blocked on some IO path

### Important nuance about wa

High wa often points toward a storage bottleneck, but not always only disk. It indicates the CPUs are idle because at least one task is waiting on IO. Most often this leads you toward storage investigation first.

### Process states to watch

In top or ps, a process state of D means uninterruptible sleep. This often indicates a task blocked in kernel space waiting for IO or another uninterruptible event.

## 4. Understanding iostat

Run:

iostat -x 1

This gives extended statistics for block devices every second.

Example output:

Linux 6.x.x (host)    03/12/2026

Device            r/s     rkB/s   rrqm/s  %rrqm  r_await rareq-sz     w/s     wkB/s   wrqm/s  %wrqm  w_await wareq-sz    d/s     dkB/s  d_await aqu-sz  %util
nvme0n1          15.00    512.00     0.00   0.00     1.20    34.13   220.00   8192.00    10.00   4.35     8.40    37.24   0.00      0.00    0.00    1.90  85.00

### Common columns you must understand

Not every system shows exactly the same set of columns, but these are the common ones:

| Column | Meaning |
|---|---|
| r/s | Reads completed per second |
| w/s | Writes completed per second |
| rkB/s | Kilobytes read per second |
| wkB/s | Kilobytes written per second |
| rrqm/s | Read merges per second |
| wrqm/s | Write merges per second |
| %rrqm | Percentage of reads merged |
| %wrqm | Percentage of writes merged |
| r_await | Average wait time for reads in ms |
| w_await | Average wait time for writes in ms |
| await | Average wait time for all IOs in ms, on some versions |
| aqu-sz | Average queue depth |
| rareq-sz | Average read request size |
| wareq-sz | Average write request size |
| svctm | Average service time, shown on some older versions |
| %util | Approximate device busy percentage |

### The most important columns in practice

If you only look at a few things first, start with:

1. r/s and w/s
2. rkB/s and wkB/s
3. r_await and w_await or await
4. aqu-sz
5. %util

### How to interpret them

#### %util

If %util is near 100 percent for a sustained period, the device is fully busy.

Important nuance:

On modern parallel devices such as NVMe, %util is less absolute than on old single queue devices, but it is still a useful warning sign.

#### await or r_await and w_await

This is the average total wait time for IO requests, usually in milliseconds.

If await is high, requests are taking a long time. That can happen because:

1. The device itself is slow
2. The queue is backed up
3. The filesystem or lower layers are congested

#### aqu-sz

Average number of requests waiting or in service.

If queue depth grows, the device is being asked to do more than it can keep up with.

### Example interpretation

Suppose you see:

1. %util = 100
2. w_await = 50 ms
3. aqu-sz = 20

Interpretation:

1. The device is saturated
2. Writes are queueing
3. Application latency is likely rising because writes are backing up

## 5. Understanding vmstat for IO issues

Run:

vmstat 1

Example output:

procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  5      0 900000  50000 300000    0    0   256  4096  500 1200  5  2 70 23  0

### Important columns for IO

| Column | Meaning |
|---|---|
| r | Runnable tasks |
| b | Tasks blocked, often waiting on IO |
| bi | Blocks received from block device |
| bo | Blocks sent to block device |
| wa | IO wait |
| si | Swap in |
| so | Swap out |

### How to read this

If b is elevated and wa is high:

1. Multiple processes are blocked
2. The system is likely waiting on storage
3. This supports the IO bottleneck hypothesis

If si and so are also active:

1. Memory pressure may be causing swap IO
2. The problem may be mixed memory and IO bound, not just pure storage workload

## 6. Using pidstat to find which process is doing IO

Run:

pidstat -d 1

Example output:

23:20:01      UID       PID   kB_rd/s   kB_wr/s kB_ccwr/s iodelay  Command
23:20:02        0      2510      0.00   8192.00      0.00      25  mysqld
23:20:02     1000      4177      4.00    128.00      0.00       0  python3

### Useful columns

| Column | Meaning |
|---|---|
| PID | Process ID |
| kB_rd/s | Read throughput per process |
| kB_wr/s | Write throughput per process |
| kB_ccwr/s | Cancelled write back, useful in some cases |
| iodelay | Delay while waiting on synchronous block IO and swapin |
| Command | Process name |

### Why pidstat is useful

iostat tells you which device is busy.

pidstat tells you which process is driving the IO.

That is an important bridge in diagnosis.

## 7. Using ps to spot IO blocked tasks

Run:

ps -eo pid,ppid,stat,wchan:32,cmd | grep '^ *[0-9]'

Useful columns:

| Column | Meaning |
|---|---|
| pid | Process ID |
| ppid | Parent process ID |
| stat | Process state |
| wchan | Kernel wait channel |
| cmd | Command |

### What to look for

If stat shows D, the process is blocked in uninterruptible sleep.

wchan may show clues like:

1. io_schedule
2. do_wait
3. balance_dirty_pages
4. jbd2 related waits
5. filesystem wait points

This can help you understand whether the process is blocked on writeback, journal activity, page flushing, or lower level storage waits.

## 8. Using strace for IO heavy applications

Run:

strace -tt -T -p PID

Useful flags:

| Flag | Meaning |
|---|---|
| -tt | Show timestamps |
| -T | Show time spent in each syscall |
| -p PID | Attach to a running process |

### Why this matters

For IO issues, strace is excellent when you suspect the application is making bad syscall choices such as:

1. Too many tiny reads or writes
2. Excessive fsync calls
3. Constant open and close cycles
4. Metadata heavy operations like stat or access
5. Blocking on read or write calls

### Example clues

You might see:

1. lots of write calls with very small sizes
2. many fsync or fdatasync calls
3. repeated open, stat, close cycles
4. long syscall durations in read, write, fsync, pwrite, pread

### Interview ready explanation

iostat tells me whether the device is saturated, pidstat tells me which process is driving the IO, and strace tells me whether the application is using the storage path efficiently or doing something silly like tiny synchronous writes.

## 9. Intermittent IO spikes and how to catch them

The nasty thing about IO spikes is that they often come and go. A checkpoint, flush storm, log rotation, or backup job may cause a spike that vanishes before you inspect the machine.

### What to do

1. Compare the 1, 5, and 15 minute load values in uptime
2. Use iostat in interval mode
3. Use sar for historical data if enabled
4. Use pidstat during the suspected window

### Examples

Run live:

iostat -x 1
pidstat -d 1
vmstat 1

Use historical stats:

sar -d
sar -b
sar -u

If sysstat is configured, you can inspect previous recordings.

### What patterns to look for

1. bursts of high write throughput
2. spikes in await
3. queue depth jumps
4. periods where wa rises sharply
5. specific processes showing transient high kB_wr/s or iodelay

## 10. How I would investigate a real IO bound issue

Suppose a service normally responds in 20 ms but now takes 400 ms and CPU is not very high.

A sensible first pass is:

### Step 1: Check high level system view

Run:

uptime
top

Look for:

1. Is load elevated
2. Is wa high
3. Are tasks blocked
4. Is CPU mostly idle apart from waiting

### Step 2: Check device health and latency

Run:

iostat -x 1

Look for:

1. Which device is busy
2. Whether await is high
3. Whether queue depth is growing
4. Whether writes or reads dominate

### Step 3: Identify process level IO

Run:

pidstat -d 1

Look for:

1. Which process is reading or writing heavily
2. Whether a particular process has high iodelay
3. Whether the expected service is the culprit or some background task is stealing the disk

### Step 4: Check blocked tasks

Run:

vmstat 1
ps -eo pid,ppid,stat,wchan:32,cmd

Look for:

1. blocked tasks
2. D state processes
3. kernel wait channels that suggest writeback or filesystem pressure

### Step 5: Inspect syscall behavior if needed

Run:

strace -tt -T -p PID

Look for:

1. tiny writes
2. excessive fsync
3. many metadata syscalls
4. long blocking times in read or write related syscalls

### Step 6: Then think about fixes

Only after you know whether the issue is:

1. device saturation
2. queue buildup
3. application syscall pattern
4. filesystem journaling
5. background writeback
6. memory pressure causing swap

That is the difference between diagnosis and ceremonial keyboard tapping.

## 11. IO scheduling basics and policies

Linux uses block layer schedulers to decide how IO requests are ordered and dispatched. The exact available schedulers depend on kernel version and storage type.

### Common schedulers you may see

Check current scheduler:

cat /sys/block/DEVICE/queue/scheduler

Example output:

[mq-deadline] none kyber bfq

The one in brackets is active.

### Main schedulers to know

#### none

This is common on fast modern devices like NVMe where the hardware has its own sophisticated queueing. The kernel does minimal scheduling.

Good for:

1. NVMe
2. Devices with strong internal parallelism

#### mq-deadline

A multi queue version of deadline scheduler. It tries to prevent starvation and keep latency more predictable.

Good for:

1. General purpose use
2. Mixed workloads
3. Situations where you want more predictable latency than pure none may give

#### bfq

Budget Fair Queueing. Designed for fairness across processes and often useful for desktop or interactive workloads.

Good for:

1. Interactive systems
2. Cases where one process should not monopolize IO

Potential tradeoff:

1. May not be ideal for maximum throughput on server style NVMe workloads

#### kyber

A scheduler designed around latency control in some environments. Not always present or commonly used, but worth knowing exists.

### Interview ready explanation

On modern NVMe systems, none or mq-deadline are common. none relies more on the device's own queueing, while mq-deadline can help provide more controlled request dispatch and latency behavior. The right choice depends on workload and hardware.

## 12. How to check and change the IO scheduler

### Check scheduler

cat /sys/block/nvme0n1/queue/scheduler

### Temporarily set scheduler

echo mq-deadline | sudo tee /sys/block/nvme0n1/queue/scheduler

### Important caution

1. Do not casually change schedulers on production systems
2. Device naming matters
3. Effects depend heavily on hardware and workload
4. Benchmark before and after, never assume

## 13. Other useful IO related tuning knobs

These are not magical cure buttons. They are workload dependent.

### Read ahead

Check:

blockdev --getra /dev/DEVICE

Set:

sudo blockdev --setra 4096 /dev/DEVICE

Read ahead matters more for sequential reads. Too low can hurt streaming workloads. Too high can waste memory or pollute cache.

### Dirty page settings

Linux can buffer writes in memory before flushing to disk.

Relevant sysctl values include:

1. vm.dirty_background_ratio
2. vm.dirty_ratio
3. vm.dirty_background_bytes
4. vm.dirty_bytes
5. vm.dirty_expire_centisecs
6. vm.dirty_writeback_centisecs

Check:

sysctl vm.dirty_ratio
sysctl vm.dirty_background_ratio

These influence when background writeback starts and when processes themselves are forced to write dirty pages.

### Why this matters

If dirty writeback settings are poor for the workload, you can get:

1. bursty flush behavior
2. latency spikes
3. applications suddenly blocking in balance_dirty_pages or related paths

### Filesystem mount options and journaling

For some workloads, filesystem behavior matters a lot. Journaling, barrier behavior, commit frequency, atime updates, and mount options can affect latency and throughput. This is advanced territory and highly filesystem dependent, so do not treat it as universal magic.

## 14. Distinguishing different types of IO problems

Not all IO bottlenecks are the same.

### Device saturation

Signs:

1. high %util
2. high await
3. growing queue depth

Likely causes:

1. too much IO volume
2. too many concurrent requests
3. device too slow for workload

### Application syscall inefficiency

Signs:

1. iostat not always terrible
2. strace shows tiny synchronous writes
3. heavy fsync behavior
4. too many open and close cycles

Likely causes:

1. poor application write pattern
2. lack of batching
3. excessive metadata work

### Memory pressure causing swap IO

Signs:

1. vmstat shows si and so
2. top shows wa
3. system becomes generally sluggish
4. disk activity rises even without obvious application write surge

Likely causes:

1. memory leak
2. oversized working set
3. poor cache behavior

### Metadata or journal bottleneck

Signs:

1. many file create, delete, rename, stat operations
2. filesystem related waits
3. write throughput not huge, but latency still high

Likely causes:

1. log rotation storms
2. small file workloads
3. directory heavy operations
4. journaling overhead

## 15. D state and uninterruptible sleep

This matters a lot for IO diagnosis.

If a process is in state D:

1. It is sleeping in kernel space
2. It usually cannot be interrupted safely until the wait resolves
3. It is often blocked on IO or a low level resource

Check with:

ps -eo pid,ppid,stat,wchan:32,cmd | awk '$3 ~ /D/'

### Important caution

Blindly killing D state tasks usually does not help immediately because the process is stuck in uninterruptible sleep. The real issue is the underlying wait, not the signal handling.

## 16. What I would say and do in a real situation

If I suspect an IO bound issue, I would first check uptime and top to see whether load is elevated and whether IO wait is high. Then I would use iostat -x 1 to identify which block device is saturated and whether request latency or queue depth is growing. After that I would run pidstat -d 1 to identify which process is driving the reads or writes. If tasks appear blocked, I would use vmstat and ps with state and wait channel columns to see whether processes are stuck in D state and where they are waiting. If I suspect inefficient application behavior rather than raw device saturation, I would attach strace to look for tiny synchronous writes, repeated fsync calls, or metadata heavy syscall patterns. Once I know whether the problem is hardware saturation, queueing, writeback pressure, swap, or poor syscall usage, I can decide whether the fix belongs in the application, filesystem, scheduler, or storage layer.

That is the sane workflow. Start broad, isolate the layer, then go deeper. No incense, no mysticism, no random sysctl sacrifices.

## 17. Hands on exercises

### Exercise 1: Generate sequential write load

Run:

dd if=/dev/zero of=testfile bs=1M count=5000 oflag=direct

Then in another terminal run:

top
iostat -x 1
vmstat 1
pidstat -d 1

Questions:

1. Does wa increase
2. Which device shows the write load
3. What happens to %util
4. What happens to w_await or await
5. Which process is writing according to pidstat

### Exercise 2: Compare buffered vs direct writes

Run first:

dd if=/dev/zero of=testfile1 bs=1M count=2000

Then:

dd if=/dev/zero of=testfile2 bs=1M count=2000 oflag=direct

Observe with:

iostat -x 1
vmstat 1

Questions:

1. Does buffered IO behave differently
2. Do you see delayed writeback later
3. Does direct IO show more immediate device activity

### Exercise 3: Observe a metadata heavy workload

Create many small files in a test directory and then remove them.

For example:

mkdir labdir
for i in $(seq 1 20000); do echo x > labdir/file_$i; done
rm -f labdir/file_*

Observe with:

iostat -x 1
pidstat -d 1
strace -tt -T -p PID if you use a custom generator program

Questions:

1. Is throughput huge, or is latency the bigger issue
2. Does this feel different from large sequential writes
3. What kind of syscall pattern appears

### Exercise 4: Watch blocked tasks

While running a heavy IO workload, execute:

vmstat 1
ps -eo pid,ppid,stat,wchan:32,cmd | awk '$3 ~ /D/'

Questions:

1. Do blocked tasks appear
2. Are they in D state
3. What do the wait channels suggest

### Exercise 5: Inspect syscall behavior

Run a program that writes frequently in tiny chunks, or make a simple script that repeatedly opens and appends to a file.

Then attach:

strace -tt -T -p PID

Questions:

1. Are there many small writes
2. Is fsync used
3. Are writes batched or fragmented
4. How long do the write related syscalls take

## 18. Key takeaways

1. IO bound systems often have low CPU but poor performance
2. High wa in top is an important clue, but not the whole story
3. iostat is the main tool for device level diagnosis
4. pidstat links device activity back to processes
5. vmstat helps you spot blocked tasks and swap related IO pressure
6. strace helps identify inefficient application IO patterns
7. await, queue depth, and utilization together tell a better story than any one metric alone
8. D state tasks usually indicate deeper blocking in kernel space and are not fixed by randomly throwing kill signals at them
9. IO schedulers matter, but the right one depends on hardware and workload
10. For modern NVMe, none or mq-deadline are common choices
11. Dirty page settings and writeback behavior can create latency spikes even when average throughput looks fine
12. Good diagnosis separates device saturation from bad syscall behavior, swap pressure, and filesystem metadata overhead
13. System level observation comes before tuning
14. Once you know which layer is causing pain, then you tune or redesign the right thing