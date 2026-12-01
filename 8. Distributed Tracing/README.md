# Distributed Tracing

> **Question it answers:** Where did the time go across services for this one operation?

In a distributed system, one user request may cross several services before returning. Each service can appear healthy while the complete operation remains slow or fails.

Distributed tracing connects those stages through one trace identity. Each database query, network request, queue operation, and internal function span becomes part of a timeline showing where time was spent and where the path ended.

<p align="center"><img width="954" height="587" alt="A single trace across API, billing and identity services to the database, showing a 1,100 ms wait at the connection gate and a retry that repeats the downstream calls" src="https://github.com/user-attachments/assets/d9a3555d-29a3-406f-b4b6-d1cbd61f1e37" /></p>

This is especially valuable when service logs disagree about responsibility. The API may show that it waited on the billing service. The billing service may show that it waited on an identity lookup. The identity service may show a fast response but only after the request spent time queued for a connection.

A trace exposes these relationships visually and chronologically.

Tracing can also reveal duplicated work. Two services may request the same information independently. A retry may create repeated downstream calls. One operation may cross a boundary several times because responsibilities are poorly placed.

Good trace instrumentation needs meaningful span names and attributes. A timeline full of generic HTTP spans is less useful than one identifying the business operation, dependency, and safe resource context.

Sampling requires thought as well. Recording every trace at high traffic may be expensive, while aggressive sampling may miss rare failures. Error traces, slow traces, and high-value operations may deserve different policies.

Tracing does not replace [logs](<../3. Structured Logs With Correlation Identifiers>) or [metrics](<../7. Metrics and Time-Series Dashboards>). Metrics reveal that a problem exists, traces show where the operation spent its time, and logs explain detailed decisions inside the relevant spans.

## Example

A span named after the business operation, with safe attributes, using the OpenTelemetry API:

```js
const tracer = trace.getTracer("billing");

await tracer.startActiveSpan("invoice.generate", async (span) => {
  span.setAttribute("invoice.id", invoiceId);
  span.setAttribute("organization.id", organizationId);
  try {
    return await generateInvoice(invoiceId);
  } finally {
    span.end();
  }
});
```

## Watch For

- **Use OpenTelemetry.** It is the vendor-neutral standard for instrumentation, and most tracing backends accept its data, so switching vendors does not mean re-instrumenting.
- **Queues break propagation unless you carry it.** HTTP passes trace context in the W3C `traceparent` header, but a message queue does not do it automatically. Put the context in message headers so the consumer's spans join or link to the producer's trace. It is the same problem the operation ID solves in [structured logs](<../3. Structured Logs With Correlation Identifiers>).
- **Prefer tail-based sampling for rare failures.** Head-based sampling decides when a trace starts and can drop the one failure you need. Tail-based sampling decides after the trace completes, so it can keep every error and slow trace.

---

[← Previous: Metrics and Time-Series Dashboards](<../7. Metrics and Time-Series Dashboards>) · [Contents](../README.md#contents) · [Next: CPU Profilers and Flame Graphs →](<../9. CPU Profilers and Flame Graphs>)
