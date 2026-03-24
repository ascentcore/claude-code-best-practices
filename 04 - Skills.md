# What are Skills

*CLAUDE.md holds global conventions; skills hold repeatable workflows.*

Skills are folders of instructions, *scripts*, and *resources* that Claude loads dynamically to improve performance on specialized tasks. Skills teach Claude how to complete specific tasks in a repeatable way, whether that's creating documents with your company's brand guidelines, analyzing data using your organization's specific workflows, or automating personal tasks.

A skill folder contains:

* **SKILL.md** (required) - Instructions in Markdown with YAML frontmatter
* **scripts/** - Executable code (Python, Bash, node, etc.)
* **references/** - Documentation loaded as needed
* **assets/** - Templates, fonts, icons used in output

Think of skills as custom commands for Claude — specific to your project, your stack, your team's way of doing things. Skills are how you stop training Claude from scratch every time. Your team figures out the right way to add an endpoint once — you write it down as a skill — and from that point on, every developer on the team gets the same quality output, every time. It's like encoding your team's best practices directly into Claude."

Skills are Markdown files stored in your `.claude/skills` folder:

```
.claude/
  - skills/
    - your-skill-name/ (use kebab-case, no spaces, no underscores, no capitals, no camelcase)
      - SKILL.md (case-sensitive, no variation accepted SKILL.MD, skill.md)
      - scripts/
        - process_data.py
        - validate.sh
      - references
        - api-guide.md
        - examples/
      - assets
        - report-template.md
```

## Minimal required format

```
---
name: your-skill-name
description: What it does. Use when user asks to [specific phrases]
---
```

## How does Claude Code find and load skills?

Skills are not magic — Claude won't find them on its own. You either tell it where they are, or you list them in CLAUDE.md so it knows they exist. The index approach gives you the best of both worlds — Claude knows your skills are there without paying the token cost of loading them all upfront. Claude Code does not auto-load all files in .claude/skills/. Skills are not automatically discovered — you need to explicitly tell Claude about them. There are three ways to do this:

1. **Reference them directly in your prompt** - The most straightforward way. You tell Claude to use a specific skill by referencing its file path directly:

```
Use the skill in .claude/skills/add-endpoint.md to create a POST /refunds endpoint
```

2.  **Import them in CLAUDE.md** - If you have skills that should always be available in every session, import them in your CLAUDE.md using the @ syntax:

```
# Payments Microservice

## Available Skills
@.claude/skills/add-endpoint.md
@.claude/skills/add-migration.md
@.claude/skills/write-test.md
@.claude/skills/add-celery-task.md
```

Claude loads them at the start of every session and knows they exist. You can then invoke them by name:
```
Use the add-endpoint skill to create a POST /refunds endpoint
```

⚠️ Warning: Importing all your skills into CLAUDE.md means they get loaded every session whether you need them or not — which burns tokens upfront. Only import skills that are genuinely used in most sessions. Leave specialist skills for on-demand referencing.

3. **Create a skills index in CLAUDE.md**- instead of importing the full skill files, you list them in CLAUDE.md as a directory so Claude knows they exist without loading their full content upfront:

```
## Available Skills
The following skills are available in .claude/skills/:
- add-endpoint.md      → Use when creating a new API endpoint
- add-migration.md     → Use when making database schema changes
- write-test.md        → Use when writing unit or integration tests
- add-celery-task.md   → Use when adding a background task
- read-docx.md         → Use when reading content from a Word document

To use a skill, say: "Use the [skill-name] skill to..."
```

Claude knows the skills exist and when to use them, but doesn't load the full content until you invoke one. This is the recommended approach — it saves tokens while keeping skills discoverable.


# Key techniques

## 1. Step-by-step workflow with validation gates

Break a skill into explicit steps where Claude must verify something is true before moving to the next step. Validation gates act as checkpoints — Claude cannot proceed unless the condition is met.

Without gates, Claude completes all steps regardless of whether earlier ones succeeded. Every gate is a moment where Claude stops, checks its own work, and only moves forward when it's confident. You're building quality control directly into the workflow.

**Example — Add API endpoint with validation gates**

```
# Skill: Add API Endpoint

## Steps

### Step 1 — Understand the requirement
- Read the task description carefully
- Identify the HTTP method, route, request body, and expected response
- ⛔ GATE: Do not proceed until you can clearly state what the endpoint 
  does in one sentence. If unclear, ask the user before continuing.

### Step 2 — Check for existing patterns
- Find a similar existing endpoint in /src/api/routers/
- Identify the Pydantic schemas it uses
- Identify the service function it calls
- ⛔ GATE: Do not proceed until you have found an existing endpoint 
  to use as a reference. Never create from scratch without checking first.

### Step 3 — Create the schemas
- Add request and response schemas in /src/schemas/
- Follow the naming convention: [Resource]Request, [Resource]Response
- ⛔ GATE: Run `mypy src/schemas/` and confirm no type errors before proceeding.

### Step 4 — Create the service function
- Add the business logic in /src/services/[resource]_service.py
- ⛔ GATE: Run `pytest tests/unit/ -v` and confirm all existing 
  tests still pass before proceeding.

### Step 5 — Create the route handler
- Add the handler in /src/api/routers/[resource].py
- ⛔ GATE: Run `pytest tests/integration/ -v` and confirm all 
  existing integration tests still pass before proceeding.

### Step 6 — Write tests
- Write integration test for the new endpoint
- ⛔ GATE: Run `pytest tests/integration/test_[resource].py -v` 
  and confirm the new tests pass before marking the task complete.
```

## 2. Templates for common structures

Embed reusable code templates directly inside a skill so Claude generates consistent, correctly structured code every time — not whatever it thinks looks right.

Without templates, Claude infers structure from the codebase. With templates, you guarantee the output matches your team's exact standard. Three developers using Claude without a template will produce three different implementations. With one, everyone gets the same structure — same logging, same error handling, same retry logic.

**Example — Celery task template**

```
# Skill: Add Celery Task

## Task Template
When creating a new Celery task, always use this exact structure:

from src.celery_app import celery_app
from src.services.[domain]_service import [action]
from src.utils.logging import get_logger

logger = get_logger(__name__)

@celery_app.task(
    name="[domain].[task_name]",
    bind=True,
    max_retries=3,
    default_retry_delay=60
)
def [task_name](self, payload: dict) -> dict:
    """
    Brief description of what this task does.

    Args:
        payload: dict containing [describe expected keys]

    Returns:
        dict with result of the operation
    """
    logger.info(
        "Starting task",
        extra={"task": self.name, "payload_keys": list(payload.keys())}
    )

    try:
        result = [action](payload)
        logger.info("Task completed", extra={"task": self.name})
        return result

    except Exception as exc:
        logger.error(
            "Task failed",
            extra={"task": self.name, "error": str(exc)}
        )
        raise self.retry(exc=exc)
```

## 3. Built-in review and improvement suggestions

Instruct Claude to pause after completing a task and critically review its own output — looking for issues, suggesting improvements, and flagging anything the developer should be aware of.

Claude will complete a task and move on unless you tell it to reflect. This is like having Claude do its own code review before handing work back to you — you get the implementation and the critique in one pass. The developer still makes the final call, but Claude surfaces the issues it found so nothing slips through unnoticed.

**Example — Service function with built-in review**

```
# Skill: Write Service Function

## Steps
1. Implement the service function following project conventions
2. Write the unit tests
3. Run pytest and confirm tests pass

## Built-in Review — run after every implementation
After completing the implementation, review your own work and 
report on the following:

### Correctness
- Does the function handle all edge cases?
- Are all expected exceptions raised correctly?
- Is the return type consistent with the schema?

### Code Quality
- Is there any duplicated logic that already exists elsewhere?
- Are there any magic numbers or hardcoded strings that should 
  be constants?
- Is the function doing more than one thing? Should it be split?

### Security
- Is any sensitive data being logged?
- Are all inputs validated before use?
- Could this function be exploited with unexpected input?

### Performance
- Are there any N+1 query risks?
- Should any results be cached?
- Is there a more efficient way to achieve the same result?

## Output format for review
Present your review as:
✅ Looks good: [list of things done well]
⚠️  Suggestions: [list of optional improvements]
🚨 Issues found: [list of things that must be fixed before finishing]
```

## 4. Iterative refinement loops

Design a skill to run in cycles — implement, evaluate, improve — until a defined quality bar is met, rather than producing one output and stopping.

First drafts are rarely perfect. Iterative refinement instructs Claude to treat its first output as a starting point, not a finished product. You define the bar; Claude keeps working until it clears it.

**Example — Database query refinement loop**

```
# Skill: Refine and Optimise Database Query

## Goal
Produce a SQLAlchemy query that is correct, performant, 
and follows project conventions.

## Refinement Loop — repeat until all criteria are met

### Iteration 1 — Write the initial query
- Write a working SQLAlchemy query that produces the correct result
- Run it against the local database and confirm the output is correct

### Iteration 2 — Review for performance
Evaluate the query against these criteria:
- [ ] Are all filtered columns indexed?
- [ ] Is the query using joins efficiently — no unnecessary subqueries?
- [ ] Is pagination applied for queries that could return large result sets?
- [ ] Are only the required columns selected — no SELECT *?

If any criteria are not met — rewrite the query and re-evaluate.

### Iteration 3 — Review for conventions
Evaluate the query against these criteria:
- [ ] Is the query using SQLAlchemy ORM — no raw SQL?
- [ ] Is the query defined as a function in /src/db/queries/?
- [ ] Does the function have a docstring explaining what it returns?
- [ ] Is the return type annotated?

If any criteria are not met — rewrite and re-evaluate.

### Iteration 4 — Final check
- Run the query one more time and confirm the result is correct
- Run pytest to confirm no existing tests are broken
- Report: iterations taken, what changed between iterations, 
  and final state of all criteria checkboxes

## Stop condition
Only mark the task complete when all criteria checkboxes 
are checked across iterations 2 and 3.
```

# Token efficiency

Skills save tokens by making Claude more precise on the first attempt.

| Without a skill | With a skill |
|---|---|
| Claude explores the codebase to figure out your patterns | Claude knows exactly what to do from the start |
| May go down the wrong path and backtrack | Fewer wrong turns, less backtracking |
| Multiple correction loops, each burning tokens | Task gets done in fewer loops |

Three tips to keep skills efficient:

- **Keep skills focused and concise** — a bloated skill with unnecessary detail wastes tokens on every invocation. Write lean, clear steps.
- **Only invoke when relevant** — don't call a skill unless the task actually requires it.
- **Don't duplicate CLAUDE.md** — if a convention is global, it belongs in CLAUDE.md. If it's a specific workflow, it belongs in a skill.

# Example skills

`.claude/skills/write-test.md`

```
# Skill: Write Unit Test

## Steps
1. Identify the function or class to test in /src/services/ or /src/utils/

2. Create or update the test file in /tests/unit/test_[module].py

3. Use existing fixtures from /tests/conftest.py — do not create new ones 
   without confirming

4. Cover these cases:
   - Happy path
   - Edge cases (empty input, boundary values)
   - Expected exceptions and error handling

5. Mock all external dependencies (Stripe, database, Redis) 
   using pytest-mock

6. Run pytest on the specific test file and confirm it passes:
   pytest tests/unit/test_[module].py -v
```

**Invocation:**
```
Use the write-test skill to write unit tests for the refund_service.py
```

`.claude/skills/add-celery-task.md`

```
# Skill: Add Celery Task

## Steps
1. Create the task in /src/tasks/[domain]_tasks.py
   - Decorate with @celery_app.task
   - Always include a task name: @celery_app.task(name="domain.task_name")
   - Use bind=True and self for retry logic

2. Add retry logic for transient failures:
   self.retry(exc=exc, countdown=60, max_retries=3)

3. Never put business logic directly in the task
   — call the relevant service function instead

4. Add a unit test in /tests/unit/test_[domain]_tasks.py
   - Mock the service function
   - Test retry behavior on failure

5. Document the task in /docs/background-tasks.md
```

**Invocation:**

```
Use the add-celery-task skill to create a background task that sends a payment confirmation email after a transaction succeeds
```


# Skills with scripts

When a task requires running code — parsing a file, calling an API, transforming data — bundle the script inside the skill folder alongside the instructions. The skill tells Claude what to do; the script does the heavy lifting.

**Example — Read a Word document**

`.claude/skills/docx/SKILL.md`

```
# Skill: Read DOCX File

## Purpose
Extract and process content from a .docx file using the 
read_docx.py utility script before performing any task 
that involves a Word document.

## Prerequisites
Ensure python-docx is installed:
pip install python-docx

## Steps
1. Use the read_docx.py script located in /scripts/read_docx.py 
   to extract content from the target .docx file:
   python scripts/read_docx.py --file path/to/file.docx

2. Review the extracted content — pay attention to:
   - Section headings and structure
   - Tables and their column headers
   - Any lists or numbered items

3. Confirm you have understood the structure before proceeding 
   with the task

4. If the file has tables, use the --tables flag to extract 
   them separately:
   python scripts/read_docx.py --file path/to/file.docx --tables

5. If the file is large, use the --section flag to extract 
   a specific section by heading name:
   python scripts/read_docx.py --file path/to/file.docx --section "Requirements"

6. Never modify the original .docx file — treat it as read-only input

## Output
The script outputs clean plain text to stdout which Claude can read and process directly.
```

`.claude/skills/docx/scripts/read_docx.py`

```
import argparse
import sys
from docx import Document
from docx.oxml.ns import qn


def extract_full_text(doc: Document) -> str:
    """Extract all text from the document preserving structure."""
    lines = []

    for para in doc.paragraphs:
        if para.style.name.startswith("Heading"):
            level = para.style.name.split(" ")[-1]
            lines.append(f"\n{'#' * int(level)} {para.text}")
        elif para.text.strip():
            lines.append(para.text)

    return "\n".join(lines)


def extract_tables(doc: Document) -> str:
    """Extract all tables from the document."""
    output = []

    for i, table in enumerate(doc.tables):
        output.append(f"\n--- Table {i + 1} ---")
        for row in table.rows:
            cells = [cell.text.strip() for cell in row.cells]
            output.append(" | ".join(cells))

    return "\n".join(output) if output else "No tables found."


def extract_section(doc: Document, section_name: str) -> str:
    """Extract content under a specific heading."""
    lines = []
    capture = False

    for para in doc.paragraphs:
        if para.style.name.startswith("Heading"):
            if para.text.strip().lower() == section_name.strip().lower():
                capture = True
                lines.append(f"\n## {para.text}")
                continue
            elif capture:
                # Stop when we hit the next heading at same or higher level
                break

        if capture and para.text.strip():
            lines.append(para.text)

    return "\n".join(lines) if lines else f"Section '{section_name}' not found."


def main():
    parser = argparse.ArgumentParser(
        description="Extract content from a .docx file"
    )
    parser.add_argument(
        "--file",
        required=True,
        help="Path to the .docx file"
    )
    parser.add_argument(
        "--tables",
        action="store_true",
        help="Extract tables only"
    )
    parser.add_argument(
        "--section",
        type=str,
        help="Extract a specific section by heading name"
    )

    args = parser.parse_args()

    try:
        doc = Document(args.file)
    except Exception as e:
        print(f"Error reading file: {e}", file=sys.stderr)
        sys.exit(1)

    if args.tables:
        print(extract_tables(doc))
    elif args.section:
        print(extract_section(doc, args.section))
    else:
        print(extract_full_text(doc))


if __name__ == "__main__":
    main()
```

**Example invocation**

```
Use the read-docx skill to read docs/payment-requirements.docx and then create Pydantic schemas based on the data models described in the Requirements section.
```

Claude will:
* Run the script with `--section "Requirements"`
* Read the extracted content
* Map the data models to Pydantic schemas
* Write the schemas following your project conventions