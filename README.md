# TehProf Dialogs — WhatsApp, Telegram and CRM for your AI assistant (MCP server)

Connect ChatGPT, Claude, Gemini, VS Code (GitHub Copilot), Cursor, Codex or any other MCP client to your
[TehProf Dialogs](https://dialogs.tehprof.kz/?utm_source=github&utm_medium=mcp&utm_content=readme) inbox: WhatsApp,
Telegram, MAX and phone calls, linked to Bitrix24 or amoCRM.

Ask your assistant who is waiting for an answer, whom to call back, what was agreed with a customer. It reads chats and
calls, drafts replies and moves deals. Every message to a customer and every CRM change waits for your explicit yes.

- **Server address:** `https://dialogs.tehprof.kz/mcp` (Streamable HTTP, hosted: nothing to install or run)
- **Sign-in:** OAuth 2.1 in the browser, with dynamic client registration. No API key
- **Account:** a TehProf Dialogs account is required —
  [create one](https://dialogs.tehprof.kz/?auth=register&utm_source=github&utm_medium=mcp&utm_content=readme)

## VS Code (GitHub Copilot)

[Install in VS Code](https://vscode.dev/redirect/mcp/install?name=tehprof-dialogs&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fdialogs.tehprof.kz%2Fmcp%22%7D),
or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "tehprof-dialogs": { "type": "http", "url": "https://dialogs.tehprof.kz/mcp" }
  }
}
```

## Claude

Add it from the [Claude connector directory](https://claude.ai/directory/connectors/tehprof-dialogs). In Claude Code:

```
claude mcp add --transport http tehprof-dialogs https://dialogs.tehprof.kz/mcp
```

## ChatGPT

Find **TehProf Dialogs** among the ChatGPT apps and connect it.

## Gemini CLI

```
gemini extensions install https://github.com/tehprof/tehprof-dialogs
```

Then type `/mcp auth tehprof-dialogs` and sign in. Without the extension the same server is one command:
`gemini mcp add --transport http tehprof-dialogs https://dialogs.tehprof.kz/mcp`.

## Antigravity

The plugin is published as a separate repository: https://github.com/tehprof/tehprof-dialogs-antigravity. Install it and
sign in when Antigravity opens the browser.

## Cursor, Cline, Codex, Kiro and other clients

Any client that supports remote MCP servers with OAuth connects to `https://dialogs.tehprof.kz/mcp`.
The `.mcp.json` file in this repository is that configuration in the Claude Code format (`"type": "http"`).
Cline names the transport differently (`"type": "streamableHttp"`): see `llms-install.md`.

## Help

[Guide for every assistant](https://dialogs.tehprof.kz/help/ai-assistants/?lang=en&utm_source=github&utm_medium=mcp&utm_content=readme) ·
[support@tehprof.kz](mailto:support@tehprof.kz)
