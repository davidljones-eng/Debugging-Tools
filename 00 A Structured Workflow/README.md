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

This is the same practice described in [Rules Files: Teaching AI Your Conventions](<../05 Rules Files - Teaching AI Your Conventions>).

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

***Get the Requirements Clear in Your Own Head***

Before a project starts, I make sure that I understand what I’m building - System Design. Then I have the model produce two documents:

1. **A product requirements document (PRD).** What the app does, how it should look and behave, and guidelines for implementing it.
2. **An implementation plan.** A phased, step-by-step guide that builds the PRD using vertical slices.

### The PRD

The PRD can start out rough, one file that explains the idea of the product or task. It just has to be clear enough that an agent builds the thing I meant instead of some thing it guessed. If I can’t write that file, I’m not ready to prompt anything yet. 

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

***Brainstorm with the LLM first (Simple Talk)***

Before any module or task, I talk it through with the model. What are the possible approaches? Which edge case am I missing? What breaks if the data shape changes later?

A short conversation costs almost nothing. An hour of the agent confidently building the wrong version costs a lot more.

Let’s say I’m adding pagination to a blog listing page.

I could immediately ask the agent to implement it. But first, I’d discuss a few questions:

- Should pagination happen on the server or in the browser?
- What should happen when someone opens page 5 directly?
- How should the page behave if there are no more results?
- What happens when a user changes a filter while viewing page 4?

These questions help me understand the choices before the agent starts making them.

I don’t need a long discussion for every task. I just want to catch the decisions that could become expensive to change later.

***Take the model's suggestions, then go check them yourself***

Models often suggest an easier way to build something than the one I had in mind.

During that discussion, the model often suggests an easier way to build the feature. I take those seriously. Sometimes its idea is simpler than mine.

But models are wrong sometimes, and they’re wrong in exactly the same confident tone they use when they’re right.

So when a suggestion matters (a library choice, an API that may have changed, anything security-related) I go and research it manually in the official docs, GitHub issues, or the changelog.

I treat it like a smart colleague who hasn’t read the docs for the latest version: usually right, but worth checking.

### Why the Implementation Plan matters more than the prompt

***Plan first, but only when it’s worth planning***

For any feature, critical change, or complex task, I make the agent write a proper plan before it writes code.

For small stuff, I skip it. Changing a button colour or renaming a label doesn’t need a plan. Planning there is just a waste of time, and a bit of ceremony for the sake of feeling organised.

The tricky part is the middle: tasks that look small and turn out not to be. I don’t have a clean rule for those yet, honestly.

I usually ask myself one question: If the agent gets this wrong, how expensive will it be to fix?

If the answer is “a few minutes,” I probably don’t need a formal plan.

If the task touches authentication, database changes, shared components, or several parts of the application, I want to see the approach first.

Consider a request to add a simple profile field. The UI change might be small, but the work could also involve a database schema, API validation, permissions, and existing forms.

That’s when I stop treating the task as a simple UI change and ask for a plan.

***Read the plan properly, and replan (sometimes five times)***

The agent works from the plan. Whatever is wrong in the plan ends up in the code, just faster. So I read it properly, and if any point can be improved, I ask for a replan. Ask the model to consider a few different plan structures, choose one, and justify the choice. Sometimes that takes three to five rounds.

I also question it directly:

- Why this library instead of that one?
- Why this architecture and not the simpler one?
- Why this strategy for caching, or auth, or state?

Sometimes the answer teaches me something, because the agent’s approach is genuinely better than what I’d have picked.

Sometimes it’s the reverse, and the question exposes a weak spot.

Either way I understand the code before it exists, which is a slightly strange sentence to write, but that’s what it feels like.

### MOST IMPORTANTLY

Have the agent review both documents for redundancy and gaps. The plan combination is a living document: when a new feature idea comes up, ask the model where it fits in the plan, and update the plan rather than bolting the feature on.

## Step 4: Build in Vertical Slices

Each phase of the implementation plan delivers one feature end to end, from the database to the interface. The first slice might be authentication: the user model, the server functions, and the login page. Later slices add complexity on top of something that already works.

For each feature, the order is:

1. Define the database entities in `schema.prisma`.
2. Declare the queries and actions in `main.wasp`.
3. Write the server logic.
4. Declare the pages and routes in `main.wasp`.
5. Build the interface in `src/features` or `src/components`.
6. Connect the interface to the server with the framework's hooks.

Vertical slices keep problems contained. When something breaks, it broke in the slice just built, and every layer of that slice is small enough to inspect. A [minimal reproduction](<../1. A Minimal Reproduction or Failing Test>) is far easier to write against one thin feature than against a half-built application.

## Step 5: Maintain a docs/ Folder

After each significant phase, have the model document what was built. Give it the relevant parts of `main.wasp` and `schema.prisma`, the server operations, the interface components, and the matching sections of the PRD and plan. Ask it to explain the core logic, how data moves from the database through the server to the client, and the key decisions, with references to specific files.

Additionally, every new module or feature becomes a phase, and before implementation starts, the agent writes a set of files for that phase:

```text
docs/
├── phase-1/
│   ├── requirement-analysis.md
│   ├── prd.md
│   ├── architecture-and-tech-stack.md
│   ├── user-stories.md
│   ├── open-questions.md
│   └── implementation-plan.md
└── phase-2/            # a UI-heavy module
    ├── ...the same six files
    ├── design-reference.md
    ├── design.md
    └── ux-patterns.md
```

The six base files cover the requirement analysis, a PRD for that specific module, the architecture and tech stack we used, user stories if there’s a UI flow, open questions for the client, and the implementation plan.

UI work gets extra files: a design reference with the images, videos, and websites I shared, a design.md for the design system and UI specs, and a file for any design library or UX patterns we’re following.

The open questions file is my favourite. When a requirement is incomplete, the model writes down what it doesn’t know. If I can answer, I answer. If I can’t decide, it goes to the client first, before anything gets built on a guess.

I do this for two reasons. The first is people. A teammate joining halfway through can open docs/phase-3/ and see the original requirements and understand the feature, which aren’t always obvious from what got built.

The second is the agent itself, and this is the one that pays off every day. A fresh session should not need to crawl the whole codebase to rebuild context. It loads the docs folder as [context](<../06 Context Engineering for Coding Agents>) and knows what we’re working on, instead of rediscovering how the feature works. On a bigger project, that saves a lot of tokens and a lot of wrong assumptions.

## Step 6: The Coding Loop

***The Edge Worth Preserving Is Not Syntax***

A senior engineer gives an AI coding agent a production bug. The agent reads the repository, finds the relevant service, traces the query, proposes a fix, adds a regression test, runs the suite, and explains what changed.

The patch works.

A few days later, the same thing happens with another problem. Then again the following week. The engineer is clearly getting more done. Bugs disappear sooner, unfamiliar codebases take less time to navigate, and tedious implementation work no longer consumes half the day.

There is nothing obviously wrong with this.

The interesting part begins much later, when the engineer notices how little time they now spend forming hypotheses before seeing an answer. They trace fewer execution paths manually. They encounter fewer wrong turns. They spend less time discovering that their first explanation of a system was incomplete.

Those activities were inefficient in one sense, but they were also part of how engineering judgment stayed calibrated.

That is the real tension for experienced developers using increasingly capable AI.

The risk is not that AI suddenly makes senior engineers incompetent. It is that a tool designed to remove unnecessary work can also remove some of the repetitions through which system intuition, debugging instincts, and architectural judgment were continually exercised.

And those abilities, not typing speed, were the edge in the first place.

***The Workflow matters***

For an experienced engineer, the valuable abilities are not syntax recall or manual speed. They are things like causal reasoning, system intuition, tradeoff recognition, architecture judgment, debugging instincts, and knowing when a perfectly reasonable-looking solution deserves skepticism.

The question, then, is not whether AI belongs in senior engineering.

It is which parts of the thinking process should become cheaper, and which parts still need active participation.

## Step 7: While it builds, and after

***Watch which files it touches, and why***

During implementation, I keep an eye on which files the agent changed, how many, and the reason for each one.

This is purely for my own understanding. If a feature I expected to touch three files ends up touching eleven, I want to know why before I move on. Usually there’s a good reason, but not always.

## Step 8: Test while the context is still alive

After implementation, the agent writes the test cases first and runs them itself. Then I test the remaining cases I have in my head, manually. The timing matters. If something breaks, I report it in the same session, while the agent still has the full context of what it just built. Explaining a bug there takes one message. Explaining it two days later in a fresh session takes a lot more than that.

Each vertical slice is a natural point to add a failing test before the feature is built and to confirm it passes after. When a slice breaks, [the debugging loop](<../04 The Debugging Loop>) applies: frame the symptom, give the model the evidence, and ask for an explanation before a fix. When a recurring mistake shows up, it becomes a new rule.

For UI, I test in the browser, and the agent can too. With the Chrome DevTools MCP, Claude in Chrome, or Playwright, it can open the page, click through the flow, and read the console on its own.

## Step 9: Close the Loop by Deploying it yourself

This is my one hard rule. If it’s possible, I do the live server deployment myself.

AI can help with deploys. It can write the script, and when something fails it can explain the error or review the config. It doesn’t get access to the server, though.

Prompt injection is basically SQL injection again 👇, and an agent holding production credentials is exactly where that stops being a theory. Maybe this rule loosens as the tooling matures. For now, it’s the one I don’t bend.

Prompt Injection Is SQL Injection Again.
- https://medium.com/@TusharKanjariya/prompt-injection-is-sql-injection-again-56703206a517?sk=829fd4c612b0f40c4e124e0eb84177f2

## Believe the Hype, but Not All of It

A full-stack app can come together in hours rather than weeks, but the author notes that a fast build is usually a boring one. The speed comes from structure, not from the model working alone. The developer still has to guide, review, and understand the code.

## The Guiding Principle

Give the model a strong foundation, written rules, a plan, and one small end-to-end feature at a time. Document each step so the next session starts from what is known rather than from a guess.

https://dev.to/wasp/a-structured-workflow-for-vibe-coding-full-stack-apps-352l

---

[← Previous: Memory and Heap Analysis](<../10. Memory and Heap Analysis>) · [Contents](../README.md#contents) · [Next: The Ralph Playbook →](<../01 The Ralph Playbook>)
