# Common Workflows

Step-by-step guides for the everyday tasks you'll reach for most: exploring codebases, fixing bugs, refactoring, testing, writing docs, and more.

---

## Understand a new codebase

Claude's three-phase loop — gather context, take action, verify — makes it well-suited for onboarding into an unfamiliar project. Start broad, then drill down.

**Get a high-level overview**

```
cd /path/to/project
claude
give me an overview of this codebase
```

Claude will read your directory structure, key files, and entry points before responding, so you get a grounded summary rather than a generic one.

**Find relevant code**

```
where is authentication handled?
how does the payment flow work end to end?
what calls the sendNotification function?
```

Ask Claude to trace execution flows and explain how components interact. It will use its Search and File operations tools to navigate the codebase rather than guessing.

---

## Reference files and directories directly

When you already know which file or directory is relevant, use `@` to include it in your message without copying and pasting paths manually.

```
@src/utils/auth.js what does the token refresh logic do?
@src/components/ are there any components that share state without a shared parent?
```

The `@` prefix tells Claude to load that file or directory into context immediately. You can also reference MCP resources the same way:

```
@github:repos/my-org/my-repo/issues what are the open bugs?
```

---

## Fix bugs efficiently

Share the error, ask for a diagnosis, then apply the fix.

```
I'm getting this error when I run `npm test`:
[paste error output]
what's causing it and how do I fix it?
```

Give Claude something to verify against. Paste test cases or expected output so it can confirm the fix works, not just that it compiles:

```
Fix the validateEmail function. Test cases: 'user@example.com' → true, 'invalid' → false.
Run the tests after.
```

---

## Refactor code

```
look at src/services/order.js — it's grown too large and hard to follow.
identify the logical responsibilities it has and suggest how to split it up.
don't make any changes yet.
```

Once you've reviewed and approved the plan:

```
go ahead and apply the refactoring
```

After Claude applies changes, ask it to verify nothing broke:

```
run the test suite and check for any type errors
```

---

## Work with tests

**Identify gaps, then fill them**

```
which functions in src/utils/ don't have test coverage?
```

```
generate test scaffolding for the calculateDiscount function — cover edge cases like zero, negative values, and maximum discount thresholds
```

```
run the tests and fix any that are failing
```

---

## Handle documentation

```
which exported functions in src/api/ are missing JSDoc comments?
generate documentation for them following the existing format in src/api/users.js
```

Review what Claude produces and refine:

```
the description for createOrder is too vague — rewrite it to explain the side effects
```

---

## Use Plan Mode for safe exploration

**Plan Mode** restricts Claude to read-only operations — no file writes, no command execution. Claude analyzes your codebase and produces a plan, but takes no action until you lift the restriction. This is useful when you want to understand impact before committing to changes, or when working in sensitive environments.

Turn on Plan Mode during a session by pressing `Shift+Tab` to cycle through permission modes. To start a session in Plan Mode directly:

```bash
claude --permission-mode plan
```

Once Claude presents its plan, press `Ctrl+G` to open it in your text editor for review and annotation.

You can also run one-shot read-only queries without entering an interactive session — this is called **headless mode**:

```bash
claude --permission-mode plan -p "what would need to change to add multi-tenancy to this app?"
```

To make Plan Mode your default, add this to `.claude/settings.json`:

```json
{
  "permissionMode": "plan"
}
```

---

## Use extended thinking for hard problems

For complex tasks — deep architecture decisions, subtle bugs, multi-file refactors — Claude can activate **extended thinking** (also called **thinking mode**): a reasoning phase where Claude works through the problem step-by-step before responding. This uses more tokens but produces significantly better results on difficult problems.

Extended thinking is on by default for Opus. You can control it several ways:

**Effort level** — use the `/effort` command to set how hard Claude should think, on a scale from 1 (minimal) to 5 (maximum):

```
/effort 4
```

**ultrathink keyword** — including the word `ultrathink` in your prompt signals Claude to use maximum reasoning effort:

```
ultrathink the best way to migrate this codebase from REST to GraphQL without breaking existing clients
```

**Keyboard toggle** — `Option+T` (macOS) or `Alt+T` (Windows/Linux) toggles extended thinking on or off mid-session.

**Global default** — use `/config` to set your preferred effort level for all sessions.

**Environment variable** — set `MAX_THINKING_TOKENS` to cap how many tokens extended thinking can consume.

To see Claude's reasoning process as it happens, enable **verbose mode** with `Ctrl+O`. You'll see the thinking steps inline before the final response.

Extended thinking is supported by Opus and Sonnet. Haiku does not support it.

---

## Use specialized subagents

Subagents, introduced in Chapter 01, get their own fresh context and work independently. Claude Code delegates to them automatically for tasks that are well-suited for isolation, but you can also direct them explicitly.

**View available subagents**

```
/agents
```

**Request a specific subagent**

```
use the security-review subagent to audit src/auth/
```

**Create a custom subagent** via `/agents` — define the agent's role, model, and any skills it should load.

---

## Run parallel sessions with Git worktrees

When you need to work on multiple tasks simultaneously — a bug fix on one branch while a feature develops on another — **Git worktrees** let you check out multiple branches in separate directories at the same time, each with its own working state. Claude Code integrates with this directly.

Start a new session in a dedicated worktree:

```bash
claude --worktree feature-auth
```

Claude Code creates the worktree at `<repo>/.claude/worktrees/feature-auth` and opens a session scoped to that branch. Each worktree is fully independent: file changes, command output, and conversation history don't bleed across sessions.

You can also instruct subagents to run in their own worktree by adding `isolation: worktree` to the subagent's frontmatter. This is useful for tasks that make sweeping changes — they run in isolation and you review the diff before merging back.

For manual control, use standard git commands:

```bash
git worktree add ../my-project-feature feature-branch
git worktree list
git worktree remove ../my-project-feature
```

---

## Create pull requests

```
create a pull request for these changes
```

Claude will stage, commit with a descriptive message, and open the PR via `gh pr create`. The session is linked to the PR, which means you can resume it later:

```bash
claude --from-pr 123
```

Or step through it manually if you want control over each part:

```
summarize the changes I've made
write a commit message
push and open a PR targeting main
```

---

## Resume previous sessions

Claude Code saves session history so you can pick up where you left off.

| Command | What it does |
| - | - |
| `claude --continue` | Resumes your most recent session |
| `claude --resume` | Shows a list of recent sessions to choose from |
| `claude --from-pr 123` | Resumes the session linked to PR #123 |
| `/resume` | Resumes a session from inside an active session |

Name sessions so they're easy to find later:

```bash
claude -n auth-refactor
```

Or rename the current session mid-session:

```
/rename auth-refactor
```

---

## Work with images

Paste an image directly into the Claude Code terminal with `Ctrl+V`, drag and drop it, or reference a file path. Claude can read screenshots, diagrams, mockups, and error screenshots.

Practical uses:
- Paste a UI mockup: `implement this layout in the Dashboard component`
- Paste a screenshot of a failing test run: `what's causing these failures?`
- Paste a diagram: `does our current architecture match this? what's different?`

---

## Get notified when Claude needs your attention

For long-running tasks, Claude may pause and wait for your input — a permission prompt, an ambiguous choice, or a completed task that needs review. You can configure a **notification hook** to alert you when this happens instead of watching the terminal.

Notification hooks live in `~/.claude/settings.json`. They fire on specific events:

| Hook matcher | When it fires |
| - | - |
| `permission_prompt` | Claude needs permission before taking an action |
| `idle_prompt` | Claude has finished and is waiting for your next input |
| `auth_success` | Authentication completed successfully |
| `elicitation_dialog` | Claude needs clarification from you |

Example: a macOS notification on idle:

```json
{
  "hooks": {
    "idle_prompt": [
      {
        "command": "osascript -e 'display notification \"Claude is waiting\" with title \"Claude Code\"'"
      }
    ]
  }
}
```

This uses the same hooks system introduced in Chapter 01, scoped to user-level settings so it applies across all your projects.

---

## Use Claude as a unix-style utility

Claude Code can participate in shell pipelines like any other unix tool. This is useful for scripting, CI pipelines, and one-off transformations.

**Pipe input and output**

```bash
cat build-error.txt | claude -p "what is causing this build failure?" > diagnosis.txt
```

**Output format flags**

| Flag | Output |
| - | - |
| `--output-format text` | Plain text (default) |
| `--output-format json` | Structured JSON |
| `--output-format stream-json` | JSON streamed line by line as Claude responds |

**Add Claude to package.json scripts**

```json
{
  "scripts": {
    "explain-build-error": "cat build-error.txt | claude -p 'explain this build error in one paragraph'"
  }
}
```

The `-p` flag (short for `--print`) runs Claude in non-interactive mode: it takes the prompt, executes it, prints the result, and exits. No session is created.

---

## Ask Claude about its capabilities

Claude has built-in access to its own documentation. If you're unsure what it can do or how a feature works, just ask:

```
how do I set up a notification hook for macOS?
what's the difference between a skill and a subagent?
show me how to configure Plan Mode as my default
```

This is faster than searching docs and Claude's answers are grounded in your current version.
