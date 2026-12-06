# My ToolBox

A small project can survive informal debugging. Add a few console statements, refresh the page, change the suspicious function, and check whether the error disappears. The complete application may be simple enough to hold in one developer's head, and most failures can be reproduced within a few minutes.

Serious software changes the nature of the problem.

A request passes through authentication, application services, databases, queues, caches, external APIs, and background workers. The failure may occur only for one customer, one data shape, or one sequence of concurrent requests. By the time someone investigates, the original process may have restarted and the user may be unable to reproduce what happened.

At that point, neither coding nor debugging can depend on intuition alone. The application must leave evidence behind.

It helps to think of debugging tools as more than a collection of products installed after the first incident. Each tool answers a different question. A debugger shows how one execution moves through code. Structured logs explain what happened during a real operation. Metrics reveal whether the problem is isolated or systemic. Traces show where time disappeared across services. Profilers expose expensive work, while heap snapshots reveal which objects refuse to leave memory.

No single tool explains the complete system. The value comes from knowing which question needs evidence and choosing the tool that can produce it.

## Contents

### Seven Workflows

Seven workflows that put the ten tools below to work on a particular kind of problem:

- [A Structured Workflow](<00 A Structured Workflow>): building a full-stack app with AI through a foundation, rules, a plan, vertical slices, and documentation.
- [The Ralph Playbook](<01 Ralph Playbook>): running a coding agent in a loop, one task per fresh context, with tests and checks to reject bad work.
- [Reverse Engineer a Feature](<02 Reverse Engineer a Feature>): taking one undocumented behavior from observation to a tested, independent implementation.
- [The Coding Loop](<03 Coding Loop>): forming your own opinion before asking AI for one, so it challenges your thinking instead of replacing it.
- [The Debugging Loop](<04 Debugging Loop>): debugging AI-generated code with an AI assistant without getting stuck in a loop of failed fixes.
- [Rules Files: Teaching AI Your Conventions](<05 Rules Files - Teaching AI Your Conventions>): writing project conventions down once, so a coding agent stops repeating mistakes the team already corrected.
- [Context Engineering for Coding Agents](<06 Context Engineering for Coding Agents>): deciding what a coding agent sees, so its fixes rest on evidence instead of guesses.

### Ten Tools

1. [A Minimal Reproduction or Failing Test](<1. A Minimal Reproduction or Failing Test>)
2. [An Interactive Debugger](<2. An Interactive Debugger>)
3. [Structured Logs With Correlation Identifiers](<3. Structured Logs With Correlation Identifiers>)
4. [Centralized Error Tracking](<4. Centralized Error Tracking>)
5. [Network Inspection Tools](<5. Network Inspection Tools>)
6. [Database Query Plans and Slow-Query Evidence](<6. Database Query Plans and Slow-Query Evidence>)
7. [Metrics and Time-Series Dashboards](<7. Metrics and Time-Series Dashboards>)
8. [Distributed Tracing](<8. Distributed Tracing>)
9. [CPU Profilers and Flame Graphs](<9. CPU Profilers and Flame Graphs>)
10. [Memory and Heap Analysis](<10. Memory and Heap Analysis>)

## Which Tool Answers Which Question

Start from the symptom in front of you, then reach for the tool that produces the missing evidence.

| Symptom | Question to answer | Start with |
| --- | --- | --- |
| It fails sometimes, and nobody can make it happen on demand | What are the smallest conditions that trigger it? | [1. Reproduction](<1. A Minimal Reproduction or Failing Test>) |
| It reproduces locally, but the cause is unclear | Where does execution first differ from what I expected? | [2. Debugger](<2. An Interactive Debugger>) |
| It failed in production and the process is gone | What happened during that operation, step by step? | [3. Structured logs](<3. Structured Logs With Correlation Identifiers>) |
| Users are hitting errors, but nobody knows how many or since when | Which failures affect real users, how often, and since which release? | [4. Error tracking](<4. Centralized Error Tracking>) |
| Frontend and backend disagree about what was sent | What actually crossed the wire? | [5. Network inspection](<5. Network Inspection Tools>) |
| An endpoint that touches the database is slow | Is the time spent executing SQL or waiting for a connection? | [6. Query plans](<6. Database Query Plans and Slow-Query Evidence>) |
| Something is wrong, but nobody knows how widespread it is | When did it start, and how far has it spread? | [7. Metrics](<7. Metrics and Time-Series Dashboards>) |
| A request is slow, and it crosses several services | Where did the time go between services? | [8. Tracing](<8. Distributed Tracing>) |
| CPU is high or the process stops responding | Which functions actually consume execution time? | [9. CPU profiler](<9. CPU Profilers and Flame Graphs>) |
| Memory grows until the process restarts | Which objects stay alive, and what is holding them? | [10. Heap analysis](<10. Memory and Heap Analysis>) |
| An AI-built app grows, and new features stop fitting together | Is there a plan, and is each feature built and documented end to end before the next? | [A Structured Workflow](<00 A Structured Workflow>) |
| An autonomous agent loop keeps committing broken or duplicate work | What checks reject bad work, and are the specs and plan clear enough to follow? | [The Ralph Playbook](<01 Ralph Playbook>) |
| Nobody knows how a feature works, and there is no documentation | What does it do, provably, and how can it be rebuilt independently? | [Reverse Engineer a Feature](<02 Reverse Engineer a Feature>) |
| I'm tempted to hand the whole problem to AI | What do I already believe, and what evidence would contradict it? | [The Coding Loop](<03 Coding Loop>) |
| An AI-generated fix keeps failing | Does the assistant have the context it needs, and is the bug local at all? | [The Debugging Loop](<04 Debugging Loop>) |
| A coding agent keeps breaking the same project convention | Which conventions does the agent need written down, and are they still accurate? | [Rules Files](<05 Rules Files - Teaching AI Your Conventions>) |
| A coding agent keeps producing plausible but wrong fixes | What does the agent need to see, and what should it not see? | [Context Engineering for Coding Agents](<06 Context Engineering for Coding Agents>) |

## Serious Debugging Requires More Than One Kind of Evidence

These tools overlap, but they are not interchangeable.

A failing test reproduces the behavior. A debugger exposes one execution. Logs preserve a production operation. Error tracking groups failures by impact. Network inspection reveals the actual contract. Query plans explain database work. Metrics show the system-wide pattern. Tracing connects distributed latency. CPU profiles reveal expensive execution, and heap analysis exposes retained memory. The two workflows combine them: the vibe debugging loop feeds that evidence to an AI assistant, and reverse engineering uses it to rebuild a feature nobody documented.

The common purpose is reducing uncertainty.

Without evidence, debugging becomes a sequence of plausible stories. The database looks slow, the network feels unreliable, or the framework seems to be rerendering too often. Developers change code according to whichever explanation sounds most familiar.

With the right tool, the explanation becomes testable.

The query executed in forty milliseconds but waited five hundred for a connection. The request was sent twice. The consumer acknowledged the message before the transaction committed. One cache retained every user response. Serialization consumed more CPU than the business logic.

Those observations lead to smaller and more reliable fixes because the team is correcting measured behavior rather than nearby code.

A serious software project does not need every expensive observability platform from its first day. It does need a deliberate way to reproduce failures, inspect execution, follow operations, measure system health, and understand resource usage.

The tools can change as the architecture grows.

The principle should not.

When the system fails, developers should be able to ask it what happened and receive something more useful than silence.

https://medium.com/skillstuff/i-use-these-10-debugging-tools-in-every-serious-software-project-b1b59983c402
