# mcp-token-optimizer

![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue)
![License MIT](https://img.shields.io/badge/License-MIT-green)
![Part of claude-workflow-engine](https://img.shields.io/badge/Part%20of-claude--workflow--engine-orange)

An MCP server that intercepts and optimizes Claude Code tool calls before they execute, delivering **60-85% overall token reduction** through four complementary strategies: pre-execution tool call interception with automatic parameter tuning, AST-based code navigation that returns class/method structure instead of raw file content (80-95% savings on code exploration), smart file analysis that selects the right read strategy based on file size and type, and fingerprint-based context deduplication that removes repeated content across SRS, README, and CLAUDE.md before it enters the context window.

---

## Features

- **Pre-execution interceptor** — rewrites Read, Grep, Glob, Bash, Edit, and Write parameters before the tool runs; enforces `head_limit`, `output_mode`, `offset`/`limit`, and directory restrictions automatically
- **AST code navigation** — extracts package, imports, classes, interfaces, and method signatures from Python, Java, TypeScript, and JavaScript files without reading full content
- **Smart read strategy** — classifies files into small / medium / large / very_large tiers and returns the optimal `offset`/`limit` combination or redirects to Grep/AST
- **Context deduplication** — compares SRS, README, and CLAUDE.md line-by-line using MD5 fingerprints; applies deduplication only when savings exceed the 20% threshold
- **Deduplication dry-run** — estimates savings ratio before committing, so you can decide whether to apply
- **Context budget monitor** — tracks total `~/.claude/memory/` size against a 200 KB budget; alerts at 85% utilization
- **Optimization metrics** — persists every intercepted call to a JSONL log; provides per-day counts, optimization rate, and total token savings
- **Manual event logging** — structured log entry endpoint for external callers to record optimization events
- **Convenience wrappers** — `optimize_read_params` and `optimize_grep_params` as lightweight single-purpose helpers for the two most frequently called tools

---

## Tool Reference

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `optimize_tool_call` | Intercept and rewrite any tool call before execution; returns optimized params + suggestions + savings estimate | `tool_name` (Read/Grep/Glob/Bash/Edit/Write), `params` (JSON string of original params) |
| `ast_navigate_code` | Parse a code file and return structure (classes, methods, imports) without reading the full file; 80-95% token savings | `file_path` (.java/.py/.ts/.tsx/.js), `show_methods` (bool, default false) |
| `smart_read_analyze` | Analyze a file and return optimal Read strategy with recommended `offset`/`limit` values | `file_path` |
| `deduplicate_context` | Remove duplicate lines across SRS, README, and CLAUDE.md using fingerprint hashing; only applies when savings > 20% | `contexts` (JSON string with keys `srs`, `readme`, `claude_md`) |
| `dedup_estimate` | Estimate deduplication savings without modifying content; returns `savings_ratio` and `would_apply` flag | `contexts` (JSON string with keys `srs`, `readme`, `claude_md`) |
| `context_budget_status` | Check total `~/.claude/memory/` usage against 200 KB budget; alerts at 85% | none |
| `get_optimization_stats` | Read JSONL log and return total calls, optimization rate, total token savings, and per-tool breakdown | `date` (YYYY-MM-DD, default today) |
| `log_optimization` | Append a structured optimization event to the JSONL log | `tool`, `optimized` (bool), `token_savings` (int), `details` |
| `optimize_read_params` | Convenience wrapper — return recommended `offset`/`limit` for a specific file based on size and access count | `file_path`, `offset` (int, -1 = not set), `limit` (int, -1 = not set) |
| `optimize_grep_params` | Convenience wrapper — return optimized Grep params with `head_limit` and `output_mode` enforced | `pattern`, `path`, `head_limit` (int, -1 = not set), `output_mode` |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/techdeveloper-org/mcp-token-optimizer.git
cd mcp-token-optimizer
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

The server depends on `mcp` (FastMCP) and the shared `base/` package included in the repository. No additional install step is required for `base/`.

### 3. Register in Claude Code settings.json

Add the server entry to `~/.claude/settings.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "token-optimizer": {
      "command": "python",
      "args": [
        "C:/path/to/mcp-token-optimizer/server.py"
      ],
      "env": {}
    }
  }
}
```

Replace `C:/path/to/mcp-token-optimizer/server.py` with the absolute path on your machine. On Linux/macOS use forward slashes; on Windows the path must be absolute.

### 4. Verify startup

Restart Claude Code. The server registers as `token-optimizer` and is available immediately as MCP tools.

---

## Configuration

The server reads its paths from the shared `utils/path_resolver` utility:

| Variable | Default | Description |
|----------|---------|-------------|
| `CLAUDE_MEMORY_DIR` | Platform-specific `~/.claude/memory/` | Root directory for session logs and optimization log; resolved by `utils/path_resolver.py` |

The optimization log is written to `$CLAUDE_MEMORY_DIR/logs/tool-optimization.jsonl`. The file is created automatically on first use.

The context budget ceiling is hardcoded at **200 KB** (`CONTEXT_BUDGET_BYTES = 200 * 1024`). The deduplication threshold is **20%** minimum savings (`_DEDUP_MIN_SAVINGS = 0.20`). Both constants are at the top of `server.py` if you need to adjust them.

---

## Usage Examples

### Example 1: Intercept a Read call on a large file

Before calling `Read` on a 3,000-line file, ask the interceptor first:

```python
# MCP tool call
optimize_tool_call(
    tool_name="Read",
    params='{"file_path": "/project/src/service/OrderService.java"}'
)
```

Response (truncated):
```json
{
  "success": true,
  "tool": "Read",
  "optimized_params": {
    "file_path": "/project/src/service/OrderService.java",
    "offset": 0,
    "limit": 200
  },
  "suggestions": [
    "Auto-optimized: 3000 lines -> offset=0, limit=200",
    "Consider ast_navigate_code for structure (80-95% savings)"
  ],
  "token_savings_estimate": 225600,
  "was_optimized": true
}
```

Reading 200 lines instead of 3,000 saves roughly 224,000 tokens.

### Example 2: Navigate a Java class without reading it

```python
ast_navigate_code(
    file_path="/project/src/service/OrderService.java",
    show_methods=True
)
```

Response:
```json
{
  "success": true,
  "language": "java",
  "package": "com.example.orders",
  "imports": ["java.util.List", "org.springframework.stereotype.Service"],
  "classes": ["OrderService"],
  "interfaces": [],
  "methods": [
    {"visibility": "public", "return_type": "Order",   "name": "createOrder"},
    {"visibility": "public", "return_type": "void",    "name": "cancelOrder"},
    {"visibility": "private","return_type": "boolean", "name": "validateStock"}
  ],
  "total_lines": 3000,
  "tokens_saved_estimate": 240000
}
```

You receive the full class contract in under 20 lines of JSON instead of reading 3,000 lines of source.

### Example 3: Estimate deduplication savings before loading context

```python
dedup_estimate(
    contexts='{"srs": "<full SRS text>", "readme": "<README text>", "claude_md": "<CLAUDE.md text>"}'
)
```

Response:
```json
{
  "success": true,
  "savings_ratio": 0.312,
  "savings_pct": "31.2%",
  "original_bytes": 48200,
  "estimated_new_bytes": 33162,
  "would_apply": true
}
```

Since 31.2% exceeds the 20% threshold, call `deduplicate_context` with the same payload to receive the cleaned versions.

### Example 4: Check daily optimization metrics

```python
get_optimization_stats(date="2026-04-14")
```

Response:
```json
{
  "success": true,
  "date": "2026-04-14",
  "total_calls": 84,
  "optimized_calls": 71,
  "optimization_rate": "84.5%",
  "total_token_savings": 1842300,
  "by_tool": {
    "Read": 38,
    "Grep": 29,
    "Bash": 12,
    "Write": 5
  }
}
```

---

## Integration with Claude Workflow Engine

`mcp-token-optimizer` is one of 13 MCP servers in the [claude-workflow-engine](https://github.com/techdeveloper-org/claude-workflow-engine) ecosystem. It operates as a **pre-execution layer** that applies before any file or search tool runs.

Within the LangGraph pipeline:

| Pipeline Stage | How token-optimizer is used |
|---------------|------------------------------|
| **Pre-0 (Pre-Analysis)** | `optimize_tool_call` intercepts Read/Grep calls during call graph scanning; AST navigation replaces full-file reads on the 578-class/3,985-method codebase |
| **Step 0 (Task Analysis)** | `context_budget_status` checks memory headroom before loading SRS + README + CLAUDE.md; `deduplicate_context` removes overlapping content before it enters the orchestration template |
| **Step 10 (Implementation)** | `ast_navigate_code` provides caller/callee awareness to the implementation agent without loading full source files; `optimize_read_params` enforces chunked reads during multi-file edits |
| **Step 13 (Documentation)** | `get_optimization_stats` surfaces the day's savings in the final summary |

The server is registered alongside the other 12 servers in `~/.claude/settings.json` and is available to every agent in the pipeline without additional wiring.

---

## How It Works

### Interception strategy

`optimize_tool_call` acts as a thin router: it dispatches to a per-tool optimizer function (`_optimize_read`, `_optimize_grep`, etc.), collects suggested parameter changes and a token savings estimate, logs the result to JSONL, and returns the rewritten params. The original params are never mutated — the caller decides whether to use the optimized version.

### AST navigation

For Python files, `ast_navigate_code` uses the stdlib `ast` module for a fully accurate parse tree. For Java, TypeScript, and JavaScript it uses targeted regex patterns that extract structural declarations (class, interface, method, export) without parsing the full grammar. This makes the tool fast and dependency-free while covering the four languages in the claude-workflow-engine codebase.

### Smart read tiers

`smart_read_analyze` classifies files into four size tiers:

| Tier | Line count | Strategy |
|------|-----------|----------|
| small | < 100 | Read full content |
| medium | 100 - 499 | Read full with optional limit |
| large | 500 - 1,999 | Chunked read (`offset=0, limit=500`); suggest AST for code files |
| very_large | 2,000+ | Grep for targeted search or AST for structure |

### Deduplication

`deduplicate_context` processes documents in priority order (`srs` > `readme` > `claude_md`). Each non-empty line is normalized (strip + lowercase) and fingerprinted with MD5. Lines whose fingerprint has already been seen in a higher-priority document are dropped. Deduplication is only committed if it reduces total byte count by at least 20%, preventing churn on documents with minimal overlap.

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-improvement`
3. Make your changes and add tests
4. Run the test suite: `pytest tests/`
5. Open a pull request

Please follow PEP 8, use type hints on all function signatures, and keep new tool implementations consistent with the single-file pattern in `server.py`.

---

## License

MIT. See [LICENSE](LICENSE) for details.

---

Part of the [claude-workflow-engine](https://github.com/techdeveloper-org/claude-workflow-engine) ecosystem — 13 MCP servers, 295 tools, built for automated Claude Code development workflows.
