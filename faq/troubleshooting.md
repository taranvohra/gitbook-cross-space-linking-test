# Troubleshooting

## Invalid token

Check your [environment variables](../guides/configuration/environment.md#variables) and the [OAuth](../api/endpoints/auth.md#oauth) setup.

Links in code are never rewritten: `../guides/quickstart.md`

{% code collapsedlinecount="10" %}
```markdown
[Quickstart](../guides/quickstart.md)
```
{% endcode %}

## Not found

A `404` usually means the token cannot see the resource. Check the token's scopes.

## Rate limited

If requests fail with `429 Too Many Requests`, wait for the number of seconds in the `Retry-After` header before retrying.

## Timeouts

Requests time out after 30 seconds. Split large exports into smaller batches, edited from GitBook via the API.
