# CPU Profilers and Flame Graphs

> **Question it answers:** Which code actually consumes execution time?

When a process consumes high CPU or becomes unresponsive, reading the code is rarely enough to identify the real cost.

CPU profilers sample what the process is executing over time and show which functions consume the largest share. Flame graphs turn that data into a visual representation of call stacks and accumulated work.

<p align="center"><img width="868" height="563" alt="A flame graph where JSON serialization takes 68% of CPU time, with before and after totals showing CPU time drop from 820 ms to 290 ms once serialization is optimized" src="https://github.com/user-attachments/assets/37738f52-d275-4b2c-9f49-d3be74b30f7e" /></p>

This is useful because expensive behavior may come from ordinary operations repeated at scale. JSON serialization, schema validation, regular expressions, object copying, date formatting, compression, or logging can dominate CPU without any one call appearing suspicious.

A profiler can also disprove assumptions. The team may spend hours optimizing a [database query](<../6. Database Query Plans and Slow-Query Evidence>) while the process is actually occupied transforming the result. A suspected algorithm may be insignificant compared with a library function called inside a tight loop.

Profiling should use realistic workloads. A function that dominates a synthetic benchmark may barely matter in production, while a small per-request cost can become enormous across high traffic.

I also compare profiles before and after optimization. A change that makes one function faster may simply move cost elsewhere or increase [memory pressure](<../10. Memory and Heap Analysis>). Performance work needs evidence that the complete request or workload improved.

A profiler replaces arguments about what seems expensive with measurements of what actually consumed execution time.

## Example

```bash
node --cpu-prof server.js                  # writes a .cpuprofile; open it in Chrome DevTools
py-spy record -o profile.svg --pid 4242    # flame graph from a running Python process
perf record -g -p 4242                     # any native process on Linux; render with a flame graph tool
```

## Watch For

- **CPU profiles show only time on the CPU.** A request waiting on I/O, a lock or a connection pool looks idle. Use a wall-clock profiler, [tracing](<../8. Distributed Tracing>), or [query plans](<../6. Database Query Plans and Slow-Query Evidence>) for time spent waiting.
- **Sampling is cheap; instrumentation is not.** Sampling profilers add little overhead and can run in production, and continuous profiling services do exactly that. Instrumenting profilers distort the timings they measure.
- **Profile a production-like build.** Development mode, debug builds and hot-reload tooling change what is expensive.

---

[← Previous: Distributed Tracing](<../8. Distributed Tracing>) · [Contents](../README.md#contents) · [Next: Memory and Heap Analysis →](<../10. Memory and Heap Analysis>)
