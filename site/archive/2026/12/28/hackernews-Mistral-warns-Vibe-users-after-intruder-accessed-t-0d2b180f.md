---
title: "Mistral warns Vibe users after intruder accessed temporary coding workspaces"
source: Hacker News
url: https://hacked.com/news/mistral-vibe-sandbox-access-notification/
date: 2026-12-28
published_at: 2026-12-28T00:46:01+00:00
tag: 行业动态
item_id: 0d2b180f494cda7a
---
# Mistral warns Vibe users after intruder accessed temporary coding workspaces

Mistral asked affected developers to replace credentials stored in Vibe workspaces created on November 3 and 4. A workspace can disappear while a key used inside it still works.

Mistral runs some Vibe Code and Vibe Work tasks in isolated cloud environments called sandboxes. Each one exists for the duration of a task. Only sandboxes created on November 3 or 4 and still active during the intrusion could have been reached, the notice says.

Depending on the task, a workspace could have contained source code from a GitHub repository, uploaded files or the contents and history of a Vibe session. Mistral said the incident did not affect information shared with Vibe after November 4.

## Why a key can outlast the task

Suppose a developer gave a test job a token that let it read a private repository. The workspace disappears when the job finishes, but the service that issued the token still decides whether to accept it.

Mistral said it blocked the intruder’s access. It advised customers to revoke and replace credentials the affected workspace may have held and check their accounts for unusual activity.

For example, [GitHub explains](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/token-expiration-and-revocation) that revoking a token stops it from authenticating Git and API requests. A team that used a shared token should identify the jobs that rely on it, revoke it with the issuer and configure those jobs with a replacement.

Fifty days passed between November 4 and the date on the email. Mistral gave no discovery date in the notice, so the interval between discovery and notification remains unknown.
