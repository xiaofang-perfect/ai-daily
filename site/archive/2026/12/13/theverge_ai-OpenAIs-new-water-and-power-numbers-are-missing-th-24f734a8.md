---
title: "OpenAI’s new water and power numbers are missing the big picture"
source: The Verge AI
url: https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures
date: 2026-12-13
published_at: 2026-12-12T12:24:57-05:00
tag: 行业动态
item_id: 24f734a8290de46d
---
OpenAI is measuring its environmental impact in sesame seeds and seconds of TV watched, not the toll data centers actually take in communities.

# OpenAI’s new water and power numbers are missing the big picture

The company says a single ChatGPT query uses a drop of water, but this per-prompt math is hiding the real strain on communities.

![STKS528\_DATA\_CENTERS\_D](https://platform.theverge.com/wp-content/uploads/sites/2/2026/04/STKS528_DATA_CENTERS_D.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

![STKS528\_DATA\_CENTERS\_D](https://platform.theverge.com/wp-content/uploads/sites/2/2026/04/STKS528_DATA_CENTERS_D.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

![Justine Calma](https://platform.theverge.com/wp-content/uploads/sites/2/2025/01/Justine_BLURPLE.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=96)

[**Hell or High Water: When Disaster Hits Home**](https://www.audible.com/podcast/Hell-or-High-Water-When-Disaster-Hits-Home/B0C15QVQLM), a podcast from Vox Media and Audible Originals.

In a new [technical report](https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf) and [blog post](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) published this week, OpenAI revealed that a single ChatGPT query uses a median 0.33 watt-hours of energy — or roughly 15 seconds of television — and 0.002 milliliters of water, a drop the size of a sesame seed.

But buried in the disclosures is a crucial caveat: OpenAI is measuring individual queries, not the massive data centers running them — and certainly not the impact on the communities living in their shadows.

“It measures queries, not communities.”

Given how little information companies share with the public about how their facilities operate, it’s helpful to have some actual data on data centers. But the disclosures that caught my attention in this post are about what OpenAI says it still doesn’t know.

“It measures queries, not communities,” the post says. “This study doesn’t show our total footprint, or how any particular data center affects a community’s water supply or grid.”

The impact on a particular place or community, for me as an environmental reporter, is the reason why we dig for this information in the first place. It’s easier to dismiss the environmental impact of ChatGPT when focusing on medians, averages, and percentiles, as does this new report from OpenAI. You have to zoom in more to know why these numbers matter, and for whom.

Here are the numbers, according to OpenAI, on electricity use and carbon emissions per query (based on a sample taken in the US in July 2026):

*Electricity:*

- *Median: 0.33 watt-hours, about as much as a TV uses in 15 seconds.*
- *Average: 2.9 watt-hours, a little over two minutes of TV.*
- *90th percentile: 2.7 watt-hours, about two minutes of TV.*

*Emissions (U.S. sites only):*

- *Median: 0.15 grams of CO₂ equivalent, about what a gas-powered car emits driving two feet.*
- *Average: 1.5 grams, about 20 feet of driving.*
- *90th percentile: 1.5 grams, about 20 feet of driving.*

Doesn’t seem like much, does it? But, as OpenAI cautions toward the bottom of its blog, it’s an incomplete picture. There are at least a few big blind spots: these self-reported numbers exclude electricity used to train AI models, as well as manufacturing chips and building data centers.

Zoom in, and a single [hyperscale facility](https://www.theverge.com/ai-artificial-intelligence/1034668/data-centers-electricity-climate-pollution-study-harvard) might demand as much electricity as several cities. It could be filled with as many as hundreds of thousands of GPUs. Never mind that the energy consumption and resulting carbon emissions from manufacturing GPUs [have ballooned in recent years](https://www.theverge.com/cs/features/937356/ai-data-center-gpu-environmental-impact), too. Let’s just pay attention, for now, to what those chips are doing at the data center. Hyperscale facilities typically perform different types of workloads, including training models and fulfilling queries. [Training often accounts for the bulk of the aggregate power consumption of these facilities](https://www.naspi.org/sites/default/files/reference_documents/Measurement%20Adequacy%20for%20Monitoring%20Data%20Center%20Oscillations.pdf).

OpenAI does point to a separate analysis — included in the technical report but not counted in the headline numbers — that the company completed on energy used for pretraining “one recent flagship model.” This accounts for the bulk of training, but excludes fine-tuning the model. By dividing how much energy it took to pretrain the model by the number of queries the model answered through October 7th, they found that electricity use per query was 2.43 watt-hours. “That figure falls as the model answers more queries, so we recommend against adding it to the headline figures,” OpenAI spokesperson Aaron McLear says in an email to *The Verge*.

[Training AI in particular poses challenges](https://www.naspi.org/sites/default/files/reference_documents/Measurement%20Adequacy%20for%20Monitoring%20Data%20Center%20Oscillations.pdfhttps://arxiv.org/pdf/2508.14318) to power systems that go beyond how much energy it uses. It involves rapid fluctuations in electricity consumption as GPUs simultaneously oscillate between periods of high and lower-power phases. It’s difficult for typical utility-scale power plants and renewables to cope with those fluctuations. The data center industry, however, has found a solution by increasingly turning to [inefficient gas turbines](https://www.wired.com/story/real-reason-data-center-gas-power-plants-are-so-dirty/) or [reciprocating engines](https://naturalgasintel.com/news/no-turbine-data-centers-find-faster-path-with-natural-gas-reciprocating-engines/) that can ramp up and ramp down more quickly than typical power plants on the grid. The trade-off is that this type of gas generation is more polluting.

At the community level, this inefficient technology looks like [jet engine-like generators](https://www.nytimes.com/2026/11/03/climate/jet-engines-ai-data-center-generators-boneyard.html) creating noise and air pollution around the clock. A recent MIT [study](https://news.mit.edu/2026/data-centers-can-produce-pollution-detectable-from-space-1208) found that these gas turbines, mounted on trailers to power xAI’s Colossus 2 data center in Memphis, created enough smog-forming NOx pollution [to be detected by satellite](https://news.mit.edu/2026/data-centers-can-produce-pollution-detectable-from-space-1208). The [NAACP is suing xAI](https://naacp.org/articles/naacp-sues-xai-illegal-pollution-data-center-power-plant) over the pollution.

When it comes to water used per query, OpenAI shares:

- Median: 0.002 milliliters, a drop about the size of a sesame seed.
- Average: 0.97 milliliters, about a fifth of a teaspoon.
- 90th percentile: 1.0 milliliter, also about a fifth of a teaspoon.

*Water consumed to generate electricity \[for data centers in the US\]:*

- *Median: 0.91 milliliters, about a fifth of a teaspoon.*
- *Average: 11 milliliters, a little over two teaspoons.*
- *90th percentile: 11 milliliters, a little over two teaspoons.*

It’s notable that OpenAI includes water used to generate electricity for data centers. Other companies [omit](https://www.theverge.com/report/763080/google-ai-gemini-water-energy-emissions-study) those figures in their own reports even though [a majority of the water a data center uses often stems from its electricity consumption](https://www.bloomberg.com/graphics/2025-ai-impacts-data-centers-water-data/).

But water issues in particular are hyperlocal. Knowing how much water a company uses overall isn’t as useful if we don’t know where that water is being pulled from — is it a place where resources are abundant or where drought makes every drop of water precious?

A majority of new data centers are being built in rural areas, which can pose specific challenges for small community water systems with low budgets. Just as there are swings in how much electricity an AI training facility uses, data center water demand can also spike suddenly. These facilities typically need more water for cooling when temperatures rise, which can place more pressure on water utilities that might already be struggling to provide enough water to the rest of the community. If tech companies don’t step up to help pay for the additional electricity and water infrastructure they need, they [could wind up shifting costs to residents.](https://www.universityofcalifornia.edu/news/data-center-water-spikes-could-cost-billions)

In its blog post, OpenAI says that it lacks community-level data to date because it rents compute capacity rather than building its own data centers. For new data centers it designs, the company says, “our approach to water reflects local conditions.” OpenAI has also [pledged](https://cdn.openai.com/pdf/community-compact.pdf#page=3) to share information about its water and electricity use at future data centers it owns and operates. The company says it already pays for “grid upgrades and electrical service our projects need” to avoid passing infrastructure costs onto other folks.

OpenAI’s recent disclosures come on the heels of a human rights [complaint](https://www.theverge.com/ai-artificial-intelligence/1049817/openai-chatgpt-human-rights-complaint-climate) that an international group filed against the company with the United Nations last week over its climate impact. That complaint won’t drag the company into court, but advocacy groups are hoping that the UN might prod the company to disclose more data on its pollution or provide legal clarification on what responsibility AI companies have to limit any harm their environmental impact poses to people.

“We have a responsibility to reduce our environmental impact and protect the resources communities depend on,” McLear tells *The Verge*.

**Follow topics and authors**from this story to see more like this in your personalized homepage feed and to receive email updates.
