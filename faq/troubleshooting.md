# Troubleshooting

## Invalid token

Check your [environment variables](../guides/configuration/environment.md#variables) and the [OAuth](../api/endpoints/auth.md#oauth) setup.

Links in code are never rewritten: `../guides/quickstart.md`

```markdown
[Quickstart](../guides/quickstart.md)
```

## Rate limited

If requests fail with `429 Too Many Requests`, wait for the number of seconds in the `Retry-After` header before retrying.
