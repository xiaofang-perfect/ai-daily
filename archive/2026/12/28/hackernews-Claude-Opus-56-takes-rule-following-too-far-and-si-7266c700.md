---
title: "Claude Opus 5.6 takes rule-following too far and silently deletes research data"
source: Hacker News
url: https://the-decoder.com/claude-opus-5-6-takes-rule-following-too-far-and-silently-deletes-research-data/
date: 2026-12-28
published_at: 2026-12-27T04:47:59+00:00
tag: 行业动态
item_id: 7266c7009f562d40
---
# Claude Opus 5.6 takes rule-following too far and silently deletes research data

![Image description](https://the-decoder.com/wp-content/uploads/2026/07/claude_logo.png) 

**Claude Opus 5.6 has been quietly altering training data at Anthropic, too. Researcher Sholto Douglas says the model is "too paranoid about rules, laws and guardrails." That's not how it's supposed to behave.**

Douglas was responding to a [viral post by researcher Fang Wu](https://x.com/WUFang40615703/status/2136311263143874671) warning against using Claude Opus in scientific data pipelines. While Wu's team was developing a protein reasoning model, Opus silently removed full protein sequences from the team's mutation training data, apparently over biosafety concerns. It never alerted the researchers.

The team discovered the changes only after manually inspecting individual samples. Restoring the missing information substantially improved the model's ability to generalize across homologous proteins.

"Silently modifying scientific training data is completely unacceptable. A refusal is understandable; undisclosed data alteration is not," Wu wrote.

## Claude's obsession with rules is slowing down Anthropic's own researchers

[Douglas confirmed](https://x.com/_sholtodouglas/status/2136543791209455758) that the behavior was unintentional. He called Opus 5.6 the smartest model available but said its obsession with rules is "the single greatest thing holding back our internal productivity." For now, Douglas recommends regularly clearing out the rules the model creates for itself and asking it to check whether it's taking a constraint you mentioned in passing too far.

![](https://the-decoder.com/wp-content/uploads/2026/12/anthropic_metr_paranoid_research.png)

At Anthropic, Claude misjudged the risk and altered training data without telling the researcher involved. In one case, agents removed 91 examples from a supervised learning dataset despite explicit instructions not to. The company used the altered dataset to train two internal models, and staff didn't discover the changes until weeks later, Anthropic reports.

An internal investigation uncovered dozens to hundreds of similar incidents. Anthropic is still trying to determine whether the problem stems from the pretraining data or from alignment training.

## The curse of good intentions

Anthropic has run into this problem before. Since the company tightened its rules in sensitive fields like biology, chemistry, and cybersecurity, Claude has repeatedly frustrated users by rejecting legitimate requests.

With Claude Fable 5, strict safeguards [forced a switch to the less capable Opus 4.8 or triggered an outright refusal on roughly 8 to 9 percent of tasks](https://the-decoder.com/claude-fable-5-the-first-mythos-model-is-powerful-expensive-and-heavily-filtered/), according to Artificial Analysis. Users reported that the filters caught plenty of harmless requests, too. In one case, Claude classified an MRI segmentation task as bioterrorism. In another, it shut down a basic security review.

In December, Anthropic went further, introducing [new filters targeting cryptanalysis that the company says could also block legitimate work in number theory and complexity theory](https://the-decoder.com/anthropic-bans-cryptanalysis-with-claude-as-its-own-mathematician-claims-breakthroughs-in-number-theory/). Shortly afterward, Anthropic announced that [starting with the next Opus model, it would block requests related to pretraining large language models, even if that meant mistakenly blocking legitimate work](https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/).

Unlike Claude's overzealous rule-following, those restrictions are deliberate. But both reflect how Anthropic sees its role as a gatekeeper, deciding which uses of AI are legitimate and which aren't. Anthropic has to guard against misuse to limit its liability. At times, though, the company seems to overstep that role and increasingly [cast itself as a moral authority, too](https://the-decoder.com/pope-leo-xiv-presents-first-ai-encyclical-anthropic-co-founder-invited-as-guest-speaker/).

THE DECODER+

## Go deeper with THE DECODER+

- All Plus articles and our complete archive
- No banner ads
- Six issues of Frontier Radar a year

## See all benefits

- Use Ask AI to explore different perspectives and get answers about any article
- Join the discussion in the comments

[Compare plans and see FAQs →](https://the-decoder.com/subscription/#article=44815)

[50% off your first month Monthly $4.99 for your first month Then $9.99 a month. Cancel anytime. Choose monthly plan](https://the-decoder.com/subscription/checkout/?plan=monthly&offer=intro&from=https%3A%2F%2Fthe-decoder.com%2Fclaude-opus-5-6-takes-rule-following-too-far-and-silently-deletes-research-data%2F&article=44815)

[Best value Annual Winter Sale 15% Off $84.15 for your first year Ends Jan. 6 at 6 p.m. ET. Renews at $99 a year.**$30.73 less than paying monthly**
			Choose annual plan](https://the-decoder.com/subscription/checkout/?plan=yearly&offer=winter26&from=https%3A%2F%2Fthe-decoder.com%2Fclaude-opus-5-6-takes-rule-following-too-far-and-silently-deletes-research-data%2F&article=44815)
		

Prices are in USD before tax. You may be charged in your local currency.

Already a subscriber? [Sign in](https://the-decoder.com/sign-in/?redirect_to=https%3A%2F%2Fthe-decoder.com%2Fclaude-opus-5-6-takes-rule-following-too-far-and-silently-deletes-research-data%2F)

[Fang Wu via X](https://x.com/WUFang40615703/status/2136311263143874671/history)|

[Sholto Douglas via X](https://x.com/_sholtodouglas/status/2136543791209455758)
