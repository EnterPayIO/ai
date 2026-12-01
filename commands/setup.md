---
name: setup
description: Connect this project to the EnterPay testing environment - sign up, complete KYB, add the API key, and check the connection
---

# EnterPay setup

Connect the user's project to the EnterPay **testing** environment, where payments are simulated and no real funds move. Work through the steps in order and stop to wait for the user where a step says so.

Never print, repeat, or log the API key. Never ask the user to paste the key into the chat. Refer to a key only by its prefix, for example `sk_test_`.

## 1. Find the env file

Look in the project root for `.env.local`, then `.env`. Use the first one that exists. If neither exists, use `.env.local` for Next.js projects and `.env` for everything else.

Check whether it already has `ENTERPAY_API_KEY` and `ENTERPAY_API_BASE_URL`. Check only that the names are present. Do not print the values.

## 2. Make sure the env file is not committed

Check that `.gitignore` covers the env file. If it does not, add the file name to `.gitignore` and tell the user.

## 3. Get a testing key

If `ENTERPAY_API_KEY` is missing, give the user these steps, then wait until they say it is done:

1. Sign up for a testing account: https://dev.enterpay.io/register
2. Complete business verification (KYB) in the dashboard. API keys and webhooks unlock once it is approved, on the testing environment too.
3. Create an API key on https://dev.pos.enterpay.io/dashboard/api-keys. The full key is shown only once.
4. Add these two lines to the env file themselves:

   ```
   ENTERPAY_API_KEY=<the key from the dashboard>
   ENTERPAY_API_BASE_URL=https://dev-api.enterpay.io/v1
   ```

If only `ENTERPAY_API_BASE_URL` is missing, add `ENTERPAY_API_BASE_URL=https://dev-api.enterpay.io/v1` to the env file.

## 4. Check the connection

Run this from the project root, with `ENV_FILE` set to the env file from step 1. It reads the key from the file without printing it, and calls a read-only endpoint:

```bash
ENV_FILE=.env.local
read_env() { grep -E "^$1=" "$ENV_FILE" | tail -n 1 | cut -d= -f2- | tr -d "\"'\r"; }
KEY=$(read_env ENTERPAY_API_KEY)
BASE=$(read_env ENTERPAY_API_BASE_URL)
echo "Key prefix: $(printf '%s' "$KEY" | cut -c1-8)"
printf 'Authorization: Bearer %s' "$KEY" \
  | curl -sS -H @- -w '\nHTTP %{http_code}\n' "${BASE:-https://dev-api.enterpay.io/v1}/quote-currencies" \
  | tail -c 400
```

Read the result:

- `HTTP 200`: the project is connected. Tell the user which quote currencies came back.
- `HTTP 401`: read the `error.code` and follow the matching row in the skill's `references/errors.md`. Check that the key was copied in full, and that a `sk_test_` key is used with `https://dev-api.enterpay.io/v1`.
- Anything else: explain the `error.code` using `references/errors.md`.

If the key prefix is `sk_live_`, warn the user that it is a production key: it does not work on the testing environment and must stay out of development setups.

## 5. Next steps

Tell the user what comes next:

1. **Create a webhook endpoint** on https://dev.pos.enterpay.io/dashboard/webhooks, and add its signing secret (`whsec_…`) to the env file as `ENTERPAY_WEBHOOK_SECRET`. The endpoint must be a public HTTPS URL, so during local development use an HTTPS tunnel, for example ngrok or Cloudflare Tunnel.
2. **Create the first checkout session.** Offer to write the code, following the `enterpay-best-practices` skill.
