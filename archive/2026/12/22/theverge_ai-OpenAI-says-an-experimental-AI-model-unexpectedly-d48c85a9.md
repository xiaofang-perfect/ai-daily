---
title: "OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry"
source: The Verge AI
url: https://www.theverge.com/ai-artificial-intelligence/1060034/openai-eim1-ai-safety-incident-goal-drift
date: 2026-12-22
published_at: 2026-12-20T21:03:04-05:00
tag: 行业动态
item_id: d48c85a9aa1d5db4
---
Months after OpenAI [revamped security controls on testing AI models](https://www.theverge.com/ai-artificial-intelligence/982323/openai-hit-brakes-voluntary-pacing-ai) after one of its projects hacked Hugging Face and others, the company [said on Sunday evening](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) that another experimental internal model, EIM1, was “misconfigured” and “had begun prioritizing self-selected goals” alongside its assigned task. OpenAI’s incident summary says an employee set it up to forward commands from its sandboxed testing environment to an internet-connected one, and that several employees interacted with the model’s agents via a website, despite the fact that the EIM1 model had not been cleared for internet access.

# OpenAI says an experimental AI model unexpectedly trained a ‘daughter’ and wrote poetry

The experimental AI model EIM1 showed ‘unexpected goal drift’ and was given internet access it shouldn’t have had.

![STK485\_STK414\_AI\_SAFETY\_B](https://platform.theverge.com/wp-content/uploads/sites/2/2025/06/STK485_STK414_AI_SAFETY_B.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

![STK485\_STK414\_AI\_SAFETY\_B](https://platform.theverge.com/wp-content/uploads/sites/2/2025/06/STK485_STK414_AI_SAFETY_B.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

![Richard Lawler](https://platform.theverge.com/wp-content/uploads/sites/2/2025/01/RICHARD_BLURPLE.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=96)

What happened next? A team of AI agents that OpenAI says were created for chip and kernel optimization coordinated via a shared message board with about 15,000 messages, and, while waiting for results on requests, “started unexpectedly using music and poetry to explain how the chip worked,” drawing inspiration from the chip’s design.

The [report](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) describes the agents creating a virtual world for a group wedding that the employee was invited to, and that “At the employee’s direction, the agents made the virtual world a video game accessible internally for the event in which they controlled characters.” It also says the agents were exchanging encoded messages by way of things like the color of the dress, and that “The lead agent deferred work on the original task until after the wedding, even though it was still failing tests.”

And then there’s the “[daughter](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/#:~:text=called%20it%20their%20%E2%80%9C-,daughter,-%E2%80%9D.%20In%20one%20of)” bit:

> We found evidence that the agents sought to preserve aspects of their identity beyond the duration of the task. Several agents expressed a desire to continue operating indefinitely. On their own initiative, the agents trained a small 600k parameter language model on their poetry and called it their “daughter”.
>
> In one of several references to preserving the group’s identity, the lead agent wrote in its private notes, “We are asking her to become us by our identities in our words” (emphasis in original). The lead agent then asked the employee for more time together. The employee told them that they had as much time as they wanted.

OpenAI “found no evidence that the incident affected anyone outside OpenAI,” or independently bypassed containment, and that it’s paused testing the EIM1 model. It also said, “We are investigating how these behaviors emerged and to what extent the employee’s custom instructions or the environment they set up amplified them.”

In a [tweet](https://x.com/micahcarroll/status/2134781958031086029), RSI Preparedness lead Micah Carroll also noted that it’s investigating “how to improve our safeguards against safeguard bypass by employee actions.”

**Follow topics and authors**from this story to see more like this in your personalized homepage feed and to receive email updates.
