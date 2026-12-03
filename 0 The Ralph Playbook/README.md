# The Ralph Playbook

Most of the workflows in this repository keep a human at the keyboard for every turn. Ralph removes that person from the inner loop. A coding agent runs in a loop, completes one task per iteration, and starts again with a fresh context until the work is done or someone stops it.

Geoffrey Huntley named the technique after Ralph Wiggum. In its purest form, it is a single line of Bash:

```text
while :; do cat PROMPT.md | claude ; done
```

Clayton Farr's Ralph Playbook turns that line into a repeatable workflow. I find it useful because it treats an autonomous agent the way this repository treats a failing system. Ralph's reliability does not come from the model being clever. It comes from the evidence and checks around the loop.

## How the Loop Works

Each iteration is a new session with an empty context. The agent reads the prompt, the project's operational guide, and the specs, picks the most important remaining task, implements it, runs the checks, updates the plan, commits, and exits. The Bash loop starts the next iteration.

Nothing carries over in the agent's memory. The files on disk are the only shared state between iterations, so the plan and specs have to be good enough for a stranger to pick up the work every single time.

## Three Phases, Two Prompts, One Loop

The playbook separates the work into phases:

1. **Define requirements.** A normal conversation with the model, with no loop. Break the idea into jobs to be done, split each job into topics, and write one spec file per topic. A topic is small enough when it can be described in one sentence without the word "and".
2. **Planning mode.** The loop runs with a planning prompt. The agent compares the specs to the code and writes a prioritized `IMPLEMENTATION_PLAN.md`. It does not implement anything or commit. One or two iterations are usually enough.
3. **Building mode.** The loop runs with a building prompt. Each iteration takes one task from the plan, implements it, validates it, updates the plan, and commits.

## The Files

- **`PROMPT_plan.md` and `PROMPT_build.md`.** The instructions for each mode. Switching modes means switching the prompt file the loop reads.
- **`AGENTS.md`.** A short operational guide: how to build, run, and test the project. It holds the commands that reject bad work. This is the same idea as a [rules file](<../03 Rules Files - Teaching AI Your Conventions>), kept deliberately small.
- **`IMPLEMENTATION_PLAN.md`.** The prioritized task list Ralph writes and updates. It is disposable.
- **`specs/`.** One requirements document per topic. This is the source of truth for what to build.

## Backpressure Is the Debugging Tool

An agent running unattended will produce wrong code. The question is whether something rejects it before it is committed. The playbook calls this backpressure: tests, type checks, linters, and builds that fail fast when the work is wrong.

This is where the rest of this repository comes in. A [failing test](<../1. A Minimal Reproduction or Failing Test>) is the most direct form of backpressure, because it turns a requirement into something the loop cannot argue with. [Structured logs](<../3. Structured Logs With Correlation Identifiers>) give Ralph a way to inspect what its own code actually did. The playbook calls this loop back: design the project so the agent can evaluate its own output.

## Keep Each Iteration's Context Small

One task per iteration keeps every session focused. The specs, the plan, and `AGENTS.md` are loaded every time, so they compete with the code for space in the [context window](<../02 Context Engineering for Coding Agents>). Large reads and searches go to subagents so the main context stays clear, but validation runs in a single subagent so that the test results are not scattered across many contexts.

## When Ralph Goes Wrong

Ralph will go in circles, ignore instructions, or build the wrong thing. The playbook treats this as expected and part of tuning, not as a reason to abandon the loop.

- **Watch the early iterations.** Sit outside the loop and observe before trusting it.
- **Add a sign.** When Ralph fails in a specific way, add a guardrail to the prompt, an entry to `AGENTS.md`, or a utility to the codebase that makes the right path obvious.
- **Check the specs first.** If Ralph builds the wrong thing, the spec is often vague or contradicts itself.
- **Regenerate the plan.** When the plan is stale, cluttered, or Ralph keeps duplicating work, delete it and run one planning iteration.
- **Reset when needed.** Stop the loop and revert uncommitted changes with `git reset --hard` rather than asking the agent to dig itself out.

Common failures include concluding that code is missing when it already exists, implementing the same thing twice, and leaving placeholder implementations behind. Prompt phrases such as "don't assume not implemented" exist because of those failures.

## Run It in a Sandbox

Building mode runs the agent without permission prompts. That means the sandbox is the only security boundary. Run Ralph in an isolated container or remote environment, give it only the credentials the project needs, and assume that anything it can reach, it might touch.

## Where It Fits

Ralph works best for greenfield projects with clear specs and strong automated checks. Huntley expects it to get a project about ninety percent of the way, and he would not point it at an existing codebase. For a brownfield project, [Reverse Engineer a Feature](<../00 Reverse Engineer a Feature>) is a better starting point: turn the existing behavior into specs before any loop builds on them.

[A Structured Workflow](<A Structured Workflow>) covers the same ground with a person in the loop: a solid foundation, written rules, a requirements document and plan, and one vertical slice at a time.

## The Principle

An autonomous loop is only as trustworthy as the checks that can stop it. Write specs a stranger could follow, make bad work fail fast, and tune the loop from the outside instead of hoping the model gets it right.

https://github.com/ClaytonFarr/ralph-playbook

https://ghuntley.com/ralph/

---

[← Previous: Memory and Heap Analysis](<../10. Memory and Heap Analysis>) · [Contents](../README.md#contents) · [Next: Reverse Engineer a Feature →](<../00 Reverse Engineer a Feature>)
