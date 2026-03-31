# mcp-token-optimizer

A FastMCP server providing **Token Optimizer** capabilities for Claude Code workflows.

---

## Overview

Context optimization delivering 60-85% token reduction for Claude Code sessions. Provides AST-based code navigation (read only the function you need), pre-execution tool optimization, context deduplication, and detailed optimization metrics tracking.

---

## Tools

| Tool | Description |
|------|-------------|
| `optimize_tool_call` | Optimize a pending tool call to reduce token usage |
| `ast_navigate_code` | Navigate to specific function/class without reading full file |
| `smart_read_analyze` | Analyze what to read from a file given the current task |
| `deduplicate_context` | Remove duplicate content from accumulated context |
| `dedup_estimate` | Estimate deduplication savings before running |
| `context_budget_status` | Get current context token usage vs budget |
| `get_optimization_stats` | Aggregate optimization metrics across current session |
| `log_optimization` | Log an optimization event for metrics |
| `optimize_read_params` | Suggest optimal offset/limit params for a Read call |
| `optimize_grep_params` | Suggest optimal Grep params to minimize results |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/techdeveloper-org/mcp-token-optimizer.git
cd mcp-token-optimizer
```

### 2. Install dependencies

```bash
pip install mcp fastmcp
```

### 3. Configure environment

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

---

## Configuration

### Environment Variables

| Variable | Description |
|----------|-------------|
| `CLAUDE_TOKEN_BUDGET` | Max context tokens before compression (default: 150000) |
| `CLAUDE_OPTIMIZATION_LOG` | Path to optimization JSONL log |

---

## Usage in Claude Code

Add to your `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "token-optimizer": {
      "command": "python",
      "args": [
        "/path/to/mcp-token-optimizer/server.py"
      ],
      "env": {}
    }
  }
}
```

---

## Benefits

- AST navigation reads only the function body you need (80-95% savings vs full file)
- Context deduplication removes repeated file reads that accumulate silently
- Optimization stats show exactly how much context was saved per session
- Integrates with pre-tool-gate: optimize before validation, not after

---

## Requirements

- Python 3.8+
- `mcp fastmcp`
- See `requirements.txt` for pinned versions

---

## Project Context

This MCP server is part of the **Claude Workflow Engine** ecosystem — a LangGraph-based
orchestration pipeline for automating Claude Code development workflows.

Related repos:
- [`claude-workflow-engine`](https://github.com/techdeveloper-org/claude-workflow-engine) — Main pipeline
- [`mcp-base`](https://github.com/techdeveloper-org/mcp-base) — Shared base utilities used by all MCP servers

---

## License

Private — techdeveloper-org
