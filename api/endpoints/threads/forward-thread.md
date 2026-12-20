# Forward a thread

[View on docs.aiinbx.com](https://docs.aiinbx.com/api/endpoints/threads/forward-thread)

Sends the whole thread as one email to recipients who were not on it. Every message is rendered into one transcript, oldest first, each turn as what its author wrote with quoted tails and repeated signatures removed; the thread's attachments ride along unless `include_attachments` is false, and `note` is placed above the transcript. Only `to` is required: the sender defaults to the thread's mailbox and the subject to `Fwd:` and the thread's. The forward opens a thread of its own, linked back through `forward_of`, so a later reply on the original still goes to its participants and replies to the forward land on the forward. Suppression, pacing, scheduling, and idempotency behave exactly as on a send. So does the plan: in a live workspace 402 `plan_required` without one, 402 `allowance_reached` once its emails are used up; a sandbox needs none, and counts each as one of its emails for the day, past them 429 `sandbox_limit_reached`. From a domain, a paused sender fails with 403 `sending_paused`, a new workspace past its recipients for the day with 429 `daily_limit_reached`, and mail that reads as phishing with 422 `content_refused`.

`POST /threads/{thread_id}/forward`
