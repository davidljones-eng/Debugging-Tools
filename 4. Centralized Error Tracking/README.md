# Centralized Error Tracking

> **Question it answers:** Which failures are affecting real users, how often, and since which release?

[Application logs](<../3. Structured Logs With Correlation Identifiers>) contain enormous amounts of information. Error tracking answers a narrower and often more urgent question: which exceptions are affecting real users, how often are they happening, and what changed when they began?

A centralized error tracker groups similar failures, preserves stack traces, records application versions, and attaches carefully selected runtime context. This is far more useful than discovering individual exceptions inside a general log stream.

<p align="center"><img width="866" height="528" alt="Dozens of identical exceptions grouped into one issue seen 42 times, first seen in v2.3.0, beside a single rare exception seen once" src="https://github.com/user-attachments/assets/ebb95dae-5a0b-4b44-9b6c-0faad603c8ae" /></p>

Frequency matters. One exception caused by an unsupported internal test record deserves different urgency from an error affecting thousands of checkout attempts. Error grouping and release comparison help separate isolated anomalies from regressions introduced by a deployment.

The stack trace provides the immediate failure location, but the surrounding context often matters more. Which route was active? Which application version handled the request? Was the user in a particular account state? Did the failure begin after a feature flag changed?

Error trackers should not receive every object available in memory. Sensitive request data, tokens, personal information, and large payloads should be removed before reporting. Useful context is intentional context.

I also avoid treating error tracking as a replacement for handling failure properly. Catching an exception, reporting it, and continuing with corrupt or incomplete state is not resilience. The tracker helps the team discover and prioritize failures. The application still needs a deliberate response when the failure occurs.

## Example

Tag every event with the release, and strip sensitive context before it leaves the process:

```js
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  release: process.env.GIT_SHA,   // lets the tracker say "first seen in" a specific deploy
  beforeSend(event) {
    delete event.request?.cookies; // intentional context only
    return event;
  },
});
```

## Watch For

- **Upload source maps for front-end code.** A minified stack trace points at `app.min.js:1:48213`. Upload source maps to the tracker for each release, without serving them publicly, so it shows the original file and line.
- **Without a release tag, there is no regression signal.** "First seen in v2.3.0" only works if every event carries the version that produced it.
- **Alert on new and regressed issues, not every occurrence.** Otherwise the team learns to ignore the alerts.

---

[← Previous: Structured Logs With Correlation Identifiers](<../3. Structured Logs With Correlation Identifiers>) · [Contents](../README.md#contents) · [Next: Network Inspection Tools →](<../5. Network Inspection Tools>)
