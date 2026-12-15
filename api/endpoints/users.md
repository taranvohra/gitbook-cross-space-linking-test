# Users

Manage and query workspace users over HTTP.

List users with the [JavaScript SDK](../../sdks/javascript.md) or configure your [environment](../../guides/configuration/environment.md) first.

## List users

`GET /v1/users`

### Query parameters

* `limit` (integer, optional) — Maximum number of users to return per page (default `25`, max `100`).
* `cursor` (string, optional) — Pagination cursor from a previous response.
* `role` (string, optional) — Filter by role (`admin`, `editor`, or `viewer`).

### Example request

```bash
curl -sS "https://api.example.com/v1/users?limit=10" \
  -H "Authorization: Bearer $API_TOKEN"
```

### Example response

```json
{
  "items": [
    {
      "id": "usr_01J9EXAMPLE",
      "email": "ada@example.com",
      "role": "admin"
    }
  ],
  "nextCursor": "cur_01J9NEXT"
}
```

## Rate limits

Responses include `X-RateLimit-Remaining` and `Retry-After` headers. For event-driven updates instead of polling, configure [webhooks](./webhooks.md).
