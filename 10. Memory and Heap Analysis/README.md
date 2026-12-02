# Memory and Heap Analysis

> **Question it answers:** Which objects stay alive after they should be gone, and what is holding them?

Memory problems are among the hardest failures to diagnose through ordinary [logs](<../3. Structured Logs With Correlation Identifiers>) because the allocation and the crash may be separated by hours.

Heap snapshots, allocation profiles, and runtime memory statistics show which objects remain in memory, how they are connected, and which references prevent garbage collection.

<p align="center"><img width="862" height="577" alt="A completed request's objects kept alive by one small global registry reference, shown in a heap snapshot's dominator tree retaining 11.7 MB" src="https://github.com/user-attachments/assets/c219b694-6c6f-45f3-8b6e-8e0ef5b565ca" /></p>

This helps distinguish a true leak from legitimate temporary growth. A process may use more memory because it is handling larger workloads, caching intentionally, or waiting for garbage collection. A leak exists when objects remain reachable after their useful lifetime has ended.

Common causes include event listeners that are never removed, timers that retain request context, unbounded maps, caches without eviction, closures holding large objects, and arrays that collect history indefinitely.

The largest object is not always the real cause. Retainer paths matter because they reveal why the object remains alive. A small global collection may indirectly retain a large graph of request and response data.

Memory debugging also requires observing behavior over time. A snapshot from one moment is less informative than comparisons taken before and after repeated workloads. If the same object categories continue growing after the operation should have released them, the investigation has a useful direction.

Process restarts can hide memory problems operationally, but they do not remove the underlying risk. As traffic grows, the restart interval becomes shorter, latency becomes unstable during garbage collection, and users experience failures during termination.

Heap analysis turns "the service uses too much memory" into a concrete question about which objects remain and who is still holding them.

## Example

Compare snapshots taken before and after a repeated workload. In Python:

```python
import tracemalloc

tracemalloc.start()
before = tracemalloc.take_snapshot()
run_workload(times=1000)
after = tracemalloc.take_snapshot()

for stat in after.compare_to(before, "lineno")[:10]:
    print(stat)  # the lines whose allocations kept growing
```

In Node, start with `node --inspect`, take a heap snapshot in Chrome DevTools, run the workload, take a second snapshot, and use the **Comparison** view sorted by size delta.

## Watch For

- **Snapshots pause the process.** A large heap can take seconds to write and may need about as much free memory again. Take snapshots from an instance removed from traffic.
- **Snapshots contain whatever was in memory.** That includes tokens, personal data and request bodies. Treat a heap snapshot like production data: restrict who can open it, and delete it when the investigation ends.
- **Separate garbage from leaks.** Compare snapshots after garbage collection. Chrome DevTools collects garbage before each snapshot; in other runtimes, force it first.

---

[← Previous: CPU Profilers and Flame Graphs](<../9. CPU Profilers and Flame Graphs>) · [Contents](../README.md#contents) · [Next: Reverse Engineer a Feature →](<../00 Reverse Engineer a Feature>)
