# Knowz — Knowledge Management Extension

This Gemini CLI extension connects to the hosted Knowz MCP server (`https://mcp.knowz.io/mcp`, Streamable HTTP, MCP `2024-11-05` through `2026-07-28`) using browser OAuth (no static API keys in the extension).

## Available Skills

- `knowz-setup` — Check connectivity and choose optional project guidance or verification reminders with Knowz CLI 0.5.17+

- `knowz-search` — Semantic search across your Knowz vaults (read-only)
- `knowz-ask` — Grounded Q&A with citations against your vaults (read-only)
- `knowz-browse` — Explore vaults, topics, contents, and recent activity (read-only)
- `knowz-session` — Owner briefs and opt-in progress reports on existing items
- `knowz-secrets` — Private storage and authorized one-use handoffs outside Knowledge
- `knowz-save` — Capture a decision, pattern, or learning after showing the exact entry for user approval
- `knowz-amend` — Apply a targeted edit via `amend_knowledge_async` (deterministic GUID `amendRequestId`) + `get_amend_request_status` polling after user approval

## Core Rules

- Use authorized research without setup. Honor project scope, privacy, offline policy and agent consent. Follow knowz-search before any discovery.
- For Knowledge writes, obtain explicit user approval of the title, vault, and content (or delta).
- Route credentials to `knowz-secrets` before search or capture. Never send values to Knowledge.
- Prefer `amend_knowledge_async` + `get_amend_request_status` polling for partial edits (fall back to deprecated `amend_knowledge` only on older self-hosted servers). Never fall back to creating a duplicate item on `staleBase`, `failed`, or `cancelled`.
- If the connected server also exposes SEP-2640 playbooks (`knowz-vault-*` via `io.modelcontextprotocol/skills`), execute each read or write once — never duplicate vault writes across local skills and server playbooks.
- KnowzCode (structured TDD workflow) is a separate extension (`knowz-io/gemini-knowzcode-extension`).
