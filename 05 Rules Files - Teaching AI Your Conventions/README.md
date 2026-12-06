# Rules Files: Teaching AI Your Conventions

Every project has conventions that nobody writes down. We use yarn, not npm. Database access goes through the repository layer. Tests live next to the code they test. New developers learn these rules in code review, one correction at a time.

A coding agent starts every session as a new developer. It has no memory of yesterday's correction, so it makes the same mistake again. A rules file is where I write those corrections down once, so the agent reads them before it writes any code.

## What a Rules File Is

A rules file is a plain Markdown file in the repository that the coding agent loads automatically. Claude Code reads `CLAUDE.md`, and many other assistants read `AGENTS.md`. Some tools also support smaller rules files scoped to file patterns, so the guidance for shell scripts only loads when the agent touches a shell script. [Context Engineering for Coding Agents](<../06 Context Engineering for Coding Agents>) compares these options.

Because the file lives in the repository, it is versioned, reviewed, and shared like any other code. Everyone on the team, and every agent session, works from the same conventions.

## What to Include in Rules Files

**Always include:**

- Tech stack and versions
- File organization conventions
- Naming patterns
- Error handling approach
- Testing expectations

**Context-dependent:**

- Current sprint/focus area
- Known issues or workarounds
- Integration patterns
- Security requirements

**Don't include:**

- Obvious things ("write clean code")
- Frequently changing information
- Personal preferences that don't affect output

The goal is to give AI the context it needs to make decisions that align with your project's conventions, without overwhelming it with irrelevant detail.

## What Belongs in It

- **Commands.** How to install, build, run the tests, and run a single test. The agent cannot verify its own work if it does not know how to run it.
- **Conventions the code does not make obvious.** Naming, error handling, where new files go, which library to use for a common job.
- **Boundaries.** Directories that are generated, files that must never be edited by hand, and changes that need a human decision.
- **Corrections that keep recurring.** If I have told the agent the same thing twice, it belongs in the file.

## What to Leave Out

- **Anything the agent can read from the code.** Restating the folder structure or the framework in prose spends context and goes stale.
- **General advice.** "Write clean code" and "be careful" do not change behavior. A rule should be specific enough that a reviewer could tell whether it was followed.
- **Long documentation.** Link to it, or move it into a scoped rule or a skill that loads only when relevant.

### Cursor: .cursor/rules/

Cursor deprecated the old `.cursorrules` file in favor of a `.cursor/rules/` directory containing multiple `.mdc` files. This change provides better organization: you can have separate files for different concerns.

**Example structure:**

```text
.cursor/
  rules/
    general.mdc       # Overall coding style
    typescript.mdc    # TypeScript-specific rules
    react.mdc         # React patterns and conventions
    api.mdc           # API and backend conventions
```

**Example `general.mdc`:**

```text
# Project Context
This is a SaaS dashboard for project management.
Stack: Next.js 14, TypeScript strict, Tailwind, Supabase.

# Coding Conventions
- Use server components by default, client components only when needed
- All database queries go through /lib/db.ts
- Error handling uses custom AppError class
- No console.log in production: use structured logging via /lib/logger.ts

# File Organization
- Components in /components, grouped by feature
- Hooks in /hooks
- Utils in /lib
- API routes in /app/api

# Testing
- Write tests for all business logic
- Use Vitest for unit tests
- E2E tests with Playwright for critical paths
```

### Claude Code: CLAUDE.md

Claude Code uses a `CLAUDE.md` file in your project root. Same concept, different tool.

**Example `CLAUDE.md`:**

```text
# Project: Analytics Dashboard

## Tech Stack
- Python 3.12 with FastAPI
- PostgreSQL with SQLAlchemy
- React frontend (separate repo)

## Conventions
- Type hints on all functions
- Docstrings in Google format
- Database models in /models
- API routes in /routes
- Business logic in /services

## Current Focus
Working on the reporting module. Key files:
- /services/reports.py
- /routes/reports.py
- /models/report.py
```

### Windsurf: .windsurfrules

Windsurf (rebranded to Devin Desktop in June 2026) uses `.windsurfrules`: similar format to Cursor's approach.

## Build It Up Iteratively

I do not start with a long rules file copied from someone else. I start with the build and test commands, then add a rule each time the agent gets something wrong in a way that a sentence could have prevented.

This makes the rules file part of the debugging loop. When an AI-generated fix fails because the agent ignored a convention, the fix has two parts: correct the code, and add the rule that would have prevented the mistake.

## Keep It Honest

A rules file decays like any other documentation. Commands change, libraries get replaced, and old rules start to contradict new ones. When the agent does something strange, I read the rules file before blaming the model. It is often following an instruction exactly as written.

Review the file when the build changes, delete rules that no longer apply, and keep it short enough that a person can read it in a few minutes.

## The Principle

Conventions that live only in people's heads are invisible to an agent. Write them down once, keep them specific and current, and the agent stops repeating the mistakes the team already corrected.

---

[← Previous: The Debugging Loop](<../04 The Debugging Loop>) · [Contents](../README.md#contents) · [Next: Context Engineering for Coding Agents →](<../06 Context Engineering for Coding Agents>)
