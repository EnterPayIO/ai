---
name: enterpay-best-practices
description: Rules and references for any code that calls the EnterPay Payments API to accept crypto payments settled in USDC. Use when integrating EnterPay checkout sessions, payment intents or webhooks, handling EnterPay API keys, choosing between the testing and production environments, or debugging EnterPay API errors.
---

# EnterPay best practices

EnterPay lets merchants accept crypto payments. Customers pay in crypto. Merchants are settled in USDC and receive the matching amount in their local currency in their bank account. Fees and payout timing are not part of the API; point merchants to https://enterpay.com/pricing instead of guessing.

Before writing integration code, check the current API contract at https://dev-api.enterpay.io/llms.txt and https://dev-api.enterpay.io/docs. Answer narrow questions directly.

## Environments

| | Testing | Production |
|---|---|---|
| Sign up | https://dev.enterpay.io/register | https://enterpay.com/register |
| API base URL | `https://dev-api.enterpay.io/v1` | `https://api.enterpay.io/v1` |
| Dashboard | https://dev.pos.enterpay.io/dashboard | https://pos.enterpay.io/dashboard |
| API keys | `sk_test_…` | `sk_live_…` |
| Payments | Simulated, no real funds move. A payment confirms automatically a few seconds after the customer picks a currency on checkout, or after a payment intent is created. | Real crypto payments |

The two environments are fully separate: separate accounts, keys, webhook endpoints, and data. A key only works on its own environment.

## MCP tools

If EnterPay MCP tools such as `get_account_info` are available, use them to check the account, look up sessions and transactions, and search the docs instead of guessing. Tool results start with **TEST MODE** or **LIVE MODE**. In live mode, created checkouts and payment intents are real, so confirm with the user before calling a create or expire tool.

## Choose the flow

- **Checkout sessions (default).** `POST /v1/checkout/sessions`, then redirect the customer to the returned `checkout_url`. The customer chooses a cryptocurrency and pays on EnterPay's hosted page. Use this unless the merchant needs its own payment screen. Useful options: `metadata.order_id` to link the session to your order, `metadata.allowed_assets` (for example `["USDT", "USDC"]`) to limit which cryptocurrencies the customer can choose, `expires_in` in seconds (default 1800), and `success_url` / `cancel_url`, which must be HTTPS (`http://localhost` is rejected).
- **Payment intents (custom flow).** Only when the merchant wants to fully customise its own checkout screen. `POST /v1/payment-intents` returns a deposit address and the exact amount to send, which the merchant shows itself. See [references/payment-intents.md](references/payment-intents.md).
- **WooCommerce.** Do not build a custom gateway. Use the official EnterPay for WooCommerce plugin from https://enterpay.com/industries/woocommerce, with the setup guide at https://enterpay.com/EnterPay-WooCommerce-Setup-Guide.pdf.

## Critical rules

- **Build against the testing environment first.** Create a separate account on the testing dashboard, then switch to production only when the integration works end to end.
- **Read the API key and base URL from server-side configuration**, for example `ENTERPAY_API_KEY` and `ENTERPAY_API_BASE_URL`, so switching environments is a configuration change, not a code change.
- **API keys are secret server keys.** Use a secrets vault or a server-side environment variable. Never put a key in browser code, mobile apps, `NEXT_PUBLIC_*` / `VITE_*` variables, or a repository. Send it as `Authorization: Bearer <key>`.
- **KYB comes first.** An account needs approved business verification (KYB) before it can create API keys or webhook endpoints, on the testing environment too. Creating checkout sessions or payment intents, and expiring sessions, also needs a key with `write` scope.
- **Send an `Idempotency-Key` on every create call** (`POST /v1/checkout/sessions`, `POST /v1/payment-intents`), for example your order ID. A retry with the same key and body returns the original response. The same key with a different body returns `409`. Retry with exactly the same JSON body: a changed field, or even a different field order, counts as a different body. Keys are kept for 24 hours.
- **Amounts are integers in minor units.** With `currency: "USD"`, `5000` means $50.00. Check `minor_unit` with `GET /v1/quote-currencies`.
- **Fulfil orders only after confirmation.** A customer returning to `success_url` is not proof of payment. Wait for a webhook whose `EnterPay-Signature` header you verified against the raw request body, or check the status from your server.
- **Reconcile from the API.** `GET /v1/checkout/sessions` lists sessions newest first and returns `{ "sessions": [...], "count": n }`. Pass `limit` (up to 100) and, for the next page, `cursor` set to the `id` of the last session you received. Stop paging once `created_at` (an ISO 8601 date-time) is older than your window. Use it to catch any order whose webhook you missed.
- **Session fields to check.** A checkout session has `status` (`open`, `complete`, `expired`, `failed`), `amount_cents`, `currency`, and `metadata.order_id`.

## References

Read the matching file before answering or writing code. Paths are relative to this skill's folder.

| Task | Reference |
|---|---|
| Building a custom checkout screen with payment intents | [references/payment-intents.md](references/payment-intents.md) |
| Receiving webhooks, verifying signatures, or fulfilling orders | [references/webhooks.md](references/webhooks.md) |
| An EnterPay API call returns an error | [references/errors.md](references/errors.md) |
| Storing, rotating, or leaking API keys and webhook secrets | [references/security.md](references/security.md) |
