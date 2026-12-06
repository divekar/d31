---
layout: post
title: "Understanding a Ring Buffer Is the Easy Part"
subtitle: "The interesting engineering begins when you ask why it's fast."
date: 2026-12-06
tags: [data-structures, concurrency, performance, systems]
---

Ring buffers are everywhere in posts lately, and the basic idea really is simple. The engineering behind making one fast and safe under concurrency is where the learning is.

## The basics

A ring buffer (circular buffer) is a fixed-size array with two indices:

- **head**: where the consumer reads next
- **tail**: where the producer writes next

When an index reaches the end of the array, it wraps to the start. Removing an element just moves `head`. Nothing is shifted, and the freed slot is reused later.

```
capacity = 8

  index:   0   1   2   3   4   5   6   7
         +---+---+---+---+---+---+---+---+
         |   |   | A | B | C | D |   |   |
         +---+---+---+---+---+---+---+---+
                   ^               ^
                  head            tail
              (read here)     (write here)
```

After a few more writes, `tail` wraps around:

```
         +---+---+---+---+---+---+---+---+
         | G | H | A | B | C | D | E | F |
         +---+---+---+---+---+---+---+---+
                   ^
              head == tail slot -> buffer is FULL
              (tail has wrapped and caught up)
```

Full and empty both look like `head == tail`. Implementations resolve this by keeping one slot empty, tracking a count, or using free-running counters (shown later).

### Where it's used

| Use case | Why a ring buffer fits |
|---|---|
| Audio / video streaming | Constant-rate producer and consumer, no allocation in the hot path |
| Network drivers (NIC rx/tx queues) | Hardware and kernel share a fixed descriptor ring |
| Logging pipelines | Hot threads enqueue cheaply; a background thread drains |
| Trading / low-latency systems | Predictable latency, no GC or malloc pauses |
| Kernel and tracing (`io_uring`, `perf`, `ftrace`) | Lock-free handoff between kernel and user space |
| Embedded / UART buffers | Tiny memory, interrupt handler produces, main loop consumes |

Now the five questions that make it interesting.

---

## 1. Why fixed-size buffers?

Why choose a queue that refuses new elements when full?

- **Preallocation**: memory is allocated once at startup. No `malloc` or `new` on the hot path.
- **Memory reuse**: the same slots are reused, so the working set stays small and cache-warm.
- **No GC pressure**: in managed runtimes (JVM, Go, .NET), reusing slots avoids churning short-lived objects.
- **Backpressure**: a bounded queue forces a decision when producers outrun consumers.

```
Unbounded queue:  producer faster than consumer
                  -> queue grows -> memory grows -> OOM / latency spikes

Bounded queue:    producer faster than consumer
                  -> queue fills -> producer is told "full"
                  -> you decide: block, drop, retry, or shed load
```

The trade-off is that you must pick a capacity and a full-policy:

| Policy | Behavior | Good for |
|---|---|---|
| Block / spin | Producer waits for space | Pipelines where data loss is unacceptable |
| Drop newest | Reject the new item | Metrics, telemetry |
| Overwrite oldest | Keep the latest data | Sensor streams, "last N events" |
| Return error | Caller handles it | Request admission / load shedding |

An unbounded queue hides overload. A bounded one surfaces it.

---

## 2. SPSC vs MPSC vs MPMC

How many threads touch each end changes the design completely.

```
SPSC            MPSC            MPMC
P --> C         P \             P \     / C
                P  --> C        P  -->  --> C
                P /             P /     \ C
```

| Variant | Who writes `tail` | Who writes `head` | Coordination needed |
|---|---|---|---|
| **SPSC** | 1 producer | 1 consumer | None beyond memory ordering. Each index has a single writer. |
| **MPSC** | many producers | 1 consumer | Producers must claim slots, typically with CAS or fetch-add on `tail`. |
| **MPMC** | many | many | Both ends contended. Per-slot state or sequence numbers are needed. |

**SPSC** is the simplest and fastest. Because each index has exactly one writer, no CAS loop or lock is needed.

**Multiple producers** introduce a new problem. Two threads may read the same `tail` and write to the same slot. Fixes:

1. Claim a slot atomically (`fetch_add` on `tail`).
2. Publish it only after the data is written. A claimed-but-unwritten slot must not look readable.

That second step is why high-performance MPMC designs (for example Dmitry Vyukov's bounded queue, or the LMAX Disruptor) attach a **sequence number to each slot** that tells you whether it's ready to write or ready to read.

---

## 3. Memory ordering and visibility

The core question: how does the consumer know the data is really there?

A naive producer does:

```
buffer[tail] = item;   // (1) write data
tail = tail + 1;       // (2) publish
```

Compilers and CPUs may reorder these, and another core may observe them out of order. The consumer could then see the new `tail`, read the slot, and get garbage.

The fix is **release/acquire** semantics:

```
Producer                          Consumer
--------                          --------
write data to slot
store tail  (RELEASE)  ------->   load tail  (ACQUIRE)
                                  read data from slot
```

- **Release store**: all writes before it become visible before the store itself.
- **Acquire load**: all reads after it see everything the matching release made visible.

Together they form a happens-before edge. Seeing the new `tail` guarantees seeing the data.

Reference SPSC implementation in C++:

```cpp
#include <atomic>
#include <cstddef>

template <typename T, size_t N>        // N must be a power of two
class SpscRing {
    static_assert((N & (N - 1)) == 0, "N must be a power of two");

    T buf[N];
    alignas(64) std::atomic<size_t> head{0};   // written by consumer only
    alignas(64) std::atomic<size_t> tail{0};   // written by producer only

public:
    bool push(const T& v) {
        size_t t = tail.load(std::memory_order_relaxed);
        if (t - head.load(std::memory_order_acquire) == N)
            return false;                          // full
        buf[t & (N - 1)] = v;                      // 1. write data
        tail.store(t + 1, std::memory_order_release); // 2. publish
        return true;
    }

    bool pop(T& out) {
        size_t h = head.load(std::memory_order_relaxed);
        if (h == tail.load(std::memory_order_acquire))
            return false;                          // empty
        out = buf[h & (N - 1)];                    // 1. read data
        head.store(h + 1, std::memory_order_release); // 2. free the slot
        return true;
    }
};
```

Things worth noticing:

- Each index is written by exactly one thread, so plain loads and stores with the right ordering are enough. No CAS.
- `head` and `tail` are **free-running counters**. They never wrap manually. Unsigned overflow plus masking handles it, and `tail - head == N` means full.
- `volatile` alone is **not** enough in C/C++. It prevents some compiler optimizations but gives no inter-thread ordering. (In Java, `volatile` does provide acquire/release semantics.)

---

## 4. CPU cache lines and false sharing

CPUs move memory in **cache lines**, typically 64 bytes on x86 (some ARM designs use 128). If two threads write different variables that share a line, the line bounces between cores even though the variables are logically independent.

```
One 64-byte cache line:
+--------------------------------------------------+
| head (consumer writes) | tail (producer writes)  |
+--------------------------------------------------+
        ^                          ^
     Core 1                      Core 2

Core 1 writes head -> invalidates Core 2's copy
Core 2 writes tail -> invalidates Core 1's copy
...repeat millions of times per second
```

This is **false sharing**. Throughput can drop dramatically with no visible bug.

The fix is padding or alignment so each hot variable gets its own line:

```
Line A: | head | ........ padding ........ |
Line B: | tail | ........ padding ........ |
```

That is what `alignas(64)` does in the code above. Related tricks:

- **Cache the other side's index.** The producer keeps a local copy of `head` and re-reads the shared one only when the buffer *looks* full. This cuts cross-core traffic.
- **Batch operations.** Publish several items per index update.

---

## 5. Why power-of-two capacities?

You'll often see this:

```c
index = (index + 1) & (capacity - 1);
```

instead of:

```c
index = (index + 1) % capacity;
```

### Why it works

If `capacity` is a power of two, `capacity - 1` is a mask of all ones in the low bits:

```
capacity = 8   (0b1000)
mask     = 7   (0b0111)

 5 & 7 = 0b0101 = 5
 8 & 7 = 0b1000 & 0b0111 = 0   (wraps)
 9 & 7 = 0b1001 & 0b0111 = 1
```

Keeping only the low bits is the same as `x mod 2^k`.

### Does it matter on modern CPUs?

It depends:

- **Compile-time constant capacity**: compilers already turn `% N` into shifts, masks, or multiply tricks, so the difference is small.
- **Runtime capacity**: `%` needs a real integer division, which costs tens of cycles on older cores and fewer on recent ones. A single AND is 1 cycle.
- **Free-running counters**: power-of-two sizes make unsigned wraparound and `tail - head` arithmetic come out correctly with no extra logic. This is a bigger benefit than the mask itself.

Rule of thumb: use a power of two. It is cheap, simple, and makes the counter math clean. Measure before claiming the speedup is dramatic.

---

## Putting it together

```
          Design decision              What it buys you
  +--------------------------+----------------------------------+
  | Fixed size               | no allocation, backpressure      |
  | Single writer per index  | no locks / CAS (SPSC)            |
  | Release/acquire          | correct visibility, low cost     |
  | Cache-line padding       | no false sharing                 |
  | Power-of-two capacity    | cheap wrap, clean counters       |
  +--------------------------+----------------------------------+
```

## Further reading

- Dmitry Vyukov, *Bounded MPMC queue* (1024cores.net)
- LMAX Disruptor technical paper
- Linux kernel `kfifo` and `io_uring` documentation
- *C++ Concurrency in Action* (memory model chapters)

---

The ring buffer is simple. The decisions around it (bounding, ownership of indices, ordering, cache layout, sizing) are what make it useful.

**Don't stop at understanding the data structure. Understand the engineering decisions that made it useful.**