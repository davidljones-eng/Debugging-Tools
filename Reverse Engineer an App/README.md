***Reverse engineering is debugging without the map.*** Instead of reading the design and predicting behavior, I observe the behavior and reconstruct the design.

The goal is not to understand everything - it is to build a model of the application that is accurate enough to answer the questions in front of me: 
 - what shape is the data,
 - where does this data come from,
 - what triggers this request,
 - which component owns this decision,
 - where does the output go, and
 - what would break if I changed it.

# Start From the Outside

The safest first view of an unknown application is the one its users and dependencies already have. I begin with what the app exposes before opening anything internal.

- **The visible workflow.** Click through the feature that matters and write down each step, input, and result. A short written path becomes the reproduction every later observation hangs from.
- **The network contract.** Open the browser developer tools or an intercepting proxy and record the traffic for that workflow. Endpoints, payload shapes, headers, status codes, and request order describe the application's real interface far more honestly than an old API document. See [Network Inspection Tools](<../5. Network Inspection Tools>).
- **Storage and configuration.** Cookies, local storage, environment files, feature flags, and configuration tables often explain behavior that looks mysterious from the code alone.
- **The deployed artifacts.** Package manifests, lockfiles, bundled JavaScript, container images, and binary names reveal the frameworks and libraries in use. Knowing that a screen is built on a particular framework immediately narrows how its state and routing probably work.

This outside view is cheap and low-risk. It also produces evidence that stays useful after I start reading internals, because every theory about the code must agree with what the network and storage already showed.

# Then Look Inside

## Phase I - Data Flow Diagrams (DFDs) in Structured Analysis

**Data Flow Diagrams (DFDs)** are a crucial tool in the structured analysis phase of SA/SD. They visually represent the flow of data within a system, highlighting how information is exchanged between processes and external entities. Here's how DFDs are utilized in structured analysis:

1. **Modeling Data Flow**: DFDs depict the movement of data through processes, showing inputs, outputs, and data stores without detailing the timing or sequence of data exchanges.
2. **Identifying Processes**: Each process in a DFD represents a specific function that transforms input data into output data, facilitating a clear understanding of system operations.
3. **Clarifying Requirements**: By illustrating data flows, DFDs help stakeholders visualize system functionality, ensuring that all necessary processes are included.
4. **Facilitating Communication**: DFDs provide a common framework for developers and stakeholders, improving understanding and collaboration throughout the project lifecycle.

### Elements of Data Flow Diagrams

- **Processes**: Represented by circles or ovals, indicating where data is processed.
- **Data Stores**: Shown as open-ended rectangles, representing where data is stored.
- **External Entities**: Illustrated as squares, indicating outside actors that interact with the system.
- **Data Flows**: Arrows that show the direction of data movement between processes, stores, and entities.

**The goal is communication.** You don't need to know a lot of technical details and there is no code.

## Phase II - Context diagram

Drawing DFD's is like a game where if you follow the rules honestly, you can be reasonably sure the design is correct and complete.

You start at the top…

<p align="center"><img width="700" height="786" alt="image" src="https://github.com/user-attachments/assets/9143d420-b173-4085-af46-093a8271d7d0" /></p>

With a few simple rules:

1. **Inputs and outputs must match**: In the diagrams above each has the same inputs and outputs such that we can replace the first drawing's single process with the second drawing
2. **No Miracles Allowed**: The data in the flows must have a source. When you are in a decomposition layer and it requires data that isn't plausibly coming from somewhere, there is a hole in the design or the layers above are structurally deficient
3. **No black holes**: The data produced by a process must go somewhere. If not, there is a hole in the requirements or the layers above are structurally deficient
4. **No avoidably vague process names**: Processes with names like *Process data* are a sign that the design is not finished or completely thought through.
5. **Iterate until done**: Keep working until you have broken the problem down to sufficient detail, fixing mistakes as they are found.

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
