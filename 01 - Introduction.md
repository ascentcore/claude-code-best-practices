# Claude Code

 Claude Code is an agentic assistant that runs in your **terminal**. While it excels at coding, it can help with anything you can do from the command line: writing docs, running builds, searching files, researching topics, and more.

# How Claude Code works

When you prompt Claude Code with a task, it works through three phases (but not always executes all):
1. Gather context - reading files, understanding structure, and figuring out what's relevant to your task before touching anything.
2. Take action - writing or editing code, running commands, installing dependencies, whatever the task requires.
3. Verify results - running tests, reading output, and course-correcting if something didn't land as expected.

The loop adapts to what you ask:
 - A question about your codebase might only need context gathering. 
 - A bug fix cycles through all three phases repeatedly. 
 - A refactor might involve extensive verification. 

Claude decides what each step requires based on what it learned from the previous step, chaining dozens of actions together and course-correcting along the way.

The agentic loop is powered by two components:
 - models: the LLM models that reason
   * **Haiku** - Best for fast, lightweight tasks where speed and cost matter most: quick lookups, simple edits, autocomplete-style work.
   * **Sonnet** (default) - The everyday workhorse. Best for most real-world coding tasks — solid reasoning, good speed, strong code quality. This is what Claude Code uses by default.
   * **Opus** - Best for the hard stuff: complex architecture decisions, deep debugging, multi-step reasoning across a large codebase. Slower and more expensive, but worth it when the problem is genuinely difficult.
 - tools: what make Claude Code agentic. Without tools, Claude can only respond with text. With tools, Claude can act: read your code, edit files, run commands, search the web, and interact with external services. Each tool use returns information that feeds back into the loop, informing Claude’s next decision.
   * **File operations** - Read files, edit code, create new files, rename and reorganize
   * **Search** - Find files by pattern, search content with regex, explore codebases
   * **Execution** - Run shell commands, start servers, run tests, use git
   * **Web** - Search the web, fetch documentation, look up error messages
   * **Code intelligence** - See type errors and warnings after edits, jump to definitions, find references (requires code intelligence plugins)


## Cost
Claude Code is agentic — meaning it doesn't just answer once, it loops. It gathers context, takes action, verifies, and may loop back again. Every one of those steps **costs tokens**. If you're running Opus on a long agentic task across a large codebase, you're not paying for one response — you're paying for **every** read, **every** reasoning step, **every** verification cycle. That adds up fast.

*The model you pick doesn't just affect quality — it affects how fast you burn through your token budget. Match the model to the complexity of the task, not to how important the task feels.*

Token consumption by model
- **Haiku** — Light on tokens. It's efficient and gets to the point. Great for tasks where you don't need deep reasoning — won't drain your budget fast.
- **Sonnet** — Moderate token usage. It thinks a bit more thoroughly, so responses are richer and slightly longer. The default for good reason — balanced cost for balanced output.
- **Opus** — Heavy token consumption. It reasons deeply, considers more angles, and produces detailed responses. That thoroughness comes at a cost — it can burn through your token budget significantly faster than the others.

Practical advice:

1. Start with Sonnet — it handles the vast majority of tasks well and won't surprise you on cost.
2. Drop to Haiku for repetitive or simple tasks — linting fixes, renaming, small edits.
3. Reach for Opus intentionally — when you're stuck, when the problem is genuinely complex, or when getting it right matters more than getting it cheap.

**Be especially careful with Opus on large codebases — the context-gathering phase alone can consume a significant amount of tokens before Claude even starts acting.**

## What Claude Can Access

When you run claude in a directory, Claude Code gains access to:
- **Your project**. Files in your directory and subdirectories, plus files elsewhere with your permission.
 - **Your terminal**. Any command you could run: build tools, git, package managers, system utilities, scripts. If you can do it from the command line, Claude can too.
 - **Your git state**. Current branch, uncommitted changes, and recent commit history.
 - **Your CLAUDE.md**. A markdown file where you store project-specific instructions, conventions, and context that Claude should know every session.
 - **Auto memory**. Learnings Claude saves automatically as you work, like project patterns and your preferences. The first 200 lines of MEMORY.md are loaded at the start of each session.
 - **Extensions you configure**. MCP servers for external services, skills for workflows, subagents for delegated work, and Claude in Chrome for browser interaction.

## Context Window

Claude’s context window holds your conversation history, file contents, command outputs, CLAUDE.md, loaded skills, and system instructions. As you work, context fills up. Claude compacts automatically, but instructions from early in the conversation can get lost. Put persistent rules in CLAUDE.md, and run /context to see what’s using space.
​

Sample `/context` output
```
Context Usage
     ⛁ ⛁ ⛁ ⛁ ⛁ ⛁ ⛁ ⛀ ⛀ ⛀   claude-sonnet-4-6 · 16k/200k tokens (8%)              
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶                                                      
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   Estimated usage by category
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ System prompt: 6k tokens (3.0%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ System tools: 8.9k tokens (4.5%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ Custom agents: 386 tokens (0.2%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ Skills: 410 tokens (0.2%)
     ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶ ⛶   ⛁ Messages: 8 tokens (0.0%)
     ⛶ ⛶ ⛶ ⛝ ⛝ ⛝ ⛝ ⛝ ⛝ ⛝   ⛶ Free space: 151k (75.6%)
     ⛝ ⛝ ⛝ ⛝ ⛝ ⛝ ⛝ ⛝ ⛝ ⛝   ⛝ Autocompact buffer: 33k tokens (16.5%)
```

Claude Code manages context automatically as you approach the limit. It clears older tool outputs first, then summarizes the conversation if needed. Your requests and key code snippets are preserved; detailed instructions from early in the conversation may be lost. Put persistent rules in CLAUDE.md rather than relying on conversation history.

To control what’s preserved during compaction, add a “Compact Instructions” section to CLAUDE.md or run `/compact` with a focus (like /compact focus on the API changes).

## Manage context with skills and subagents

Beyond compaction, you can use other features to control what loads into context.

- **Skills** load on demand. Claude sees skill descriptions at session start, but the full content only loads when a skill is used.
- **Subagents** get their own fresh context, completely separate from your main conversation. Their work doesn’t bloat your context. When done, they return a summary. This isolation is why subagents help with long sessions.

### Context costs

Every feature you add consumes some of Claude’s context. Too much can fill up your context window, but it can also add noise that makes Claude less effective; skills may not trigger correctly, or Claude may lose track of your conventions. Understanding these trade-offs helps you build an effective setup.

| Feature | Definition | When | What | Context Cost |
| - | - | - | - | - |
| `CLAUDE.md` | This is Claude Code's memory. It's a markdown file you place in your project where you define how Claude should behave — coding conventions, architecture rules, things it should always or never do. Think of it as the briefing document Claude reads before starting any task. The better you write it, the less you have to repeat yourself. | Session start | Full content of all CLAUDE.md files (managed, user, and project levels).  | Every request |
| Skills | Skills are reusable, pre-built instructions that extend what Claude Code can do. Instead of re-explaining how to handle a specific workflow every time, you package it once as a skill and invoke it when needed. Great for team-wide consistency — everyone uses the same playbook. | Session start + when used | Descriptions at start, full content when used | By default, skill descriptions load at session start so Claude can decide when to use them. Set disable-model-invocation: true in a skill’s frontmatter to hide it from Claude entirely until you invoke it manually. This reduces context cost to zero for skills you only trigger yourself.
| MCP Servers | MCP stands for Model Context Protocol. It's how Claude Code connects to external tools and services — think databases, APIs, internal systems. Instead of copy-pasting context into your prompt, MCP lets Claude reach out and pull what it needs directly. It turns Claude Code from a coding assistant into something that can interact with your actual environment. |  Session start | All tool definitions and schemas | Every request |
| Subagents | When a task is too big or too complex for one agent to handle linearly, Claude Code can spin up subagents — essentially delegating parts of the work to parallel workers. Each subagent handles a slice of the problem, and the results come back together. It's how Claude Code scales up to larger, multi-step tasks without losing track of the bigger picture. | When spawned | Fresh context with specified skills | Isolated from the main session |
| Hooks | Hooks let you inject your own logic into Claude Code's workflow at specific moments — before it takes an action, after it runs a command, when it finishes a task. Think of them as event listeners for Claude's behavior. They're powerful for enforcing guardrails, logging, or triggering automated steps without breaking Claude's flow. | On trigger | Nothing | Zero, unless hook returns additional context |

# Ask Claude for Help

Claude Code can teach you how to use it. Ask questions like “how do I set up hooks?” or “what’s the best way to structure my CLAUDE.md?” and Claude will explain.

Built-in commands also guide you through setup:
 * `/init` walks you through creating a CLAUDE.md for your project
 * `/agents` helps you configure custom subagents
 * `/doctor` diagnoses common issues with your installation
​
## Interrupt and steer

You can interrupt Claude at any point. If it’s going down the wrong path, just type your correction and press Enter. Claude will stop what it’s doing and adjust its approach based on your input. You don’t have to wait for it to finish or start over.

## Be specific

The more precise your initial prompt, the fewer corrections you’ll need. Reference specific files, mention constraints, and point to example patterns. Vague prompts work, but you’ll spend more time steering. Specific prompts like the one above often succeed on the first attempt.

```
Update the split the /src/apis.py into multiple api files that handle payments, auth, workflows 
```

##  Give Claude something to verify against

Claude performs better when it can check its own work. Include test cases, paste screenshots of expected UI, or define the output you want. For visual work, paste a screenshot of the design and ask Claude to compare its implementation against it.

```
Implement validateEmail. Test cases: 'user@example.com' → true,
'invalid' → false, 'user@.com' → false. Run the tests after.
```

## Explore before implementing

For complex problems, separate research from coding. Use plan mode `(Shift+Tab twice)` to analyze the codebase first:

One of the most important habits to build when working with Claude Code is telling it to explore before it does anything. By default, Claude Code wants to be helpful, which means it can jump into making changes before it fully understands the codebase. Telling it to explore first forces it to slow down, read the relevant code, understand the structure, and come back to you with a plan before touching anything.

Without this, Claude can make changes that are technically correct in isolation but wrong in context — using the wrong pattern, missing an existing utility, or solving the problem in a way that clashes with how the rest of the codebase is built.

Do
```
Explore the codebase and understand how form validation is currently handled, then propose an approach for adding email validation to the registration form. Don't make any changes yet.
```

Instead
```
Add email validation to the registration form.
```

Once you approve the approach, you follow up with:
```
Looks good, go ahead and implement it.
```

