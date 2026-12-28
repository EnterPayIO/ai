# EnterPay AI

Skills, commands and an MCP server that help AI coding agents integrate [EnterPay](https://enterpay.com) crypto payments.

## Install

### Claude Code

```
/plugin marketplace add EnterPayIO/ai
/plugin install enterpay@enterpay
```

Claude Code asks for two options when you enable the plugin:

- **EnterPay API key**: connects the MCP server. Use a `sk_test_…` key from the testing dashboard. Leave it empty if you only want the skills and commands.
- **EnterPay MCP server URL**: defaults to the testing server. Change it to the production server only with a `sk_live_…` key.

Change either one later with `/plugin configure enterpay@enterpay`. The key is stored in Claude Code's credential store, not in `settings.json`.

### Cursor

```bash
git clone https://github.com/EnterPayIO/ai.git ~/.cursor/plugins/local/enterpay
```

For the MCP server, set `ENTERPAY_API_KEY` to a `sk_test_…` key in the environment Cursor starts from, then restart Cursor. The plugin connects to the testing server. To use production, change the `url` in `mcp.json` to `https://mcp.enterpay.com/mcp` and use a `sk_live_…` key.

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
