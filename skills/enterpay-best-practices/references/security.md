# EnterPay security

## API keys

- Every EnterPay API key is a secret server key. Testing keys start with `sk_test_`, production keys with `sk_live_`.
- Keys are created in the dashboard of each environment. The full key is shown only once, at creation.
- Store keys in the platform's secrets vault when one exists, for example Google Cloud Secret Manager, AWS Secrets Manager, Azure Key Vault, or a Vercel sensitive environment variable. Fall back to a server-side environment variable such as `ENTERPAY_API_KEY`.
- Never put a key in source code, committed `.env` files, browser or mobile code, or `NEXT_PUBLIC_*` / `VITE_*` variables.
- Use separate keys per environment and service, so one leaked key can be revoked without breaking the others.
- Never log the `Authorization` header or the key.

## Finding leaked keys in code

- A string starting with `sk_live_` in source code is a live EnterPay key. Treat it as leaked: tell the user to revoke it immediately.
- A string starting with `sk_test_` is a testing key. Warn that keys must not be in code, and move it to the environment.
- Do not repeat a found key back in full. Refer to it by its prefix only (for example `sk_live_aB3x…`).

## If a key leaks

1. Revoke the key in the dashboard. Requests with it fail with `401 key_revoked` from then on.
2. Create a new key and update the secret on the server.
3. Check the key's "Last used" time and recent payments in the dashboard for activity you do not recognise.
4. Remove the key from the code and its history, or treat the repository as exposed.

## Webhook secrets

- Each webhook endpoint has its own signing secret, shown only once when the endpoint is created. Store it like an API key, never in client code.
- Verify the `EnterPay-Signature: t=<unix_seconds>,v1=<hex>` header on every webhook: compute HMAC-SHA256 of `<t>.<raw request body>` with the full secret, including its `whsec_` prefix, compare it to `v1` in constant time, and reject timestamps older than 5 minutes.
- Use the raw request body exactly as received. Parsing and re-serialising the JSON changes the bytes and breaks the signature.
- Rotate the secret from the Webhooks page in the dashboard if it may have leaked, then update it on the server.

## Least privilege

- Keys have `read` and/or `write` scope. Write scope is needed only for creating checkout sessions or payment intents and expiring sessions.
