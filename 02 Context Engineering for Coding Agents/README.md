# Context Engineering for Coding Agents

A coding agent only knows what is in front of it. It cannot see the production incident, the design decision made in a meeting last month, or the convention everyone on the team follows without writing it down. When the agent produces a wrong fix, the cause is often not the model. The context was missing, stale, or buried under material that did not matter.

I think of context engineering as deciding what the agent sees, in what form, and when. It is the same discipline as debugging: reduce uncertainty by supplying evidence rather than hoping the right explanation surfaces on its own.

## What Belongs in the Context

The useful context for a coding task usually falls into a few kinds:

- **The task itself**, framed as behavior. "After a user signs up, the sidebar is empty" gives the agent intent. "Fix line 47" gives it a location and nothing else.
- **The evidence**. The exact error and stack trace, a [log line](<../3. Structured Logs With Correlation Identifiers>) with its correlation identifier, a [failing test](<../1. A Minimal Reproduction or Failing Test>), a [captured request](<../5. Network Inspection Tools>). Evidence turns the agent's guess into a testable claim.
- **The relevant code**. The files on the path of the behavior, not the whole repository. A [data flow sketch](<../00 Reverse Engineer a Feature>) is a good way to decide which files are on that path.
- **The recent change**. The diff that most likely introduced the problem.
- **The project's standing rules**. Build and test commands, conventions, and the things that must never change. These belong in a persistent instructions file the agent reads at the start of every session, not in each prompt.

## What to Leave Out

More context is not better context. A large paste of unrelated files dilutes the signal and invites the agent to "fix" code that was never broken. Old conversation turns full of failed attempts are especially harmful: the agent keeps building on theories that were already disproven.

When a session has gone through several failed fixes, I start a fresh one and give it a short summary of what is known: what was observed, what was ruled out, and what is still unknown.

## Context Interfaces

I couldn't really find an established term for what I'd call **context interfaces**: Descriptions for the LLM of how it can get even more context, should it decide to.

- **Tools**: Built-in capabilities like calling bash commands, searching files, etc.
- **MCP Servers**: Custom programs or scripts that run on your machine (or on a server) and give the agent access to data sources and other actions.
- **Skills**: These newest entrants into coding context engineering are descriptions of additional resources, instructions, documentation, scripts, etc. that the LLM can load on demand when it thinks it's relevant for the task at hand.

The more of these you configure, the more space they take up in the context. So it's prudent to think strategically about what context interfaces are necessary for a particular task.

## Make the Agent Show Its Reasoning

Before any code changes, I ask the agent to explain its theory and label each claim as observed, inferred, or unknown. A wrong theory is cheap to correct in prose and expensive to correct in a diff. This is the same step that keeps [the debugging loop](<../01 The Debugging Loop>) short.

## Verify Outside the Agent

The agent's report that a fix works is not evidence. Run the failing case yourself, check the logs or [metrics](<../7. Metrics and Time-Series Dashboards>) that showed the original problem, and confirm the behavior changed for the reason the agent claimed.

## Sharing Context Configurations

Instruction files, tools, MCP servers, and skills are only the foundation. The actual work is still human: filling them with reasonable context. It takes quite a bit of time to build up a good setup, because you have to use a configuration for a while to be able to say if it's working well or not - there are no unit tests for context engineering. Therefore, people are keen to share good setups with each other.

Challenges for sharing:

- The context of the sharer and the receiver has to be as similar as possible - it works a lot better inside of a team than between strangers on the internet
- There is a tendency to overengineer the context with unnecessary, copied & pasted instructions up front, in my experience it's best to build this up iteratively
- Different experience levels might need different rules and instructions
- If you have low awareness of what's in your context because you copied a lot from a stranger, you might inadvertently repeat instructions or contradict existing ones, or blame the poor coding agent for being useless when it's just following *your* instructions

## The Principle

An agent is only as reliable as the evidence it is given. Curate that evidence deliberately, keep it small and current, and check the result against the system rather than against the agent's confidence.

---

[← Previous: The Vibe Debugging Loop](<../01 The Debugging Loop>) · [Contents](../README.md#contents)
