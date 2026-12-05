# The Debugging Loop

Coding has a loop. So does debugging. Done badly, it spirals. Done well, it closes in two or three turns.

## The Loop

1. ***The symptom shows up***. A user reports it, a test fails, an [error-tracking](<../4. Centralized Error Tracking>) alert fires, the page is suddenly slow. Something that worked yesterday does not work today.

2. ***You frame the symptom in natural language***. Not "TypeError on line 47," but "after a user signs up, the dashboard loads for them but the sidebar is empty." The model investigates intent, not just text.

3. ***You feed the AI structured context***. This is the part most people skip. The model needs:

   - The exact error message and stack trace, ideally from your [error tracker](<../4. Centralized Error Tracking>)
   - The relevant source file (not the whole repo)
   - The most recent diff in the affected area
   - One signal of production state: a [log line](<../3. Structured Logs With Correlation Identifiers>), a [query result](<../6. Database Query Plans and Slow-Query Evidence>), a screenshot

4. ***You ask for an explanation before a fix***. Have the model walk through its theory. If the theory is wrong, you catch it before any code changes. If the theory is right, the patch is usually trivial. Asking the model to label each claim as observed, inferred, or unknown, as in [Reverse Engineer a Feature](<../00 Reverse Engineer a Feature>), makes a wrong theory easier to spot.

5. ***You verify by running the [failing case](<../1. A Minimal Reproduction or Failing Test>) yourself***. Not "tests pass" — verify the actual flow. AI-generated fixes often pass tests by deleting the failing assertion.

6. ***If the bug is systemic, stop and escalate***. Two failed attempts means the model does not have the right context, or the bug is not localized. Get a human in the loop.

That is the whole protocol. Most "debugging is a nightmare" stories come from skipping steps 3 and 4 and chasing the loop in step 5 forever.

Two adjacent practices keep the loop short:

- **Logging.** Before you re-prompt, add print statements, assertions, or [instrumentation](<../3. Structured Logs With Correlation Identifiers>) to the code path you suspect. Give the next AI turn signal it cannot otherwise see. This is the cheapest leverage in the workflow.
- **Refactor.** Once a fix lands, schedule a small follow-up session to rename, deduplicate, and comment the touched area. AI-generated code tolerates this beautifully and the next debug session benefits.

-----

## Why AI-Generated Code Breaks the Way It Does

Vibe debugging would be a smaller category if AI-generated code did not have a distinctive failure profile. It does.

| Failure mode | What happens | Example |
| --- | --- | --- |
| Security defects | The model writes plausible-looking auth or input handling that fails under attack. Around 45 percent of AI-generated code carries security issues per recent academic studies. | Hardcoded API keys in client bundles, missing CSRF checks, SQL strings concatenated from user input. |
| Broken authentication | Session validation gets confused; protected routes leak data; password reset flows skip steps. | Lovable apps with Supabase often ship with RLS misconfigured. See our broken authentication fix guide. |
| Slopsquatting | The model hallucinates a package name. Attackers register that name on npm or PyPI. AI-generated code installs malware. Documented in 2025. | A vibe-coded project imports react-supabase-helper, a package that does not exist but suddenly does, and it ships a crypto-miner. |
| The three-month black box | Nobody on the team understands the code. Every new feature requires the AI to re-derive context, and the AI gets it wrong half the time. | Common in startups where the technical co-founder vibe-coded the MVP, then hired engineers who inherited a maze. |
| Tests pass, app broken | The model writes both the code and the tests, optimizing for both passing. Real behavior is wrong. | Auth tests assert that login returns 200, not that the session is actually valid. |

These are not edge cases. They are the modal failure profile of vibe-coded apps. Most of our problem pages are dedicated to one of them.

## Moving Beyond Prompt Engineering

For a long time, when an LLM application gave a weak result, the obvious fix was to rewrite the prompt.

For today’s agentic systems, that could not be the right layer to optimize.

Take a production bug that appears only after a configuration change. One AI setup receives the stack trace and a carefully written instruction, then returns a patch. Another can inspect the repository, read project rules, reproduce the failure, edit the code, run tests, observe what broke and try again.

<img width="753" height="103" alt="image" src="https://github.com/user-attachments/assets/a84c8c5c-4e8d-4bc4-8c0d-d3691f4d3dff" />

Once that loop exists, prompt wording becomes one of many parameters. We can also improve:
- task decomposition
- retrieval
- tools
- examples
- verification
- retry policy
- execution isolation and the
- evaluator that decides whether the work is actually correct

That is the connection between Stanford’s work on DSPy, MIPRO, STORM and GEPA and Anthropic’s production work around Claude Code and the Model Context Protocol.

They are not the same architecture. The useful pattern is deeper: AI engineering is the move from optimizing one prompt to
- engineering a system that can act
- measure what happened and
- improve the program around the model

### The Prompt Became One Parameter Inside a Larger Program

A one-shot application has a small control surface:

```text
Task → Prompt → Model → Result
```

This is perfectly reasonable for bounded work. It becomes fragile when the task needs multiple stages, external information, real actions, verification, or recovery after a bad intermediate decision.

A production-shaped AI system looks more like this:

```text
 Task
  ↓
Program / Planner
  ↓
Context + Retrieval
  ↓
Tools + Environment
  ↓
Execution Trace
  ↓
Evaluator
  ↓
Retry, Repair, or Optimize
  ↓
Result
```

Now a bad result can have several causes.

The model may be too weak. The retrieved context may be wrong. The planner may have decomposed the task badly. A tool may have returned stale data. The verifier may have accepted an invalid result, Or the instructions may genuinely need improvement.

***Prompt engineering does not disappear. It becomes part of a larger debugging and optimization problem.***

### DSPy Makes the LM Program Explicit and Measurable

DSPy's original contribution was to stop treating an LM pipeline as a collection of hand-written prompt strings.

The [DSPy paper](https://arxiv.org/abs/2310.03714) describes LM applications as computational graphs built from declarative modules, then introduces a compiler that optimizes those modules against a metric.

***Current DSPy documentation describes the same idea more directly:*** *define structured signatures and modules, provide examples and a scoring function, then compile the program rather than manually tuning every prompt.*

A small DSPy program can be expressed like this:

```python
import dspy

class Diagnose(dspy.Signature):
    """Identify the most likely root cause from an issue and repository evidence."""
    issue: str = dspy.InputField()
    evidence: str = dspy.InputField()
    diagnosis: str = dspy.OutputField()

program = dspy.ChainOfThought(Diagnose)

optimizer = dspy.GEPA(
    metric=score_diagnosis,
    auto="medium",
)

optimized = optimizer.compile(
    program,
    trainset=historical_incidents,
)
```

The important part is not the API syntax.

***We have separated four things that are usually mixed together in a prompt:*** *the task contract, the execution strategy, the examples and the metric.*

That changes the engineer's job. Instead of spending the whole iteration budget asking whether *"be concise"* should become *"reason carefully before answering",* we can ask a more useful question:

> *What behaviour are we trying to improve and how will we measure it?*

Without a meaningful metric, automatic optimization simply makes the system better at the wrong objective.

### MIPRO Turns Multi-Stage Prompt Tuning Into a Search Problem

The difficulty grows when the LM program has several modules.

Imagine a bug-fix workflow with diagnosis, patch generation and review where the final test suite fails.

*The questions could be:*\
*Which module caused the failure?*\
*Which instruction should change?*\
*Which few-shot example is misleading?*\
*Would improving diagnosis make patch generation worse?*

That is the credit-assignment problem behind MIPRO.

The [MIPRO paper](https://arxiv.org/abs/2406.11695) does not merely rewrite one prompt. It jointly optimizes free-form instructions and few-shot demonstrations across modules.

The approach combines program- and data-aware instruction proposals, mini-batch evaluation and a surrogate model that helps search promising combinations.

Conceptually:

```text
Bootstrap useful demonstrations
          ↓
Propose task-grounded instructions
          ↓
Search instruction + demo combinations
          ↓
Evaluate the whole program
```

The [MIPRO paper](https://arxiv.org/abs/2406.11695) reports that the optimizer outperformed its baselines on five of seven multi-stage programs using Llama-3-8B, with gains reaching 13% on the reported accuracy metric in its strongest case.

That result is narrower than "automatic prompts beat humans." The more important idea is architectural:

**once instructions and demonstrations become parameters of a multi-stage program, improvement becomes a search problem over the system rather than a writing exercise over one string.**

### STORM Shows That Program Structure Comes Before Optimization

Optimization cannot rescue a badly shaped workflow.

Stanford's [STORM](https://arxiv.org/abs/2402.14207) is useful here because it tackles program structure rather than prompt search.

Instead of asking one model to research a topic and write a long article in one pass, STORM separates the pre-writing work.

*It discovers different perspectives, uses those perspectives to drive source-grounded questioning, curates the collected material into an outline and then generates the article.*

The paper reports a 25 percentage-point absolute improvement in organization and a 10-point improvement in breadth over its outline-driven retrieval baseline.

The [STORM repository](https://github.com/stanford-oval/storm) is equally important about the boundary: the generated articles are not publication-ready and often need substantial editing.

The transferable lesson is not *"use more agents"*.

It is that **decomposition creates separate places to control context, evidence, failure handling and evaluation**.

Before we optimize a workflow, we need a workflow whose stages correspond to real failure modes.

### GEPA Learns From Execution Trajectories, Not Only Scalar Scores

A scalar evaluator can tell us that a run was mediocre.

It does not necessarily tell us why.

A real execution can leave behind much richer evidence:

```text
input
  ↓
retrieval choice
  ↓
reasoning
  ↓
tool call
  ↓
tool result
  ↓
constraint failure
  ↓
final output
```

[GEPA](https://arxiv.org/abs/2507.19457), published in July 2025, uses this richer signal. GEPA stands for Genetic-Pareto.

> *It samples execution trajectories, reflects on them in natural language, proposes prompt changes, evaluates the candidates and uses a Pareto frontier to preserve complementary strategies.*

In the [GEPA paper](https://arxiv.org/abs/2507.19457)'s six evaluated tasks, GEPA outperformed GRPO by 6% on average while using up to 35 times fewer rollouts. It also reported more than 10% improvement over MIPROv2 in its comparison, including a 12% accuracy gain on AIME-2025.

The production interpretation needs one important boundary:

***GEPA is an optimizer over observed trajectories. It is not a reason to let a live production agent rewrite itself after every user request.***

We still need an evaluation set, an optimization budget, versioned candidates, held-out validation and a promotion gate before a newly optimized program replaces the current one.

That distinction separates useful self-improvement from uncontrolled self-modification.

### Claude Code Brings the Feedback Loop Into a Real Engineering Environment

DSPy approaches the problem from the program-optimization side and Claude Code approaches it from the runtime side.

Anthropic's current material describes Claude Code as an agentic coding environment that works inside a repository, reads project instructions, edits files, executes commands and tests and iterates from the resulting evidence.

Anthropic's [advanced Claude Code patterns](https://claude.com/resources/webinars/claude-code-advanced-patterns) explicitly discuss subagents and hooks for multi-step orchestration, plus MCP integrations for internal tools and services.

The important architecture is not *"chat with a better coder"*.

It is closer to:

```text
Repository + Project Rules + Task
             ↓
           Model
      ↙      ↓      ↘
     Read   Edit   Execute
      ↘      ↓      ↙
      Tests / Runtime Evidence
             ↓
        Next Decision
```

That runtime evidence changes what the model can do. A failed test is stronger feedback than *"please reconsider"*. A compiler error is more useful than a model judging its own patch. A diff boundary can be checked deterministically instead of asking another model whether the change looks appropriately scoped.

Anthropic's own internal productivity data is interesting but should not be over-read. In its [2026 analysis](https://www.anthropic.com/institute/recursive-self-improvement), the company reports roughly eight times as many lines of code per engineer per day by Q2 2026 relative to earlier periods, while explicitly warning that lines of code overstates true productivity.

The same period also spans major changes in models and Claude Code, so the number does not prove that orchestration alone caused the gain.

> **The useful signal is simpler:** *modern coding systems increasingly convert model output into* **actions, observations and another decision**.

### MCP Connects Capabilities, but It Is Not the Orchestrator

MCP is often grouped with agents, tool use and orchestration as though those terms were interchangeable but they are not.

The [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture) defines a standard client-server protocol through which AI applications can discover and use tools, resources and prompts.

The MCP host coordinates clients and remains responsible for permissions, context management, security policy and the way the LLM is integrated.

So MCP solves one layer:

```text
Model                 capability envelope
Program / graph       task decomposition
Context / state       what the model can see
Tools / MCP           what the system can access or do
Runtime / harness     where actions execute
Evaluator             what counts as success
Optimizer             how the program improves
Observability         why a run succeeded or failed
```

No single framework owns this whole stack.

That is exactly why the system view matters.

### A Practical Production Pattern: Optimize the Bug-Fix Loop, Not the Prompt

Return to the bug from the opening.

Instead of one instruction saying "find the issue and fix it," we can make the workflow explicit:

```text
  Issue + Repository
         ↓
    Diagnosis
         ↓
      Patch
         ↓
Tests + Lint + Runtime Checks
         ↓
    Diff Review
         ↓
  Accept or Revise
```

Now every stage produces evidence.

The runtime records files read, commands executed, failed patches, test output and the final diff.

***Deterministic checks handle what can be proved mechanically:*** *required tests pass, lint stays clean, forbidden files are untouched, the patch remains inside the allowed scope.*

Model judgment is reserved for genuinely semantic questions, such as whether the diagnosis explains the likely root cause.

Over time, historical cases become an evaluation set. MIPRO can search instructions and demonstrations across diagnosis and repair modules.

GEPA can use failed trajectories and textual evaluator feedback to propose better program text.

But optimization should happen behind a release boundary:

```text
Production traces
    ↓
Curated evaluation set
    ↓
Offline optimizer
    ↓
Candidate program
    ↓
Held-out validation
    ↓
Controlled promotion
```

### What Changes for AI Engineers

The most important shift is not that prompts have become irrelevant.

It is that **we now have more useful places to intervene**.

*When an AI workflow performs badly, the debugging order should not automatically begin with prompt wording. We should ask which layer failed:*

- *Was the base model capable of the task?*
- *Did the system retrieve the right context?*
- *Was the task decomposed at the right boundaries?*
- *Did the tool return trustworthy evidence?*
- *Was execution isolated and observable?*
- *Did the evaluator measure the behaviour we actually care about?*
- *Is the optimizer improving held-out quality or merely fitting the development set?*

This system view also exposes the trade-offs that hype usually hides.

A weak model does not become a frontier model because we wrapped it in a graph, A poor metric can optimize the wrong behaviour, more tools create more failure paths and a larger security boundary, Optimization consumes model calls and evaluation budget, and a self-modifying loop without versioning and held-out validation can make a system less reliable while appearing more autonomous.

So, the right conclusion is not:

> *The model no longer matters.*

It is:

> ***Model quality sets the capability envelope. System design determines how much of that capability we can convert into reliable work.***

That is the deeper connection between Stanford's DSPy research and Anthropic's Claude Code ecosystem.

*DSPy makes the LM program explicit, MIPRO makes multi-stage instructions and demonstrations searchable, STORM shows why workflow shape matters, GEPA learns from richer execution evidence, Claude Code places the model inside an executable engineering harness and MCP standardizes one of the boundaries to external capabilities.*

Different projects, different layers, one useful engineering direction.

When the next AI system fails, the first question should no longer be only, *"What prompt should we try next?"*

It should be, ***"Which part of the system failed and what evidence would let us improve it?"***

### References

- Stanford’s DSPy to Anthropic’s Claude Code: AI Engineering Beyond Prompt Engineering [TODO: attach link - https://medium.com/@pankaj_pandey/from-stanfords-dspy-to-anthropic-s-claude-code-ai-engineering-beyond-prompt-engineering-9756e9e51a7d?sk=fa9145883fb2a5c0ae99a66fbacfd615]
- *[DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines](https://arxiv.org/abs/2310.03714)*
- *[Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs](https://arxiv.org/abs/2406.11695)*
- *[GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457)*
- *[Claude Code Advanced Patterns](https://claude.com/resources/webinars/claude-code-advanced-patterns)*

## More Debugging Tools

There is no single vibe debugging tool any more than there is a single vibe coding tool. There are categories, and you pick based on where the bug lives. The products below are examples as of 2026; this space changes quickly.

**IDE-side debugging**

Best for: code you are still actively shipping. The AI sees the file, the diff, and the error in one place.

- Cursor — chat panel pulls in selected code and stack traces; the Composer can edit across files based on a single debug prompt.
- Claude Code — terminal-based, stronger on long investigations and reading large files in context.
- Devin — agent-driven, runs commands and reads logs without prompting.

**Production triage**

Best for: bugs that only show up under real load or in prod data. The AI talks to your telemetry instead of your code.

- Resolve.ai — agentic SRE, conversational interface over traces and incidents
- Panto AI — code-level conversational debug
- Sentry AI features — error-message explanations and suggested fixes inline in stack traces
- Datadog Bits AI — incident triage assistant

## When Debugging Fails

The honest version. AI-driven debugging is fast on a narrow class of problems and bad on a wider one.

**Race conditions.** The model does not have a mental model of concurrency. It will see two functions, declare one of them the cause, and refactor it to look cleaner. The race remains.

**Distributed state.** Bugs that involve a queue plus a worker plus a database plus a cache are out of reach for any chat interface that only sees one of those layers at a time.

**Security models.** Authentication, authorization, multi-tenancy. The AI will "fix" a permissions bug by removing the permission check. This is not a hypothetical: it is the most common failure mode in our broken authentication guide.

**Architecture mistakes.** If your data model is wrong, no amount of chat is going to fix it. Vibe debugging treats symptoms. Architecture problems are causes.

**Anything that crosses repos or teams.** Context is the binding constraint. If the bug spans three services owned by three teams, you need humans.

For those classes, the right answer is either a senior engineer who already knows the system, or a specialized agency.

## How to Get Started

If you are shipping AI-generated code and want to fix what breaks without the panic loop:

1. Catalog the most common failure modes in your stack. Our Vibe Debugging hub is a starting point. Bookmark the three problem pages most relevant to you.
2. Adopt [the loop](#the-loop) above, including its rule to escalate after two failed attempts.
3. Pair an IDE tool with a triage tool. Cursor or Claude Code for the editor, Sentry's AI or a similar service for production signal.
4. Have an escalation path. Know which problems you will hand off, and to whom. Our agencies directory is filtered specifically for fixing AI-generated apps.
5. Audit before you scale. A vibe-coded MVP at 100 users is fine. The same code at 10,000 users with a payment flow needs a human review pass.

The shortcut: if you already shipped something with AI and you are not sure what to fix first, walk the Vibe Debugging hub top to bottom. Critical issues first.

https://vibecoding.app/vibe-debugging

---

[← Previous: Reverse Engineer a Feature](<../00 Reverse Engineer a Feature>) · [Contents](../README.md#contents) · [Next: Context Engineering for Coding Agents →](<../02 Context Engineering for Coding Agents>)
