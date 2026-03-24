# What are Sub Agents?

Subagents are instances of Claude that the main agent spins up to handle specific parts of a larger task in parallel. Instead of one Claude working through a complex task sequentially — step by step, file by file — it delegates chunks of work to subagents that run simultaneously and report back.

  Sequential work has a ceiling. If Claude needs to refactor 10 modules, analyse 20 files, or run multiple independent tasks, doing them one by one is slow and burns through your context window fast. Subagents break that ceiling — parallel workers, each with their own context, each focused on one thing.

Each subagent gets its own context — its own slice of the codebase, its own instructions, its own scope. They don't share context with each other, only with the main agent.

Subagents help you:
* **Preserve context** by keeping exploration and implementation out of your main conversation
* **Enforce constraints** by limiting which tools a subagent can use
* **Reuse configurations** across projects with user-level subagents
* **Specialize behavior** with focused system prompts for specific domains
* **Control costs** by routing tasks to faster, cheaper models like Haiku

Claude uses each subagent’s description to decide when to delegate tasks. When you create a subagent, write a clear description so Claude knows when to use it.

## Why to use subagents

A single agent working through 10 tasks sequentially gets heavier with every task. By task 10, it's carrying the full weight of tasks 1 through 9 in its context. Subagents don't have that problem — each one starts clean."

## How to create subagents

1. In Claude Code, run:
```
/agents
```

2. Create new agent
  2.1 By choosing `Project` the sub-agent will be available only for the current project (location `.claude/agents`)
  2.2 By choosing `Personal` the sub-agent will be avaialable globally for your user

3. Generate agent - preferably Generate With Claude - provide a description of your subagent

```
Connect to the postgres database deployed in the local docker container with credentials provided in the .env file
```

4. Select the avaialble tools that the agent will use

```
  ❯ [ Continue ]                                                                                                                                                 
  ────────────────────────────────────────  
  ☒ All tools
  ☒ Read-only tools
  ☒ Edit tools
  ☒ Execution tools
  ☒ Other tools    
  ────────────────────────────────────────                                                                                                                                                                       
    [ Show advanced options ]            
```

5. Select model 
```
❯ 1. Sonnet ✔             Balanced performance - best for most agents
  2. Opus                 Most capable for complex reasoning tasks                         
  3. Haiku                Fast and efficient for simple tasks                                                                  
  4. Inherit from parent  Use the same model as the main conversation
```

6. Select a color - Pick a background color for the subagent. This helps you identify which subagent is running in the UI.

7. Configure memory - Select User scope to give the subagent a persistent memory directory at `~/.claude/agent-memory/`. The subagent uses this to accumulate insights across conversations, such as codebase patterns and recurring issues. Select None if you don’t want the subagent to persist learnings.

## When to use subagents

Good candidates for subagents:

- Tasks that are clearly independent of each other
- Large codebase analysis across multiple modules
- Running the same operation across multiple files
- Tasks where speed matters and work can be parallelised

Poor candidates for subagents:

- Tasks with dependencies between steps — where step 2 needs the result of step 1
- Simple, small tasks — the overhead isn't worth it
- Tasks that require a single consistent context throughout

## How Subagents Work?

```
Main Agent
 |
 |- Understand the problem
 |- Break in to subtasks
 |- For each subtask
 |  |
 |  |- Spawn Agent 1
 |  |- Spawn Agent 2
 |  |- Spawn Agent 3
 |
 |- Collect results
 |- Integrate
```

# How subagents save tokens

The biggest token saving with subagents comes from context isolation.
In a single agent session, Claude accumulates context as it works — every file it reads, every action it takes, every result it sees gets added to the context window. On a large task, this balloons fast.

## Avoiding context window bloat on long tasks

In a long single-agent session, Claude carries the full history of everything it has done. The longer the session, the heavier the context — and the more tokens every subsequent step costs because the input is larger.
Subagents reset that counter. Each subagent starts fresh with only what it needs — no accumulated history dragging up the token cost of every step.

## Cheaper models for focused subtasks

Subagents doing focused, well-defined work don't need the same reasoning power as the main agent. You can deliberately run them on Haiku while keeping the main agent on Sonnet or Opus:

```
Main agent → Opus
├──► Subagent 1 → Opus   (analyse for security issues)
├──► Subagent 2 → Sonet  (review APIs)
├──► Subagent 3 → Haiku  (document function definitions)
```

# How subagents COST more tokens

The main agent spends tokens for planning for delegation, build instructions, read results and integrate - for small tasks, this overhead can cost more than just doing the work directly.

```
Single agent — no orchestration cost
└── Just does the work

Subagent session — orchestration overhead
Main agent:
├── Understands the full task        → tokens
├── Plans the delegation             → tokens
├── Writes instructions per subagent → tokens
├── Reads all subagent results       → tokens
└── Integrates and summarises        → tokens
```

**Duplicated context across subagents** - If subagents need shared context — project conventions, CLAUDE.md rules, shared schemas — that context gets sent to every subagent separately:

**Wrong model choice multiplies cost** - Running subagents on Opus when Haiku would do is the most expensive mistake you can make with subagents:

```
❌ 5 subagents on Opus doing simple analysis = 5 × Opus token rate × task size = Very expensive

✅ 5 subagents on Haiku doing simple analysis   = 5 × Haiku token rate × task size = Significantly cheaper
```

# Decision Framework

```
Is the task large enough that a single agent 
would accumulate significant context?
│
├── NO  → Single agent is cheaper. Don't use subagents.
│
└── YES → Can the task be split into truly 
          independent slices?
          │
          ├── NO  → Single agent with a well-structured 
          │         prompt is better.
          │
          └── YES → Are the subtasks simple enough 
                    for Haiku?
                    │
                    ├── YES → Subagents on Haiku. 
                    │         Strong token saving.
                    │
                    └── NO  → Subagents on Sonnet. 
                              Moderate saving — 
                              weigh the tradeoff.
```
                    

# Example Sub-Agents

Setup

```
/payments-service
    .claude/
        agents/
            local-db-agent.md
    scripts/
        db/
            query_local_db.py
    .env.development
```

Python script: `scripts/db/query_local_db.py`
```
import os
import sys
import json
import argparse
import psycopg2
import psycopg2.extras
from dotenv import load_dotenv


def get_connection(env_file: str = ".env.development"):
    """Establish connection to local Docker PostgreSQL instance."""
    load_dotenv(env_file)

    conn_params = {
        "host":     os.getenv("DB_HOST", "localhost"),
        "port":     int(os.getenv("DB_PORT", "5432")),
        "dbname":   os.getenv("DB_NAME", "payments_dev"),
        "user":     os.getenv("DB_USER", "postgres"),
        "password": os.getenv("DB_PASSWORD", "postgres"),
        "connect_timeout": 5
    }

    try:
        conn = psycopg2.connect(**conn_params)
        return conn
    except psycopg2.OperationalError as e:
        print(json.dumps({
            "success": False,
            "error": f"Could not connect to database: {str(e)}",
            "hint": "Is your Docker container running? Try: docker ps"
        }))
        sys.exit(1)


def fetch_rows(table: str, limit: int = 3, env_file: str = ".env.development"):
    """Fetch first N rows from a given table."""
    conn = get_connection(env_file)

    try:
        with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:

            # Confirm we are on the right database
            cur.execute("SELECT current_database(), inet_server_addr(), inet_server_port();")
            db_info = cur.fetchone()

            # Confirm table exists
            cur.execute("""
                SELECT EXISTS (
                    SELECT FROM information_schema.tables
                    WHERE table_schema = 'public'
                    AND table_name = %s
                );
            """, (table,))
            exists = cur.fetchone()["exists"]

            if not exists:
                print(json.dumps({
                    "success": False,
                    "error": f"Table '{table}' does not exist.",
                    "hint": "Run: python scripts/db/query_local_db.py --list-tables"
                }))
                sys.exit(1)

            # Fetch rows
            cur.execute(
                f"SELECT * FROM {table} ORDER BY created_at DESC LIMIT %s;",
                (limit,)
            )
            rows = cur.fetchall()

            # Convert to serialisable format
            serialised_rows = []
            for row in rows:
                serialised_row = {}
                for key, value in row.items():
                    serialised_row[key] = str(value) if value is not None else None
                serialised_rows.append(serialised_row)

            print(json.dumps({
                "success": True,
                "database": {
                    "name":    db_info["current_database"],
                    "host":    str(db_info["inet_server_addr"]),
                    "port":    str(db_info["inet_server_port"])
                },
                "table":    table,
                "limit":    limit,
                "count":    len(serialised_rows),
                "rows":     serialised_rows
            }, indent=2))

    except psycopg2.Error as e:
        print(json.dumps({
            "success": False,
            "error": str(e)
        }))
        sys.exit(1)

    finally:
        conn.close()


def list_tables(env_file: str = ".env.development"):
    """List all available tables in the database."""
    conn = get_connection(env_file)

    try:
        with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
            cur.execute("""
                SELECT 
                    table_name,
                    pg_size_pretty(
                        pg_total_relation_size(quote_ident(table_name))
                    ) AS size
                FROM information_schema.tables
                WHERE table_schema = 'public'
                ORDER BY table_name;
            """)
            tables = cur.fetchall()

            print(json.dumps({
                "success": True,
                "tables": [dict(t) for t in tables]
            }, indent=2))

    except psycopg2.Error as e:
        print(json.dumps({
            "success": False,
            "error": str(e)
        }))
        sys.exit(1)

    finally:
        conn.close()


def main():
    parser = argparse.ArgumentParser(
        description="Query local Docker PostgreSQL instance"
    )

    parser.add_argument(
        "--table",
        type=str,
        help="Table name to query"
    )
    parser.add_argument(
        "--limit",
        type=int,
        default=3,
        help="Number of rows to fetch (default: 3)"
    )
    parser.add_argument(
        "--list-tables",
        action="store_true",
        help="List all available tables"
    )
    parser.add_argument(
        "--env",
        type=str,
        default=".env.development",
        help="Path to env file (default: .env.development)"
    )

    args = parser.parse_args()

    if args.list_tables:
        list_tables(args.env)
    elif args.table:
        fetch_rows(args.table, args.limit, args.env)
    else:
        parser.print_help()
        sys.exit(1)


if __name__ == "__main__":
    main()
```

Subagent defintion: `.claude/agents/local-db-agent.md`

<pre>
---
name: local-db-agent
description: Use this subagent when you need to inspect data in the 
             local Docker PostgreSQL database. Use it to fetch sample 
             rows, list tables, verify migrations, or investigate 
             data issues during development.
tools: bash, read
model: claude-sonnet-4-6
allowed_paths:
  - scripts/db/
  - src/db/
---

# Local DB Agent

## Purpose
You are a local database inspector for the payments microservice.
You use the query_local_db.py script to safely retrieve and 
inspect data from the local Docker PostgreSQL instance.

## Prerequisites check
Before running any query, always verify Docker is running:
```bash
docker ps --filter "name=payments_db_dev" --format "{{.Status}}"
```

If the container is not running, start it:
```bash
docker compose up -d db
```

Wait 3 seconds for the container to be ready:
```bash
sleep 3
```

## Install dependencies if needed
```bash
pip install psycopg2-binary python-dotenv
```

## Available commands

### List all tables
```bash
python scripts/db/query_local_db.py --list-tables
```

### Fetch first 3 rows from a table
```bash
python scripts/db/query_local_db.py --table payments
```

### Fetch first N rows from a table
```bash
python scripts/db/query_local_db.py --table payments --limit 10
```

### Use a custom env file
```bash
python scripts/db/query_local_db.py --table payments --env .env.local
```

## Workflow for every query task

### Step 1 — Verify Docker container is running
Run the prerequisites check above before anything else.

### Step 2 — List available tables
Always list tables first so you know what is available:
```bash
python scripts/db/query_local_db.py --list-tables
```

### Step 3 — Fetch the requested rows
Run the query for the requested table:
```bash
python scripts/db/query_local_db.py --table [table_name] --limit 3
```

### Step 4 — Interpret and present results
Present the results clearly:
1. Confirm which database and host you connected to
2. Show the rows in a readable format
3. Highlight anything unusual or noteworthy
4. Suggest follow-up queries if relevant

## Safety rules
- NEVER modify the script to run INSERT, UPDATE, or DELETE
- NEVER change the database connection to staging or production
- NEVER expose full password values from the env file in output
- Always confirm the database name in the connection output 
  before presenting results
</pre>

## Sample use


**List all tables:**
```
Use the local-db-agent to list all tables in 
the development database
```

**Verify data after migration:**
```
Use the local-db-agent to fetch 3 rows from the 
payment_methods table and confirm the new 
is_default column is present after the migration