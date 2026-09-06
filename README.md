English | [简体中文](./README.zh-CN.md)

# GeekAgent Roadmap (Day 1 – Day 28)

> Project positioning: purely experimental, building an Agent in the **simplest** possible way, benchmarked against PI / OpenCode.
> Four principles: ① implement one feature per day, each the simplest implementation; ② each day's feature is **added** on top of the previous day, without invasive changes (two exceptions, see Day 2 / Day 4 notes); ③ every day delivers a runnable result; ④ keep each day within 100–300 lines of code (500 hard cap), quality over quantity.

## Running

```bash
npm run dev -- dayN/index.ts
```

## Daily Plan

### Phase A: Foundations (Day 1–4) — Can chat, and starts to act

| Day | Feature | Simplest implementation notes |
|---|---|---|
| 1 | [REPL + streaming multi-turn chat](https://geektutu.com/en/post/geekagent-day1.html) | `readline` reads line by line, a `Chat` class holds history, OpenAI-compatible API streams the output |
| 2 | [Tool calling loop](https://geektutu.com/en/post/geekagent-day2.html) | Model returns `tool_call` → execute → send result back → continue; first tool: current time. (Exception: structural changes to the `Chat` class are allowed to support tool_calls delta) |
| 3 | [Shell execution tool](https://geektutu.com/en/post/geekagent-day3.html) | `child_process` runs commands, with timeout + output truncation + confirmation before execution (confirmation logic extracted as a standalone function, ready for a later permission model to replace) |
| 4 | [File read/write tools + tool consolidation](https://geektutu.com/en/post/geekagent-day4.html) | `ls`/`read`/`glob` are read-only and need no confirmation; `write`/`patch` show a diff + confirmation before writing; the 7 accumulated tools get a unified `Tool` interface + registry — the Agent closes the loop on "read → modify → verify" for the first time |

### Phase B: Context & Display (Day 5–7) — Chat longer, sessions apart, usage visible

| Day | Feature | Simplest implementation notes |
|---|---|---|
| 5 | [History compression](https://geektutu.com/en/post/geekagent-day5.html) | When history grows too long, the model summarizes old text to free up context |
| 6 | [Multi-session + session persistence](https://geektutu.com/en/post/geekagent-day6.html) | `/new` `/sessions` `/open` in-memory multi-session; `/save` `/load` persist all sessions and the current ID to `.geekagent/sessions.json`, auto-save on exit |
| 7 | [Lightweight TUI + usage display](https://geektutu.com/en/post/geekagent-day7.html) | A persistent right-side panel shows per-turn/cumulative tokens and context usage ratio in real time; streamed replies and tool progress lines all enter the main area with coloring. Alt screen + two-pane full-frame redraw |

### Phase C: Safety & Permissions (Day 8) — Dares to act, and can contain the blast radius

| Day | Feature | Simplest implementation notes |
|---|---|---|
| 8 | [Permission model + directory isolation + secret protection + undo](https://geektutu.com/en/post/geekagent-day8.html) | Tool-level policy (ask/allow/deny) and the allowed root directory are configured via `.geekagent/GeekAgent.json`; file tools only read/write inside the root, tool results automatically mask KEY-type environment variables; the latest state is backed up before writing files, `/undo` restores |

### Phase D: Capability Upgrades (Day 9–12) — More like a real Agent

| Day | Feature | Simplest implementation notes |
|---|---|---|
| 9 | [Task planner + sub-agent decomposition](https://geektutu.com/en/post/geekagent-day9.html) | Maintain a TODO list and execute it step by step, view with `/todos`; big tasks split into subtasks executed serially (simple pipeline, not parallel) |
| 10 | [Project instructions + searchable long-term memory](https://geektutu.com/en/post/geekagent-day10.html) | Project-root `AGENTS.md` fully injected into the system prompt; important runtime conclusions written to a memory file, searched by keyword and reused across sessions |
| 11 | [Skills system](https://geektutu.com/en/post/geekagent-day11.html) | A `skills/` directory = a set of system prompts + tool collections, `/use <name>` loads on demand |
| 12 | [Code search + web fetch](https://geektutu.com/en/post/geekagent-day12.html) | A `search` tool (ripgrep style) searches the repo; `fetch` turns web pages into markdown, letting the model see the outside world |

### Phase E: Memory & Knowledge Base (Day 13–14) — Remembers well, reads well

| Day | Feature | Simplest implementation notes |
|---|---|---|
| 13 | [Memory upgrade (BM25 chunked retrieval + auto recall)](https://geektutu.com/en/post/geekagent-day13.html) | `memory_search` upgrades from "whole-entry keyword inclusion" to "windowed chunking + BM25 scoring", hitting precise paragraphs even in long entries; each turn slices the user's input into bigrams for automatic retrieval, relevant memories are injected straight into the system prompt — the model doesn't have to remember to search |
| 14 | [Lightweight RAG knowledge base](https://geektutu.com/en/post/geekagent-day14.html) | `rag_add` batch collection (internal fetch, full text to disk, bypassing model context) → chunking → reuses Day 13's BM25 scoring → `rag_search` retrieves with sources by question; the `/rag` command builds the index offline |

### Phase F: Ecosystem Connectivity (Day 15–16) — Tools you don't have to write

| Day | Feature | Simplest implementation notes |
|---|---|---|
| 15 | [MCP tool integration](https://geektutu.com/en/post/geekagent-day15.html) | `.geekagent/mcp.json` declares servers; at startup spawn subprocesses and exchange line-delimited JSON-RPC over stdio: initialize handshake → tools/list → register as `mcp_<server>_<tool>` into the Day 4 registry; calls are forwarded as tools/call, defaulting to ask confirmation |
| 16 | [Plugin framework + web chat UI](https://geektutu.com/en/post/geekagent-day16.html) | At startup scan `plugins/*/plugin.ts`, register commands, tools and lifecycle hooks through a `PluginContext`; an echo plugin demonstrates the extension points, a web plugin starts an HTTP service and reuses the existing chat & tool loop over SSE |
