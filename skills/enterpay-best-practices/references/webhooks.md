# EnterPay webhooks

EnterPay sends an HTTPS `POST` to your webhook endpoint when a payment changes. Create the endpoint on the Webhooks page of the dashboard, separately on each environment. The signing secret (`whsec_…`) is shown once, when the endpoint is created.

## Events

| Event | Meaning | What to do |
|---|---|---|
| `checkout.session.completed` | The payment is complete. | Fulfil the order. |
| `checkout.session.expired` | The session ended without a completed payment. | Release the order. A late payment can still arrive, see below. |
| `checkout.session.failed` | The payment failed. | Do not fulfil. |
| `transaction.detected` | A payment was seen on the network. | Show "payment pending". Do not fulfil. |
| `transaction.confirmed` | The payment was confirmed on the network. | Do not fulfil yet. Wait for `checkout.session.completed`. |
| `transaction.underpaid` | Less than the requested amount was paid. | Do not fulfil. |
| `transaction.manual_review` | The payment needs a review by EnterPay. | Do not fulfil. Wait for the final session event. |
| `transaction.failed` | The payment failed. | Do not fulfil. |
| `transaction.expired` | No payment arrived in time. | Do not fulfil. |

Fulfil only on `checkout.session.completed`.

## Payload

```json
{
  "id": "evt_...",
  "type": "checkout.session.completed",
  "created": 1767225600,
  "data": {
    "object": {
      "id": "<checkout session ID>",
      "transaction_id": "<transaction ID or null>",
      "status": "complete"
    }
  }
}
```

The request also carries an `EnterPay-Event` header with the event type, and an `EnterPay-Signature` header.

The payload does not include the amount. Before fulfilling, get the session with `GET /v1/checkout/sessions/{id}` from your server, and check its `status`, `amount_cents`, and `currency` against your order. A completed session has `status: "complete"`.

## Handle a webhook

1. Read the raw request body. Do not parse it first: parsing and re-serialising the JSON changes the bytes and breaks the signature.
2. Verify the `EnterPay-Signature` header. Reject the request with `400` if it fails.
3. Store the event, then return a `2xx` within 10 seconds. Do slow work, such as emails or shipping, after responding.
4. Process the event: check the status with the API, then fulfil.

The endpoint must be a public HTTPS URL: `localhost` and private network addresses are rejected, and redirects are not followed. To receive webhooks while developing locally, expose your server through an HTTPS tunnel, for example ngrok or Cloudflare Tunnel, and register the tunnel URL.

## Verify the signature

The header looks like `EnterPay-Signature: t=<unix_seconds>,v1=<hex>`. The `v1` value is the HMAC-SHA256 of `<t>.<raw body>`, keyed with the endpoint's full signing secret, including its `whsec_` prefix. Reject timestamps older than 5 minutes.

Node.js with Express:

```js
import crypto from "node:crypto";
import express from "express";

const app = express();

app.post(
  "/webhooks/enterpay",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const rawBody = req.body.toString("utf8");
    const isValid = verifyEnterPaySignature(
      rawBody,
      req.get("EnterPay-Signature"),
      process.env.ENTERPAY_WEBHOOK_SECRET
    );
    if (!isValid) return res.sendStatus(400);

    const event = JSON.parse(rawBody);
    try {
      await saveEventForProcessing(event);
    } catch {
      // A non-2xx reply makes EnterPay retry the delivery later.
      return res.sendStatus(500);
    }
    res.sendStatus(200);
  }
);

function verifyEnterPaySignature(rawBody, header, secret, toleranceSeconds = 300) {
  if (!header || !secret) return false;
  const parts = Object.fromEntries(header.split(",").map((part) => part.split("=", 2)));
  const timestamp = Number(parts.t);
  if (!Number.isInteger(timestamp) || !parts.v1) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - timestamp) > toleranceSeconds) return false;

  const expected = crypto
    .createHmac("sha256", secret)
    .update(`${timestamp}.${rawBody}`)
    .digest();
  const received = Buffer.from(parts.v1, "hex");
  return received.length === expected.length && crypto.timingSafeEqual(received, expected);
}
```

Python:

```python
import hashlib
import hmac
import time


def verify_enterpay_signature(raw_body: bytes, header: str | None, secret: str, tolerance: int = 300) -> bool:
    if not header or not secret:
        return False
    parts = dict(part.split("=", 1) for part in header.split(",") if "=" in part)
    try:
        timestamp = int(parts["t"])
        received = parts["v1"]
    except (KeyError, ValueError):
        return False
    if abs(time.time() - timestamp) > tolerance:
        return False

    signed_payload = f"{timestamp}.".encode() + raw_body
    expected = hmac.new(secret.encode(), signed_payload, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected.encode(), received.encode())
```

In Flask, pass `request.get_data()`. In Django, pass `request.body`.

## Delivery

- Events can be delivered more than once. Before fulfilling, check that the order is not already fulfilled, or track the session ID together with the event type.
- Events can arrive out of order. Decide from the current status returned by the API, not from the order events arrive in.
- A late payment can complete a session after `checkout.session.expired`. When `checkout.session.completed` arrives for an order you already released, do not drop it: fulfil the order or contact the customer.
- If your endpoint does not return a `2xx`, EnterPay retries with increasing delays for about 3 days. An endpoint that keeps failing is disabled. Re-enable it on the Webhooks page once it is fixed, then list checkout sessions to catch any orders you missed.
