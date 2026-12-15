# JavaScript

The official TypeScript/JavaScript client for Node.js and edge runtimes.

## Install

Run the [Quickstart](../guides/quickstart.md) first, then call the [users endpoint](../api/endpoints/users.md).

```bash
npm install @example/sdk
```

## Quick example

Configure `API_TOKEN` in your [environment](../guides/configuration/environment.md#variables) and instantiate the client:

```ts
import { ExampleClient } from '@example/sdk';

const client = new ExampleClient({
  token: process.env.API_TOKEN!,
  timeoutMs: 15_000,
});

const { items } = await client.users.list({ limit: 10 });
console.log(items.map((user) => user.email));
```

## Handling webhooks

Use `verifyWebhookSignature` to validate incoming requests described in the [webhooks reference](../api/endpoints/webhooks.md):

* Pass the raw request payload string.
* Pass the `X-Example-Signature` header value.
* Pass your `WEBHOOK_SECRET` environment variable.
