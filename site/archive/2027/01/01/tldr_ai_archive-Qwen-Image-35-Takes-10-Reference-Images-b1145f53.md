---
title: "Qwen-Image-3.5 Takes 10 Reference Images"
source: TLDR AI · 2026-12-31
url: https://www.qwencloud.com/models/qwen-image-3.5?utm_source=tldrai
date: 2027-01-01
published_at: 2026-12-31T12:00:00+00:00
tag: 产品发布
item_id: b1145f535d750d39
---
# Qwen-Image-3.5

NEW
Service Deployment Scope

Service deployment scope defines the boundary for inference processing. Static data will be strictly hosted within the region you select.

For more information, please refer to[Region and service deployment scope](https://docs.qwencloud.com/developer-guides/getting-started/regions)

## Overview

Qwen-Image-3.5 is a unified model for image generation and editing, supporting text-to-image, image-to-image, and other workflows. Compared with its predecessor, it delivers significantly faster inference and improved visual consistency. It supports up to 10 reference images in a single request, combining references for people, products, backgrounds, and styles, with flexible input options including region selection, masking, and brush annotations; maintains pixel-level consistency across more than 100 rounds of iterative editing; supports four-channel RGBA output with an alpha channel, enabling direct generation of product images, logos, icons, and sprite sheets with transparent backgrounds, eliminating the need for background removal; supports text rendering in dozens of languages for global commercial image generation; and leverages a new agentic architecture to enhance its knowledge capabilities and deepen its understanding of the real world.

#### Input

#### Output

## Features

#### Negative Prompt

A negative prompt describes content that should not appear in the image, allowing you to constrain the generated image.
[View docs](https://docs.qwencloud.com/developer-guides/image-generation/text-to-image)

#### Prompt Extend

Uses a large language model to automatically rewrite the input prompt. This feature provides significant quality improvement for short prompts.
## Pricing

- 1K Image Input$0.008Per image
- 1K Image Output$0.012Per image
- 2K Image Input$0.008Per image
- 2K Image Output$0.024Per image

## Rate Limits & Context

- Max Input991K
- Max Output128K
- Context1M
- Concurrency10concurrent
- Async Queue Limit200tasks
- RPMRequests Per Minute60

## API Reference

[Call API](https://home.qwencloud.com/api-keys)

```
curl --location 'https://ap-southeast-1.maas.qwencloudapi.com/api/v1/services/aigc/multimodal-generation/generation' \
--header 'Content-Type: application/json' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--data '{
    "model": "qwen-image-3.5",
    "input": {
        "messages": [
            {
                "role": "user",
                "content": [
                    {
                        "text": "A vertical outdoor portrait photograph with a warm, film-like afternoon street atmosphere, featuring a beautiful young adult woman looking back over her shoulder at the camera with a joyful toothy smile, her long thick wavy black hair catching the golden rim light, her fair skin, delicate eyebrows, bright eyes, and soft coral-red lips creating a radiant expression. She wears a simple black backless dress with thin spaghetti straps, showcasing her back, and cradles a large, lush bouquet of orange, apricot, pink, and pale peach roses in her arms, creating a sharp contrast against her dress. The top-left of the frame is covered with dark green vines and small orange flowers draping naturally, partially obscuring a matte dark blue signboard with the white Gothic text \"Il Messaggero\". Below the sign is a blurred glass newsstand window with black metal frames showing hints of newspapers and magazines. The right background features strong golden hour backlighting streaming down a warm-toned, sun-drenched city street, with buildings blurred into soft beige-gray shapes, creating a beautiful bokeh effect and a blurry red traffic sign in the far distance. The entire image has a cinematic, romantic, and bright urban stroll atmosphere, characterized by soft contrast, fine film grain, a shallow depth of field, and stunning backlit highlights."
                    }
                ]
            }
        ]
    },
    "parameters": {
        "prompt_extend": true
    }
}'
```
