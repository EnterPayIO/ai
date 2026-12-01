# EnterPay payment intents (custom checkout)

Use payment intents only when the merchant builds its own payment screen. Otherwise, redirect to EnterPay's hosted checkout with a checkout session.

## Flow

1. **List the supported currencies.** `GET /v1/pay-currencies` returns `token`/`network` pairs. Show `display_name` to the customer, and keep its `token` and `network` for the next call. Read the list from the API instead of hardcoding it.
2. **Create the payment intent** from your server with an `Idempotency-Key`:

   ```json
   POST /v1/payment-intents
   {
     "amount": 5000,
     "currency": "USD",
     "token": "USDT",
     "network": "ERC20",
     "reference_id": "order_123"
   }
   ```

   Optional fields: `description`, `customer_email`, `metadata`, and `expires_in` (seconds).
3. **Show the payment instructions** from the response:
   - `address`: where the customer sends the funds
   - `amount`: the exact token amount to send. Show it exactly as returned, as a string. Do not round or convert it.
   - the network (from `display_name`), so the customer sends on the right one
   - `payin_extra_id`, when it is not `null`: a memo or destination tag the customer must include with the transfer
   - `expires_at`: when the instructions stop being valid
4. **Wait for the result.** Use webhooks (see [webhooks.md](webhooks.md)), or check `GET /v1/transactions/{transaction_id}` from your server. Fulfil only on `checkout.session.completed`, or when the transaction status is `complete`.
5. **If it expires**, create a new payment intent with a new `Idempotency-Key`. Do not show an expired address again.

## Field traps

- **Two different amounts.** In the request, `amount` is the order amount in minor units of `currency` (`5000` = $50.00). In the response, `amount` is the token amount to send (for example `"50.25"`), and `amount_cents` is the order amount.
- **One ID for webhooks.** The payment intent `id` is the ID that webhooks carry in `data.object.id`, and it works with `GET /v1/checkout/sessions/{id}`. Store `id` and `transaction_id` with the order.
- **Payment intents are write calls.** They need a key with `write` scope and an account with approved KYB.

## Errors on create

| HTTP | `code` | `param` | What to do |
|---|---|---|---|
| 400 | `validation_error` | `amount` | The amount is below the minimum for this token and network. Increase it or offer another currency. |
| 400 | `validation_error` | `token` | This currency is not available for this amount right now. Offer another currency, or change the amount. |
| 400 | `validation_error` | `network` | This `token`/`network` pair is not supported. Use a pair from `GET /v1/pay-currencies`. |
| 502 | `internal_error` | | The payment instructions could not be created. Retry with the same `Idempotency-Key`. |

For other errors, see [errors.md](errors.md).
