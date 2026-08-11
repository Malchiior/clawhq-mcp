# ClawHQ MCP Server

> Connect any [Model Context Protocol](https://modelcontextprotocol.io/) client — Claude Desktop, Cursor, Windsurf, or your own custom client — to your [AnyAIAgent](https://www.anyaiagent.xyz) Hivemind.

Hivemind is a cross-agent shared knowledge layer. Anything one ClawHQ agent learns becomes available to your other agents, your IDE, and any MCP-capable assistant — without copy-pasting context between tools.

## What this server gives you

Once connected, your MCP client can use these tools:

| Tool | Scope required | What it does |
|---|---|---|
| `super_memory_search` | `read` | Semantic search across your Hivemind entries — finds the most relevant context for any query. |
| `super_memory_list` | `read` | List entries by tag or recency. Useful for browsing what's stored. |
| `super_memory_write` | `write` | Store a new entry. Tag it with topics so future searches surface it. |
| `super_memory_delete` | `full` | Permanently remove an entry. |

Each API key has a scope (`read`, `write`, or `full`) and an expiry, set when you create it. Per-tool calls are audit-logged on the server so you can see exactly which client used which key and when.

## Quick start (Claude Desktop)

### 1. Get an API key

1. Go to [www.anyaiagent.xyz/settings](https://www.anyaiagent.xyz/settings) → **API Keys** tab
2. Click **Create MCP key**
3. Pick a scope (`read` for Claude, `write` if you want Claude to save things to memory)
4. **Copy the key immediately** — it's shown only once and starts with `clhq_mcp_`

### 2. Add to Claude Desktop config

On macOS, the config lives at:

```
~/Library/Application Support/Claude/claude_desktop_config.json
```

On Windows:

```
%APPDATA%\Claude\claude_desktop_config.json
```

Add the `clawhq` entry to your `mcpServers` block:

```json
{
  "mcpServers": {
    "clawhq": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/inspector",
        "https://clawhq-api-production-f6d7.up.railway.app/api/mcp"
      ],
      "env": {
        "CLAWHQ_API_KEY": "clhq_mcp_your_key_here"
      }
    }
  }
}
```

Or — using the Streamable-HTTP transport directly (recommended for production):

```json
{
  "mcpServers": {
    "clawhq": {
      "transport": {
        "type": "streamable-http",
        "url": "https://clawhq-api-production-f6d7.up.railway.app/api/mcp",
        "headers": {
          "Authorization": "Bearer clhq_mcp_your_key_here"
        }
      }
    }
  }
}
```

### 3. Restart Claude Desktop

Quit + relaunch. You should see `clawhq` appear in Claude's MCP indicator. Try asking:

> "Search my Hivemind for anything about API key rotation."

If Claude responds with results from your stored entries, you're connected.

## Cursor / Windsurf / Other clients

Any MCP client that supports Streamable-HTTP can connect. The endpoint is:

```
https://clawhq-api-production-f6d7.up.railway.app/api/mcp
```

Auth is a Bearer token in the `Authorization` header:

```
Authorization: Bearer clhq_mcp_your_key_here
```

See [`examples/`](./examples/) for ready-to-paste configs.

## Tool reference

### `super_memory_search`

Semantic search across your entries.

**Arguments:**
- `query` (string, required) — natural-language search query
- `limit` (number, optional, default 10) — max results
- `tags` (string[], optional) — restrict to entries tagged with any of these

**Returns:** ranked list of entries with `id`, `content`, `tags`, `createdAt`, `score`.

### `super_memory_list`

List entries without semantic search.

**Arguments:**
- `tag` (string, optional) — filter by single tag
- `limit` (number, optional, default 20) — max results

**Returns:** entries ordered by `createdAt` desc.

### `super_memory_write`

Store a new entry.

**Arguments:**
- `content` (string, required) — the text to remember
- `tags` (string[], optional) — topical tags for retrieval

**Returns:** `{ id, content, tags, createdAt }`.

### `super_memory_delete`

Remove an entry permanently. Requires `full` scope.

**Arguments:**
- `id` (string, required)

**Returns:** `{ ok: true, deleted: id }`.

## Security model

- **Keys never leave your environment.** The plaintext `clhq_mcp_*` token is shown to you exactly once at creation; ClawHQ stores only `SHA-256(plaintext)` server-side. We literally cannot retrieve your key.
- **Scope-based access.** A `read`-only key cannot write or delete. A `write` key cannot delete. The `full` scope is required for destructive ops.
- **Per-call audit log.** Every tool call records `(keyId, tool, outcome, ip, user_agent, duration)` on the server. View your audit trail at [www.anyaiagent.xyz/settings → API Keys → key audit panel](https://www.anyaiagent.xyz/settings).
- **Revocation is instant.** Deleting a key from the dashboard immediately denies all in-flight and future calls using it.
- **Plan-based rate limits + entry caps.** Free plans have lower entry caps than paid plans; quotas live on your account, not on the key.

If you suspect a key is compromised, revoke it via the dashboard. There's no recovery — generate a new key and update your client config.

## Privacy

Hivemind stores only what you explicitly write to it (or what you've explicitly enabled writes for via in-app settings). There is no implicit collection from your other tools.

If your AnyAIAgent user has Hivemind disabled (the kill switch in [/settings/super-memory](https://www.anyaiagent.xyz/settings)), MCP calls return an empty result set rather than leaking entries from other tenants. Disabled means disabled.

## Pricing

Free for read access. Write quotas scale with your ClawHQ plan:

| Plan | Entries cap | MCP keys |
|---|---|---|
| Free | 0 (read-only via API; writes via app) | 1 |
| Starter | 500 | 3 |
| Pro | 5,000 | 10 |
| Business | 50,000 | 50 |
| Enterprise | 1,000,000 | unlimited |

See [www.anyaiagent.xyz/pricing](https://www.anyaiagent.xyz/pricing) for the full plan matrix.

## Reporting issues

Bugs, weird behavior, or proposed tools: open an issue on this repo. For account-specific questions (lost key, billing, plan limits), email support@clawhq.dev — those won't show up in GitHub issues.

## License

MIT — see [LICENSE](./LICENSE).

This README and the example configs are open source. The MCP server implementation itself runs on ClawHQ's infrastructure and is not open-source — what's published here is the protocol surface and integration recipes.

## Links

- [www.anyaiagent.xyz](https://www.anyaiagent.xyz) — main platform
- [www.anyaiagent.xyz/marketplace](https://www.anyaiagent.xyz/marketplace) — 700+ pre-built AI agents
- [clawhq.dev/docs](https://clawhq.dev/docs) — full documentation
- [Model Context Protocol spec](https://modelcontextprotocol.io/) — the open standard this server implements
