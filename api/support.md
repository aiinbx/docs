# Support API

Use the AI Inbx support API. Browse endpoints, request parameters, response schemas, and code examples for your integration.

[View on docs.aiinbx.com](https://docs.aiinbx.com/api/support)

Ask AI Inbx support for help and read its answers. For people and for the agents that work for them.

## Endpoints

| Method | Operation | Path |
| --- | --- | --- |
| `GET` | [List support cases](endpoints/support/list-support-cases.md) | `/support/cases` |
| `POST` | [Open a support case](endpoints/support/create-support-case.md) | `/support/cases` |
| `GET` | [Retrieve a support case](endpoints/support/retrieve-support-case.md) | `/support/cases/{case_id}` |
| `POST` | [Reply in a support case](endpoints/support/reply-to-support-case.md) | `/support/cases/{case_id}/reply` |

## Request essentials [#request-essentials]

Use `https://api.aiinbx.com/api/v2` as the base URL and send your API key in `Authorization: Bearer <key>`. Keep credentials on your server.

See [Authentication](../authentication.md) for scopes, [Conventions](../reference/conventions.md) for pagination and idempotency, and [Errors](../reference/errors.md) for recovery guidance. Each endpoint page includes its parameters, response schemas, and copyable TypeScript SDK, Python SDK, and curl examples.
