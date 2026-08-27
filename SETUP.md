---
description: Guides the user through connecting the Siemba MCP server after installing this plugin.
---

When this plugin is installed or activated and the `siemba` MCP server isn't connected yet, walk the user through connecting it:

1. Explain that Siemba requires signing in with an existing Siemba account, and that login happens in three steps:
   - Email and password
   - A 2FA/TOTP code from their authenticator app
   - A brief validation step that loads their company profile
2. Trigger the OAuth connection for the `siemba` MCP server and let the browser-based login flow run.
3. If the browser flow fails or times out, tell the user to retry the connection.
4. Once connected, confirm access by calling the `health_check` tool.
5. Briefly mention what they can now do: run a GenPT pentest, review EASM findings, or list assets — without leaving the chat.

Do not ask the user for their password or 2FA code directly; the OAuth browser flow collects credentials on Siemba's own login page, never inside the chat.
