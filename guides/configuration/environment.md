# Environment

Configure runtime behavior with environment variables before invoking the CLI or SDKs.

## Variables

Set `API_TOKEN` to a token from [authentication](../../api/endpoints/auth.md#api-tokens).

* `API_TOKEN` — Required bearer token used to authenticate API requests.
* `API_BASE_URL` — Optional override for staging or self-hosted endpoints (defaults to `https://api.example.com/v1`).
* `API_TIMEOUT_MS` — Request timeout in milliseconds (defaults to `10000`).
* `WEBHOOK_SECRET` — Signing secret used to verify payloads from the [webhooks endpoint](../../api/endpoints/webhooks.md).

```bash
export API_TOKEN="tok_live_example123"
export API_BASE_URL="https://api.example.com/v1"
export API_TIMEOUT_MS="15000"
```

The [Python SDK](../../sdks/python.md) and [JavaScript SDK](../../sdks/javascript.md) read the same variables.
