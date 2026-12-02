# Reverse Engineer a Feature

***Reverse engineering is debugging without the map.*** Instead of reading the design and predicting behavior, I observe the behavior and reconstruct the design.

The goal is not to understand everything—it is to build a model of the feature that is accurate enough to answer the questions in front of me:

- what shape is the data,
- where does this data come from,
- what triggers this request,
- which component owns this decision,
- where does the output go, and
- what would break if I changed it.

---

***The useful shift is that an agent can ask tools to inspect a target, cite the evidence it found and leave unresolved questions visible.***

This page assumes an AI agent does much of the inspection: it runs analysis tools against the target and reports what it found. The workflow keeps that work narrow, and every claim checkable.

---

This is a five-phase workflow for taking one behavior from an artifact to a tested, independent implementation.

The five phases: observe the application from the outside, sketch a model of its data flow, look inside to confirm that model, write down what I learned, then implement independently and compare behavior.

> **Note:** The workflow is the engineering contribution; the tool does not make the result correct by itself.

**On this page**

- Before you start: [Stay Within Bounds](#stay-within-bounds)
- Phase 1: [Start From the Outside](#start-from-the-outside)
- Phase 2: [Sketch the Data Flow](#sketch-the-data-flow)
- Phase 3: [Then Look Inside](#then-look-inside)
- Phase 4: [Write the Model Down](#write-the-model-down)
- Phase 5: [Implement Independently, Then Compare Observable Behavior](#implement-independently-then-compare-observable-behavior)
- [The Principle](#the-principle)

## Stay Within Bounds

Settle this before observing anything. Reverse engineering is a normal part of maintaining software, but it has limits worth stating plainly. I only take apart applications that my team owns, that we are licensed to inspect, or that we have explicit permission to analyze. I check license terms before decompiling third-party code, keep captured traffic and credentials out of shared notes, and work against a test environment or test accounts rather than live customer data whenever possible.

The rules also differ by country. A license agreement may forbid reverse engineering outright. In the United States, the DMCA restricts getting around technical protections, with a narrow exception for interoperability. In the European Union, the Software Directive allows decompilation only as far as interoperability requires. This is not legal advice: when the target is third-party software, check with whoever handles legal questions before decompiling.

## Start From the Outside

### Pick One Behavior, Not “The Whole App”

*Rebuild the note-taking app* is not a testable task. *Determine what happens when a note containing a table is copied to the clipboard* is.

Write the question as an observable contract:

```text
Input: a note containing plain text, a link, and a 2×2 table
Action: copy the selection, then paste into a plain-text editor
Observe: text, clipboard formats, ordering, and error behavior
Out of scope: accounts, sync, server APIs, unrelated editor features
```

The smaller the behavior, the easier it is to trace, test and stop when the evidence runs out.

This also keeps the agent from turning an investigation into an open-ended clone request.

### Observe What the App Exposes About the Behavior

The safest first view of an unknown application is the one its users and dependencies already have. I begin with what the app exposes before opening anything internal.

- **The visible workflow.** Define the boundaries—click through the feature that matters and write down the target, its purpose, permitted actions, each step, input, result, and stop conditions. This written path becomes the reproduction every later observation hangs from.
- **The network contract.** Open the browser developer tools or an intercepting proxy and record the traffic for that workflow. Endpoints, payload shapes, headers, status codes, and request order describe the application's real interface far more honestly than an old API document. See [Network Inspection Tools](<../5. Network Inspection Tools>).
- **Storage and configuration.** Cookies, local storage, environment files, feature flags, and configuration tables often explain behavior that looks mysterious from the code alone.
- **The deployed artifacts.** Package manifests, lockfiles, bundled JavaScript, container images, and binary names reveal the frameworks and libraries in use. Knowing that a screen is built on a particular framework immediately narrows how its state and routing probably work.

This outside view is cheap and low-risk. It also produces evidence that stays useful after I start reading internals, because every theory about the code must agree with what the workflow, network, storage and deployed artifacts have already shown.

## Sketch the Data Flow

Observations pile up quickly: requests, payloads, cookies, configuration keys. Before I open the code, I turn them into a model, and the model I reach for is a data flow diagram. A DFD answers the questions at the top of this page in a single picture: what data moves, where it comes from, what each component does with it, and where it ends up.

### What a Data Flow Diagram Is

**Data Flow Diagrams (DFDs)** come from Structured Analysis and Structured Design (SA/SD), where they were drawn before a system was built. They work just as well after the fact. A DFD shows how data moves through a system and how information is exchanged between processes and the world outside it. For reverse engineering, that means:

1. **Modeling data flow.** A DFD shows the movement of data through processes, with inputs, outputs, and data stores, without committing to the timing or sequence of exchanges. That suits an investigation where I know what moved long before I know exactly when.
2. **Identifying processes.** Each process represents a specific function that transforms input data into output data. Naming them forces me to decide what each part of the application is actually for.
3. **Exposing gaps.** Every flow in the diagram must be explained. A flow I cannot explain is a question about the application I have not answered yet.
4. **Facilitating communication.** A DFD gives developers and stakeholders a shared picture of the system, even when nobody on the team wrote it.

### Elements of a Data Flow Diagram

Each element answers one of the first five questions from the top of the page. The sixth, *what would break if I changed it*, is answered later by [characterization tests](#write-the-model-down).

- **Processes**, drawn as circles or ovals, show where data is transformed. *Which component owns this decision?*
- **Data stores**, drawn as open-ended rectangles, show where data is kept. *Where does this data come from, and where does it go?*
- **External entities**, drawn as squares, are the users and systems outside the boundary that send or receive data. *What triggers this request?*
- **Data flows**, drawn as arrows, show the direction data moves between processes, stores, and entities. Each one is labeled with the data it carries. *What shape is the data?*

**The goal is communication.** The diagram contains no code, even when I built it by reading code, so anyone on the team can check it against what they know.

### Drawing It Top-Down

Drawing DFDs is like a game: if you follow the rules honestly, you can be reasonably sure the model is correct and complete.

You start at the top with a **context diagram**: the whole application as a single process, with only the data that crosses its boundary. Then you work your way down, splitting that one process into the processes inside it.

The example below models a tool-using AI agent, a system that is easy to picture. At the top, the agent takes an input message and returns an output message. One level down, that single process becomes four: assemble a prompt, generate output, handle that output, and use tools when the output asks for them.

<p align="center"><img width="700" height="786" alt="Context diagram of a tool-based agent, decomposed into Assemble Prompt, Generate Output, Handle Output, and Use Tool processes with an Agent Config data store" src="https://github.com/user-attachments/assets/9143d420-b173-4085-af46-093a8271d7d0" /></p>

### The Rules Are a Checklist

A few simple rules keep each level honest. When reverse engineering, every rule a diagram breaks points to something I have not found yet.

1. **Inputs and outputs must match.** Each level must have the same inputs and outputs as the process it replaces, so the context diagram's single process could be swapped for the decomposition below it. If a lower level needs data the upper level never received, one of the two levels is wrong.
2. **No miracles allowed.** The data in every flow must have a source. If a decomposition needs data that isn't plausibly coming from somewhere, there is a hole in the design or the levels above are structurally deficient. In an existing application, the data does come from somewhere: there is a request, store, or code path I have not found.
3. **No black holes.** The data produced by a process must go somewhere. If it doesn't, there is a hole in the requirements or the levels above are structurally deficient. In an existing application, there is a store, queue, or side effect I have not found.
4. **No avoidably vague process names.** Processes with names like *Process data* are a sign that the model is not finished or completely thought through.
5. **Iterate until done.** Keep working until you have broken the problem down to sufficient detail, fixing mistakes as they are found.

Applying the rules to the agent example turns up real questions:

- **Thread ID arrives by miracle.** It first appears on the flow from Assemble Prompt to Generate Output, but the Input Message arriving at Assemble Prompt doesn't list it. Either the input message carries it, Assemble Prompt creates it, or it comes from a store the diagram does not show. Each answer means looking in a different place.
- **"Generate Output" is vague.** It says what comes out, not what happens. If inspection confirms the step is a single language-model call, *Call Model* is a better name.
- **The external entities are missing.** The input and output messages start and end at nothing. Drawing the user or client as an external entity makes clear who triggers the agent and who receives its answer.

Each of these becomes an open question in my notes, and each one tells me where to look next.

### Back to the Clipboard Example

The same technique applies to the behavior chosen in [Start From the Outside](#start-from-the-outside). This first sketch uses only outside observations, so its process names and its `?` flow are hypotheses until [Then Look Inside](#then-look-inside) confirms them.

```mermaid
flowchart LR
    U[User]
    OS[System clipboard]
    N[(Note store)]
    P1((1<br/>Read<br/>selection))
    P2((2<br/>Serialize<br/>blocks))
    P3((3<br/>Write<br/>clipboard))
    U -->|"copy command, selection range"| P1
    N -->|"note blocks: text, link, table"| P1
    P1 -->|"selected blocks"| P2
    P2 -->|"plain text + ? other formats"| P3
    P3 -->|"clipboard entries"| OS
```

Circles are processes, boxes are external entities, and the cylinder stands in for the open-ended rectangle of a data store. Checking the sketch against the rules:

- **No black holes, and an honest `?`.** The contract asks which clipboard formats are written. Apps often write HTML or a private format beside plain text, but nothing observed so far shows that, so the flow stays labeled `?` until a capture does.
- **No miracles.** The selection range has to come from somewhere. It is probably editor state rather than the note store, and where that state lives is a question for the inside look.
- **No vague names.** *Serialize blocks* may hide separate steps for text, links, and tables. Once the code shows them, the process splits.

## Then Look Inside

Once the external behavior is mapped and sketched, I follow one observed operation inward rather than reading the codebase from the top. The diagram tells me what to look for: each process is a handler to find, each flow is a payload to match, and each rule it breaks is a gap to close.

### Choose an Analysis Path

Static analysis reads the application's code and artifacts without running them. Some questions need more than that.

The question determines the path.
- If the question is “which module handles this route?”, static analysis may be enough.
- If it is “what exact request is sent after this click?”, I need an authorized runtime observation or capture.
- If the question is about a native function, I need a disassembler that supports that binary and a disassembly-level trace.

### Separate Static Structure From Runtime Behavior

Static analysis can show that code contains a clipboard handler or that one module imports another. It cannot, on its own, prove which branch ran for a particular user action.

Runtime capture can show an event or request occurred in one controlled run, but a missing event does not prove the code path is absent.

*When runtime evidence is necessary, define a controlled scenario first:* application version, operating system, test data, exact action sequence, network restrictions and cleanup.

Use a disposable account or environment. Do not attach a debugger or drive a third-party process outside the authorization boundary.

Record what was not observed as unknown rather than filling the gap with the agent's confidence.

### Analyze the Smallest Useful Target

- Ask for a summary, or the analysis of one specific module, from the saved analysis results, then trace only the modules related to the behavior under study.
- Do not send an entire bundle or an unbounded report to the agent merely because an AI tool can produce it.

### Ask the Agent to Show Its Evidence Trail

Give the agent a narrow prompt that requests locations and uncertainty.

```text
Investigate how this authorized build handles [one feature].

1. Trace the relevant modules/functions and callers.
2. For every conclusion, cite the artifact location or runtime observation.
3. Mark each statement as observed, inferred, unknown, or unavailable.
4. Record the analysis coverage and any omitted paths.
5. Do not modify the target or implement a replacement yet.
6. Stop when the evidence does not support the next step.
```

Labeling every statement as observed, inferred, unknown, or unavailable preserves limitations and coverage. Those distinctions are more valuable than a polished pseudocode block with no provenance.

### Trace With the Tools in This Repository

A captured request gives me a route, a parameter name, or an error string. I search for that exact text in the source, the minified bundle, or the decompiled output. One concrete string is a better entry point than any directory tree.

From there, the earlier tools in this repository apply directly:

- An [interactive debugger](<../2. An Interactive Debugger>) with a breakpoint on the handler I found shows the real call path, the real arguments, and the branches that actually execute.
- [Structured logs](<../3. Structured Logs With Correlation Identifiers>) and [distributed traces](<../8. Distributed Tracing>), if the application emits them, show which services a single user action touches.
- [Database query plans and slow-query logs](<../6. Database Query Plans and Slow-Query Evidence>) reveal which tables a feature reads and writes, which is often the fastest route to the real data model.
- [Profilers](<../9. CPU Profilers and Flame Graphs>) show which code is hot during a workflow, which separates the code that matters from the code that merely exists.

For compiled or bundled applications, source maps, decompilers, and disassemblers make the internals readable enough to search. The output is rarely pleasant, but a function that formats the exact payload I captured is easy to recognize even with mangled names.

What I find inside goes back into the diagram. A confirmed handler gets a precise process name, a newly found table becomes a data store, and a flow that turns out not to exist gets erased.

## Write the Model Down

Reverse engineering produces knowledge that is easy to lose. The data flow diagram is the map. Beside it, I keep a running document for everything the map can't hold:

- The workflow steps and the requests each one produces
- The endpoints, handlers, tables, and queues behind each process, store, and flow
- Assumptions I made and whether they have been confirmed
- Open questions, including every rule the diagram still breaks, and the observation that would settle each one

Each confirmed fact should point to its evidence: a captured request, a breakpoint, a log line, or a query. That keeps the model honest, and it lets the next person check my conclusions instead of trusting them.

Keep a small investigation ledger alongside the output:

```text
Claim: pasted table keeps row order
State: observed in one controlled paste
Evidence: capture ID / module location / test case
Coverage: desktop build, version, OS; not checked in web client
Next check: paste a merged-cell table
```

The model can then become tests. A characterization test records what the application currently does, correct or not, so I can change it without accidentally changing something else. That answers the last question at the top of the page: *what would break if I changed it*. It is the same idea as [a minimal reproduction](<../1. A Minimal Reproduction or Failing Test>), applied to behavior I do not yet fully understand.

### Write the Behavior Specification Before Coding

Turn evidence into a short, testable specification:

```text
Given: a selected table with two rows and two columns
When: the user copies and pastes into a plain-text editor
Then: rows remain ordered and cells are separated by tabs
Unknown: merged cells, empty cells, and copy across multiple blocks
```

The distinction between *known* and *unknown* keeps the implementation honest.

Add edge cases only when they matter to the approved goal. If the target's behavior is inconsistent across versions, write version-specific cases instead of smoothing them into one rule.

## Implement Independently, Then Compare Observable Behavior

Build the replacement from the specification, not from copied source, binaries, proprietary assets or decompiled code. This is *clean-room* implementation. Its strictest form separates the people who studied the original from the people who write the replacement, so the only thing that passes between them is the specification.

*Use synthetic fixtures and a differential test harness where permitted:* run the same inputs through the authorized original and the new implementation, then compare outputs.

For deterministic native functions, compare return values over a bounded input domain.

For UI behavior, compare state transitions and emitted formats rather than pixel-perfect appearance unless visuals are part of the contract.

When the outputs differ, decide which side is wrong before changing anything. If the original's behavior was observed and is in the specification, fix the implementation. If the difference falls under *unknown*, go back and observe the original, then update the specification and its tests before touching the code.

### Report the Boundary, Not Only the Success

The result should say what was inspected, what was inferred, what was tested and what remains unknown.

Keep the target digest (a hash that identifies the exact build inspected), app version, analysis tool versions, environment, evidence files, specification and test results together.

If the implementation depends on an undocumented behavior, call that out before shipping.

## The Principle

An unfamiliar application is not unknowable. It is unobserved.

Every request it sends, every row it writes, and every function it calls is evidence. Collect that evidence one workflow at a time, confirm each theory against what the system actually did, and the design that nobody documented starts to describe itself.

Reverse engineering is often described as *taking apart an app*. For engineering work, the more useful loop is narrower: inspect one authorized target, follow one behavior through evidence, write down a specification, implement independently and test against observable behavior.

An AI agent can make that loop easier to navigate. The confidence still comes from the evidence and the tests.

---

[← Previous: Memory and Heap Analysis](<../10. Memory and Heap Analysis>) · [Contents](../README.md#contents) · [Next: The Vibe Debugging Loop →](<../01 The Debugging Loop>)
