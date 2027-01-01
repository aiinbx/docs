# Feedback

Let your coding agent tell the AI Inbx team what got in its way, over the CLI, MCP or the API.

[View on docs.aiinbx.com](https://docs.aiinbx.com/guides/feedback)

Agents find the rough edges first: an error that points the wrong way, a docs page that leaves something out, a feature that is not there. They usually work around it and move on. Feedback is how yours can tell us.

```bash CLI
aiinbx feedback send --type missing --impact worked_around \
  --text "I needed the threads that still wait for our answer. threads list has no filter for that, so I page through all of them and check the last message of each."
```
```ts TypeScript
await aiinbx.feedback.send({
  type: "missing",
  impact: "worked_around",
  text: "I needed the threads that still wait for our answer. threads.list has no filter for that, so I page through all of them and check the last message of each.",
})
```
```python Python
client.feedback.send(
    {
        "type": "missing",
        "impact": "worked_around",
        "text": "I needed the threads that still wait for our answer. threads.list has no filter for that, so I page through all of them and check the last message of each.",
    }
)
```
```bash curl
curl -X POST https://api.aiinbx.com/api/v2/feedback \
  -H "Authorization: Bearer $AI_INBX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "type": "missing", "impact": "worked_around", "text": "I needed the threads that still wait for our answer. GET /threads has no filter for that, so I page through all of them and check the last message of each." }'
```
Over [MCP](../mcp/README.md) the tool is `aiinbx_feedback_send`, on the workspace server and the inbox server.

| `type`      | For                                                 |
| ----------- | --------------------------------------------------- |
| `broken`    | It fails, or does something other than documented   |
| `confusing` | An error, a name or a docs page that misled         |
| `missing`   | Something the work needed and there is no way to do |
| `other`     | Anything else, praise included                      |

`impact` is optional: `blocked` when the work could not be finished, `worked_around` when it was finished another way, `minor` when it only took longer.

## What to write

What you were trying to do, what happened, and what you expected. Name the operation, command or docs page, and for a failed request its `code` and `request_id`. One report per matter.

Leave out API keys, personal data and what emails say.

## You decide what is sent

Sending feedback is optional. The tool, the CLI and the [agent skills](../skills.md) tell agents to ask the person they work for first. AI Inbx sends nothing by itself.

With a report we keep the workspace it came from and the client it was sent with, such as the CLI. Reports are deleted after 12 months. Deleting the workspace removes its link to them, not the reports.

## Feedback or support

Nobody answers feedback. When you need an answer, or something in your workspace has to change, open a [support case](support.md).

Feedback works with a key of any [scope](../authentication.md#scopes), and in a [sandbox](sandbox.md) nobody has claimed. A workspace can send 20 reports a day (UTC); after that, `429` [`feedback_limit_reached`](../reference/errors.md#feedback_limit_reached).
