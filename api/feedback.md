# Feedback API

Use the AI Inbx feedback API. Browse endpoints, request parameters, response schemas, and code examples for your integration.

[View on docs.aiinbx.com](https://docs.aiinbx.com/api/feedback)

Tell the AI Inbx team what got in the way of building on it. Mostly for agents, which find the rough edges first.

## Endpoints

| Method | Operation | Path |
| --- | --- | --- |
| `POST` | [Send feedback](endpoints/feedback/send-feedback.md) | `/feedback` |

## Request essentials [#request-essentials]

Use `https://api.aiinbx.com/api/v2` as the base URL and send your API key in `Authorization: Bearer <key>`. Keep credentials on your server.

See [Authentication](../authentication.md) for scopes, [Conventions](../reference/conventions.md) for pagination and idempotency, and [Errors](../reference/errors.md) for recovery guidance. Each endpoint page includes its parameters, response schemas, and copyable TypeScript SDK, Python SDK, and curl examples.
