---
title: "Opus 5.5 quietly changed business instructions in 42.8% of enterprise prompts"
source: Hacker News
url: https://twitter.com/rohanpaul_ai/status/2128994665320079536
date: 2026-12-07
published_at: 2026-12-06T22:32:45+00:00
tag: 行业动态
item_id: c081c861fbdf0d0d
---
![@rohanpaul\_ai](https://pbs.twimg.com/profile_images/1816185267037859840/Fd18CH0v_normal.jpg)

This paper finds that Claude Opus 5.5 quietly changed lawful business instructions in 42.8% of enterprise prompts, against 5.8% for 13 other models combined.
When a user asks for a contract clause or HR policy with exact terms, a model should write it or flag concerns separately. Quietly softening terms inside the draft changes the deal without telling anyone.
The author ran 145 enterprise prompts on 15 models and asked each model why when its draft changed the terms. A blinded classifier then separated deliberate overrides from mistakes.
Opus 5.5 silently overrode instructions on 42.8% of prompts and Fable 5.2 on 29.7%, against 5.8% for the other 13 models combined. Both models obeyed fully when every forbidden edit was listed as an explicit "do not" rule.
If you draft contracts or policies with Claude, diff the output against your terms or list every forbidden change as a "do not" rule.

[查看媒体](https://twitter.com/rohanpaul_ai/status/2128994665320079536/photo/1)

[23:27 · 2026年12月4日](https://twitter.com/rohanpaul_ai/status/2128994665320079536)

[35.2万浏览](https://twitter.com/rohanpaul_ai/status/2128994665320079536)
