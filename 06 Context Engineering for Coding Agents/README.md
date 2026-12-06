# Context Engineering for Coding Agents

A coding agent only knows what is in front of it. It cannot see the production incident, the design decision made in a meeting last month, or the convention everyone on the team follows without writing it down. When the agent produces a wrong fix, the cause is often not the model. The context was missing, stale, or buried under material that did not matter.

I think of context engineering as deciding what the agent sees, in what form, and when. It is the same discipline as debugging: reduce uncertainty by supplying evidence rather than hoping the right explanation surfaces on its own.

## What Belongs in the Context

The useful context for a coding task usually falls into a few kinds:

- **The task itself**, framed as behavior. "After a user signs up, the sidebar is empty" gives the agent intent. "Fix line 47" gives it a location and nothing else.
- **The evidence**. The exact error and stack trace, a [log line](<../3. Structured Logs With Correlation Identifiers>) with its correlation identifier, a [failing test](<../1. A Minimal Reproduction or Failing Test>), a [captured request](<../5. Network Inspection Tools>). Evidence turns the agent's guess into a testable claim.
- **The relevant code**. The files on the path of the behavior, not the whole repository. A [data flow sketch](<../02 Reverse Engineer a Feature>) is a good way to decide which files are on that path.
- **The recent change**. The diff that most likely introduced the problem.
- **The project's standing rules**. Build and test commands, conventions, and the things that must never change. These belong in a persistent instructions file the agent reads at the start of every session, not in each prompt.

## The Components of Good Context

### 1. Project Documentation That AI Can Read

If you want AI to understand your architecture, write it down. Not for humans, for AI.

```text
# Architecture Overview

## Data Flow
1. User action triggers API call from React component
2. API route validates input with Zod schema
3. Service layer handles business logic
4. Repository layer interacts with database
5. Response returns through the same chain

## Key Patterns
- All async operations use try/catch with AppError
- User context available via useAuth() hook
- Database transactions for multi-step operations
```

### 2. Type Definitions and Schemas

TypeScript interfaces and Zod schemas are gold for AI. They constrain what's possible and make intent explicit.

```text
// This gives AI everything it needs
interface CreateProjectInput {
  name: string;           // 3-50 characters
  description?: string;   // Max 500 characters
  teamId: string;         // UUID of owning team
  visibility: 'private' | 'team' | 'public';
}
```

### 3. Example Code That Demonstrates Patterns

When using specific APIs or frameworks, paste relevant documentation directly into the context window. Or better: reference existing code that does it right.

```text
@/services/user-service.ts: this file shows our standard service pattern.
Create a similar service for projects.
```

## What to Leave Out

More context is not better context. A large paste of unrelated files dilutes the signal and invites the agent to "fix" code that was never broken. Old conversation turns full of failed attempts are especially harmful: the agent keeps building on theories that were already disproven.

When a session has gone through several failed fixes, I start a fresh one and give it a short summary of what is known: what was observed, what was ruled out, and what is still unknown.

## Context Window Management

AI context windows are large but not infinite. Be strategic:

- **Include:** Directly relevant files, type definitions, the specific code you're modifying
- **Exclude:** Entire codebases, unrelated modules, verbose logs
- **Reference:** Use @file mentions to pull in specific files rather than pasting everything

Cursor and Claude Code both handle this well: they're designed to pull relevant context automatically. But explicit references help when the AI misses something.

## Context Interfaces

I couldn't really find an established term for what I'd call **context interfaces**: Descriptions for the LLM of how it can get even more context, should it decide to.

- **Tools**: Built-in capabilities like calling bash commands, searching files, etc.
- **MCP Servers**: Custom programs or scripts that run on your machine (or on a server) and give the agent access to data sources and other actions.
- **Skills**: These newest entrants into coding context engineering are descriptions of additional resources, instructions, documentation, scripts, etc. that the LLM can load on demand when it thinks it's relevant for the task at hand.

The more of these you configure, the more space they take up in the context. So it's prudent to think strategically about what context interfaces are necessary for a particular task.

### Example: Claude Code

This is how Claude Code's context configuration features looked as of January 2026. For each one: what it holds, who decides when it loads, when to reach for it, and what other coding assistants offer.

#### [CLAUDE.md](https://code.claude.com/docs/en/memory)

- **What:** Guidance
- **Who decides to load:** Claude Code - Always used at start of a session
- **When to use:** For most frequently repeated general conventions that apply to the whole project
- **Example use cases:**
  - "we use yarn, not npm"
  - "don't forget to activate the virtual environment before running anything"
  - "when we refactor, we don't care about backwards compatibility"
- **Other coding assistants:** Basically all coding assistants have this feature of a main "rules file"; There are attempts to standardise it as [`AGENTS.md`](https://agents.md/)

#### [Rules](https://code.claude.com/docs/en/memory)

- **What:** Guidance
- **Who decides to load:** Claude Code, when files at the configured paths have been loaded
- **When to use:** Helps organise and modularise guidance, and therefore limit size of the always loaded CLAUDE.md. Rules can be scoped to files (e.g. \*.ts for all TypeScript files), which means they will then only be loaded when relevant.
- **Example use cases:** "When writing bash scripts, variables should be referred to as ${var} not $var." paths: \*\*/\*.sh
- **Other coding assistants:** More and more coding assistants allow this path-based rules configuration, e.g. GH Copilot and Cursor

#### [Slash commands](https://code.claude.com/docs/en/slash-commands)

- **What:** Instructions
- **Who decides to load:** Human
- **When to use:** Common tasks (review, commit, test, …) that you have a specific longer prompt, and that you want to trigger yourself, inside the main context<br>*DEPRECATED in Claude Code, superceded by Skills*
- **Example use cases:** `/code-review` · `/e2e-test` · `/prep-commit`
- **Other coding assistants:** Common feature, e.g. GH Copilot and Cursor

#### [Skills](https://code.claude.com/docs/en/skills)

- **What:** Guidance, instructions, documentation, scripts, …
- **Who decides to load:** LLM (based on skill description) or Human
- **When to use:** In its simplest form, this is for guidance or instructions that you only want to "lazy load" when relevant for the task at hand. But you can put whatever additional resources and scripts you want into a skill's folder, and reference them from the main `SKILL.md` to be loaded.
- **Example use cases:**
  - JIRA access (skill e.g. describes how agent can use CLI to access JIRA)
  - "Conventions to follow for React components"
  - "How to integrate the XYZ API"
- **Other coding assistants:** Cursor's "Apply intelligently" rules were always a bit like this, but they're now also switching to Claude Code style Skills

#### [Subagents](https://code.claude.com/docs/en/sub-agents)

- **What:** Instructions + Configuration of model and set of available tools; Will run in its own context window, can be parallelised
- **Who decides to load:** LLM or Human
- **When to use:**
  - Common larger tasks that are suitable for and worth running in their own context for efficiency (to improve results with more intentional context), or to reduce costs).
  - Tasks for which you usually want to use a model other than your default model
  - Tasks that need specific tools / MCP servers that you don't want to always have available in your default context
  - Orchestratable workflows
- **Example use cases:**
  - Create an E2E test for everything that was just built
  - Code review done by a separate context and with a different model to give you a "second opinion" without the baggage of your original session
  - subagents are foundational for swarm experiments like claude-flow or Gas Town
- **Other coding assistants:** [Roo Code has had subagents for quite a while](https://martinfowler.com/articles/pushing-ai-autonomy.html#MultipleAgents), they call them "modes"; [Cursor just got them](https://cursor.com/docs/context/subagents); [GH Copilot allows agent configuration](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents), but they can only be triggered by humans for now

#### [MCP Servers](https://code.claude.com/docs/en/mcp)

- **What:** A program that runs on your machine (or on a server) and gives the agent access to data sources and other actions via the Model Context Protocol
- **Who decides to load:** LLM
- **When to use:** Use when you want to give your agent access to an API, or to a tool running on your machine. Think of it as a script on your machine with lots of options, and those options are exposed to the agent in a structured way. Once the LLM decides to call this, the tool call itself is usually a deterministic thing. There is a trend now to supercede some MCP server functionality with skills that describe how to use scripts and CLIs.
- **Example use cases:** JIRA access (MCP server that can execute API calls to Atlassian) · Browser navigation (e.g. Playwright MCP) · Access to a knowledge base on your machine
- **Other coding assistants:** All common coding assistants support MCP servers at this point

#### [Hooks](https://code.claude.com/docs/en/hooks-guide)

- **What:** Scripts
- **Who decides to load:** Claude Code lifecycle events
- **When to use:** When you want something to happen deterministically every single time you edit a file, execute a command, call an MCP server, etc.
- **Example use cases:**
  - Custom notifications
  - After every file edit, check if it's a JS file and if so, then run prettier on it
  - Claude Code observability use cases, like logging all executed commands somewhere
- **Other coding assistants:** Hooks are a feature that is still quite rare. Cursor has just started supporting them.

#### [Plugins](https://code.claude.com/docs/en/plugins)

- **What:** A way to distribute all or any of these things
- **Example use cases:** Distribute a common set of commands, skills and hooks to teams in an organisation

This is quite a long list! However, we're in a "storming" phase right now and will surely converge on a simpler set of features. I expect e.g. Skills to not only absorb slash commands, but also rules, which would reduce this list by two entries.

## Make the Agent Show Its Reasoning

Before any code changes, I ask the agent to explain its theory and label each claim as observed, inferred, or unknown. A wrong theory is cheap to correct in prose and expensive to correct in a diff. This is the same step that keeps [the debugging loop](<../04 Debugging Loop>) short.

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

https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html

---

[← Previous: Rules Files: Teaching AI Your Conventions](<../05 Rules Files - Teaching AI Your Conventions>) · [Contents](../README.md#contents) · [Next: A Minimal Reproduction or Failing Test →](<../1. A Minimal Reproduction or Failing Test>)
