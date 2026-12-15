# Quickstart

Get up and running with the CLI and SDK in under five minutes.

## Install

Install the CLI globally using npm or Homebrew, then [create an API token](../api/endpoints/auth.md#api-tokens).

```bash
npm install -g @example/cli
example-cli --version
```

## Configure

Point the CLI at the [users endpoint](../api/endpoints/users.md) and read what changed in the [2026 changelog](../changelog/2026.md).

1. Export your token in your shell as described in [Environment](configuration/environment.md#variables).
2. Choose a client library such as the [JavaScript SDK](../sdks/javascript.md) if you are integrating into an app.
3. Subscribe to [webhook events](../api/endpoints/webhooks.md) for real-time updates.

## Verify setup

Run a quick health check to confirm your credentials work:

```bash
example-cli whoami
example-cli users list --limit 5
```

{% include "../api/.gitbook/includes/token-warning.md" %}
