# hybrid-lock

A hyper-optimized, header-only, cache-isolated hybrid spin-semaphore lock designed specifically for low-latency systems, micro-critical sections, and core-mapped memory allocators.

---

## Overview

`hybrid-lock` is engineered to bridge the performance gap between raw user-space spinning and operating system synchronization primitives. Traditional mutexes drop threads to sleep too early, introducing devastating context-switch penalties for short-lived critical sections. Conversely, naive spinlocks thrash the hardware system bus under heavy contention.

This library resolves low-contention encounters in user-space and uses
adaptive OS parking under contention. Apple arm64 delegates that policy to
Darwin's native unfair lock; other targets use a single-word state engine and
dynamically damp execution loops as concurrency spikes.

---

## Key Features

* **Header-Only Layout:** Declared entirely as `static inline` primitives, granting the compiler full visibility to fuse locking operations directly into surrounding code, eliminating function-call overhead.
* **Apple Silicon Native Backend:** On 64-bit Apple arm64, uses
  Darwin's adaptive `os_unfair_lock` parking engine. Other targets retain the
  single-atomic spin/semaphore state machine.
* **Queue-Aware Spin Truncation (Fallback Backend):** Threads spinning in
  user-space monitor the global state. Once a thread enters the OS queue, the
  remaining spinners abort their loops to prevent system-bus thrashing.
* **Hardware Cache Isolation:** Apple arm64 lock objects use 128-byte
  alignment, matching the platform's cache-line geometry; other targets retain
  64-byte isolation.
* **Cross-Platform Portability:** Automatically adapts to host environments,
  utilizing the Darwin unfair-lock engine on Apple silicon, Grand Central
  Dispatch semaphores on Intel macOS, POSIX semaphores on Linux, and optimized
  hardware spin hints across x86 (`PAUSE`), ARM (`YIELD`), and WebAssembly
  sandboxes.

---

## API Reference

All synchronization operations are atomic, branchless on fast-paths, and fully thread-safe.

| Function Signature | Execution Type | Description |
| :--- | :--- | :--- |
| `void hybrid_initial(struct hybrid* lock)` | Bounded O(1) | Initializes the lock state word and constructs the underlying OS backplane primitive. |
| `int hybrid_try(struct hybrid* lock)` | Strict Non-Blocking O(1) | Attempts a single atomic acquisition. Returns 1 on success, or 0 immediately if the lock is held or contended. |
| `void hybrid_lock(struct hybrid* lock, int spin)` | Adaptive / bounded | Secures the lock. Fallback backends spin for up to `spin` iterations; Apple arm64 delegates the adaptive policy to `os_unfair_lock`. |
| `void hybrid_unlock(struct hybrid* lock)` | Fast-Path O(1) | Relinquishes the lock, executing a lightweight user-space release or signaling the OS semaphore if waiters are detected. |

---

## Mechanical Deep-Dive: Self-Dampening

Unlike traditional adaptive mutexes that blindly execute fixed loop iterations across all threads, `hybrid-lock` introduces a dynamic congestion sensor directly into the spin-evaluation loop:

```c
do
{
	int expected = 0;
	if(atomic_compare_exchange_strong_explicit(&lock->wait, &expected, 1, memory_order_acquire, memory_order_relaxed))
		return;
} while(spin-- > 0 
&& (platform_spin_pause(), 1) 
&& 1 >= atomic_load_explicit(&lock->wait, memory_order_relaxed));
```

When multiple threads concurrently storm the lock, the state shifts dynamically:
1. **Fast-Path:** Thread A secures the lock, driving the `wait` status to 1.
2. **Spin-Phase:** Thread B arrives, fails the fast path, and enters the `do-while` spin loop.
3. **Truncation Trigger:** Thread B exhausts its spin counter and commits to a kernel sleep, invoking `atomic_fetch_add` to bump `wait` to 2.
4. **Self-Dampening Cascade:** Threads C and D, still spinning in user space, read `wait == 2` on their next evaluation loop. They instantly break out of their spins and drop to the OS queue without executing any further atomic calculations.

On 64-bit Apple arm64, the public API is backed by `os_unfair_lock` instead of
this spin/semaphore state machine. Darwin owns the adaptive spinning and
parking policy; the `spin` argument remains accepted for source compatibility
but is not used on that backend. Apple arm64 lock objects are isolated on
128-byte cache-line boundaries.

---

## Integration & Usage

To integrate `hybrid-lock` into your architecture, save `hybrid_lock.h` into your project's include path and reference it directly.

```c
#include "hybrid_lock.h"
#include <stdio.h>

// Allocate and isolate the lock structure
struct hybrid local_mutex;

void critical_section_example(void) {
    // Acquire lock with a deterministic 500-cycle user-space spin ceiling
    hybrid_lock(&local_mutex, 500);

    /* --- Perform low-latency mutations here --- */

    // Release and signal potential waiters
    hybrid_unlock(&local_mutex);
}

int main(void) {
    // Initialize the synchronization subsystem
    hybrid_initial(&local_mutex);
    
    critical_section_example();
    return 0;
}
```

### Compilation

When targeting Linux, ensure your toolchain links against the POSIX threads and real-time extensions libraries:

```bash
gcc -O3 -Wall main.c -o main -lpthread
```

On macOS, the Makefile selects the hardware architecture (`hw.machine`) rather
than the architecture of a possible Rosetta shell and enables `-mcpu=native`
for Apple arm64 builds.

When targeting WebAssembly, the library automatically translates hardware hints into standard web-safe constraints, ensuring compile-time compatibility out-of-the-box.

---

## License

This project is licensed under the Apache License, Version 2.0. See the `LICENSE` file for details.
