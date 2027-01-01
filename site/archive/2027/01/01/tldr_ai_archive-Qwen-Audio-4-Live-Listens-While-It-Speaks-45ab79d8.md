---
title: "Qwen-Audio-4-Live Listens While It Speaks"
source: TLDR AI · 2026-12-31
url: https://www.qwencloud.com/models/qwen-audio-4-live?utm_source=tldrai
date: 2027-01-01
published_at: 2026-12-31T12:00:00+00:00
tag: 产品发布
item_id: 45ab79d80d58c0ea
---
# Qwen-Audio-4-Live

NEW
Service Deployment Scope

Service deployment scope defines the boundary for inference processing. Static data will be strictly hosted within the region you select.

For more information, please refer to[Region and service deployment scope](https://docs.qwencloud.com/developer-guides/getting-started/regions)

## Overview

Qwen-Audio-4-Live is a next-generation, natively full-duplex speech interaction model service that delivers significant advancements in model intelligence, low-latency full-duplex interaction, and agentic task execution. It enables smarter, more natural, and more capable voice experiences, allowing users to converse and accomplish tasks simultaneously. The model enhances complex query understanding, logical reasoning, multi-turn context comprehension, and instruction following, enabling it to better understand user intent and handle complex tasks involving multiple constraints. With significantly reduced response latency and semantic turn-taking control, the model leverages conversational context, intonation, and pauses to distinguish between hesitation, acknowledgment, additional input, and intentional interruptions. It also supports proactive interjections and bidirectional interruptions, enabling more fluid, responsive, and human-like conversations. The service adopts a collaborative architecture combining a foreground speech model with a background reasoning model. Enhanced intent recognition, execution planning, and tool-calling capabilities enable intelligent task routing and coordinated execution, with independent tool registration for foreground and background models. Simple tasks can be handled directly by the foreground model, while complex tasks are delegated to the background model. Users can continue the conversation and provide additional instructions, modify requests, or cancel tasks during execution. Task progress and results are seamlessly integrated into the ongoing conversation. Qwen-Audio-4.0-Live also improves speech naturalness, generation stability, and emotional expressiveness, with enhanced capabilities in dialects, singing, empathetic interaction, and role-playing. It supports multi-party voice interactions and introduces a Standby mode to reduce inference overhead during idle periods in persistent connections. The service is suitable for personal AI assistants, workplace agents, intelligent cockpits, embodied AI, AI-powered hardware, customer service, educational coaching, and emotional companionship.

#### Input

#### Output

## Pricing

- Session Duration(Active)$0.00065Per second
- Session Duration(Standby)$0.000325Per second

## Rate Limits & Context

- Max Input64K
- TPMTokens Per Minute100000
- RPMRequests Per Minute60

## API Reference

[Call API](https://home.qwencloud.com/api-keys)

```
# Install the dependency: python -m pip install "websockets>=15"
# Set DASHSCOPE_API_KEY to your API key for the selected region.
# Record "Please count from one to three" as input.wav and convert it to PCM:
# ffmpeg -i input.wav -ar 16000 -ac 1 -f s16le input.pcm
# Run python live_quickstart.py input.pcm to print the transcript and save the reply to reply.wav.
import base64
import json
import os
import sys
import time
import uuid
import wave
from pathlib import Path
from websockets.sync.client import connect
MODEL = "qwen-audio-4-live"
WEBSOCKET_URL = "wss://ap-southeast-1.maas.qwencloudapi.com/api-ws/v1/live?model=" + MODEL
REPLY_TIMEOUT_SECONDS = 12
def main():
    if len(sys.argv) != 2:
        raise SystemExit("Usage: python live_quickstart.py input.pcm")
    audio = Path(sys.argv[1]).read_bytes()
    if not audio or len(audio) % 2:
        raise ValueError("Please provide a non-empty 16-bit PCM file")
    headers = {"Authorization": f"Bearer {os.environ['DASHSCOPE_API_KEY']}"}
    with connect(
        WEBSOCKET_URL,
        additional_headers=headers,
        close_timeout=2,
    ) as ws:
        def send(event_type, **payload):
            ws.send(json.dumps({
                "type": event_type,
                "event_id": uuid.uuid4().hex,
                **payload,
            }))
        # The URL selects the Live service. session.model selects its voice model.
        session = {
            "modalities": ["text", "audio"],
            "voice": "zhixia",
        }
        if MODEL == "qwen-audio-4-live":
            session["model"] = "beta"
            session["delegation"] = {"type": "none"}
            session["instructions"] = "You are a voice assistant. Reply briefly in English. When counting, say each number separately."
        elif MODEL == "qwen-audio-3.1-live":
            session["model"] = "qwen-audio-4.0-realtime-preview"
            session["turn_detection"] = {"type": "duplex"}
            session["delegation"] = {"type": "client"}
        else:
            raise ValueError("Unsupported Live model: " + MODEL)
        send("session.update", session=session)
        deadline = time.monotonic() + 20
        while True:
            event = json.loads(ws.recv(timeout=max(0, deadline - time.monotonic())))
            if event["type"] == "session.updated":
                break
            if event["type"] in ("error", "session.closed"):
                raise RuntimeError(event)
        audio += bytes(32000 * 3)
        with wave.open("reply.wav", "wb") as reply:
            reply.setparams((1, 2, 24000, 0, "NONE", "not compressed"))
            start = time.monotonic()
            offset = 0
            deadline = start + len(audio) / 32000 + REPLY_TIMEOUT_SECONDS
            while time.monotonic() < deadline:
                if offset < len(audio) and time.monotonic() >= start + offset / 32000:
                    frame = audio[offset:offset + 640]
                    send("session.input_audio.append",
                         audio=base64.b64encode(frame).decode("ascii"))
                    offset += len(frame)
                try:
                    event = json.loads(ws.recv(timeout=0.02 if offset < len(audio) else 0.25))
                except TimeoutError:
                    continue
                event_type = event["type"]
                if event_type == "session.output_audio.delta":
                    reply.writeframesraw(base64.b64decode(event["delta"]))
                elif event_type == "session.output_transcript.delta":
                    print(event["delta"], end="", flush=True)
                elif event_type == "session.closed":
                    break
                elif event_type == "error":
                    raise RuntimeError(event["error"])
            else:
                send("session.close")
                close_deadline = time.monotonic() + 8
                while time.monotonic() < close_deadline:
                    try:
                        event = json.loads(ws.recv(timeout=max(0, close_deadline - time.monotonic())))
                    except TimeoutError:
                        break
                    if event["type"] == "session.closed":
                        break
            if event["type"] != "session.closed":
                raise TimeoutError("Timed out waiting for session.closed")
            if not reply.getnframes():
                raise RuntimeError("No audio response received.")
main()
```
