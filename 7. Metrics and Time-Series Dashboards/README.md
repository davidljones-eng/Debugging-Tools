# Metrics and Time-Series Dashboards

> **Question it answers:** When did the problem start, how far has it spread, and is it getting worse?

[Logs](<../3. Structured Logs With Correlation Identifiers>) explain individual events. Metrics reveal behavior across the complete system.

Request rates, error percentages, latency percentiles, memory usage, CPU consumption, queue depth, [connection-pool saturation](<../6. Database Query Plans and Slow-Query Evidence>), and dependency timing show when a failure began and how widely it spread.

<p align="center"><img width="897" height="527" alt="Time-series panels for p95 latency, queue depth, database connections and average latency: after 10:30 the p95 spikes, queues grow and connections saturate while the average stays flat" src="https://github.com/user-attachments/assets/ef7b8fad-3d4f-4391-8295-34b42b09a6f2" /></p>

The shape of a metric often suggests the type of problem. A gradual memory increase points toward retention or unbounded growth. A sudden latency increase after a deployment suggests a regression. Stable query execution beside rising request latency may indicate queueing elsewhere in the application. A healthy median with a terrible ninety-ninth percentile suggests that a subset of traffic is waiting or encountering an expensive path.

Percentiles matter because averages hide user pain. Most requests may complete quickly while a smaller but important group waits several seconds. Averages can remain respectable even when those users experience an unusable product.

Metrics also help verify a fix. The error may disappear in local testing, but the production dashboard should show whether latency, saturation, retries, or failures actually changed after deployment.

The strongest dashboards are designed around operational questions rather than visual completeness. I want to know whether the service is accepting work faster than it completes it, whether one dependency is consuming the latency budget, and whether resource usage grows with traffic in the way the design expects.

## Example

p95 latency per route in Prometheus, aggregated from histograms:

```promql
histogram_quantile(0.95,
  sum by (le, route) (rate(http_request_duration_seconds_bucket[5m])))
```

## Watch For

- **Start from a standard set.** RED for services (Rate, Errors, Duration) and USE for resources (Utilization, Saturation, Errors) cover most first questions.
- **Keep label cardinality low.** User IDs, request IDs or raw URLs as labels create one time series per value and can overwhelm the metrics backend. That detail belongs in [logs](<../3. Structured Logs With Correlation Identifiers>) and [traces](<../8. Distributed Tracing>).
- **Percentiles cannot be averaged.** Averaging each instance's p95 does not give the fleet's p95. Aggregate the histograms first, then compute the percentile, as in the example.

---

[← Previous: Database Query Plans and Slow-Query Evidence](<../6. Database Query Plans and Slow-Query Evidence>) · [Contents](../README.md#contents) · [Next: Distributed Tracing →](<../8. Distributed Tracing>)
