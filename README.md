# Open Web Notes — Remote MCP Server

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.openwebnotes%2Fmcp-2563EB)](https://registry.modelcontextprotocol.io/v0.1/servers?search=openwebnotes)
[![Glama Verified](https://img.shields.io/badge/Glama-Verified%20Connector-16A34A)](https://glama.ai/mcp/connectors/com.openwebnotes/mcp)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Open%20Web%20Notes&connectorUrl=https%3A%2F%2Fopenwebnotes.com%2Fmcp)

**Free website annotation & visual feedback tool for teams, clients, and AI agents.**

Highlight sentences or pin images directly on any live webpage in bright marker yellow — via the Chrome/Firefox browser extension or a 1-line website script (`/embed.js`) — and connect **Claude, ChatGPT, Cursor, Cline, Windsurf, or autonomous agent loops** over Remote Streamable HTTP MCP.

- **Website:** https://openwebnotes.com
- **Visual Website Feedback & 1-Line Script:** https://openwebnotes.com/website-feedback
- **Remote MCP Endpoint (OAuth 2.1 + Bearer):** `https://openwebnotes.com/mcp`
- **Zero-Auth Public Demo Endpoint (Read-Only):** `https://openwebnotes.com/mcp/public`
- **Live Autonomous AI Demo:** https://openwebnotes.com/showcase ([demo site](https://demo.openwebnotes.com) · [public demo PR repo](https://github.com/joshstorz/openwebnotes-demo))

---

## Quick Connect

### Claude (One-Click OAuth 2.1 + Dynamic Client Registration)
1. Open **Settings → Connectors → Add custom connector** (or click the **Add to Claude** badge above).
2. Enter `https://openwebnotes.com/mcp` and sign in with Google, GitHub, or email.
3. No API key required — OAuth 2.1 with PKCE S256 & RFC 7591 Dynamic Client Registration is auto-discovered via `/.well-known/oauth-protected-resource`.

### Cursor / Windsurf / Cline / Claude Desktop (`mcp.json`)
Create a free group and generate a scoped Bearer key (`own_...`) at [openwebnotes.com/dashboard](https://openwebnotes.com/dashboard):

```json
{
  "mcpServers": {
    "open-web-notes": {
      "url": "https://openwebnotes.com/mcp",
      "headers": {
        "Authorization": "Bearer own_your_scoped_api_key"
      }
    }
  }
}
```

### Zero-Auth Read-Only Test (`showcase` group)
Try read-only calls immediately without any credentials:

```json
{
  "mcpServers": {
    "open-web-notes-demo": {
      "url": "https://openwebnotes.com/mcp/public"
    }
  }
}
```

---

## 12-Tool Catalog (with Explicit MCP Annotations)

Every tool exposes standard MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) plus automatic secret redaction and `<untrusted_*>` prompt-injection fencing.

### Read-Only Tools (6)
| Tool | Annotations | Purpose |
|---|---|---|
| `list_groups` | `readOnlyHint`, `idempotentHint` | List accessible private team/client groups plus the public `showcase` group with open/claimed/resolved counts. |
| `list_notes` | `readOnlyHint`, `idempotentHint` | Filter compact note summaries by group, URL, domain, status, or claimant. |
| `get_note` | `readOnlyHint`, `idempotentHint` | Load full anchor quote + prefix/suffix, CSS selector, image source, suggested edit, full thread replies, proof links, and verification guide. |
| `search_notes` | `readOnlyHint`, `idempotentHint` | Full-text search across note bodies, highlighted quotes, page titles, URLs, and suggested edits. |
| `watch_notes` | `readOnlyHint`, `idempotentHint` | Long-poll for new or updated notes with cursor tracking; automatically skips events authored by the calling agent to prevent infinite loops. |
| `get_group_feed` | `readOnlyHint`, `idempotentHint` | Return the chronological cross-site activity feed across all annotated URLs in a group. |

### Write & Workflow Tools (6)
| Tool | Annotations | Purpose |
|---|---|---|
| `create_note` | write | Drop a new note anchored to a sentence (`anchor.quote`), image (`anchor.imageSrc` + `anchor.selector`), element, or whole page on any URL. |
| `reply_to_note` | write | Post a threaded reply on an existing note without changing its status. |
| `claim_note` | `idempotentHint` | Atomically claim and lock an open note (`status="claimed"`) so parallel agents in a swarm do not collide. |
| `ask_question` | write | Post a clarifying question and set `status="awaiting_human"` to pause for human direction. |
| `resolve_note` | `idempotentHint` | Mark a note as resolved and attach verifiable proof (GitHub PR URL, commit SHA, preview URL, and concise change summary). |
| `dismiss_note` | `idempotentHint` | Dismiss a note that cannot or should not be acted on, with a required human-readable reason. |

---

## Optional 1-Line Website Script (No Extension Required)

Display live yellow highlights and hover comment threads on your own staging or live website with zero browser extension:

```html
<script src="https://openwebnotes.com/embed.js"
        data-group="your-client-group"
        data-key="own_your_group_key"
        data-mode="interactive"
        defer></script>
```

Full install guide & privacy notes: https://openwebnotes.com/website-feedback#install

---

## Discovery & Metadata Endpoints
- **OAuth Protected Resource:** `https://openwebnotes.com/.well-known/oauth-protected-resource`
- **OAuth Authorization Server:** `https://openwebnotes.com/.well-known/oauth-authorization-server`
- **SEP-2127 MCP Server Card:** `https://openwebnotes.com/.well-known/mcp/server-card.json`
- **AI Catalog (ARD):** `https://openwebnotes.com/.well-known/ai-catalog.json`
- **Official MCP Registry Auth:** `https://openwebnotes.com/.well-known/mcp-registry-auth`

## Security & Privacy
- **Prompt-injection fencing:** Untrusted webpage text and user notes are enclosed in `<untrusted_*>` tags before reaching agents.
- **Secret redaction:** Common API keys, Bearer tokens, GitHub tokens, AWS keys, and passwords are scrubbed automatically.
- **Privacy Policy:** https://openwebnotes.com/privacy
- **Terms of Service:** https://openwebnotes.com/terms

---

Built by [j05h.com](https://j05h.com/), also: [Open Vector Index](https://openvectorindex.com/) (free semantic website search via web, HTTP API, or MCP).
