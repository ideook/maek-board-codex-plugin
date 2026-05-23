# MAEK Board Plugin

This package connects Codex to MAEK Board through an authenticated HTTP MCP
server.

## Official Codex plugin shape

OpenAI's Codex plugin docs describe this baseline structure:

```text
maek-board/
  .codex-plugin/
    plugin.json
  .mcp.json
  skills/
    maek-board/
      SKILL.md
```

The manifest entry point is `.codex-plugin/plugin.json`. Its `skills` and
`mcpServers` paths are plugin-root-relative `./` paths. The repo-local
marketplace entry lives at:

```text
../../.agents/plugins/marketplace.json
```

The marketplace entry uses `policy.authentication: "ON_USE"` so an installed
plugin can start OAuth when a MAEK Board MCP call later needs
authentication, rather than only during installation.

Reference docs:

- https://developers.openai.com/codex/plugins
- https://developers.openai.com/codex/plugins/build

The baseline was checked against the system `$plugin-creator` skill at:

```text
/Users/dukhyunlee/.codex/skills/.system/plugin-creator/SKILL.md
```

## Runtime behavior

When the user asks for MAEK Board tasks in a Codex workspace, Codex should:

1. Read the current workspace Git remote URL.
2. Pass that URL as `repo_url` to the hosted MCP tool.
3. Return the matching MAEK Board project and tasks.

No user-facing owner id, agent token, OS path, or shell command is required.

## Installation auth

The hosted MCP server supports OAuth authorization code + PKCE for plugin
installation. During installation or first use, Codex can discover:

- `/.well-known/oauth-protected-resource/api/mcp`
- `/.well-known/oauth-authorization-server`
- `/api/mcp/oauth/authorize`
- `/api/mcp/oauth/token`
- `/api/mcp/oauth/register`

The authorization page lives at:

```text
https://board.maek.app/codex/authorize
```

After the user signs in with MAEK Board and approves access, Codex exchanges
the authorization code for a Bearer access token and sends that token to:

```text
https://api.board.maek.app/api/mcp
```

If a tool call returns `Auth required`, the plugin skill should start the MCP
OAuth flow instead of reporting the lookup as failed:

```powershell
codex.cmd mcp login maek-board --scopes project:read,task:read
```

After the browser sign-in/approval completes, retry the same MAEK Board MCP
tool call with the same repository URL.

If that retry still returns `Auth required`, the current MCP transport has not
reloaded the saved credential yet. Stop and ask the user to rerun the same
plugin prompt in a fresh chat or reconnect the plugin. Do not fall back to
`.env.local`, Supabase service keys, direct database queries, or private API
calls; plugin results must come from the MCP server.

## MCP tools

The hosted MCP server exposes:

- `priority_board_find_project_by_repo`
- `priority_board_list_tasks_by_repo`

Project responses include project attachment metadata when files exist.
Task-list responses include both project attachments and per-task attachment
metadata. Attachment entries include signed `download_url` links for direct
file access.

## Runtime model

The MCP configuration is OS-neutral:

```json
{
  "mcpServers": {
    "maek-board": {
      "url": "https://api.board.maek.app/api/mcp",
      "oauth_resource": "https://api.board.maek.app/api/mcp",
      "scopes": ["project:read", "task:read"]
    }
  }
}
```
