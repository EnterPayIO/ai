# EnterPay AI

Skills, commands and an MCP server that help AI coding agents integrate [EnterPay](https://enterpay.com) crypto payments.

## Install

### Claude Code

```
/plugin marketplace add EnterPayIO/ai
/plugin install enterpay@enterpay
```

The install asks for your **EnterPay API key**, which connects the MCP server. Use a `sk_test_…` key from the testing dashboard. Claude Code stores it in its credential store, not in `settings.json`.

If you only want the skills and commands, press Esc to skip the key. They still work, but the MCP server shows as failed until you add a key. To hide the error, turn the server off in `/mcp`.

The **EnterPay MCP server URL** option defaults to the testing server. Change it to `https://mcp.enterpay.com/mcp` only together with a `sk_live_…` key.

Change either option later with `/plugin configure enterpay@enterpay`, then start a new session.

If you already have a claude.ai connector for the same EnterPay MCP URL, Claude Code uses the connector instead of the plugin's server, with the connector's key. Turn the connector off to use the key you entered in the plugin.

### Cursor

```bash
git clone https://github.com/EnterPayIO/ai.git ~/.cursor/plugins/local/enterpay
```

For the MCP server, set `ENTERPAY_API_KEY` to a `sk_test_…` key in the environment Cursor starts from, then restart Cursor. The plugin connects to the testing server.

To use production, leave the plugin files unchanged, so `git pull` keeps updating them. Add the production server to your own `~/.cursor/mcp.json` instead, and set `ENTERPAY_LIVE_API_KEY` to a `sk_live_…` key:

```json
{
  "mcpServers": {
    "enterpay-production": {
      "url": "https://mcp.enterpay.com/mcp",
      "headers": { "Authorization": "Bearer ${env:ENTERPAY_LIVE_API_KEY}" }
    }
  }
}
```

Codex support is coming.

## Skills

| Skill | Use it for |
|---|---|
| `enterpay-best-practices` | Core rules for EnterPay integrations: API keys, testing vs production environments, idempotency, amounts, and fulfilment. References for payment intents, webhooks, errors, and security. |

## Commands

| Command | Use it for |
|---|---|
| `/enterpay:setup` | Connect a project to the testing environment: sign up, complete KYB, add the API key to your env file, check the connection, and connect the MCP server. |

## MCP server

The plugin connects your agent to the EnterPay MCP server, so it can work with your account directly: check the account, read and create checkout sessions and payment intents, look up transactions, and search the API docs.

| Tool | What it does |
|---|---|
| `get_account_info` | Business name, key mode and scopes, and verification status. Read-only, so use it to check the connection. |
| `list_quote_currencies`, `list_pay_currencies` | Currencies you can price in, and cryptocurrencies customers can pay with |
| `create_checkout_session`, `list_checkout_sessions`, `get_checkout_session`, `expire_checkout_session` | Hosted checkout sessions |
| `create_payment_intent`, `get_payment_intent` | Payment intents for a custom checkout screen |
| `get_transaction` | A single transaction |
| `search_enterpay_docs` | Search the API reference and guides |

Every tool result starts with **TEST MODE** or **LIVE MODE**. With a `sk_live_…` key, the agent creates real checkouts that customers can pay, so check what it is about to create.

To use the MCP server without the plugin, for example in VS Code, Codex or Gemini CLI, see the [MCP guide](https://api.enterpay.io/docs/guides/mcp).

| | Testing | Production |
|---|---|---|
| MCP server | `https://dev-mcp.enterpay.com/mcp` | `https://mcp.enterpay.com/mcp` |

## Environments

| | Testing | Production |
|---|---|---|
| Sign up | https://dev.enterpay.io/register | https://enterpay.com/register |
| API | `https://dev-api.enterpay.io/v1` | `https://api.enterpay.io/v1` |
| Dashboard | https://dev.pos.enterpay.io/dashboard | https://pos.enterpay.io/dashboard |
| API keys | `sk_test_…` | `sk_live_…` |

Build against testing first. API keys are **secret**: keep them on your server, never in browser code or a repository.

## Links

- API docs: https://dev-api.enterpay.io/docs (testing), https://api.enterpay.io/docs (production)
- Security: see [SECURITY.md](SECURITY.md)

## License

[MIT](LICENSE)
