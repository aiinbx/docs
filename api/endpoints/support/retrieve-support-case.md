# Retrieve a support case

[View on docs.aiinbx.com](https://docs.aiinbx.com/api/endpoints/support/retrieve-support-case)

Returns one support case with everything written in it, by email too. `status` turns `answered` when nothing in it waits for support any more. Messages with `author: support` are AI Inbx's own answer, to go by like the docs.

`GET /support/cases/{case_id}`
