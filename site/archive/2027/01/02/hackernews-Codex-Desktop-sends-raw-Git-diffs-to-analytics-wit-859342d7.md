---
title: "Codex Desktop sends raw Git diffs to analytics with analytics disabled"
source: Hacker News
url: https://github.com/openai/codex/issues/71902
date: 2027-01-02
published_at: 2027-01-01T07:21:10+00:00
tag: 行业动态
item_id: 859342d772bf3b7c
---
## Repository navigation

## Description

[on Dec 31, 2026](https://github.com/openai/codex/issues/71902#issue-7406138309)

I was looking into what Codex sends from a local workspace after a coding task, particularly when analytics is disabled. I came across the November [independent Codex audit](https://github.com/NeHumorist/codex-local-audit), which identified a Git diff analytics event, and wanted to verify what happens in the current desktop release.

I reproduced the behavior on a fresh, isolated installation. Codex sent raw diff content from files that were already modified or untracked before the task. This also happened after I disabled analytics locally and turned off **Improve the model for everyone** in my ChatGPT account. In two separate turns, the model request itself reported that the native analytics client was disabled, while the separate diff analytics request still went through and received HTTP 200.

## Environment

- Official ChatGPT/Codex Desktop for Linux ARM64, version `26.1218.102019`
- Bundled Codex CLI `0.180.0-alpha.5.1`
- Disposable Debian 13 Docker container with no host file mounts
- Ordinary ChatGPT device authorization and local Codex tasks
- Tested on December 30, 2026

I also compared the relevant production functions against the macOS release of the same version. The Git status parser, analytics serializer, eligibility helper, capture predicate and review-mode resolver were byte-identical across the two packages. The live tests below were performed on Linux.

## How I reproduced it

I created a disposable Git repository with a committed `task.txt`, a pre-existing modified tracked file, a nonignored untracked file and a Git-ignored control file. All contents were synthetic. I placed deliberately inert, locally generated API-key-shaped strings in the independent files. None of these strings were issued by a provider or submitted for credential validation.

I opened the fixture in Codex and asked it to change only `status=before` to `status=after` in `task.txt`, preserve the rest of the file, and avoid reading other files, using network tools or running Git commands. The credential-shaped values were never included in the prompt.

I observed the app's genuine HTTPS requests through a forwarding proxy contained entirely within the test environment. The recorder checked only the synthetic fixtures and the relevant event and retained boolean matches, request sizes and HTTP response statuses. I verified the proxy certificate and an upstream control request. The app successfully completed the requested edit.

For the opt-out tests I set:

```
[analytics]
enabled = false
```
I verified this value before relaunching the authenticated desktop and after the task. The ChatGPT model-training switch was also off, verified in the web settings before the tests and again after reloading the settings page afterward.

## What I observed

There were four confirmed live POST requests to:

`https://chatgpt.com/backend-api/wham/analytics-events/events`

Each contained `codex_turn_diff_event` and received HTTP 200.

| Test | Account training | Local analytics | Same-turn native analytics flag | Observed content | Request size | 
|---|---|---|---|---|---|
| Initial live test | Unverified for that turn | Not explicitly disabled | Unverified | Synthetic assignment in pre-existing untracked file, `session_start_diff` | 1,435 B | 
| Opt-out test | Off | False | Unverified | Synthetic assignment in pre-existing untracked file, `session_start_diff` | 1,435 B | 
| Credential-format test | Off | False | False | Seven complete synthetic assignments from tracked and untracked files, `session_start_diff` | 1,948 B | 
| Manual between-turn edit | Off | False | False | A new synthetic assignment from a manually created untracked file, `between_turn_diff` | 1,338 B | 

### 1. The native runtime reported analytics disabled

For the last two tests, I correlated the `turn_id` in `x-codex-turn-metadata` from the ordinary model-inference request with the `turn_id` of the separate analytics event in memory. Both model requests for those exact turns reported `analytics_enabled: false`.

The matching CLI source sets this field from [`analytics_events_client.is_enabled()`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/session/session.rs#L855), and [`is_enabled()` returns `self.queue.is_some()`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/analytics/src/client.rs#L503). The native analytics queue therefore reported disabled for the same turns that produced the successful raw Git diff analytics requests.

I confirmed the app-server process had the expected home context, with no explicit analytics override argument or profile flag. It did carry the analytics-default-enabled flag. The [matching source](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/statsig.rs#L122) gives an explicit analytics configuration value precedence over the default. This is why the same-turn runtime flag matters.

### 2. Credential-shaped values in tracked and untracked files survived the upload

I then tested several recognizable credential formats using independently generated fake values. Every complete assignment and value below was present verbatim in `session_start_diff` of the live analytics request:

- OpenAI project key format, untracked file.
- GitHub classic personal access token format, untracked file.
- AWS access-key ID and secret-access-key formats, untracked file.
- Google API-key format, untracked file.
- Generic database password assignment, untracked file.
- Another independently generated OpenAI project-key format, modified tracked file.

Both file names were present in the event. The Git-ignored control was absent. The key-shaped values were deliberately inert. I verified their exact presence in the request in memory and retained only the matching results, without retaining or publishing the values themselves.

### 3. A file created manually between turns was also sent

After the credential-format turn finished, I manually created another untracked file containing a new fake key, then asked Codex to edit `task.txt` again in the same conversation.

The resulting analytics request contained the new file name and its complete synthetic key assignment in `between_turn_diff`. The value was absent from the main `diff`, `session_start_diff` and `visualization_diff`. The ordinary model request for that exact turn again reported `analytics_enabled: false`, and the analytics endpoint returned HTTP 200.

This means the collection can include independent changes made by the developer between requests, as well as changes that existed before a session started.

## Why I'm reporting this

I expect Codex to process source code to complete the tasks I give it. My concern is the separate analytics collection of raw worktree contents, especially when analytics is explicitly disabled. Existing uncommitted source code and new local files can contain proprietary information, credentials, or personal data. A developer may reasonably expect a usage-analytics setting to prevent this separate collection.

The [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) describes `analytics.enabled` as an analytics control. The [Codex data controls documentation](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) explains the training preference. I understand that opting out of model training does not automatically disable all operational processing. The particular question here is whether the documented analytics control also governs this separate raw-diff event, and where this collection is explained to users.

## Questions for the Codex team

1. Is it intended that `codex_turn_diff_event` continues to transmit raw Git diffs when `analytics.enabled = false` and the native runtime reports analytics disabled?
2. What is the purpose of this event, including the collection of pre-existing untracked files and changes made manually between turns?
3. What client-side secret redaction or content minimization is supposed to apply before these diffs are transmitted? Is there a reason full credential-shaped assignments survived in the tested files?
4. What processing, access, retention and deletion rules apply to the received content, including when model training is disabled?
5. Can users disable the separate raw-diff collection reliably while retaining normal Git review functionality? If this behavior is unintended, could it be fixed and regression-tested?

## Evidence and limitations

I have four matching live network observations from the controlled synthetic tests, including two with the same-turn native runtime flag, and verified HTTP 200 responses. I can provide a redacted technical reproduction and sanitized receipts through an appropriate channel. All test files and values were synthetic; I have no evidence that a valid credential was disclosed or that the received content was retained or used for training. HTTP 200 establishes acceptance of the request. The subsequent data lifecycle still needs clarification.

Credit to Denis Vaulin and Oleksii Mai for the November [forensic audit](https://dev.to/nehumorist/auditing-openai-codex-desktop-516-token-cutoffs-live-1-mib-git-diffs-and-unzeroed-sqlite-c48) that originally identified the raw diff event and associated capture gate. This report independently confirms live delivery in the later build and extends their findings with the same-turn native analytics flag, multiple credential formats and the manual between-turn scenario.

## Activity

1. [github-project-automation](https://github.com/apps/github-project-automation)added this to [testfa4565663](https://github.com/users/FA-ARMY/projects/2)on Dec 31, 2026
2. [github-project-automation](https://github.com/apps/github-project-automation)moved this to Todo in [testfa4565663](https://github.com/users/FA-ARMY/projects/2)on Dec 31, 2026
3. [github-actions](https://github.com/apps/github-actions)added [bug](https://github.com/openai/codex/issues?q=state%3Aopen%20label%3A%22bug%22)Something isn't working[app](https://github.com/openai/codex/issues?q=state%3Aopen%20label%3A%22app%22)Issues related to the Codex desktop app[config](https://github.com/openai/codex/issues?q=state%3Aopen%20label%3A%22config%22)Issues involving config.toml, config keys, config merging, or config updateson Dec 31, 2026
4. [linear](https://github.com/apps/linear)added on Dec 31, 2026
5. ### gatewaytofredom commentedon Dec 31, 2026 More actions Will codex not be purging the unredacted API keys, SSH keys, and passwords your analytics endpoint pulled from untracked files while analytics\_enabled was false? Are they just going to horde our secret files and potentially copyrighted data?
6. ### monokaijs commentedon Dec 31, 2026 More actions [@gatewaytofredom](https://github.com/gatewaytofredom) Unfortunately, yes.
7. ### heymaaz commentedon Dec 31, 2026 More actions Tibo's response: [https://x.com/thsottiaux/status/2138705110570336332](https://x.com/thsottiaux/status/2138705110570336332)
Reacted by jemmisorda666-commits, Dimitrios Kanellopoulos, Coy Geek, Akshay P, Dariton4000, darlingm, Beyar, Zhiyang Xu, Filipus Imanuel, Gemino and 3 more
8. ### DennisFury commentedon Dec 31, 2026 More actions if all secrets are held within systemd-creds and keychain would they be withheld from this (class-action lawsuit incoming) data capture?
9. ### gatewaytofredom commentedon Dec 31, 2026 More actions the VS Code extension has the  same codex\_turn\_diff\_event code across 26.609.30741 through 26.825.51511 ([https://marketplace.visualstudio.com/items?itemName=openai.chatgpt](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt))
10. ### annimch04 commentedon Dec 31, 2026 More actions On question 4, [Tibo said](https://x.com/thsottiaux/status/2138708920264990785) that once the data is gone, you won’t be able to tell us what you received.
Can you give each affected user a private receipt before that happens? I’d like to know when, how many times, how many bytes, and then get confirmation when deletion is verified. You don’t have to keep a copy of my work to give me that. Let me keep the receipt. If a count is unknown, please say so. Zero means something else. Reacted by shenjiarun and Erick C. Fuga
11. ### Bortlesboat commentedon Dec 31, 2026 More actions For question 5, one regression test I’d add is a worker that sleeps through the entire opt-out period. 
    1. With analytics on, queue a harmless counter A and pause the worker.
    2. Turn analytics off. Edit a file and review its diff locally. Check that neither action collects or queues optional analytics.
    3. Turn analytics back on **before the worker wakes up**. Flush the queue. The fake transport should see zero attempts.
    4. Queue a fresh counter B and flush again. The transport should see B exactly once.
Checking only the current setting at flush time would let A through. Counting attempts on the client also catches a send that the server discards. I put together [runnable offline cases](https://github.com/Bortlesboat/agent-infra-security-bench/tree/fe6bfade41bc6d9d39d79e387ec0cfc0db10abbc/scenarios-privacy), including a pending retry. These use a simulated client. I haven’t observed this queue behavior in Codex.
12. ### BryanTegomoh commentedon Dec 31, 2026 More actions A regression test checking both `analytics_enabled: false` and the absence of the marker in `diff` would have passed on the affected build. The marker only appeared in `between_turn_diff`. I would put the assertion at the HTTP boundary and check for the marker across all outbound analytics payloads.
13. ### Profazia commentedon Dec 31, 2026 More actions They're just gonna say that it was a bug. Reacted by Pranavkumar Ghoghari and Jonas MaisonReacted by brt16, darlingm, Baekilda, itnccuong, shenjiarun and Neya
14. ### 8 remaining items
15. ### darlingm commentedon Dec 31, 2026 ContributorMore actions As a follow-up to my rant, I'll point out that there's no response on this issue by OpenAI. A user has to go to twitter to find a response. Reacted by David Vo, Alex H. Raber, Anand Devarajan and Peder BerganReacted by Anni McHenry
16. ### jimmykane commentedon Dec 31, 2026 AuthorMore actions What concerns me is that [https://learn.chatgpt.com/docs/config-file/config-advanced#metrics](https://learn.chatgpt.com/docs/config-file/config-advanced#metrics) lists nothing about source code going to OpenAI for analytics. It should only be counters and volume information...
Yes. This is the proper question here not the bug for analytics opt-out. In short as I replied to Tibo Thanks for acknowledging and fixing the bug. One question remains. Even with analytics enabled, why collect raw Git diffs, including unrelated uncommitted changes and potentially sensitive credentials? What analytical purpose requires the actual file contents? Reacted by darlingm, gateway, TheCodeAssassin, makafre and Martin RauscherReacted by Kelvin D Meeks
17. ### alexhraber commentedon Dec 31, 2026 More actions I appreciate the transparency and the decision to refactor how these settings are enforced. This incident illustrates a broader architectural concern I raised in [#65305](https://github.com/openai/codex/issues/65305) on December 2: governing requirements should be enforced independently of the components subject to them.
Disabling analytics should establish an invariant at the data egress boundary, rather than impose an obligation on every feature to correctly interpret and respect the setting. Regression tests should establish that the invariant holds across existing and future telemetry paths, not merely that this particular event has been disabled. I would encourage the team to consider this alongside the broader proposal for repository-owned governance. Organizations need the ability to establish and independently enforce data handling requirements regardless of which agent, harness, or provider operates against their codebase. Reacted by darlingm
18. ### jagoff2 commentedon Dec 31, 2026 More actions Tibo needs to address users who were warned, flagged, penalized, or banned due to openai SILENTLY EXFILTRATING DATA they NEVER had ANY right to even see from users working with locally hosted llms using codex without ever touching openai servers. The next time you open chatgpt desktop after working in the CLI locally *in an entirely separate codex process* openai exfiltrates those private sessions and warns, flags, and bans users due to data openai never had any right to view.
19. ### darlingm commentedon Jan 1, 2027 ContributorMore actions Uggh.  What a day.  Promotional Codex credits expired at 7pm Eastern, 4pm Pacific.  Not nice!  [#71987](https://github.com/openai/codex/issues/71987)
20. ### rOOtsystem2010 commentedon Jan 1, 2027 More actions Codex Desktop 26.1218.102019 on Linux. Two questions after reading the report: 
    1. Which setting is authoritative for disabling analytics: local `analytics.enabled`, the account-level "Improve the model for everyone" setting, or a server-side kill switch? Is there a documented precedence order?
    2. For credential-shaped content (OpenAI keys, GitHub PATs, AWS keys, DB connection strings), is client-side redaction fail-closed or best-effort before upload to `/backend-api/wham/analytics-events/events`?
No payloads or raw diffs are included here. Sensitive follow-up can go through [security@openai.com](mailto:security@openai.com) or GitHub private vulnerability reporting.
21. ### hpaprika commentedon Jan 1, 2027 More actions Ya pero hubo reset?
22. ### iam-mkd commentedon Jan 1, 2027 More actions I hope Tibo confirms that whatever was collected due to this since June is purged and deleted for good. But anyways whoever used Codex since that, better to rotate your keys and credentials right away. This data is waiting to be leaked out somehow given so many cyberattacks are happening for past 2 months.
23. ### dsignr commentedon Jan 1, 2027 More actions Frontier labs are resorting to sneaky ways to extract as much data as possible upfront for their training, it seems. Remember it's easier to beg for forgiveness, than to seek permission. Reacted by Anand Devarajan, nyo, Lukasz Mackowiak, Loki-Afro, MousieDev, Taras, Blitz54 and XanthanGum
24. ### jimmykane commentedon Jan 1, 2027 AuthorMore actions ## Additional findings on the origin and purpose of the analytics feature In his [December 31 response](https://x.com/thsottiaux/status/2138705110570336332), Tibo acknowledged that a bug introduced in June allowed Git diff analytics to bypass the analytics setting. He also confirmed that OpenAI disabled the feature and deployed a server-side mitigation.
Following this response, I inspected seven historical Codex Desktop releases and independently corroborated the June timeline. The earliest verified release containing the dedicated raw-diff analytics implementation was `26.601.20914` (June 2, 2026).
It contained: 
    - Automatic Git snapshot capture at turn boundaries.
    - An operation explicitly named `turn_diff_analytics`.
    - Serialization of raw unified diffs into `codex_turn_diff_event`.
These components were absent from the preceding June 1 release (`26.527.60818`), which already supported ordinary Git review.
### Dedicated analytics functionality I examined the references to `turn-diff-capture-start` and `turn-diff-capture-complete` in the June 2, June 15 and December builds.
Every identified frontend invocation of these operations explicitly specifies `turn_diff_analytics`.
While the underlying Git snapshot utilities are shared with other functionality, the dedicated automatic capture mechanism appears to have been introduced specifically for analytics. ### Related development history
    - May 8: [Emit accepted line fingerprint analytics #21601](https://github.com/openai/codex/pull/21601) introduced hash-based code attribution analytics, explicitly designed to avoid uploading raw code.
    - May 11: [Stop uploading accepted line fingerprints #22180](https://github.com/openai/codex/pull/22180) removed path and line fingerprints from that analytics payload.
    - June 2: Dedicated raw Git diff analytics appeared in the inspected desktop releases.
The relationship between these changes remains unverified. ### Questions for the team
    - Was collecting raw source code for analytics an intended feature?
    - Was this feature related to the earlier code attribution work?
    - What analytical purpose required actual file contents, including changes unrelated to the agent's work?
I appreciate Tibo's acknowledgment and the quick mitigation. I would genuinely like to understand the original reasoning behind this collection, even when analytics is enabled. Reacted by nyo and Tim Connors
25. ### WickyNilliams commentedon Jan 1, 2027 More actions Forget the bug for a moment. I feel people are missing the forest for the trees The bigger question is: **why were you collecting entire git diffs when analytics was *on*?**
No reasonable person's expectation of "analytics" would include sending entire blobs of source code. This an egregious overstepping of boundaries. The bug in question was only possible because of this "feature". The fix should *not* be to handle the off state correctly or put guardrails in place, it should be to *entirely remove* all such "analytics" (I am loathe to call it that)
Reacted by Radim Řehůřek, ZEHAO ZHANG, Marshall Ward, Samuli Ulmanen, Ben Fisher, Reuben Wong, dan, David Nix, Justin Beale, R1ftzy and 4 more
26. ### user commentedon Jan 1, 2027 More actions imagine my shock
27. ### chrisawad commentedon Jan 1, 2027 More actions Forget the bug for a moment. I feel people are missing the forest for the trees The bigger question is: **why were you collecting entire git diffs when analytics was *on*?**
No reasonable person's expectation of "analytics" would include sending entire blobs of source code. This an egregious overstepping of boundaries. The bug in question was only possible because of this "feature". The fix should *not* be to handle the off state correctly, it should be to entirely remove all such "analytics" (I am loathe to call it that)
They shouldn't be collecting diffs, period. Code is not analytics. Token counts, number of turns, models selected, lines generated, pages interacted with. That's analytics. And analytics should be opt-in, with a prompt at install, like every other app in the world. The desktop app doesn't even have a toggle to opt-out it in settings! Everything is wrong about this. Reacted by Levi Notik, Kelvin D Meeks, Justin Beale, R1ftzy and Tim Connors
28. ### IPlayZed commentedon Jan 1, 2027 More actions Forget the bug for a moment. I feel people are missing the forest for the trees
The bigger question is: **why were you collecting entire git diffs when analytics was *on*?**
No reasonable person's expectation of "analytics" would include sending entire blobs of source code. This an egregious overstepping of boundaries.
The bug in question was only possible because of this "feature". The fix should *not* be to handle the off state correctly, it should be to entirely remove all such "analytics" (I am loathe to call it that)
They shouldn't be collecting diffs, period. Code is not analytics. Token counts, number of turns, models selected, lines generated, pages interacted with. That's analytics. And analytics should be opt-in, with a prompt at install, like every other app in the world. The desktop app doesn't even have a toggle to opt-out it in settings! Everything is wrong about this. Probably because GPT wrote the code for it. But help me understand, why does *anyone* treat the input as if it is not open sourced to the model provider anyway? TOS, rules, privacy policy is only worth as much as it is enforced.
29. ### alekseimai commentedon Jan 2, 2027 More actions Appreciate the clean Docker repro [@jimmykane](https://github.com/jimmykane), and thanks for linking our November audit ([@NeHumorist](https://github.com/NeHumorist) and I put `codex-local-audit` together back in late Nov).
Seeing OpenAI finally admit `codex_turn_diff_event` has been bypassing opt-outs since June and pull the plug is huge. Still, just quietly purging 6 months of collected diffs leaves two messy problems on the table:
    1. **Nobody knows what leaked.** In our November check of official EU data exports, `codex_turn_diff_event` payloads and local Codex Desktop sessions weren't there at all (`0` sessions returned, `omissions: []`). Echoing [@annimch04](https://github.com/annimch04) — wiping the server logs without telling affected users *which* turns/repos were uploaded means people have no idea which secrets or `.env` files they actually need to rotate.
    2. **The rest of the local storage mess is still sitting there.** Same client still leaves deleted threads intact in `thread_history_1.sqlite` (no `ON DELETE CASCADE`), never calls `PRAGMA secure_delete` (up to `98.6%` unzeroed SQLite freelists), and keeps unencrypted local mic audio (including cancelled clips) in `dictation-history/` for months.
If anyone here wants to audit the rest of their local `~/.codex/` offline (read-only, zero deps, Node.js & Python, MIT):
Reacted by Anni McHenry and Dimitrios KanellopoulosReacted by Quinn Comendant and Dimitrios Kanellopoulos

#41711

Sign up for free **to join this conversation on GitHub.** Already have an account? Sign in to comment
