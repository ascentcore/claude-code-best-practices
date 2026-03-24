# What are Hooks?

Hooks are user-defined shell commands that execute automatically at specific points in Claude Code's workflow. They let you inject your own logic into Claude's execution lifecycle, before it runs a command, after it edits a file, when a tool is called, or when a session ends.

## Lifecycle

```
Claude receives task
        │
        ▼
┌─────────────────┐
│   PreToolCall   │ ← Hook fires BEFORE Claude runs a tool
└─────────────────┘
        │
        ▼
   Tool executes
        │
        ▼
┌─────────────────┐
│  PostToolCall   │ ← Hook fires AFTER a tool completes
└─────────────────┘
        │
        ▼
┌─────────────────┐
│   Notification  │ ← Hook fires when Claude sends a notification
└─────────────────┘
        │
        ▼
┌─────────────────┐
│      Stop       │ ← Hook fires when Claude finishes the session
└─────────────────┘
```

Without hooks, Claude Code operates in its own bubble — you see the results but you have no programmatic control over what happens during execution. Hooks give you that control:

* **Enforce guardrails** — stop Claude before it does something dangerous
Automate side effects — trigger actions when Claude does something
* **Add observability** — log everything Claude does for audit purposes
* **Integrate with existing tooling** — connect Claude's actions to your CI, monitoring, or alerting systems

# Define and Configure 

Hooks are defined in `.claude/settings.json`

```
{
  "hooks": {
    "PreToolCall": [
      {
        "matcher": "bash",
        "hooks": [
          {
            "type": "command",
            "command": "scripts/hooks/pre_bash_check.sh"
          }
        ]
      }
    ],
    "PostToolCall": [
      {
        "matcher": "write_file",
        "hooks": [
          {
            "type": "command",
            "command": "scripts/hooks/post_write_check.sh"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "scripts/hooks/session_end.sh"
          }
        ]
      }
    ]
  }
}
```

Claude passes context to your hook via stdin as JSON:

```
{
  "tool": "bash",
  "input": {
    "command": "alembic upgrade head"
  },
  "session_id": "abc123",
  "working_directory": "/payments-service"
}
```

The Hook controls what happens next via its exit code:

* **`0`** - Allow - Claude proceeds normally
* **`1`** - Block - Claude is stopped
* **`2`** - Warn - Claude proceeds but message is shown as warning

# Examples

## Block Dangerous Commands

Claude might run destructive commands like dropping tables, deleting files, or modifying production config.

`scripts/hooks/pre_bash_check.sh`


```
#!/bin/bash

# Read the tool input from stdin
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(data.get('input', {}).get('command', ''))
")

# Block dangerous database commands
DANGEROUS_PATTERNS=(
    "DROP TABLE"
    "DROP DATABASE"
    "TRUNCATE"
    "DELETE FROM"
    "alembic downgrade"
    "rm -rf"
    "DROP SCHEMA"
)

for pattern in "${DANGEROUS_PATTERNS[@]}"; do
    if echo "$COMMAND" | grep -qi "$pattern"; then
        echo "🚨 BLOCKED: Dangerous command detected: '$pattern'" >&2
        echo "Command: $COMMAND" >&2
        echo "Please confirm with the user before running this command." >&2
        exit 1
    fi
done

# Block any command targeting production
if echo "$COMMAND" | grep -qi "production\|prod_\|DATABASE_PROD"; then
    echo "🚨 BLOCKED: Command appears to target production environment." >&2
    echo "Command: $COMMAND" >&2
    exit 1
fi

exit 0
```

### Hook config

```
{
  "hooks": {
    "PreToolCall": [
      {
        "matcher": "bash",
        "hooks": [
          {
            "type": "command",
            "command": "scripts/hooks/pre_bash_check.sh"
          }
        ]
      }
    ]
  }
}
```

## Run Tests automatically when session ends

Claude finishes a task and declares it done — but did it actually run the tests? This hook enforces it automatically at the end of every session.

`scripts/hooks/session_end_tests.sh`

```
#!/bin/bash

echo "Running test suite before session close..."

# Run pytest
pytest --tb=short -q
TEST_EXIT=$?

if [ $TEST_EXIT -ne 0 ]; then
    echo "🚨 Tests are failing at end of session." >&2
    echo "Claude should not have marked this task complete." >&2
    echo "Review failing tests before closing." >&2
    exit 2  # Warn — session still ends but developer is notified
fi

echo "✅ All tests passing. Session complete."
exit 0
```

### Hook Config

```
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "scripts/hooks/session_end_tests.sh"
          }
        ]
      }
    ]
  }
}
```

