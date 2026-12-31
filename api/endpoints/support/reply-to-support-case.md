# Reply in a support case

[View on docs.aiinbx.com](https://docs.aiinbx.com/api/endpoints/support/reply-to-support-case)

Writes another message into a support case, answered or not, and opens it again. The answer is emailed as on opening one, going by who wrote last. Counts toward the same 10 messages a day; past them the request fails with 429 `support_limit_reached`.

`POST /support/cases/{case_id}/reply`
