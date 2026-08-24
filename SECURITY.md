# Security policy

## Credentials

Do not commit API keys or paste them into issues, pull requests, chats, command arguments, logs, or generated reports. Store the AppGrowing API key in the local `APPGROWING_API_KEY` environment variable.

If a credential is exposed:

1. Revoke or rotate it immediately in AppGrowing Global.
2. Remove it from the working tree and Git history before publishing.
3. Review access and API usage for unexpected activity.

Deleting a secret in a later commit does not remove it from earlier Git history.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting or Security Advisories for this repository. Do not include live credentials or private customer data in the report.
