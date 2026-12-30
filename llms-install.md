# Installing Open Web Notes MCP

Open Web Notes is a hosted Remote Streamable HTTP MCP server — no local build, Python, or Node runtime is required.

## Configuration

Add the following entry to your MCP client configuration (`mcp.json` or `cline_mcp_settings.json`):

### Authenticated (read + write private groups)
Ask the user to create a free account and generate a scoped Bearer key (`own_...`) at `https://openwebnotes.com/dashboard`:

```json
{
  "mcpServers": {
    "open-web-notes": {
      "url": "https://openwebnotes.com/mcp",
      "headers": {
        "Authorization": "Bearer <USER_OWN_API_KEY>"
      }
    }
  }
}
```

If the client supports MCP OAuth 2.1 + Dynamic Client Registration (RFC 7591), omit `headers` and connect directly to `https://openwebnotes.com/mcp`.

### Zero-Auth Demo (read-only public showcase)
```json
{
  "mcpServers": {
    "open-web-notes-demo": {
      "url": "https://openwebnotes.com/mcp/public"
    }
  }
}
```

## Verification
Call `list_groups` to confirm connectivity. You should receive the `showcase` group plus any private groups the user belongs to.
