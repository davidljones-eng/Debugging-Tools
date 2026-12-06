# 5 Ways Senior Engineers Use AI Without Losing Their Edge

***The best engineers are not avoiding AI. They are learning which work to automate without outsourcing the judgment that made them senior.***

The crucial question: Are we becoming better engineers, or simply becoming better at asking AI to do engineering for us?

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

A large part of expertise develops through prediction error. You expect one mechanism, observe another, and adjust the mental model you will use next time.

If AI supplies the correct explanation before you form any expectation of your own, the incident can still be solved successfully. What disappears is the opportunity to discover where your understanding was incomplete.

This does not mean every bug deserves an independent diagnosis before AI is allowed into the conversation. Routine problems do not need ceremony.

But when the problem involves a mechanism you want to understand better, make your own prediction first.

Not because your answer needs to beat the model.

Because being wrong is much more educational when you know what you originally believed.

## 2. Some Things Are Safer to Delegate Than Others

Consider a request that sounds almost trivial:

> Add automatic retries to failed payment requests.

The implementation is not difficult for a capable coding agent. It can generate retry middleware, exponential backoff, configuration, logs, and tests quickly.

The dangerous part sits outside the code.

What exactly counts as a failed payment request?

A timeout?

A connection error?

A `500` response?

What if the original request actually succeeded but its response never arrived?

Can the second attempt charge the customer again?

Does the provider support idempotency keys?

How long can the business tolerate not knowing whether a payment succeeded?

Those questions determine whether retries make the system more reliable or create duplicate financial operations. An excellent implementation cannot rescue a bad answer to them.

This is why problem framing deserves a different level of attention from implementation.

AI can participate heavily in both. It can suggest failure modes, compare retry policies, point out idempotency concerns, or challenge the assumptions behind the feature. There is no reason to reserve architectural exploration for humans alone.

But someone still needs to understand what guarantees the system is trying to provide and why those guarantees were chosen.

As implementation gets faster, this becomes more important rather than less. A weak assumption that once took a week to turn into production code may now spread through a system in an afternoon.

DORA’s 2025 research describes AI as an amplifier of the engineering environment around it. That is a useful way to think about this. Better tools can magnify strong practices, but they can also make poorly framed decisions travel faster.

The question is not, “Should AI design this?”

A better question is, “If this assumption is wrong, how expensive will the mistake become?”

The more expensive the answer, the more deliberate the framing should be.

## 3. Stop Asking AI to Agree With You

There is another habit that becomes more valuable as models get better: using them to create resistance.

Most AI conversations begin cooperatively.

> Review this architecture.
>
> Improve this design.
>
> Does this approach look reasonable?

Those prompts are useful, but they begin inside the engineer’s existing frame. If the framing itself contains the mistake, the model may spend most of its effort improving a design that should have been challenged earlier.

Suppose you are considering an event-driven workflow connecting orders, billing, inventory, and notifications.

Instead of asking whether it looks good, assume it fails.

Ask:

> Six months from now this architecture causes a serious production incident. What are the three most plausible reasons?

Then ask the opposite:

> Make the strongest argument that this event-driven design is unnecessary.

You might follow with questions about duplicate messages, reordering, partial failure, observability, schema evolution, operational burden, or recovery.

After that, defend the design again:

> Under which constraints would the event-driven version still be clearly preferable?

That kind of conversation is far more valuable than asking for approval.

Experienced engineers have always benefited from resistance. Architecture reviews provide it. Strong teammates provide it. Production incidents provide it rather painfully.

AI can provide another form of resistance cheaply.

It can search for counterexamples, imagine migration problems, expose assumptions, model ugly failure cases, or argue for a simpler design than the one you are emotionally attached to.

Sometimes the most useful response from AI is not a better implementation.

It is a reason to become less confident.

## 4. A Working Patch Is Not Always the End of the Bug

An intermittent duplicate-order bug appears.

AI examines the code, identifies a race condition, proposes a fix, generates a test, and the test passes.

The duplicate orders stop.

For many bugs, that is enough. Nobody needs to perform an archaeological investigation every time a variable is misspelled or a null check is missing.

This one is different because the mechanism is reusable.

Suppose the failure occurred like this:

<img width="717" height="254" alt="Two requests both read 'not processed' and both insert an order" src="https://github.com/user-attachments/assets/64b92971-0fd0-4dcb-a866-8bc66b015c6d" />

The useful thing you learned is not simply “add this lock.”

You learned that the system relied on a check-then-write sequence as though the two actions happened atomically.

That same misunderstanding can appear in inventory reservation, account balances, job processing, idempotency checks, seat booking, or distributed coordination. Once the mechanism becomes part of your mental model, future bugs that look unrelated become easier to recognize.

This is where AI can quietly change the learning loop.

Without AI, you might have spent enough time inside the failure to discover the mechanism almost accidentally. With AI, the patch can arrive before that understanding forms.

There is no reason to reject the faster path. Take the patch.

Then, when the bug is important enough, spend a little more time reconstructing why it worked.

What sequence of events made the failure possible?

Which assumption was false?

What guarantee did the fix introduce?

Where else in the system could the same mechanism exist?

Stack Overflow’s 2026 survey shows that debugging and troubleshooting are already common AI use cases. That will almost certainly continue because debugging is exactly the kind of work where fast search and broad codebase context are useful.

The danger is not that AI becomes good at debugging.

It is that engineers become good at accepting patches and stop building explanations.

A fixed bug restores the system.

An understood bug improves the engineer too.

## 5. Keep a Few Skills Expensive on Purpose

This does not mean scheduling a ceremonial “no AI Friday.”

It also does not mean writing boilerplate manually because struggle is somehow virtuous.

Most friction in software development deserves to disappear.

But some abilities remain valuable precisely because they are needed when normal assumptions fail. Reading unfamiliar code without a summary, reasoning from incomplete logs, understanding transaction boundaries, evaluating a risky migration, tracing concurrency, estimating blast radius, or making an architectural tradeoff are examples.

If losing one of those abilities would make you unable to judge the output of your tools, it deserves occasional exercise.

That might mean reading a trace yourself before asking AI what happened. It might mean sketching the state transitions of a failure before requesting a diagnosis. For a critical database migration, you might inspect the locking and rollback implications yourself before asking an agent to review them.

The goal is not independence for its own sake.

It is calibration.

A calculator can outperform a human at arithmetic while numerical intuition remains valuable. If the calculator says a restaurant bill is $83,000, you want enough intuition to know something is wrong before carefully verifying the calculation.

Software has similar moments.

An AI may suggest retrying a state-changing request. An engineer with enough distributed-systems intuition should immediately wonder whether the operation is idempotent.

It may generate a migration that rewrites an enormous table. Someone should instinctively ask about locking, runtime, deployment strategy, and rollback.

Those instincts do not require manually performing every task forever. They require enough continued contact with the underlying mechanisms that surprising output still feels surprising.

METR’s work on developer productivity is a useful reminder of how quickly this space is changing. Its early-2025 experiment found experienced open-source developers slower with the AI tools tested at the time. Its 2026 follow-up suggested newer systems were probably providing more benefit, while also explaining why selection effects made the magnitude difficult to estimate cleanly.

The tools will continue improving.

That makes calibration more important, not less, because eventually the machine may be correct often enough that skepticism itself gets less exercise.

## A Workflow That Keeps the Engineer in the Loop

There does not need to be a complicated ritual around all of this.

For important work, the process can be fairly simple.

Start by framing the problem clearly enough that you know what success means. Form a prediction when the task contains something worth learning. Then let AI do as much expensive exploration or implementation as it can usefully handle.

Once you have an answer, challenge it. Ask what would make it wrong. Compare it with runtime evidence, documentation, tests, traces, or source code. If the issue involves a mechanism you expect to encounter again, make sure you can explain that mechanism without simply repeating the model’s explanation.

Finally, ask the question that matters most for senior work:

- If this breaks in production, do I understand the decision well enough to own what happens next?

If I cannot explain why the proposed solution works, what assumptions it makes, and under what conditions it might fail, I'm not ready to approve it.

That is a much better standard than insisting a human personally produce every line.

## The Point Is Not to Preserve Difficulty

There is an obvious objection to all of this.

If AI can solve a task correctly in thirty seconds, deliberately spending twenty minutes on it may simply be wasteful.

That is true.

Boilerplate does not become educational because you type it yourself. Looking up syntax repeatedly does not necessarily build judgment. Many old sources of friction were just friction.

The useful distinction is between work that consumes expertise and work that creates or calibrates expertise.

The first category should be automated aggressively.

The second deserves more thought before it disappears completely.

## The Point Is Not to Stay Better Than AI

Senior engineers do not need to prove they can work without assistance. They do not need to memorize everything an AI system can retrieve, and they do not need to preserve tedious workflows simply because those workflows existed during their own careers.

Their value comes from something broader: recognizing questionable assumptions, seeing consequences that are not yet visible in the code, investigating failures, weighing tradeoffs, and remaining accountable for what a system does after it reaches production.

AI can make all of that more effective.

But only if the engineer stays mentally present where judgment is being formed.

Automate the typing. Automate the searching. Automate the boilerplate, exploration, and repetitive implementation wherever it helps.

Just be more deliberate about automating the moments where you learn how the system actually works.

***The goal is not to prove you can still work without AI. It is to make sure the judgment you bring to AI keeps getting better.***

[← Previous: Reverse Engineer a Feature](<../02 Reverse Engineer a Feature>) · [Contents](../README.md#contents) · [Next: The Debugging Loop →](<../04 Debugging Loop>)
