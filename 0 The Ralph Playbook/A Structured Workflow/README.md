# A Structured Workflow

Vibe coding works well for a weekend demo. It struggles when the app has authentication, a database, server logic, and a real interface. The model loses track of how the pieces connect, repeats the same mistakes, and builds features that do not fit together. The thing that took me longest to accept is that the agent is rarely the weak link. When the output went wrong, it usually traced back to something I skipped: a fuzzy requirement, a plan I skimmed, a test I meant to run “later”. 

AI-assisted coding works when the developer provides structure: a solid foundation, written rules, a plan, small end-to-end features, and documentation that feeds back into the next session. The core idea is simple: build a solid foundation, then add complexity in focused chunks.

## Step 1: Lay the Foundation

Do not ask the model to glue a full stack together from scratch. Start from something that already handles the plumbing:

- **UI component libraries** for consistent interface pieces
- **Boilerplate templates** for a working project structure
- **Full-stack frameworks with batteries included**, such as Wasp for React, Node.js, and Prisma, or Laravel for PHP

Component libraries and templates are great ways to give the LLM a known foundation to build upon. It also takes the guess work out of styling and helps those styles be consistent as the app grows.

When the framework handles server setup, routing, and authentication, the model can spend its effort on business logic. A central configuration file helps even more. In Wasp, `main.wasp` declares the app's authentication methods, routes, pages, queries, and actions in one place-a main config file, so the model has a single source of truth to check before it guesses; the LLM can always reference it to see how the app is defined as it builds new features.

## Step 2: Teach the AI With Rules

***Write a AGENTS.md (or CLAUDE.md) with strict rules***

Every project gets an instruction file the agent reads at the start of a session. Claude Code reads CLAUDE.md. A lot of other coding agents read AGENTS.md. This is where the rules go that I’m tired of repeating in every chat. A trimmed example of the kind of thing I put in there:

```markdown
## Project
Next.js (App Router), TypeScript in strict mode, Postgres via Prisma.

## Commands
- npm run dev
- npm run test
- npm run lint

## Rules
- Do not install new packages without asking me first.
- Do not touch anything inside /legacy.
- Read the docs/ folder before starting any new feature.
- Ask before changing the database schema.

## Style
- Server components by default. Client components only when needed.

## Rules
- Read /docs/<current-phase>/ before starting any task.
- Plan before implementing any feature. Wait for approval.
- After implementing, list every file you changed and why.
- Ask before adding a new dependency.
- Never deploy, push to main, or touch .env files.
```

To arrive at a solid set of rules you need to:

1. Start building something
2. Each time the model misses the same expectation more than once, write a rule for it
3. Constantly ask the LLM to help you improve your workflow

This is the same practice described in [Rules Files: Teaching AI Your Conventions](<../../03 Rules Files - Teaching AI Your Conventions>).

I keep the wording strict on purpose. ***When a rule is phrased as a gentle suggestion, the model tends to treat it like one.*** The key here is to provide structured context for the LLM so that it doesn't have to rely on broader knowledge. What does that mean exactly? It means telling the LLM about the current project and template you'll be building on, what conventions it should use, and how it should deal with common issues.

In Cursor, rules live in a `.cursor/rules/` directory, with separate files for general style and for project-specific topics such as conventions, server operations, and authentication. Some rules are reusable thinking strategies, rather than project facts, that you can manually reference in chat windows. For example, I often like telling the LLM to "think about 3 different strategies/approaches, pick the best one, and give your rationale for why you chose it." So I created a rule for it, `7-possible-solutions-thinking.mdc`, and I pass it in whenever I want to use it, saving myself from typing the same thing over and over.

```text
.cursor/rules/
  1-wasp-overview.mdc
  2-project-conventions.mdc
  3-database-operations.mdc
  4-authentication.mdc
  5-frontend-styling.mdc
  6-advanced-troubleshooting.mdc
  7-possible-solutions-thinking.mdc
  8-deployment.mdc
```

### Let the AI Critique the Workflow

Rules, plans, and READMEs are living documents. Periodically hand them back to the model and ask it to review them for breadth and clarity, using the past chat sessions as context as well - reminding it that they exist to serve as context for AI-assisted coding.

A lot of time this just means asking the LLM something like:

> Can you review for breadth and clarity and think of a few ways it could be improved, if necessary. Remember, these documents are to be used as context for AI-assisted coding workflows.

## Step 3: Define the What and the How

***Get the Requirement Clear in Your Own Head***

Before a project starts, I make sure that I understand what I’m building - System Design. Then I have the model produce two documents:

1. **A product requirements document (PRD).** What the app does, how it should look and behave, and guidelines for implementing it.
2. **An implementation plan.** A phased, step-by-step guide that builds the PRD using vertical slices.

The PRD can be rough, one file that explains the idea of the product or task. It just has to be clear enough that an agent builds the thing I meant instead of some thing it guessed. If I can’t write that file, I’m not ready to prompt anything yet. 

```markdown
# PRD: Invoice Export (rough)

## Problem
What is broken or missing today?

## Users
Who uses this, and how often?

## Must have
- ...

## Out of scope
- ...

## Constraints
Performance, browser support, backwards compatibility, budget

## Open questions
Things I can't decide yet
```

Ask the model to consider a few different plan structures, choose one, and justify the choice. Then have it review both documents for redundancy and gaps. The plan is a living document: when a new feature idea comes up, ask the model where it fits in the plan, and update the plan rather than bolting the feature on.

## Step 4: Build in Vertical Slices

Each phase of the implementation plan delivers one feature end to end, from the database to the interface. The first slice might be authentication: the user model, the server functions, and the login page. Later slices add complexity on top of something that already works.

For each feature, the order is:

1. Define the database entities in `schema.prisma`.
2. Declare the queries and actions in `main.wasp`.
3. Write the server logic.
4. Declare the pages and routes in `main.wasp`.
5. Build the interface in `src/features` or `src/components`.
6. Connect the interface to the server with the framework's hooks.

Vertical slices keep problems contained. When something breaks, it broke in the slice just built, and every layer of that slice is small enough to inspect. A [minimal reproduction](<../../1. A Minimal Reproduction or Failing Test>) is far easier to write against one thin feature than against a half-built application.

## Step 5: Close the Loop With Documentation

After each significant phase, have the model document what was built. Give it the relevant parts of `main.wasp` and `schema.prisma`, the server operations, the interface components, and the matching sections of the PRD and plan. Ask it to explain the core logic, how data moves from the database through the server to the client, and the key decisions, with references to specific files.

The result goes into a Markdown file under `ai/docs/`. It serves two readers: a person who needs to understand the feature later, and the next AI session, which can load it as [context](<../../02 Context Engineering for Coding Agents>) instead of rediscovering how the feature works.

## Where Debugging Fits

The article does not include a testing or debugging section, and that is the gap I would fill first. Each vertical slice is a natural point to add a failing test before the feature is built and to confirm it passes after. When a slice breaks, [the debugging loop](<../../01 The Debugging Loop>) applies: frame the symptom, give the model the evidence, and ask for an explanation before a fix. When a recurring mistake shows up, it becomes a new rule.

## Believe the Hype, but Not All of It

A full-stack app can come together in hours rather than weeks, but the author notes that a fast build is usually a boring one. The speed comes from structure, not from the model working alone. The developer still has to guide, review, and understand the code.

## The Principle

Give the model a strong foundation, written rules, a plan, and one small end-to-end feature at a time. Document each step so the next session starts from what is known rather than from a guess.

https://dev.to/wasp/a-structured-workflow-for-vibe-coding-full-stack-apps-352l

---

[↑ Up: The Ralph Playbook](<../../0 The Ralph Playbook>) · [Contents](../../README.md#contents)
