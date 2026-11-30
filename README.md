# Unipile Node SDK

TypeScript SDK for the Unipile API.

This SDK is only for **Unipile API v2**. Use https://github.com/unipile/unipile-node-sdk for Unipile API v1.

## Installation

```sh
npm install @unipile/sdk
```

## Usage

Set `UNIPILE_API_KEY` in your environment and configure the shared client once at startup. SDK classes use this client by default.

```ts
import { client, UnipileAccounts } from "@unipile/sdk";

client.setConfig({ auth: process.env.UNIPILE_API_KEY });

const accounts = new UnipileAccounts();
const { data } = await accounts.listAccounts();
```

If you need different credentials for an instance, pass it a dedicated client.

```ts
import { createClient, UnipileAccounts } from "@unipile/sdk";

const accounts = new UnipileAccounts({
  client: createClient({
    baseUrl: "https://api.unipile.com",
    auth: process.env.UNIPILE_API_KEY,
  }),
});

const { data } = await accounts.listAccounts();
```

For endpoint details, see the Unipile v2 API documentation.

## Links

- [Documentation](https://developer.unipile.com/v2.0/docs/welcome)
- [API Reference](https://developer.unipile.com/v2.0/reference/api-usage)
- [Dashboard](https://dashboardv2.unipile.com)
