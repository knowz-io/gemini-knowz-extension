# Knowz for Gemini CLI

Search, ask, browse, and save to your [Knowz](https://knowz.io) knowledge vaults directly from Gemini CLI via the hosted Knowz MCP server.

## Install

```bash
gemini extensions install https://github.com/knowz-io/gemini-knowz-extension --auto-update
```

On first use, Gemini CLI opens your browser to sign in to Knowz (OAuth 2.1 with PKCE and dynamic client registration — no API keys stored in the extension). New to Knowz? Create an account at https://app.knowz.io/register.

## What's Included

- **MCP Server:** `https://mcp.knowz.io/mcp` (Streamable HTTP, MCP `2024-11-05` through `2026-07-28`)
- **Context:** `GEMINI.md`
- **Skills:**
  - `knowz-setup` — optional project guidance and verification
  - `knowz-search` — semantic search across vaults
  - `knowz-ask` — grounded Q&A with cited sources
  - `knowz-browse` — inspect vaults, contents, and topics
  - `knowz-session` — Owner briefs and opt-in progress reports on existing items
  - `knowz-secrets` — private storage and authorized one-use handoffs outside Knowledge
  - `knowz-save` — user-confirmed knowledge capture with duplicate check
  - `knowz-amend` — user-confirmed targeted edit via `amend_knowledge_async`

## Privacy & Support

- No hooks, no binaries, no background egress. Writes require explicit user approval first.
- Privacy policy: https://knowz.io/privacy
- Support: support@knowz.io · Status: https://status.knowz.io
- Source repository: https://github.com/knowz-io/knowz-skills

Looking for the structured TDD workflow? Install the separate KnowzCode extension: https://github.com/knowz-io/gemini-knowzcode-extension.
