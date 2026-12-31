# Support

Ask AI Inbx support from the console, the API, the CLI or MCP, and read the answer in the same place.

[View on docs.aiinbx.com](https://docs.aiinbx.com/guides/support)

A support case is a conversation with AI Inbx support. You open one in the console under **Support**, or your agent opens one with the access it already has. Support looks into the workspace itself, its setup, usage and events, so name what the case is about by id and skip the background.

```ts TypeScript
const supportCase = await aiinbx.support.create({
  type: "problem",
  subject: "Domain stays pending",
  text: "mail.example.com (dom_...) has been pending for two days. Diagnostics report every record as found. What is missing?",
})
```
```python Python
support_case = client.support.create(
    {
        "type": "problem",
        "subject": "Domain stays pending",
        "text": "mail.example.com (dom_...) has been pending for two days. Diagnostics report every record as found. What is missing?",
    }
)
```
```bash CLI
aiinbx support create --type problem --subject "Domain stays pending" \
  --text-file report.md --attach diagnostics.json
```
```bash curl
curl -X POST https://api.aiinbx.com/api/v2/support/cases \
  -H "Authorization: Bearer $AI_INBX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "type": "problem", "subject": "Domain stays pending", "text": "mail.example.com (dom_...) has been pending for two days." }'
```
Over [MCP](../mcp/README.md) the tools are `aiinbx_support_create`, `aiinbx_support_retrieve`, `aiinbx_support_reply` and `aiinbx_support_list`.

The `type` says what the case is about:

| Type       | For                                       |
| ---------- | ----------------------------------------- |
| `question` | How something works, or how to build it   |
| `problem`  | Something that does not work as it should |
| `billing`  | The plan, an invoice or a payment         |
| `account`  | A limit, a pause, access or a deletion    |

For a failed request, give the call, its status, `code`, `detail` and `request_id`, and what you expected instead. Up to 20 files can be attached per message, 3 MB together. Leave out API keys and passwords.

## Reading the answer

A case is `open` while a message in it waits for support, and `answered` once none does. Answers usually come within the hour, sometimes a day later. An agent should go on with other work and read the case later:

```bash
aiinbx support retrieve case_... --json | jq -r '.status, first(.messages[] | select(.author == "support")).text'
```
Messages come newest first, and those with `author: support` are the answer. The answer is also emailed: to the person who wrote, or to the workspace's owners and admins when it was an API key. Replying to that email continues the same case, as does `aiinbx support reply case_...`. Writing into an answered case opens it again.

## What support can do for you

Asked in the case, or told yes there, support takes an address off a suppression list, releases held emails, or changes a pacing rule or a webhook endpoint. Checking a domain again, retrying failed webhook deliveries, sending a test webhook and syncing a mailbox it also does unasked, when that solves the case. The answer says what was changed.

That takes a case written in the console, or with a key or connection that has `full` access. Written by email or with a `sending` key, the answer has the call to make instead.

## Your emails stay private

Support works with ids, times, statuses and events. It does not read subjects, bodies or attachments of the emails in your workspace, and sees the addresses in them only by their domain. Name an email by its id, and paste only what the case needs.

When sending is paused because a message read as phishing, a person at AI Inbx reviews it, and looks at that message to decide.

## Who sees a case

Owners and admins read every case of the workspace, and so does an API key. Members read the ones they opened.

Reading cases works with a key of any [scope](../authentication.md#scopes); opening one and replying needs `sending` or `full`. An agent connected as an [inbox](agent-inbox.md) has no access to support.

In a [sandbox](sandbox.md) nobody has claimed, an agent can open cases with the sandbox's key and reads the answers on the case.

## Limits

One person can write 10 messages a day (UTC) across all cases, and a workspace's API keys 10 together; after that, `429` [`support_limit_reached`](../reference/errors.md#support_limit_reached).
