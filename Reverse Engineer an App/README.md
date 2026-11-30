Sometimes the bug is not in code I wrote. It is in an application I inherited, a vendor service with thin documentation, or a mobile client whose original developers left years ago. The source may be incomplete, out of date, or unavailable. The application still works, more or less, and somebody needs to understand why it fails.

***Reverse engineering is debugging without the map.*** Instead of reading the design and predicting behavior, I observe the behavior and reconstruct the design.

The goal is not to understand everything. It is to build a model of the application that is accurate enough to answer the question in front of me: where does this data come from, what triggers this request, which component owns this decision, and what would break if I changed it.

## Start From the Outside

The safest first view of an unknown application is the one its users and dependencies already have. I begin with what the app exposes before opening anything internal.

- **The visible workflow.** Click through the feature that matters and write down each step, input, and result. A short written path becomes the reproduction every later observation hangs from.
- **The network contract.** Open the browser developer tools or an intercepting proxy and record the traffic for that workflow. Endpoints, payload shapes, headers, status codes, and request order describe the application's real interface far more honestly than an old API document. See [Network Inspection Tools](<../5. Network Inspection Tools>).
- **Storage and configuration.** Cookies, local storage, environment files, feature flags, and configuration tables often explain behavior that looks mysterious from the code alone.
- **The deployed artifacts.** Package manifests, lockfiles, bundled JavaScript, container images, and binary names reveal the frameworks and libraries in use. Knowing that a screen is built on a particular framework immediately narrows how its state and routing probably work.

This outside view is cheap and low-risk. It also produces evidence that stays useful after I start reading internals, because every theory about the code must agree with what the network and storage already showed.

## Then Look Inside

Once the external behavior is mapped, I follow one observed operation inward rather than reading the codebase from the top.

A captured request gives me a route, a parameter name, or an error string. I search for that exact text in the source, the minified bundle, or the decompiled output. One concrete string is a better entry point than any directory tree.

From there, the earlier tools in this repository apply directly:

- An [interactive debugger](<../2. An Interactive Debugger>) with a breakpoint on the handler I found shows the real call path, the real arguments, and the branches that actually execute.
- [Structured logs](<../3. Structured Logs With Correlation Identifiers>) and [distributed traces](<../8. Distributed Tracing>), if the application emits them, show which services a single user action touches.
- [Database query plans and slow-query logs](<../6. Database Query Plans and Slow-Query Evidence>) reveal which tables a feature reads and writes, which is often the fastest route to the real data model.
- [Profilers](<../9. CPU Profilers and Flame Graphs>) show which code is hot during a workflow, which separates the code that matters from the code that merely exists.

For compiled or bundled applications, source maps, decompilers, and disassemblers make the internals readable enough to search. The output is rarely pleasant, but a function that formats the exact payload I captured is easy to recognize even with mangled names.

## Write the Model Down

Reverse engineering produces knowledge that is easy to lose. I keep a running document beside the investigation:

- The workflow steps and the requests each one produces
- The endpoints, handlers, tables, and queues involved
- Assumptions I made and whether they have been confirmed
- Open questions and the observation that would settle each one

Each confirmed fact should point to its evidence: a captured request, a breakpoint, a log line, or a query. That keeps the model honest, and it lets the next person check my conclusions instead of trusting them.

The model can then become tests. A characterization test records what the application currently does, correct or not, so I can change it without accidentally changing something else. That is the same idea as [a minimal reproduction](<../1. A Minimal Reproduction or Failing Test>), applied to behavior I do not yet fully understand.

## Stay Within Bounds

Reverse engineering is a normal part of maintaining software, but it has limits worth stating plainly. I only take apart applications that my team owns, that we are licensed to inspect, or that we have explicit permission to analyze. I check license terms before decompiling third-party code, keep captured traffic and credentials out of shared notes, and work against a test environment or test accounts rather than live customer data whenever possible.

## The Principle

An unfamiliar application is not unknowable. It is unobserved.

Every request it sends, every row it writes, and every function it calls is evidence. Collect that evidence one workflow at a time, confirm each theory against what the system actually did, and the design that nobody documented starts to describe itself.
