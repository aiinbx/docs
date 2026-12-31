# Open a support case

[View on docs.aiinbx.com](https://docs.aiinbx.com/api/endpoints/support/create-support-case)

Asks AI Inbx support for help, when the docs and the error do not settle it: something that does not work, a limit or a pause to lift, a question about the plan. Support can look into the workspace's setup, usage and events, so name what it is about by id. The case is `open` until the answer is there, usually within the hour and sometimes a day later, so go on with other work and retrieve the case then instead of polling. The answer is also emailed to the person signed in, or to the workspace's owners and admins when an API key asked, and replying to that email goes on with the case. One case per matter: write into an existing one with `POST /support/cases/{case_id}/reply`. A person can write at most 10 messages a day, and so can a workspace's API keys together; past them the request fails with 429 `support_limit_reached`.

`POST /support/cases`
