# Structured Logs With Correlation Identifiers

> **Question it answers:** What happened during this production operation, and where did it stop progressing?

[Interactive debugging](<../2. An Interactive Debugger>) is excellent for reproducible local behavior. Production failures require evidence that survives after the request and process are gone.

That is where structured logs become essential.

<p align="center"><img width="877" height="612" alt="One request flowing through authentication, service, database and worker, each step logging an event tied to the same request_id, above a pile of unrelated log lines from other requests" src="https://github.com/user-attachments/assets/11134159-aa41-41e6-8458-30da32d12c0e" /></p>

A useful log entry should describe an event through stable fields rather than only through a sentence. The operation name, request identifier, user or tenant identifier where appropriate, entity identifier, status, duration, and safe error category allow logs to be searched and connected later.

```js
logger.info({
  event: "invoice_generation_completed",
  requestId,
  operationId,
  invoiceId,
  organizationId,
  durationMs,
});
```

The correlation identifier is what turns separate entries into one story. A request ID can connect middleware, controller, service, and response logs. An operation ID can continue across retries, queues, and background processing even when each delivery receives a new request ID.

Without correlation, production debugging becomes a search through approximate timestamps and similar messages. A single customer action may generate hundreds of unrelated-looking lines across several processes.

Good logs also require restraint. Recording entire request bodies, authentication headers, user entities, or external responses can expose sensitive data and create so much noise that the useful evidence becomes difficult to find.

I want logs to answer what happened, which operation it belonged to, and where the operation stopped progressing. I do not want them to become an uncontrolled copy of production data.

## Watch For

- **Add the trace ID.** When the service also emits [traces](<../8. Distributed Tracing>), include the trace ID in each entry so a log line opens the full timeline and a slow span leads back to its logs. OpenTelemetry's logging integrations do this automatically.
- **Redact in the logger, not by convention.** Configure the logger to drop or mask fields such as `authorization`, `password`, `token`, and `cookie`, so one careless call cannot leak them.
- **Use levels deliberately.** `error` should mean someone needs to act. If everything is an error, alerting on errors stops working.

---

[← Previous: An Interactive Debugger](<../2. An Interactive Debugger>) · [Contents](../README.md#contents) · [Next: Centralized Error Tracking →](<../4. Centralized Error Tracking>)
