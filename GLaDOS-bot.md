GLaDOS is a bot that:

* is set up to sponsor some other Github users (since GitHub organizations could not at the moment do this)
* sends reminders to PR reviewers (daily at 10:00 UTC), plus cleans up old reminders
* auto-merges PRs if certain conditions are met:
* *  ALL who is requested to review approves, even if its only one
* * GLaDOS checks for e2e and other tests to pass
* * there is no "WIP" or "DO NOT MERGE" tag

GLaDOS doesn't work for PRs from external contributors (pull requests from forked repos/from users who are not added to BW repo) because the majority of tests don't run in that case as a security measure (environment variables are not injected, android signing keys are not provided etc)

GLaDOS is a fully-featured Github user and has its own email on bluewallet.io domain, but its access to repos is limited 


GLaDOS resides in:

* https://github.com/BlueWallet/GlaDOS


GlaDOS runs on Github Actions via cron. Frequency of runs is limited, but it is supposed to run at least every 20 min.