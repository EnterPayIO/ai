---
name: setup
description: Connect this project to the EnterPay testing environment - sign up, complete KYB, add the API key, check the connection, and connect the MCP server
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

## 5. Connect the MCP server

The plugin includes the EnterPay MCP server, which lets you work with the user's testing account directly. Check whether EnterPay MCP tools such as `get_account_info` are available to you. If they are not, skip to the matching "Not available" case below.

Call `get_account_info`. It only reads data. Then follow the case that matches:

- **It returns the account:** tell the user the business name, the key's mode, and whether `payments_enabled` is `true`. Ask the user to confirm that this is the account they expect. In Claude Code, a claude.ai connector for the same EnterPay MCP URL takes priority over the plugin's server and uses its own key. If the account is not the expected one, ask the user to turn that connector off and start a new session. If `payments_enabled` is `false`, KYB is not approved yet, so reads work but creating payments does not.
- **The mode is live:** warn the user that the MCP server is connected to their production account, where checkouts are real. Do not create or expire anything. This command is for the testing environment, so suggest a `sk_test_` key with `https://dev-mcp.enterpay.com/mcp`.
- **It returns `invalid_api_key` or `key_revoked`:** the server is reachable but the key was rejected. Ask the user to check that the key was copied in full, and that key and URL match: `sk_test_` with `https://dev-mcp.enterpay.com/mcp`, `sk_live_` with `https://mcp.enterpay.com/mcp`. A key from the other environment is rejected too. They correct it with `/plugin configure enterpay@enterpay` in Claude Code, or `ENTERPAY_API_KEY` in Cursor, then start a new session or restart Cursor.
- **Not available in Claude Code:** tell the user to run `/plugin configure enterpay@enterpay`, enter the same `sk_test_` key from the dashboard (not by pasting it into the chat), keep the testing MCP server URL, and start a new session.
- **Not available in Cursor:** tell the user to set `ENTERPAY_API_KEY` to the key in the environment Cursor starts from, then restart Cursor.

The MCP server is optional. Skip this step if the user does not want it.

## 6. Next steps

Tell the user what comes next:

1. **Create a webhook endpoint** on https://dev.pos.enterpay.io/dashboard/webhooks, and add its signing secret (`whsec_…`) to the env file as `ENTERPAY_WEBHOOK_SECRET`. The endpoint must be a public HTTPS URL, so during local development use an HTTPS tunnel, for example ngrok or Cloudflare Tunnel.
2. **Create the first checkout session.** Offer to write the code, following the `enterpay-best-practices` skill.
