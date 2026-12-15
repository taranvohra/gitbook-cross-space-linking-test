# Webhooks

Receive real-time HTTP callbacks when users or workspace resources change.

## Supported events

* `user.created` — Fired when a new user joins the workspace.
* `user.updated` — Fired when a user's profile or role changes.
* `user.deleted` — Fired when a user is removed.

## Payload format

```json
{
  "id": "evt_01J9WEBHOOK",
  "type": "user.created",
  "createdAt": "2026-12-15T10:00:00Z",
  "data": {
    "id": "usr_01J9EXAMPLE",
    "email": "ada@example.com"
  }
}
```

## Verifying signatures

Every delivery includes an `X-Example-Signature` HMAC-SHA256 header computed with your `WEBHOOK_SECRET` from [Environment](../../guides/configuration/environment.md#variables).

1. Read the raw request body before JSON parsing.
2. Compute the HMAC-SHA256 digest with `WEBHOOK_SECRET`.
3. Compare using a constant-time comparison function, or use the helper in the [JavaScript SDK](../../sdks/javascript.md#handling-webhooks).

To test your integration end to end, follow the [Quickstart verification steps](../../guides/quickstart.md#verify-setup).
