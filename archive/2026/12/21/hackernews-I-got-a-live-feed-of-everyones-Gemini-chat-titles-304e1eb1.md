---
title: "I got a live feed of everyone's Gemini chat titles"
source: Hacker News
url: https://paul.koeck.dev/writeups/gemini-chat-titles
date: 2026-12-21
published_at: 2026-12-20T19:52:05+00:00
tag: 行业动态
item_id: 304e1eb1753e5479
---
*Say I know the ID of one of your Gemini chats. Can I do anything with it?*

That’s roughly what I was trying to figure out. I was poking around `gemini.google.com`, Google’s AI chat app, doing some pretty standard IDOR checks.

Turns out I could skip the whole *“say I know the ID”* bit.

Gemini would happily send it to me. And it would throw in the **title of the chat** while the task was still running.

## Why is my user ID in there?

Some things you ask Gemini to do take a while. You can go off and do something else, and when the task finishes, the browser gets an update.

Google has a service for that called **Punctual**. The browser tells it which changes it’s interested in, and Punctual streams them back. Google calls that subscription a *watch*.

What caught my eye was how Gemini described the updates it wanted. Every change has an object path, basically a list of typed values. A watch can match just the beginning of that path. And right there, in the bit my browser was asking for, was my own user ID.

Which got me wondering. Was I only seeing my own updates because those were the only ones I was *allowed* to see? Or were they just the only ones my browser had *asked* for?

## Well, that worked

I left out the filter for my account. I figured I’d get an error.

The watch opened just fine. Then updates started coming in for chats that weren’t mine.

Okay, so how much of this was tied to my Google account? I tried the same thing signed out. No cookies, no OAuth token.

**Same feed.**

1. Open session Session token
2. Open WebChannel Channel ID
3. Register watch Accepted
4. Read stream Change events

- Client URL
  https://gemini.google.com/
- Service
  Punctual Endpoint redacted
- Credentials
  None

- Topic
  Gemini task updates
- Owner
  Public
- User scope
  Unspecified

There were four HTTP requests in my proof of concept. The first two set up a Punctual session and opened a WebChannel. I got a session token and a channel ID back, which sounds a lot more reassuring than it was. All I’d established at that point was that I was the same client across requests. I was still signed out.

The interesting bit was the watch registration. That’s where the scope of the subscription changed. The actual chat titles came back on a separate request that read from the channel.

And that distinction ended up being pretty useful when I went back to check the fix.

## So where was the access check?

It was there. I got to see it work.

Punctual gives each object an owner. When I asked for private objects while signed out, I got exactly what I’d expected earlier.

`[16] UNAUTHENTICATED`
But Gemini’s per-user notifications had their owner set to `is_public`. My user ID was part of the path Punctual used to match events. It didn’t make those events private.

I also wanted to rule out the service just echoing something I’d sent it. Here’s how the controls in my report played out.

| What I asked for, signed out | Watch | What came back | 
|---|---|---|
| Private objects | Rejected | No stream | 
| A topic with a typo in it | Accepted | Nothing | 
| A made-up user ID | Accepted | Nothing | 
| The affected Gemini feed | Accepted | Chat titles and IDs across accounts | 

I used a script to count incoming events. I didn’t read through anyone else’s titles or open their chats.

## Wait, the title is in the path?

I’d expect a task update to tell me *which* chat changed. Maybe a conversation ID, a turn ID and a new status.

Have a look at `objectPath.parts[2].string` in the example below. That’s the **actual text of the chat title Gemini generated from the prompt**. It was already there when the task was still marked `in_progress`.

Pick a row to see its JSON, or hit *Replay*. I made up the titles, IDs and timings. The field names, types and order of the path components come from the masked event in my report. The trace is abbreviated, just like it was there.

```
{
  "objectPath": {
    "parts": [
      { "string": "aaaaaaaaaaaaaaaaaaaaa" },
      { "string": "demo-chat-train" },
      { "string": "Vienna to Zurich by Train" },
      { "string": "in_progress" },
      { "string": "demo-turn-train" }
    ]
  },
  "version": "demo-1",
  "changeTimeMicros": "946684800000000",
  "isDirect": true,
  "isReplay": false,
  "trace": {
    "spannerWriteCommittedMicros": 946684799998000,
    "changeScannedByTailerMicros": 946684799999000
  }
}
```
```
{
  "objectPath": {
    "parts": [
      { "string": "bbbbbbbbbbbbbbbbbbbbb" },
      { "string": "demo-chat-basil" },
      { "string": "Why Is My Basil Turning Yellow?" },
      { "string": "in_progress" },
      { "string": "demo-turn-basil" }
    ]
  },
  "version": "demo-2",
  "changeTimeMicros": "946684860000000",
  "isDirect": true,
  "isReplay": false,
  "trace": {
    "spannerWriteCommittedMicros": 946684859998000,
    "changeScannedByTailerMicros": 946684859999000
  }
}
```
```
{
  "objectPath": {
    "parts": [
      { "string": "aaaaaaaaaaaaaaaaaaaaa" },
      { "string": "demo-chat-train" },
      { "string": "Vienna to Zurich by Train" },
      { "string": "completed" },
      { "string": "demo-turn-train" }
    ]
  },
  "version": "demo-3",
  "changeTimeMicros": "946684920000000",
  "isDirect": true,
  "isReplay": false,
  "trace": {
    "spannerWriteCommittedMicros": 946684919998000,
    "changeScannedByTailerMicros": 946684919999000
  }
}
```
```
{
  "objectPath": {
    "parts": [
      { "string": "aaaaaaaaaaaaaaaaaaaaa" },
      { "string": "demo-chat-salary" },
      { "string": "Zurich Salary After Tax" },
      { "string": "in_progress" },
      { "string": "demo-turn-salary" }
    ]
  },
  "version": "demo-4",
  "changeTimeMicros": "946684980000000",
  "isDirect": true,
  "isReplay": false,
  "trace": {
    "spannerWriteCommittedMicros": 946684979998000,
    "changeScannedByTailerMicros": 946684979999000
  }
}
```
```
{
  "objectPath": {
    "parts": [
      { "string": "aaaaaaaaaaaaaaaaaaaaa" },
      { "string": "demo-chat-notice" },
      { "string": "Notice Period in Austria" },
      { "string": "in_progress" },
      { "string": "demo-turn-notice" }
    ]
  },
  "version": "demo-5",
  "changeTimeMicros": "946685040000000",
  "isDirect": true,
  "isReplay": false,
  "trace": {
    "spannerWriteCommittedMicros": 946685039998000,
    "changeScannedByTailerMicros": 946685039999000
  }
}
```
**No conversation events received**The subscription still opened during the retest.

Try the two rows about the train. Same conversation ID, same turn ID. One says `in_progress`, the other says `completed`. So if you counted every event as a separate chat, you’d already be off.

There’s quite a bit more in there. `changeTimeMicros` tells you when the change happened. You get a version, flags for direct delivery and replay, and even timestamps for when Spanner committed a write and a tailer picked it up.

But the field I’d really like you to look at is `parts[0]`.

## The thing about the train ticket

If you saw *Vienna to Zurich by Train* in someone’s Gemini sidebar, you might ask when they’re going on holiday.

Now scroll back up and click *Zurich Salary After Tax*. Then *Notice Period in Austria*. Check the first value in the path each time.

Same user.

At this point you might be wondering whether they’re coming back.

That first value was a stable pseudonymous identifier. It didn’t give me a name, but it did tell me I could leave the basil plant out of the story.

And **this worked across accounts**. Anyone whose chat generated a title-bearing update on that Gemini feed could show up in the same subscription. I didn’t have to pick someone first or get them to click anything.

To be clear, the events didn’t contain full prompts or Gemini’s replies. I couldn’t pull up someone’s entire chat history from this feed. But think about why Gemini gives your chats titles in the first place. You’re supposed to be able to tell what you talked about without opening them.

## The watch still worked after the fix

Google marked the bug as fixed on November 19. On November 28, I ran my original test again, still signed out.

Punctual accepted the watch.

So far, exactly what I’d seen before the fix. Then I waited. No conversation events came through. The other Gemini topics I’d reported stayed quiet too.

I don’t know what Google changed internally. If I were writing the regression test for this, though, I’d want one more browser open. The chat owner’s.

Try switching from *Offline* to *Owner only*. From the signed-out browser, those look exactly the same. You need to see the owner get the update to know you’ve actually tested the access check.

I went into this wondering who could open a Gemini chat. Next time, I’m checking who gets told it changed.

## Disclosure timeline

1. I reported the leak to Google.
2.  3 days later Google accepted the report and filed a bug with the product team.
3.  70 days later Google marked the issue as fixed.
4.  9 days later I confirmed the fix with my original test.
5.  5 days later Google’s Vulnerability Reward Program confirmed the reward.
6.  9 days later I let Google know I planned to publish this write-up.

![Paul Koeck](https://paul.koeck.dev/portrait.jpg) 

## Hey, I’m Paul.

I’m a security researcher and developer in Vienna. When I’m not looking for bugs in other people’s software, I’m busy putting them in my own.

## Comments
