# mcp-token-optimizer — Claude Project Context

**Type:** FastMCP Server
**Transport:** stdio
**Python:** 3.8+

---

## What This Server Does

Context optimization delivering 60-85% token reduction for Claude Code sessions. Provides AST-based code navigation (read only the function you need), pre-execution tool optimization, context deduplication, and detailed optimization metrics tracking.

---

## Entry Point

```
server.py
```

Run via `python server.py` — communicates over stdio using the MCP protocol.

---

## Available Tools

- `optimize_tool_call` — Optimize a pending tool call to reduce token usage
- `ast_navigate_code` — Navigate to specific function/class without reading full file
- `smart_read_analyze` — Analyze what to read from a file given the current task
- `deduplicate_context` — Remove duplicate content from accumulated context
- `dedup_estimate` — Estimate deduplication savings before running
- `context_budget_status` — Get current context token usage vs budget
- `get_optimization_stats` — Aggregate optimization metrics across current session
- `log_optimization` — Log an optimization event for metrics
- `optimize_read_params` — Suggest optimal offset/limit params for a Read call
- `optimize_grep_params` — Suggest optimal Grep params to minimize results

---

## Shared Utilities (in this repo)

- `base/` — Shared MCP infrastructure package (response builder, decorators, persistence, clients)
- `mcp_errors.py` — Structured error response helpers
- `input_validator.py` — Null-byte strip, length limits, prompt injection detection
- `rate_limiter.py` — Token bucket rate limiter (enable via ENABLE_RATE_LIMITING=1)

---

## Environment Variables

- `CLAUDE_TOKEN_BUDGET` — Max context tokens before compression (default: 150000)
- `CLAUDE_OPTIMIZATION_LOG` — Path to optimization JSONL log

---

## Development

### Running locally

```bash
# Install deps
pip install -r requirements.txt

# Run the MCP server (stdio mode)
python server.py
```

### Testing a tool call manually

```python
import subprocess, json

proc = subprocess.Popen(
    ["python", "server.py"],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
)
# Send MCP initialize + tool call via stdin
```

### File structure

```
mcp-token-optimizer/
+-- server.py          # Main FastMCP server (entry point)
+-- base/              # Shared base package (response, decorators, persistence, clients)
+-- mcp_errors.py      # Error helpers
+-- input_validator.py # Input validation
+-- rate_limiter.py    # Rate limiting
+-- requirements.txt
+-- .gitignore
+-- README.md
+-- CLAUDE.md
```

---

## Key Rules

1. Do NOT edit `base/` directly — it is a copy from `mcp-base` repo
2. To update shared utilities, edit in `mcp-base` and re-copy
3. Keep `server.py` as the single entry point
4. All tool handlers must use `@mcp_tool_handler` decorator for consistent error handling
5. All responses must use `success()` / `error()` / `MCPResponse` builder from `base.response`

---

**Last Updated:** 2026-03-31
