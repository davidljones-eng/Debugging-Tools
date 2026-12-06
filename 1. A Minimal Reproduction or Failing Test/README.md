# A Minimal Reproduction or Failing Test

> **Question it answers:** What are the smallest conditions that make this failure happen every time?

The first debugging tool I reach for is not a dashboard or profiler. It is a small, repeatable way to make the failure happen.

A production symptom may initially be vague. A record is occasionally duplicated, a component sometimes displays old data, or an endpoint becomes slow only for certain accounts. ***Before changing the implementation, I try to identify the smallest conditions required to reproduce the behavior.***

<p align="center"><img width="945" height="535" alt="A tangled system map with one dark path traced from the failure point, narrowed through funnels into a small clamped test fixture that reproduces the break" src="https://github.com/user-attachments/assets/7d2af1e4-ab29-44b0-9bf6-ebe6b0f3a0f4" /></p>

That reproduction may become an automated test, a short script, a [saved HTTP request](<../5. Network Inspection Tools>), or a small fixture containing the exact data shape that triggers the problem. The format matters less than repeatability.

A reliable reproduction separates necessary conditions from nearby noise. If the failure requires two concurrent requests, a sequential test is not enough. If it occurs only for a record with a missing historical relationship, creating a clean modern record will hide it. If it depends on request order, running each request independently proves very little.

This tool is valuable because it creates a stable target. Without it, every attempted fix is evaluated against memory and luck. The error may appear to disappear simply because the triggering conditions were not repeated.

A good reproduction also becomes a permanent asset. Once the cause is understood, the same scenario can be preserved as a regression test. The system then remembers the failure even after the developers involved have forgotten its details.

## Example

A reproduction pins down everything that could vary, then forces the suspicious condition directly:

```js
test("two concurrent submits create one invoice for a legacy account", async () => {
  vi.useFakeTimers();                                         // freeze the clock
  const account = await fixtures.legacyAccount({ seed: 42 }); // the exact data shape, no customer data
  await Promise.all([submit(account), submit(account)]);      // force the race instead of hoping for it
  expect(await invoices.countFor(account.id)).toBe(1);
});
```

## Watch For

- **Intermittent failures need their variables pinned.** Fix random seeds, freeze clocks and time zones, control ordering, and force concurrency deliberately. Rerunning a flaky test in a loop until it fails is not a reproduction.
- **A reproduction must fail before the fix.** Run it against the unfixed code first. A test that never failed proves nothing about the fix.
- **Keep the shape, drop the data.** Copy the structure that triggers the bug, not the customer's values.

---

[← Previous: Context Engineering for Coding Agents](<../06 Context Engineering for Coding Agents>) · [Contents](../README.md#contents) · [Next: An Interactive Debugger →](<../2. An Interactive Debugger>)
