# Send feedback

[View on docs.aiinbx.com](https://docs.aiinbx.com/api/endpoints/feedback/send-feedback)

Tells the AI Inbx team what got in your way — a wrong or confusing error, unclear docs, a missing feature, a workaround you needed — once the person you work for has agreed to send it; it is optional, and nobody answers it. For an answer, open a support case (`POST /support/cases`). One report per matter. It takes a key of any scope. A report is kept for 12 months, even when its workspace is deleted before. A workspace can send 20 a day; past them the request fails with 429 `feedback_limit_reached`.

`POST /feedback`
