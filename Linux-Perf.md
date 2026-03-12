# Linux Performance Investigation Fundamentals

This section introduces the core reasoning model used to diagnose performance problems on Linux systems.

Most performance issues eventually reduce to one dominant bottleneck area:

- CPU bound
- I O bound
- memory bound
- syscall bound

The aim is to recognise these patterns quickly, choose the right tools early, and avoid guesswork.

## Why this matters

When a Linux system feels slow, the first job is not to jump straight into deep tracing or low level profiling.

The first job is to identify **which resource is under pressure** and whether the issue is:

- system wide or isolated
- constant or intermittent
- caused by workload, contention, waiting, or design

A good investigation starts broad, then narrows down.

## Performance investigation mindset

Follow a structured sequence.

1. Is the system genuinely overloaded, or only appearing slow from the user side?
2. Which resource is the bottleneck?
3. Is the issue system wide or tied to one process or service?
4. Which process, thread, syscall, or code path is responsible?
5. Is this a short spike, a repeating pattern, or a sustained limit?
6. What change would actually remove or reduce the bottleneck?

## The four main bottleneck classes

### CPU bound

The system spends most of its time executing work.

Typical signs:

- high CPU usage
- busy cores
- growing run queues
- one or more processes consuming significant CPU time

### I O bound

The system is limited by storage activity or wait time.

Typical signs:

- processes blocked waiting for reads or writes
- elevated I O wait
- queueing on storage devices
- low throughput relative to demand

### Memory bound

Performance is limited by memory pressure or inefficient memory behaviour.

Typical signs:

- swapping or paging
- reclaim activity
- cache inefficiency
- slowdown without obviously high CPU usage

### Syscall bound

A process spends excessive time entering the kernel through frequent or expensive system calls.

Typical signs:

- high syscall frequency
- heavy kernel time
- processes spending time in `read`, `write`, `poll`, `futex`, `recv`, `send`, or similar calls
- overhead caused by too many small operations or blocking behaviour

## Investigation flow

A practical Linux performance investigation usually follows this path:

### Step 1. Check high level system state

Start with simple observation tools such as:

- `uptime`
- `top`
- `htop`
- `mpstat`
- `vmstat`
- `iostat`
- `free`

These tell you whether the system is busy, where time is being spent, and whether the issue looks CPU, memory, or I O related.

### Step 2. Identify the dominant bottleneck

Decide which of the four categories best matches the symptoms:

- CPU
- I O
- memory
- syscall

Do not dive deep until this is reasonably clear.

### Step 3. Find the responsible process or service

Once the bottleneck area is known, identify:

- the process
- the thread
- the CPU
- the disk
- the service

that is driving the behaviour.

### Step 4. Drill down only when needed

Use deeper tools such as:

- `perf`
- `strace`
- `ftrace`
- eBPF based tools

only after the broad shape of the problem is clear.

### Step 5. Decide on the real fix

The fix may involve:

- code optimisation
- batching
- caching
- concurrency changes
- reducing syscall frequency
- algorithm changes
- tuning
- architectural redesign
- adding capacity

## Important principle

Tools do not diagnose systems on their own.

They expose signals.

The real skill is learning how to connect:

- symptoms
- system behaviour
- resource pressure
- process behaviour
- low level cause
- architectural fix

That is the foundation of Linux performance investigation.

## Investigation paths

- [CPU bound investigation](./cpu-bound.md)
- [I O bound investigation](./io-bound.md)
- [Memory bound investigation](./memory-bound.md)
- [Syscall bound investigation](./syscall-bound.md)

## Guiding rule

Start wide.  
Narrow carefully.  
Prove the bottleneck.  
Then optimise the right thing.

That saves a great deal of ceremonial keyboard abuse.

# Sections
## [CPU Bound](https://github.com/ocagdas/linux-perf/wiki/CPU-Bound) 
##
##
##