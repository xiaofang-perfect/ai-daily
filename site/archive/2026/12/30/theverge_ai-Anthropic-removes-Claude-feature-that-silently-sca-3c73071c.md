---
title: "Anthropic removes Claude feature that silently scanned your devices"
source: The Verge AI
url: https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner
date: 2026-12-30
published_at: 2026-12-29T06:11:29-05:00
tag: 行业动态
item_id: 3c73071c9f9550a5
---
Anthropic has removed an intrusive module from the Claude Desktop app that was used to silently gather information about some users’ devices, following backlash that described [the inspection feature as “spyware.”](https://www.reddit.com/r/singularity/comments/1yw8c4o/update_on_the_intrusive_claude_desktop_scanner/) The undisclosed [“Umber Finch” module](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md) was uncovered by Chinese developer [WildVariable](https://x.com/addyosmani/status/2137276318526148657), who found that it performed 153 native system queries about his PC and generated a report containing 136 data fields. Information gathered by the feature included details about hardware specifications, security software, and even user activity.

# Anthropic removes Claude feature that silently scanned your devices

The undocumented “Umber Finch” module was collecting information about users’ computers without clear notice.

![STKB364\_CLAUDE\_2\_C\_96d15c (3)](https://platform.theverge.com/wp-content/uploads/sites/2/2026/12/STKB364_CLAUDE_2_C_96d15c-3.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

![STKB364\_CLAUDE\_2\_C\_96d15c (3)](https://platform.theverge.com/wp-content/uploads/sites/2/2026/12/STKB364_CLAUDE_2_C_96d15c-3.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

![Jess Weatherbed](https://platform.theverge.com/wp-content/uploads/sites/2/chorus/author_profile_images/195820/JESSICA_WEATHERBED.0.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=96)

In an [updated Claude Support article](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), Anthropic said the module was a “fraud prevention test” that ran between December 15th and December 27th on fewer than 10 percent of Free, Pro, Max, and Ultra accounts. The company said the test “did not read your chats, documents, or anything you typed,” and that it was introduced after detecting a spike in account abuse, including fake accounts being created and then sold to users who don’t live in regions that support Claude Desktop, or have previously been banned from the service.

Anthropic says it has now terminated the test, removed its code from the app, and are deleting the data that was gathered using it. Users can also remove any inactive code by updating to the latest version of the Claude Desktop app. In the support page update, Anthropic said:

> “Preventing fraud is important, but with this test we added code to our app that led to confusion about what data we were collecting, and why. While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we did not collect. We will find ways to be more transparent with users when conducting similar tests in the future.”

**Follow topics and authors**from this story to see more like this in your personalized homepage feed and to receive email updates.
