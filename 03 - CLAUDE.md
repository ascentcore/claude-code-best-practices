# Purpose

CLAUDE.md is Claude Code's persistent memory for a project. Every time Claude Code starts a session, it automatically reads this file before doing anything else. It's your way of giving Claude standing instructions so you don't have to repeat yourself every single session.

# What should it contain?

CLAUDE.md is the difference between Claude that knows your project and Claude that's working blind. The time you invest writing it pays back every single session — it's the closest thing Claude Code has to institutional knowledge.

* Project context — what the project is, what it does, what stack it uses
* Coding conventions — naming conventions, folder structure, patterns to follow
* Rules and guardrails — things Claude should never do, e.g. "never modify the auth module directly"
* Workflow instructions — how to run tests, how to build, how to deploy
* Team preferences — PR conventions, commit message format, review checklist

# Setup a project `CLAUDE.md`

A project CLAUDE.md can be stored in either `./CLAUDE.md` or `./.claude/CLAUDE.md`. Create this file and add instructions that apply to anyone working on the project: build and test commands, coding standards, architectural decisions, naming conventions, and common workflows. These instructions are shared with your team through version control, so focus on project-level standards rather than personal preferences.

```
Run /init to generate a starting CLAUDE.md automatically. Claude analyzes your codebase and creates a file with build commands, test instructions, and project conventions it discovers. If a CLAUDE.md already exists, /init suggests improvements rather than overwriting it. Refine from there with instructions Claude wouldn’t discover on its own.
```

# Effective `CLAUDE.md` file

CLAUDE.md files are loaded into the context window at the start of every session, consuming tokens alongside your conversation. Because they’re context rather than enforced configuration, how you write instructions affects how reliably Claude follows them. Specific, concise, well-structured instructions work best.

`Size`: target under **200** lines per `CLAUDE.md` file. Longer files consume more context and reduce adherence. If your instructions are growing large, split them using imports or `.claude/rules/` files. Instead of cramming everything into one long file, you can break your rules into focused files and import them where needed. Claude Code supports an @import syntax that lets you reference external files from within your CLAUDE.md.

Example of imported file

```
# Payments Microservice

## Project Overview
Python-based payments microservice using FastAPI and Stripe.

## Stack
- Python 3.11, FastAPI, PostgreSQL, Redis, Stripe SDK

## Coding Conventions
- Use async/await throughout
- All amounts in cents — never floats for money
- Never write raw SQL — use SQLAlchemy ORM

@.claude/security-rules.md
@.claude/testing-conventions.md
@.claude/git-workflow.md
@.claude/stripe-guidelines.md
```

| Include | Exclude |
| - | - |
| Bash commands Claude can’t guess | Anything Claude can figure out by reading code |
| Code style rules that differ from defaults | Standard language conventions Claude already knows |
| Testing instructions and preferred test runners | Detailed API documentation (link to docs instead) |
| Repository etiquette (branch naming, PR conventions) | Information that changes frequently |
| Architectural decisions specific to your project | Long explanations or tutorials |
| Developer environment quirks (required env vars) | File-by-file descriptions of the codebase |
| Common gotchas or non-obvious behaviors | Self-evident practices like “write clean code” |

If Claude keeps doing something you don’t want despite having a rule against it, the file is probably too long and the rule is getting lost. If Claude asks you questions that are answered in CLAUDE.md, the phrasing might be ambiguous. Treat CLAUDE.md like code: review it when things go wrong, prune it regularly, and test changes by observing whether Claude’s behavior actually shifts.

## Template


Here's a clean, generic template they can copy and adapt:

```
# [Project Name]

## Project Overview
Brief description of what this project does, its purpose, and who uses it.

## Stack
- Language & version
- Framework
- Database
- Key libraries / services

## Project Structure
- /src          → [describe what lives here]
- /tests        → [describe what lives here]
- /config       → [describe what lives here]
- /docs         → [describe what lives here]

## Coding Conventions
- Language style guide to follow (e.g. PEP8, Airbnb, Google)
- Naming conventions (variables, functions, classes, files)
- Patterns to always follow
- Patterns to never use
- How to handle errors
- How to handle logging

## Architecture Rules
- Where business logic lives
- Where data access lives
- Boundaries between layers — what can call what
- Any modules that should never be modified directly

## Testing
- How to run tests
- What needs to be tested (unit, integration, e2e)
- Where tests live
- Any test conventions or fixtures to reuse

## Security Rules
- Sensitive data that must never be logged
- Auth patterns to always follow
- Any endpoints or modules with special handling requirements

## Dependencies
- How to install dependencies
- Process for adding new dependencies (confirm first, etc.)
- Any banned or deprecated libraries

## Git & Workflow
- Branch naming convention
- Commit message format
- PR checklist
- How to handle merge conflicts

## Running Locally
- How to start the project
- How to run migrations
- How to run tests
- How to lint / format

## Never
- Hard rules Claude must never break
- Modules or files that are off-limits without confirmation
- Actions that require human approval before proceeding

## Always
- Things Claude must always do regardless of the task
- Checklists to run before marking a task complete
```


# Nesting CLAUDE.md files

Claude Code supports multiple CLAUDE.md files across your project hierarchy. You can place them at different levels of your codebase, and Claude will load them based on where it's working at any given moment.

## How they are loaded

Claude Code loads CLAUDE.md files in this order:

1. Root level — loaded always, every session. This is your global project rules.
2. Subdirectory level — loaded when Claude is working in or reading files from that directory.
3. Home directory — a global CLAUDE.md you can place at the user level (~/.claude/CLAUDE.md) that applies across all your projects.

The rules stack and combine — Claude doesn't pick one and ignore the others. The root rules apply everywhere, and subdirectory rules add on top when relevant.

Example CLAUDE.md nested files for a payments folder structure:

```
/payments-service
    CLAUDE.md                  ← Global project rules
    /src
        /api
            CLAUDE.md          ← API-specific rules
        /services
            CLAUDE.md          ← Service layer rules
        /db
            CLAUDE.md          ← Database rules
```

Where

`/src/api/CLAUDE.md`

```
## API Layer Rules
- Route handlers must never contain business logic
- Always use the auth dependency for protected endpoints
- Return types must always match the Pydantic response schema
- Keep handlers thin — delegate everything to /src/services
```

`/src/services/CLAUDE.md`

```
## Service Layer Rules
- This is where all business logic lives
- Every public function must have a docstring explaining what it does
- All Stripe calls go through stripe_service.py — never call Stripe directly here
- Always validate idempotency before processing a payment
```

`/src/db/CLAUDE.md`

```
## Database Rules
- Never write raw SQL — use SQLAlchemy ORM only
- Never modify a model directly — create an Alembic migration
- All query functions must be async
- Never commit inside a query function — let the service layer manage transactions
```

| Question | Answer |
| - | - |
| What if there's a conflict between root and subdirectory rules? | The more specific rule — the one closer to where Claude is working — generally takes precedence. To be safe, be explicit and avoid contradictions between levels. |
| Should every directory have one? | No — only add them where you have specific rules worth enforcing. Don't create CLAUDE.md files just for the sake of it. If the root rules cover it, you don't need another one. | 
| Can teammates see and edit them? | Yes — commit them to the repo just like any other file. They are a team asset, not a personal config. |

# Examples

Example `CLAUDE.md` for node project:

```
## Project
This is a Node.js REST API using Express and PostgreSQL.

## Conventions
- Use async/await, never callbacks
- All database queries go through /src/db/queries — never write raw SQL elsewhere
- Follow existing error handling patterns in /src/middleware/error.js

## Testing
- Run tests with `npm test` before marking any task as done
- Every new function needs a unit test

## Never
- Modify anything in /src/config without asking first
- Install new dependencies without confirming with the user
```

Example `CLAUDE.md` for python project for a payments microservice:

```
# Payments Microservice

## Project Overview
This is a Python-based payments microservice responsible for processing transactions, 
handling refunds, and managing payment methods. It integrates with Stripe as the 
primary payment gateway.

## Stack
- Python 3.11
- FastAPI
- PostgreSQL (via SQLAlchemy ORM)
- Redis (for idempotency keys)
- Stripe SDK

## Project Structure
- /src/api        → Route handlers only, no business logic
- /src/services   → All business logic lives here
- /src/db         → SQLAlchemy models and query functions
- /src/schemas    → Pydantic models for request/response validation
- /src/utils      → Shared utilities

## Coding Conventions
- Use async/await throughout — this is a fully async codebase
- Never write raw SQL — always use SQLAlchemy ORM
- All Stripe interactions go through /src/services/stripe_service.py only
- Use Pydantic schemas for all request validation — never access request body directly
- Follow existing error handling patterns in /src/utils/exceptions.py
- All amounts are stored and processed in cents (integers) — never use floats for money

## Testing
- Run tests with `pytest` before marking any task complete
- Every new endpoint needs an integration test in /tests/integration
- Every new service function needs a unit test in /tests/unit
- Use existing fixtures in /tests/conftest.py — don't create new ones without asking

## Security Rules
- Never log card numbers, CVVs, or full Stripe tokens — ever
- Never expose internal error details in API responses — use the error mapping in 
  /src/utils/exceptions.py
- All endpoints require authentication — use the existing auth dependency in 
  /src/api/dependencies.py
- Never bypass idempotency key checks for payment and refund endpoints

## Never
- Modify /src/services/stripe_service.py without confirming the change with the user
- Change the database schema directly — always create a migration with Alembic
- Install new dependencies without confirming with the user
- Handle retries manually — use the existing retry logic in /src/utils/retry.py

## Running Locally
- Start the service: `uvicorn src.main:app --reload`
- Run migrations: `alembic upgrade head`
- Run tests: `pytest`
- Lint: `ruff check .`
```


| Question | Answer |
| - | - |
| Can I have multiple CLAUDE.md files? | Yes — you can have one at the root level for global project rules, and additional ones in subdirectories for rules specific to that part of the codebase. Claude reads them all. |
| Does Claude always follow it? | It treats CLAUDE.md as strong guidance, not a hard lock. For critical guardrails, be explicit and direct in your wording — "never", "always", "do not under any circumstances." |
| Who maintains it? | Treat it like code — commit it to the repo, keep it up to date, and let the whole team contribute to it. It's a shared contract between your team and Claude. |

# Auto-memory

Claude Code can automatically update your CLAUDE.md file during a session. When Claude discovers something useful about your project — a pattern, a convention, a preference you expressed — it can write that back into CLAUDE.md so it remembers it for future sessions.

During a session, if you correct Claude, establish a preference, or it discovers something worth remembering, you can tell it to save that to CLAUDE.md. Claude will then write a new entry into the appropriate section of the file. 

This is how CLAUDE.md evolves naturally over time. You don't have to sit down and write the perfect file from day one. You work with Claude, you correct it, you refine it — and those corrections become permanent. The file gets smarter as your sessions progress.

## Example

```
When writing API endpoints, always add a request_id to every  log entry for traceability.
```

Claude follows the instruction. Then you say:

```
Save that to CLAUDE.md so you always do it going forward.
```

Claude updates CLAUDE.md automatically:

```
## Logging Conventions
- Always include request_id in every log entry for API endpoints
```

Advice:
- Review auto-memory entries regularly — Claude writes what it understood, which may not always be exactly what you meant. Treat it like a PR — check before merging.
- Be explicit when you want something saved — don't assume Claude will always auto-save. Say "add that to CLAUDE.md" to be sure.
- Commit CLAUDE.md changes to git — auto-memory entries are just file changes. Review them, commit them, and let the team benefit from them.


| Question | Answer |
| - | - |
| Does Claude update CLAUDE.md automatically without being asked | It can suggest updates, but generally you need to explicitly tell it to save something. Claude won't silently rewrite your rules without your involvement. | 
| Can auto-memory overwrite existing rules | It adds or updates entries — which is why reviewing changes before committing is important. Treat your CLAUDE.md like code and version control it | 
| What if Claude saves something incorrectly | Just edit the file directly — it's a plain markdown file. Then correct Claude in the session so it understands the right rule going forward. |