# CoinGecko TypeScript SDK

Typed client for the CoinGecko REST API from server-side TypeScript/JavaScript. Published as `@coingecko/coingecko-typescript`.

## Do this first

1. `npm install @coingecko/coingecko-typescript`
2. Set `COINGECKO_PRO_API_KEY` (or `COINGECKO_DEMO_API_KEY`).
3. Run the example below.

## Quick example

```ts
import Coingecko from '@coingecko/coingecko-typescript';

const client = new Coingecko({
  proAPIKey: process.env['COINGECKO_PRO_API_KEY'],
  environment: 'pro', // 'demo' for Demo API access (use demoAPIKey)
});

const price = await client.simple.price.get({ vs_currencies: 'usd', ids: 'bitcoin' });
console.log(price);
```

## Requirements

| Runtime | Version |
|---|---|
| Node.js | 20 LTS or later |
| Deno | v1.28.0+ |
| Bun | 1.0+ |
| Cloudflare Workers | supported |

## Learn more

| Topic | Where |
|---|---|
| Every method and type | `api.md` |
| REST API reference | docs.coingecko.com |
| Errors, retries (default 2), timeouts (default 1 min) | `README.md` |
| MCP server for AI assistants | `@coingecko/coingecko-mcp` (see `README.md`) |

## Versioning

The SDK follows SemVer. Rare exceptions ship as minor releases: type-only changes, undocumented internals, changes unlikely to affect users. Releases are automated with release-please; see `CHANGELOG.md` and GitHub Releases.

## Issues and contributing

1. Bugs, questions, suggestions: open a GitHub issue on this repo.
2. Security reports: follow `SECURITY.md`.
3. Contributing: read `CONTRIBUTING.md` (`yarn`, `yarn build`, `yarn run test`, `yarn lint`).

Most of the SDK is generated code; edits may conflict with regeneration. `src/lib/` and `examples/` are never overwritten.

## If it breaks

| Symptom | Fix |
|---|---|
| `AuthenticationError` (401) | Check the API key and that `environment` matches it (`pro` / `demo`) |
| `RateLimitError` (429) | Lower request rate; retries already run (`maxRetries`) |
| Method missing after upgrade | Check the installed version and `CHANGELOG.md` |

---

_This page was generated with AI assistance and reviewed by a human (2026-11-26)._
