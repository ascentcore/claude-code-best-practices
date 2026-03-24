---
name: Documentation Chapter Structure
description: Which terms are first defined in which chapters of the claude-code-best-practices docs
type: project
---

Tracks the canonical term glossary across the documentation set. Use this to avoid forward references when writing or reviewing new chapters.

**Why:** The docs are designed to build knowledge progressively — no term should appear before its defining chapter. This map is the source of truth for that contract.

**How to apply:** Before using any term in a new chapter, check here to confirm it has been introduced in a prior chapter. If not, define it in the new chapter and add it to this map.

---

## Chapter 01 — Introduction

Terms first defined here (do NOT redefine in later chapters, just reference naturally):

- **Claude Code** — agentic assistant that runs in the terminal
- **terminal** — the runtime environment for Claude Code
- **agentic loop** / **three-phase loop** — Gather context → Take action → Verify results
- **models** — the LLM reasoning layer; three tiers introduced:
  - **Haiku** — fast, lightweight, low cost
  - **Sonnet** — default, balanced
  - **Opus** — deep reasoning, high cost
- **tools** — what make Claude Code agentic (File operations, Search, Execution, Web, Code intelligence)
- **token** / **token budget** — cost unit for agentic loops
- **CLAUDE.md** — project-level instructions file Claude reads every session
- **Auto memory** / **MEMORY.md** — learnings Claude saves automatically; first 200 lines loaded at session start
- **MCP** / **Model Context Protocol** — how Claude connects to external tools and services
- **skills** — reusable, pre-built instruction packages invoked on demand
- **subagents** — delegated workers with their own fresh context
- **hooks** — event listeners injected into Claude's workflow at specific moments
- **context window** — holds conversation history, file contents, outputs, CLAUDE.md, skills, system instructions
- **autocompact** / **compaction** — automatic context summarization near the limit
- **/context** command — shows context usage breakdown
- **/compact** command — manually triggers compaction with optional focus
- **/init** command — walks through creating a CLAUDE.md
- **/agents** command — configure custom subagents
- **/doctor** command — diagnoses installation issues
- **interrupt and steer** — typing mid-run to redirect Claude
- **explore before implementing** — pattern of asking Claude to analyze before acting

---

## Chapter 02 — Common Workflows

Terms first defined here (do NOT redefine in later chapters, just reference naturally):

- **`@` file reference** — prefix to include a file or directory in context directly (e.g., `@src/utils/auth.js`)
- **Plan Mode** — permission mode that restricts Claude to read-only operations; no writes or execution
  - activated with `Shift+Tab` (cycle) or `claude --permission-mode plan`
  - configured in `.claude/settings.json` as `"permissionMode": "plan"`
- **headless mode** — one-shot non-interactive query via `claude --permission-mode plan -p "..."` or `claude -p "..."`; `-p` / `--print` flag
- **`Ctrl+G`** — opens Claude's plan in external text editor
- **extended thinking** / **thinking mode** — reasoning phase before response; uses more tokens, better for hard problems
  - supported by Opus and Sonnet; NOT supported by Haiku
- **effort level** — scale 1–5 controlling thinking depth, set via `/effort` command
- **ultrathink** — keyword in prompt that triggers maximum reasoning effort
- **`Option+T` / `Alt+T`** — keyboard toggle for extended thinking
- **`/config`** — sets global session defaults (e.g., effort level)
- **`MAX_THINKING_TOKENS`** — environment variable capping extended thinking token use
- **verbose mode** / **`Ctrl+O`** — shows Claude's reasoning steps inline as it works
- **Git worktrees** — git feature allowing multiple branches to be checked out simultaneously in separate directories
  - `claude --worktree <name>` — starts a session in a dedicated worktree
  - worktrees created at `<repo>/.claude/worktrees/<name>`
  - `isolation: worktree` — subagent frontmatter option for worktree isolation
- **`claude --continue`** — resumes most recent session
- **`claude --resume`** — shows recent session list to choose from
- **`claude --from-pr <number>`** — resumes session linked to a PR
- **`/resume`** — resumes a session from inside an active session
- **`claude -n <name>`** / **`/rename`** — name or rename a session
- **notification hooks** — user-level hooks in `~/.claude/settings.json` that fire on idle/permission events
  - matchers: `permission_prompt`, `idle_prompt`, `auth_success`, `elicitation_dialog`
- **`--output-format`** flag — controls CLI output: `text`, `json`, `stream-json`
- **`-p` / `--print` flag** — non-interactive mode; runs prompt and exits without creating a session

---

## Chapter 03 — CLAUDE.md

Terms first defined here:

- **CLAUDE.md (deep dive)** — chapter 01 introduced the concept; chapter 03 covers its full structure, content guidelines, sizing rules, nesting, and examples
- **nesting / nested CLAUDE.md files** — placing CLAUDE.md at multiple directory levels; root, subdirectory, and home directory (`~/.claude/CLAUDE.md`)
- **home-directory CLAUDE.md** — `~/.claude/CLAUDE.md`; user-level global instructions that apply across all projects
- **`.claude/rules/` files** — import targets for splitting large CLAUDE.md content
- **imports (CLAUDE.md)** — mechanism to split instructions across multiple files and reference them from the root CLAUDE.md
- **"Compact Instructions" section** — named section in CLAUDE.md that controls what is preserved during compaction (back-referenced from chapter 01)

---

## Chapter 04 — Skills

Terms first defined here:

- **SKILL.md** — required file in each skill folder; contains instructions in Markdown with YAML frontmatter
- **skill folder structure** — `.claude/skills/<skill-name>/` containing SKILL.md, scripts/, references/, assets/
- **validation gates** — checkpoints inside a skill where Claude must verify a condition before proceeding to the next step; marked with ⛔ GATE
- **iterative refinement loops** — skill design pattern where Claude cycles through implement → evaluate → improve until a quality bar is met
- **built-in review** — skill pattern that instructs Claude to self-critique its output after completing a task
- **skills index** — listing skill names and descriptions in CLAUDE.md without importing their full content; the recommended low-token-cost discovery method
- **`disable-model-invocation: true`** — skill frontmatter option that hides a skill from Claude's automatic selection until manually invoked
- **kebab-case** — naming convention required for skill folder names

---

## Chapter 05 — Hooks

Terms first defined here (hooks were introduced briefly in Ch 01; Ch 05 is the deep dive):

- **PreToolCall** — hook lifecycle event that fires before Claude runs any tool
- **PostToolCall** — hook lifecycle event that fires after a tool completes
- **Notification** — hook lifecycle event that fires when Claude sends a notification
- **Stop** — hook lifecycle event that fires when Claude finishes a session
- **hook exit codes** — `0` (allow), `1` (block), `2` (warn); controls Claude's next action
- **hook stdin context** — JSON object passed to hook scripts containing `tool`, `input`, `session_id`, `working_directory`
- **matcher** — field in hook config that scopes the hook to a specific tool name (e.g., `"matcher": "bash"`)
- **`.claude/settings.json`** — project-level config file; first introduced here as the location for hook definitions (NOTE: also referenced in Ch 02 for Plan Mode — Ch 02 is the true first definition)

---

## Chapter 06 — Subagents

Terms first defined here (subagents were introduced briefly in Ch 01 and referenced in Ch 02; Ch 06 is the deep dive):

- **orchestration overhead** — the token cost a main agent pays to plan, delegate, and integrate subagent results
- **context isolation** — the property that each subagent starts with a fresh context, preventing accumulated history from increasing token costs
- **main agent** — the primary Claude instance that spawns and coordinates subagents
- **`.claude/agents/` directory** — where custom subagent definition files are stored (introduced via example at end of chapter)
- **`db-query-agent.md`** — example subagent definition file (chapter ends before its contents are shown — chapter appears incomplete)

---

## Chapters not yet written / incomplete

- Ch 06 ends abruptly after showing a file tree; the `db-query-agent.md` and `query-dev-db.md` skill example are never shown
- MCP server configuration (setup, adding servers)
- Security and permission model (trust levels, allowlists)
- Extensions and plugins (Claude in Chrome, code intelligence plugins)
- Subagent frontmatter schema (model selection, system prompt fields) — partially introduced in Ch 02 (`isolation: worktree`) but never formally documented
