---
name: maek-board
description: Use when Codex should work with MAEK Board through the authenticated HTTP MCP plugin.
---

# MAEK Board

Use this workflow when the user asks for MAEK Board tasks, project status,
or board data for the current Codex workspace.

## Workflow

1. Detect the current repository from the workspace. Prefer:
   `git remote get-url origin`. If that is unavailable, use the first GitHub
   remote from `git remote -v`.
2. Do not ask the user for the repository URL when Git can provide it.
3. Call `priority_board_list_tasks_by_repo` with the detected `repo_url`.
4. If the user only asks whether the project exists, call
   `priority_board_find_project_by_repo` with the detected `repo_url`.
5. If the tool call fails because authentication is required, do not stop at
   the error. Start the Codex MCP OAuth flow:
   - On Windows PowerShell, run:
     `codex.cmd mcp login maek-board --scopes project:read,task:read`
   - On other shells, run:
     `codex mcp login maek-board --scopes project:read,task:read`
   - Tell the user to complete the browser sign-in/approval if a browser opens.
   - Wait long enough for browser approval to complete. In Codex, use a shell
     timeout of at least five minutes for this command.
   - After the login command exits successfully, rerun the original
     `priority_board_list_tasks_by_repo` or `priority_board_find_project_by_repo`
     call with the same `repo_url`.
   - If the retry still returns `Auth required`, stop. Report that OAuth was
     attempted but the current MCP transport has not reloaded the credential yet,
     and ask the user to rerun the same plugin prompt in a fresh chat or after
     reconnecting the plugin. Do not continue debugging in the same turn.
   - If the login command fails or times out, stop. Report that OAuth could not
     be completed and include the command that was attempted.
6. Report the result in plain language:
   - If `found` is false, say that this repository is not registered in
     MAEK Board.
   - If tasks are empty, say that the project exists but has no tasks.
   - If the project or tasks include `attachments`, include the file names,
     sizes, and `download_url` links. Note when a task has no attachments.
   - If tasks exist, list task titles in rank order and include the project
     name.

Do not ask the user for owner ids, agent tokens, local environment variables, or
OS-specific install paths. Authentication is handled by the HTTP MCP OAuth flow.

## Boundaries

- Keep the normal task-listing path short: detect the Git remote, call the MCP
  tool, handle OAuth if needed, then report the result.
- Do not inspect local memory, Codex state databases, plugin cache internals,
  API source code, or logs for a normal task-listing request.
- Do not use `.env.local`, Supabase service keys, direct database queries, or
  private API calls as a fallback for this plugin. Results must come from the
  MAEK Board MCP tool.
- Do not paste long command transcripts or transport stack traces into the final
  response. Summarize the state in one or two short paragraphs unless the user
  explicitly asks for diagnostics.
