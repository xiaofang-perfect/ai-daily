---
title: "MAI Transcribe 2.5: The new frontier of speech recognition"
source: TLDR AI · 2026-12-04
url: https://microsoft.ai/news/mai-transcribe-2-5/?utm_source=tldrai
date: 2026-12-05
published_at: 2026-12-04T12:00:00+00:00
tag: 产品发布
item_id: 61c6816ca2d977d2
---
### MAI Transcribe 2 is the fastest, most accurate and cheapest speech recognition model in the world


![Abstract image with horizontal green, yellow, and pink bands, evoking the feel of a blurry landscape or seascape at sunset, with a soft, hazy, and gradient effect throughout.](https://microsoft.ai/wp-content/uploads/2026/09/Transcribe-2_Final_No_Text.webp) 

Models

Today we’re releasing MAI Transcribe 2.5. It outperforms MAI Transcribe 2, which is already one of the strongest speech recognition models available, across every dimension. It’s faster, more accurate at both transcription and diarization, supports up to **10,000 keywords**, and covers 65 languages, all at **$0.10 per hour of audio**.


It’s built for work where every word matters. From business-specific jargon to noisy calls and crowded meetings, MAI Transcribe 2.5 captures every detail and processes **an hour of audio in under 6 seconds**.

- **10,000-term keyword biasing:** MAI Transcribe 2.5 supports *ten times* more keywords than most competing models. You can give it an entire product catalog, drug formulary, CRM contact list, or legal glossary in a single request. And rarely used terms that are easy to mishear, such as medication names, SKUs, tickers, and street names, all come through spelled correctly the first time.
- **Better speaker diarization:** It tracks who said what a lot more accurately than the previous model generation. This is particularly impactful in downstream tasks that rely on knowing what each speaker said, such as summarizing meetings or documenting doctor-patient consultations.
- **Higher accuracy:** MAI Transcribe 2.5 reduces the word error rate by 23% relative to MAI Transcribe 2 on the set of previously supported 60 languages.
- **Improved word-level timestamps:** Start and end times more accurately span each word.
- **Supports 65 languages:** Consistent accuracy with automatic language detection.
- **Transcribes an hour of audio in under 6 seconds:** MAI Transcribe 2.5 delivers higher accuracy while running multiple times faster than the competing models.

MAI Transcribe 2.5 ranks first on FLEURS across 64 languages<sup>[1](https://microsoft.ai/news/mai-transcribe-2-5/?utm_source=tldrai#fn-1)</sup>, with an average word error rate of 4.5%, ahead of Scribe v3, Gemini 3.5 Transcribe, and GPT-Transcribe.

It ranks **number 1** on [David AI’s](https://research.withdavid.ai/blog/dai-asr-i18n#leaderboard) independent speech recognition leaderboard which tests models on real, messy, and unscripted conversations between native speakers across 21 languages.

MAI Transcribe 2.5 marks a big leap forward for speaker diarization. It attributes words to the right speaker much more accurately than the previous model generation, reducing the Word Diarization Error Rate (WDER) by **66%** in complex meetings.

Across various evaluations, MAI Transcribe 2.5 is consistently one of the best at separating each speaker and their words.

For example, on the David AI Benchmark, MAI Transcribe 2.5 has performed:

- As one of the leading models with the lowest Diarization Error Rate.
- As *the* leading model by Concatenated Minimum-Permutation Word Error Rate, which measures transcription and speaker attribution mistakes, combined.

For many applications, such as transcribing call center interactions, podcasts, or meetings, high quality diarization is essential.

Models that look nearly perfect on clean benchmarks can still struggle with noisy, accented, real-world audio. And sometimes they hallucinate words no one actually said.

[WildASR](https://arxiv.org/abs/2603.25727) is a benchmark built to expose these failures. Its cleverly designed to test each factor separately: environmental noise, speaker demographics and accents, and linguistic diversity.

Across the examples of this dataset, MAI Transcribe 2.5 has the **lowest error rate of any model tested**.

MAI Transcribe 2.5 sits on the Artificial Analysis accuracy-latency Pareto frontier, delivering higher accuracy while running **7.5x** faster than Scribe v3, **8.7x** faster than GPT-Transcribe, and **3.7x** faster than Gemini 3.5 Transcribe.[2](https://microsoft.ai/news/mai-transcribe-2-5/?utm_source=tldrai#fn-2)

That speed changes what’s possible. An **hour of audio is transcribed in under 6 seconds**, so meeting transcripts are ready the moment the meeting ends, call-center analytics arrive as soon as the call does, and videos and podcasts are captioned as soon as they’re uploaded.

MAI Transcribe 2.5 is available now through [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/mai-transcribe?pivots=programming-language-rest), [OpenRouter](http://openrouter.ai/microsoft/mai-transcribe-2.5), [Microsoft Labs](https://labs.microsoft.ai/?model=mai-transcribe-2-5), and [Vercel](https://vercel.com/ai-gateway/models/microsoft/mai-transcribe-2.5).

**About these results**

1. Serbian is excluded from the FLEURS average because models output different scripts (Cyrillic vs. Latin). WER is the mean per-example Word Error Rate on the FLEURS test split.
2. Speed comparisons are based on Artificial Analysis speed factors. Throughput and latency figures are based on internal measurements.



Data & privacy
		Delete all your data?
		Data deleted
		Export your data
		Exporting...
		Model activity is paused for data deletion. Open Data & privacy from your profile menu to continue.
		Preparing your data export.
		Data exported. Your download is ready.
		Deleting your data. Please wait. Closing the page does not cancel a deletion already received by the service.
		Starting a fresh service account.
		Deletion has not been confirmed. Retry to continue the same deletion request. Do not start a new one.
		Retry deletion
		Delete everything
		Close
		Cancel
		The data service did not respond in time. An accepted deletion may still be running. Use Retry deletion to continue the same request.
		The data service is currently unavailable. Please try again later.
		Your data could not be exported. Please try again later.
		A fresh service account could not be confirmed. Select Reload page to try again.
		Deletion recovery could not be saved or read in this browser. Check browser storage permissions and reopen this dialog. No new deletion will be started without a saved retry identifier.
		A data operation is running in another tab. Continue there, then reopen this dialog.
		This browser cannot safely coordinate deletion across tabs. Please use a current browser.
		Your sign-in needs attention. Close this dialog and sign in again before retrying.
