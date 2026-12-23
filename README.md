# TehProf Dialogs: WhatsApp, Telegram and MAX chats and calls in Bitrix24, amoCRM/Kommo and 1C (MCP server)

[TehProf Dialogs](https://dialogs.tehprof.kz/?lang=en&utm_source=github&utm_medium=mcp&utm_content=readme) connects a company's WhatsApp, Telegram and MAX lines to its
CRM. Chats and calls appear in the client card of Bitrix24, amoCRM/Kommo, 1C and other CRMs, or in the TehProf Dialogs
workspace without a CRM. This repository holds the client configuration for its hosted MCP server: connect ChatGPT,
Claude, Gemini, VS Code (GitHub Copilot), Cursor, Codex or any other MCP client to your inbox.

- **Server address:** `https://dialogs.tehprof.kz/mcp` (Streamable HTTP, hosted: nothing to install or run)
- **Sign-in:** OAuth 2.1 in the browser, with dynamic client registration. No API key
- **Account:** a TehProf Dialogs account is required —
  [create one](https://dialogs.tehprof.kz/?auth=register&utm_source=github&utm_medium=mcp&utm_content=readme), 3-day trial, no automatic charges

## What you can ask

- Who is waiting for an answer, and for how long?
- Whom do I need to call back today?
- What did we agree with this customer? Draft a reply.
- Which deals should move to the next stage?
- How did each manager work this week: replies, calls, won deals?

Every message to a customer and every CRM change waits for your explicit yes. The assistant sees only what you can see.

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

Or install the plugin: the same server plus five ready roles (daily digest, find customers ready to buy, reply to a
customer, sales team report, end of day). Claude picks the right one from an ordinary question.

```
/plugin marketplace add tehprof/tehprof-dialogs
/plugin install tehprof-dialogs@tehprof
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

## What the service does

- **WhatsApp** three ways: by QR code (unofficial, a number can be restricted), the official WhatsApp Business Platform
  (Cloud API), or Coexistence, where the number keeps working in the WhatsApp Business app
- **Calls**: WhatsApp calls in the CRM with history and recording; Telegram and MAX calls; ordinary telephony
- **CRM**: Bitrix24 (Market app and robots), amoCRM/Kommo (tasks, Salesbot), 1C (chats and calls in the 1C window)
- **Team**: roles and access per line, distribution of new conversations, templates, scheduled messages, analytics
- **Apps**: web, Windows, iPhone, iPad and Android. Interface in English, Russian and Kazakh
- Instagram Direct and Facebook Messenger open to customers after Meta's app review

## For developers

The Gateway API sends messages and templates, delivers signed webhooks and works with n8n; the Calls API has a Python SDK.
It is separate from the MCP server and uses its own key.
[Gateway API guide](https://dialogs.tehprof.kz/help/gateway-api/?lang=en&utm_source=github&utm_medium=mcp&utm_content=readme) ·
[Calls API](https://dialogs.tehprof.kz/help/calls-api/?lang=en&utm_source=github&utm_medium=mcp&utm_content=readme) ·
[OpenAPI schema](https://dialogs.tehprof.kz/api/v1/gw/schema/)

## Prices

Per line (one working number) per month, in Kazakhstani tenge, the same for every country:

| WhatsApp by QR code | Price |
| --- | --- |
| Chats | 12,000 KZT |
| Chats and calls | 22,000 KZT |
| Chats, groups and calls | 25,000 KZT |
| Calls only | 15,000 KZT |

Official WhatsApp API: chats 18,000 KZT, chats and calls 33,000 KZT. Coexistence: chats 18,000 KZT, chats and calls
28,000 KZT. Telegram and MAX: chats 12,000 KZT, chats and calls 22,000 KZT. Meta's own fees are not included.
Current list with connection fees: [pricing.md](https://dialogs.tehprof.kz/pricing.md).

## Русский · Қазақша

**WhatsApp, Telegram и MAX в Битрикс24, amoCRM и 1С**: переписка и звонки в карточке клиента. Подключите ChatGPT, Claude
или Gemini и спросите, кто ждёт ответа и кому перезвонить. [Сайт](https://dialogs.tehprof.kz/?utm_source=github&utm_medium=mcp&utm_content=readme) ·
[Как подключить ИИ-помощника](https://dialogs.tehprof.kz/help/ai-assistants/?utm_source=github&utm_medium=mcp&utm_content=readme)

**WhatsApp, Telegram және MAX Bitrix24, amoCRM және 1C ішінде**: хат алмасу мен қоңыраулар клиент карточкасында.
[Сайт](https://dialogs.tehprof.kz/?lang=kk&utm_source=github&utm_medium=mcp&utm_content=readme)

## Help

[Guide for every assistant](https://dialogs.tehprof.kz/help/ai-assistants/?lang=en&utm_source=github&utm_medium=mcp&utm_content=readme) ·
[support@tehprof.kz](mailto:support@tehprof.kz) · Developer: [TehProf.kz](https://tehprof.kz), Kazakhstan
