# EnterPay AI

Skills and plugins that help AI coding agents integrate [EnterPay](https://enterpay.com) crypto payments.

## Install

### Claude Code

```
/plugin marketplace add EnterPayIO/ai
/plugin install enterpay@enterpay
```

### Cursor

```bash
git clone https://github.com/EnterPayIO/ai.git ~/.cursor/plugins/local/enterpay
```

Then restart Cursor.

Codex support is coming.

## Skills

| Skill | Use it for |
|---|---|
| `enterpay-best-practices` | Core rules for EnterPay integrations: API keys, testing vs production environments, idempotency, amounts, and fulfilment. References for payment intents, webhooks, errors, and security. |

## Commands

| Command | Use it for |
|---|---|
| `/enterpay:setup` | Connect a project to the testing environment: sign up, complete KYB, add the API key to your env file, and check the connection. |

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
