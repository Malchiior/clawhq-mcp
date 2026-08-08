# CLAUDE.md — clawhq-mcp

## ⚠️ THIS REPO IS PUBLIC

Everything here — code, commits, issues, PR text — is world-readable. Rules:

1. **Never commit a real credential of any kind.** API keys in examples must
   be obvious placeholders (`clhq_mcp_your_key_here`). No internal tokens,
   no infrastructure hostnames/IPs beyond the public API base URL that the
   README already documents, no screenshots containing real keys.
2. **This repo is documentation + client examples only.** The actual MCP
   server is implemented in the private monorepo (`Malchiior/clawhq`,
   backend `/api/mcp`). Behavior changes happen THERE; this repo documents
   the public contract. If docs and server disagree, the server is truth —
   fix the docs here, not by guessing.
3. Keep `examples/` in sync with the README's config snippets, and verify
   instructions against a real key + client before publishing changes.

## Brand note

The product's user-facing name is **AnyAIAgent** (https://www.anyaiagent.xyz)
since 2026-07; "ClawHQ" is the legacy/internal name. clawhq.dev redirects
permanently and stays valid, and the `clhq_mcp_*` key prefix NEVER changes
(installed clients depend on it). When editing docs, prefer the new domain
for links while keeping legacy URLs working.
