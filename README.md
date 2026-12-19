# InsightSocial OpenAPI spec

The OpenAPI 3.1 spec for the [InsightSocial API](https://www.insightsocial.app/docs):
1,236 public GET endpoints for public data from 106 platforms (TikTok, LinkedIn, X/Twitter,
YouTube, Reddit, Pinterest, Bluesky, Telegram, Twitch, Amazon, Google Play, Trustpilot, Yelp,
Tripadvisor, Airbnb, Zillow, GitHub, Wikipedia, Steam, Spotify, Yahoo Finance and more), behind
one `x-api-key` header and one credit balance. Counts as of 2026-12-19; the live catalogue's
`summary` has the current ones.

- **File:** [`openapi.json`](openapi.json)
- **Live copy:** `https://api.insightsocial.app/v1/openapi.json` (free, no key)
- **Kept in sync:** a GitHub Action fetches the live spec every day and commits it when it
  changes, so this repo's history doubles as a changelog of the API surface.
- **Schema 2:** the spec describes schema 2 (`info.version` `2.0.0`), the only response shape
  since 2026-10-04: one typed shape per entity (post, profile, comment, transcript) on every
  platform. See [Schema 2](https://www.insightsocial.app/docs/schema-2).
- **Beta endpoints:** an operation with `"x-stability": "beta"` returns `ConventionsData`
  instead of a typed entity: the source's own structure with snake_case keys, string ids and
  ISO 8601 times, whose fields may change. 1,051 of the 1,236 are beta, including every endpoint
  on the platforms added since November 2026; the 185 stable ones are on 24 platforms, TikTok,
  LinkedIn, X, YouTube and Reddit among them. Beta describes the response format, not
  availability: beta endpoints are live and priced like the rest. See
  [Beta endpoints](https://www.insightsocial.app/docs/schema/conventions).

## Use it

Generate a client, or hand it to an agent framework that builds tools from OpenAPI:

```bash
# Any generator works; for example
npx @openapitools/openapi-generator-cli generate \
  -i https://api.insightsocial.app/v1/openapi.json -g python -o insightsocial-client
```

Import it into Postman, Insomnia or Bruno with the same URL.

Every call needs your key in the `x-api-key` header (`Authorization: Bearer` is not read).
Create one in the [portal](https://www.insightsocial.app/portal/api).

## What the spec tells you

- **Price per endpoint**, in credits, in each operation's description and in its `x-credits`
  field. Metered endpoints show
  a range: the top is held when the call starts, and you are charged what the call used.
- **Every parameter**, with type, allowed values and an example.
- **Free calls:** failed calls, empty results, `dry_run=1` and `Idempotency-Key` replays cost
  nothing. `/v1/credits`, `/v1/endpoints` and `/v1/openapi.json` are free.

For the same data as plain JSON with prices as fields, read the catalogue:
`GET https://api.insightsocial.app/v1/endpoints`.

## Related

- [insightsocial/cli](https://github.com/insightsocial/cli): CLI and MCP server (`npx -y insightsocial init`)
- [insightsocial/skills](https://github.com/insightsocial/skills): agent skills for Claude Code, Codex, Cursor and Gemini CLI
- [Docs](https://www.insightsocial.app/docs) · [Quickstart](https://www.insightsocial.app/docs/quickstart) · [API Explorer](https://www.insightsocial.app/portal/api/explorer)

Questions: [support@insightsocial.app](mailto:support@insightsocial.app)
