# Memory Bound Systems, Investigation and Control

This section covers memory related diagnostics and tuning for Linux systems. It focuses on how to identify memory pressure, how to interpret the main command outputs, how to distinguish real memory shortage from harmless cache usage, how to detect swapping and reclaim pressure, how to inspect which processes are consuming memory, how Linux virtual memory behavior affects performance, and how to think about fixes.

The goal is to make this practical and interview ready.

## 1. What a memory bound system means

A memory bound system is one where memory capacity, memory access behavior, or memory management overhead is the limiting factor. The problem may be that the machine does not have enough RAM, that the working set is too large, that the application allocates badly, or that the system is thrashing between RAM and swap.

Typical symptoms are:

1. High memory usage
2. Swap activity
3. Rising latency and sluggishness
4. Unexpected disk activity caused by swap
5. Processes getting killed by the OOM killer
6. Performance collapsing even though CPU usage is not very high
7. Frequent page faults or reclaim activity
8. Cache misses or poor locality in more advanced cases

Typical causes are:

1. Memory leaks
2. Very large allocations
3. Inefficient data structures
4. Too many in memory caches
5. Too many concurrent processes or containers
6. Large working set exceeding physical RAM
7. Fragmentation or allocator behavior
8. Excessive copy operations or short lived heap churn
9. Poor locality causing the CPU to wait on memory rather than useful work

Useful first tools are:

1. free
2. top
3. vmstat
4. ps
5. pidstat
6. sar

Later, after identifying the memory heavy process or pressure pattern, you may move to:

1. pmap
2. smem
3. /proc based inspection
4. perf for cache misses and memory access behavior
5. application level heap profilers

## 2. Understanding memory symptoms at a high level

A memory bound system does not always scream in an obvious way. Sometimes it looks like an IO problem because swap causes disk traffic. Sometimes it looks like a CPU problem because page fault handling and reclaim consume CPU. Sometimes it looks like random latency because the system periodically stalls during reclaim or compaction.

Classic clues include:

1. free shows low available memory
2. swap is active
3. vmstat shows si or so activity
4. top shows many processes but the machine feels slow
5. CPU usage is not necessarily maxed out
6. disk activity appears even though the application is not intentionally doing much IO
7. processes may be killed by the kernel if memory runs out

Important nuance:

Linux uses RAM aggressively for cache. High used memory is not automatically a problem. The important question is whether memory is available when needed and whether the system is reclaiming or swapping heavily.

That is the central trick. Used memory is not the villain. Memory pressure is the villain.

## 3. Understanding free

Run:

free -h

Example output:

               total        used        free      shared  buff/cache   available
Mem:            31Gi        18Gi       1.2Gi       500Mi        12Gi        11Gi
Swap:          2.0Gi       256Mi       1.8Gi

### Columns explained

| Column | Meaning |
|---|---|
| total | Total physical RAM |
| used | Memory in use, including memory that could be reclaimed from cache in some contexts |
| free | Completely unused memory |
| shared | Shared memory, often tmpfs related |
| buff/cache | Memory used by kernel buffers and page cache |
| available | Best estimate of memory available for starting new applications without heavy swapping |
| Swap total | Total configured swap |
| Swap used | Swap currently in use |
| Swap free | Remaining swap space |

### The most important field

For practical diagnosis, `available` is usually much more useful than `free`.

Why:

Linux intentionally keeps free memory low and uses RAM for useful caching. A low `free` value alone does not mean trouble. A low `available` value combined with swapping or reclaim pressure is much more significant.

### How to interpret free output

Example:

1. free is low
2. buff/cache is high
3. available is still healthy

Interpretation:

The system is probably fine. Linux is using RAM for cache, which it can reclaim if needed.

Another example:

1. available is very low
2. swap is increasing
3. system feels slow

Interpretation:

The machine is under real memory pressure.

## 4. Understanding top for memory issues

Run:

top

### Main parts to care about for memory diagnosis

1. Memory lines
2. Process table
3. CPU line if reclaim activity is occurring
4. Tasks line for context

### Example summary lines

top - 23:45:10 up 6 days, 1:31, 2 users, load average: 3.20, 3.50, 3.00
Tasks: 310 total, 2 running, 307 sleeping, 0 stopped, 1 zombie
%Cpu(s): 12.0 us, 9.0 sy, 0.0 ni, 70.0 id, 8.0 wa, 0.0 hi, 1.0 si, 0.0 st
MiB Mem :  32000.0 total,   200.0 free,  25000.0 used,   6800.0 buff/cache
MiB Swap:   2048.0 total,   1200.0 used,    848.0 free.   1500.0 avail Mem

### What to notice

1. free memory is low, but that alone is not enough
2. swap usage is non trivial
3. available memory is low
4. CPU has some system time and some IO wait, which may be reclaim and swap related

### Process table memory columns

Useful columns in top:

| Column | Meaning |
|---|---|
| VIRT | Virtual address space size |
| RES | Resident set size, memory currently in RAM |
| SHR | Shared memory |
| %MEM | Percentage of physical RAM used |
| COMMAND | Process name |

### Important nuance about VIRT and RES

VIRT can be very large and still not be the main problem. What matters more for actual RAM pressure is usually RES and the total working set across processes.

## 5. Using ps to find memory heavy processes

Run:

ps -eo pid,ppid,ni,pri,stat,%mem,rss,vsz,cmd --sort=-rss | head -20

### Useful columns

| Column | Meaning |
|---|---|
| pid | Process ID |
| ppid | Parent process ID |
| ni | Nice value |
| pri | Kernel priority |
| stat | Process state |
| %mem | Percentage of RAM used |
| rss | Resident memory in KB |
| vsz | Virtual memory size in KB |
| cmd | Full command |

### Why sort by rss

Sorting by RSS is usually more informative than sorting by VSZ for RAM pressure because RSS shows how much physical memory the process is actually holding in RAM.

### Example interpretation

If one service dominates RSS, it may be leaking or caching excessively.

If many medium sized workers all have large RSS, the issue may be the number of workers rather than a single leak.

## 6. Understanding vmstat for memory issues

Run:

vmstat 1

Example output:

procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2  1 524288 120000  40000 800000   64  128   512  1024 1200 4000 10 12 60 18  0

### Important columns for memory diagnosis

| Column | Meaning |
|---|---|
| swpd | Amount of virtual memory used, effectively swap used in KB |
| free | Free memory in KB |
| buff | Buffers |
| cache | Page cache |
| si | Swap in from disk |
| so | Swap out to disk |
| bi | Blocks received from block device |
| bo | Blocks sent to block device |
| us | User CPU time |
| sy | Kernel CPU time |
| id | Idle CPU |
| wa | IO wait |

### How to read this

If si and so are non zero for sustained periods:

1. The system is actively swapping
2. The machine is under memory pressure
3. Performance is likely suffering

If sy is high and memory is tight:

1. Reclaim work may be consuming kernel CPU
2. The system may be spending time on memory management rather than useful work

If wa is also high:

1. Swap IO may be contributing to IO wait
2. The problem is partly memory bound and partly IO bound

### Important nuance

A little swap used is not automatically catastrophic. Continuous swap activity is the real warning sign.

## 7. Understanding pidstat for page faults and memory behavior

Run:

pidstat -r 1

Example output:

23:55:01      UID       PID  minflt/s  majflt/s     VSZ     RSS   %MEM  Command
23:55:02        0      2510   1200.00      0.00  800000  400000   1.2   java
23:55:02     1000      4177     80.00      5.00  120000   85000   0.3   python3

### Useful columns

| Column | Meaning |
|---|---|
| minflt/s | Minor page faults per second |
| majflt/s | Major page faults per second |
| VSZ | Virtual size |
| RSS | Resident size |
| %MEM | Percentage of RAM |
| Command | Process name |

### Why this matters

Minor faults are usually not terrible. They often mean pages are being mapped without disk access.

Major faults are more serious because they usually require disk access, such as bringing data in from swap or mapped files.

If majflt/s is elevated, that can explain latency spikes.

## 8. Memory pressure, reclaim, and swap

When RAM becomes scarce, Linux tries to reclaim memory. It can:

1. Drop clean page cache
2. Write dirty pages back and reclaim them
3. Swap anonymous memory to disk
4. Compact memory in some situations

If reclaim is enough, the system may survive gracefully.

If reclaim cannot keep up, the system may begin thrashing.

### What thrashing means

Thrashing happens when the machine spends a large fraction of time moving pages in and out of memory rather than doing useful work.

Classic signs:

1. high si and so in vmstat
2. high disk activity without intentional application IO
3. low throughput
4. severe latency spikes
5. CPU may still be far from fully utilized for application work

This is one of the most miserable states a Linux box can enter. It becomes a haunted house of page movement.

## 9. OOM killer basics

If memory pressure becomes extreme and the kernel cannot reclaim enough memory, it may invoke the Out Of Memory killer.

Symptoms:

1. Processes suddenly die
2. dmesg or journalctl shows OOM messages
3. the kernel selects a victim process

Check logs with:

dmesg | grep -i -E 'oom|killed process'
journalctl -k | grep -i -E 'oom|killed process'

### Important nuance

The OOM victim is not always the process that originally caused the problem. It is selected by kernel heuristics. That makes postmortem analysis important.

## 10. Distinguishing harmless cache usage from real memory trouble

This is one of the most important interview points.

### Healthy case

1. used memory high
2. free memory low
3. buff/cache high
4. available memory healthy
5. no swap activity
6. system responsive

Interpretation:

Linux is using RAM efficiently. No problem.

### Unhealthy case

1. available memory low
2. swap activity present and growing
3. vmstat shows si and so
4. latency rising
5. possible major faults increasing

Interpretation:

Real memory pressure exists.

### Interview ready explanation

I do not panic just because free memory is low. Linux uses memory for page cache by design. I look at available memory, swap activity, vmstat si and so, and process RSS to determine whether the machine is actually under pressure.

## 11. Using pmap and smem for deeper process memory inspection

### pmap

Run:

pmap -x PID | tail -n 1

This gives a summary of a process memory map.

Useful for:

1. checking total mapped space
2. seeing resident usage
3. getting a quick per process memory picture

### smem

If available, smem can show proportional set size, which is often better for shared memory accounting.

Useful because:

1. RSS can double count shared memory across processes
2. PSS gives a fairer split of shared pages

### Interview nuance

If many worker processes share large libraries, RSS alone can exaggerate apparent total use. Tools like smem help account for shared memory more realistically.

## 12. Memory scheduling and policy related concepts

Memory does not have a scheduler in the same sense CPU and block IO do, but Linux does have important memory management policies and behaviors that affect performance.

The most relevant things to know here are:

1. swappiness
2. overcommit behavior
3. NUMA policy in larger systems
4. transparent huge pages
5. cgroup memory limits in containerized environments

### swappiness

Check:

sysctl vm.swappiness

This influences how aggressively Linux prefers reclaiming page cache versus swapping anonymous memory.

Typical interpretation:

1. lower values bias more against swapping
2. higher values make swapping more likely under pressure

Important nuance:

Swappiness is not a simple on off switch. It influences reclaim behavior, but it will not save a badly undersized machine.

### overcommit

Relevant sysctls:

1. vm.overcommit_memory
2. vm.overcommit_ratio

These control how the kernel handles memory allocation promises.

High level idea:

1. some systems allow allocations that assume not all memory will be touched
2. strict settings can reduce risk of overcommit surprises
3. behavior depends on workload

### NUMA

On multi socket systems, memory locality matters. Accessing remote NUMA memory is slower than local memory.

This becomes more important in large servers and HPC style workloads.

Useful tools later include:

1. numactl
2. numastat

### Transparent Huge Pages

THP can help some workloads and hurt others. It changes page sizing and can affect TLB behavior, allocation overhead, and latency.

Check status on some systems via:

cat /sys/kernel/mm/transparent_hugepage/enabled

### cgroups and containers

In containerized systems, a process may be memory constrained by a cgroup even when the host still has RAM. Always remember that the apparent machine totals may not be the whole truth if containers are involved.

## 13. How to check and change some memory tuning knobs

### swappiness

Check:

sysctl vm.swappiness

Temporarily set:

sudo sysctl -w vm.swappiness=10

Persist by adding to sysctl config if you really intend to keep it.

### Important caution

Do not randomly crank knobs and declare victory. Tune only after diagnosis. Swappiness will not fix a memory leak. It will only change how the pain arrives.

## 14. Major versus minor page faults

This often comes up in practical analysis.

### Minor page fault

A page fault that can be satisfied without disk IO, for example mapping a page already in memory.

### Major page fault

A page fault that requires disk IO, for example reading from swap or a file backed mapping not currently in RAM.

### Why it matters

High major fault rates often correlate with bad latency because the process is waiting on storage.

pidstat -r helps expose this.

## 15. Distinguishing different memory related problems

Not all memory bottlenecks are the same.

### True memory shortage

Signs:

1. available memory low
2. swap activity ongoing
3. major faults increasing
4. OOM risk

Likely causes:

1. total working set exceeds RAM
2. too many services or workers
3. leak or oversized cache

### Memory leak

Signs:

1. one process RSS steadily grows over time
2. memory is not released
3. pressure worsens gradually

Likely causes:

1. application bug
2. retained objects or caches
3. allocator not returning memory in some patterns

### Harmless cache usage

Signs:

1. used high
2. free low
3. available healthy
4. no swap pressure
5. system responsive

Likely causes:

1. normal Linux page cache behavior

### Poor locality or cache miss heavy workload

Signs:

1. CPU may not be fully utilized
2. performance poor
3. later perf analysis may show many cache misses

Likely causes:

1. inefficient data layout
2. random access patterns
3. large sparse working sets

This is more advanced, but worth remembering because not all memory bound workloads are about running out of RAM.

## 16. How I would investigate a real memory bound issue

Suppose a service becomes slow and the machine feels generally sticky.

A sensible first pass is:

### Step 1: Check high level memory picture

Run:

free -h
top

Look for:

1. available memory
2. swap usage
3. whether memory lines look strained
4. whether CPU has extra system time or IO wait

### Step 2: Check swapping and reclaim behavior

Run:

vmstat 1

Look for:

1. si and so activity
2. blocked processes
3. whether IO seems tied to memory pressure
4. whether the problem is sustained or just a short burst

### Step 3: Identify memory heavy processes

Run:

ps -eo pid,ppid,ni,pri,stat,%mem,rss,vsz,cmd --sort=-rss | head -20

Look for:

1. who has the largest RSS
2. whether one process dominates
3. whether many medium sized processes together are the issue

### Step 4: Check fault behavior

Run:

pidstat -r 1

Look for:

1. major faults
2. growing RSS
3. problem processes with high fault rates

### Step 5: Check for OOM events if things crashed

Run:

dmesg | grep -i -E 'oom|killed process'
journalctl -k | grep -i -E 'oom|killed process'

### Step 6: Then think about fixes

Only after you know whether the issue is:

1. insufficient RAM
2. leak
3. oversized caches
4. swap policy
5. too many workers
6. bad memory locality
7. cgroup limit issues

That is how you avoid confusing cache use with real memory failure.

## 17. Memory bound issues that look like other issues

This matters a lot in interviews and real systems.

### Looks like IO

If the machine is swapping, disk activity rises and the system may appear IO bound.

### Looks like CPU

Reclaim, compaction, page fault handling, and allocator overhead can consume system CPU.

### Looks random

Intermittent reclaim and major faults can cause bursty latency that feels mysterious.

The fix depends on identifying the underlying memory pressure rather than treating the symptom alone.

## 18. What I would say and do in a real situation

If I suspect a memory bound issue, I would first check free -h and top to understand whether available memory is actually low and whether swap is in use. Then I would run vmstat 1 to see whether the system is actively swapping with si and so activity, which tells me whether memory pressure is ongoing rather than just historical. After that I would use ps sorted by RSS to identify the largest memory consumers and pidstat -r 1 to look at page fault behavior, especially major faults that can explain latency. If the machine has killed anything, I would check dmesg or journalctl for OOM events. Once I know whether the issue is a leak, too large a working set, swap pressure, or just normal cache use, I can decide whether the fix belongs in application memory usage, worker count, cache sizing, or memory policy.

That is the sane workflow. Start broad, identify pressure, isolate the process, then decide whether the issue is capacity, behavior, or policy.

## 19. Hands on exercises

### Exercise 1: Observe healthy cache usage

Run some file reads on a test file and then inspect memory:

free -h
vmstat 1

Questions:

1. Does buff/cache grow
2. Is available memory still healthy
3. Is there swap activity
4. Would you call this a problem

Expected lesson:

High used memory by itself is not enough to declare trouble.

### Exercise 2: Create memory pressure

Use a tool such as stress in a safe lab environment:

stress --vm 1 --vm-bytes 4G --timeout 60

Then observe with:

free -h
top
vmstat 1
pidstat -r 1

Questions:

1. Does available memory drop
2. Does swap begin to rise
3. Do si and so become non zero
4. Does system responsiveness change

### Exercise 3: Compare one large process versus many medium processes

Run one memory hungry program, then several smaller ones if you have a safe lab setup.

Observe with:

ps -eo pid,ppid,%mem,rss,vsz,cmd --sort=-rss | head -20
free -h

Questions:

1. Is one process dominating RSS
2. Or is aggregate usage across many workers the issue
3. Which case would you fix differently

### Exercise 4: Check page faults

Run a memory pressure workload or a program with a large mapped file.

Observe with:

pidstat -r 1

Questions:

1. Are faults mostly minor or major
2. If major faults appear, what might that imply
3. How would that affect latency

### Exercise 5: Inspect OOM behavior in logs

In a safe lab or by reviewing an existing system that has experienced memory pressure, check:

dmesg | grep -i -E 'oom|killed process'
journalctl -k | grep -i -E 'oom|killed process'

Questions:

1. Was a process killed
2. Was it the obvious memory hog
3. What would you investigate next

## 20. Key takeaways

1. Low free memory alone is not enough to declare a memory problem
2. Available memory is usually more meaningful than free memory
3. Swap usage is not automatically fatal, but active swap in and swap out is a serious warning sign
4. vmstat is central for seeing ongoing swap and reclaim pressure
5. ps sorted by RSS is a practical way to find major RAM consumers
6. pidstat -r helps expose page fault behavior, especially major faults
7. Memory problems can masquerade as IO or CPU problems
8. Linux page cache is usually helpful, not harmful
9. OOM kills are an important clue but not always proof that the killed process was the root cause
10. Tuning knobs like swappiness matter only after proper diagnosis
11. Some memory bound workloads are about capacity, others are about locality and cache miss behavior
12. System level observation comes before application level blame
13. Once you know whether the issue is capacity, leak, swap pressure, or policy, then you can fix the right thing

