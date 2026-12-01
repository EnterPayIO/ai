# EnterPay API errors

Every error response has this shape:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Amount is too small for the selected token/network. Increase the amount or choose a different token/network.",
    "param": "amount"
  }
}
```

`param` names the field to fix and is only present on some `validation_error` responses. Other errors have only `code` and `message`. Branch on the HTTP status and `error.code`, never on `message`.

| HTTP | `code` | Cause | What to do |
|---|---|---|---|
| 400 | `validation_error` | A request field is missing or invalid. | Fix the field named in `param`. Do not retry unchanged. |
| 401 | `missing_api_key` | No `Authorization: Bearer <key>` header, or a malformed one. | Send the header with the full key. |
| 401 | `invalid_api_key` | The key does not exist on this environment. | Check the key was copied fully, and that `sk_test_` keys go to `dev-api.enterpay.io` and `sk_live_` keys to `api.enterpay.io`. |
| 401 | `key_revoked` | The key was revoked in the dashboard. | Create a new key and update the server's secret. |
| 403 | `kyb_required` | A write call from an account without approved KYB. | Finish KYB verification in the dashboard. Read calls still work. |
| 403 | `insufficient_scope` | The key lacks the scope this call needs. | Use a key with `write` scope for create and expire calls. |
| 404 | `not_found` | The ID does not exist for this account and environment. | Check the ID, and that it was created on the same environment (testing vs production) as the key. |
| 404 | `wrong_host` | The API was called on the dashboard host instead of the API host. | Use `https://dev-api.enterpay.io/v1` (testing) or `https://api.enterpay.io/v1` (production). |
| 409 | `transaction_in_flight` | Expiring a session after the customer already got payment instructions. | Do not expire it. Wait for the payment result. |
| 409 | `validation_error` | A create call reused an `Idempotency-Key` with a different request body. | Send a new key for the new request, or retry with exactly the original body. |
| 429 | `rate_limited` | Too many requests. | Wait for the `Retry-After` header (seconds), then retry. |
| 500, 502 | `internal_error` | An error at EnterPay or its payment provider. | Retry with the same `Idempotency-Key`. If it continues, contact EnterPay support. |

## Retry rules

- Retry `429` (after `Retry-After`), `500`, `502`, and network timeouts, with backoff.
- Always reuse the same `Idempotency-Key` when retrying a create call, so a retry never creates a second session or payment.
- Never retry `400`, `401`, `403`, or `404` without changing the request.
