# 5 Ways Senior Engineers Use AI Without Losing Their Edge

***The best engineers are not avoiding AI. They are learning which work to automate without outsourcing the judgment that made them senior.***

## 1. Form an Opinion Before Asking AI for One

Suppose a production endpoint becomes slow.

You have logs, traces, query timings, and several possible explanations. At this point, asking AI to analyze everything is extremely tempting. It may notice a pattern immediately and save half an hour.

But there is value in waiting a few minutes before doing that.

Imagine the database queries themselves are still completing quickly, while total request latency has increased sharply. You suspect the application is waiting for database connections rather than executing expensive SQL.

That hypothesis may be wrong.

Good.

Now you have something that can be tested.

You can ask AI:

> I suspect connection-pool exhaustion because request latency increased without a corresponding increase in query duration. What evidence would contradict that explanation?

The conversation is now fundamentally different from:

> Why is my endpoint slow?

In the first version, you have already built a model of the system. AI can challenge it, identify alternatives, or reveal something you overlooked. If the evidence later disproves your theory, the gap between what you expected and what actually happened teaches you something.

That gap matters.

[← Previous: Reverse Engineer a Feature](<../02 Reverse Engineer a Feature>) · [Contents](../README.md#contents) · [Next: The Debugging Loop →](<../04 Debugging Loop>)
