---
title: "Google's new transcription models include Hebrew: what changes in the Gemini app and on YouTube"
date: 2026-12-11
slug: gemini-transcribe-1-hebrew-gemini-app-youtube
category: tech-news
world: techhigh
type: news
excerpt: "Gemini Transcribe 1 handles recordings up to eight hours long, separates speakers and supports 93 languages, Hebrew among them. Google says it's already live in the Gemini app and in YouTube's automatic captions, with Chrome next. What's new, what's still unclear, and why it matters if you record lectures, meetings or podcasts."
image: img/posts/gemini-transcribe-1-hero.webp
image_alt: "Google banner on a light blue background reading Introducing Gemini Transcribe Live 1 & Gemini Transcribe 1, with the colorful Gemini star below and a speech icon in the corner"
image_credit: "Image: Google"
image_credit_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
source_links:
  - "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
  - "https://ai.google.dev/gemini-api/docs/models/gemini-transcribe-1"
  - "https://www.theverge.com/news/1053977/google-gemini-transcribe-live-1-ai-audio-model"
---

If you've ever tried turning a recorded lecture, meeting or interview into text, you know the drill. Apps mangle names, lose track when several people talk, and Hebrew usually fares worse. Google is trying to fix that.

On December 10 Google announced two new transcription models: **Gemini Transcribe 1**, for existing recordings, and **Gemini Transcribe Live 1**, for real-time speech. Google says both are more accurate than its previous models, and they're coming to regular users, not just developers.

![Gemini Transcribe 1 at a glance: up to 8 hours of audio, up to 8 speakers, 93 languages including Hebrew, and where it's available](img/posts/gemini-transcribe-1-facts-en.webp "What's new. Graphic: TechSite")

## Where you'll find it

According to Google's blog:

- **The Gemini app**: available starting today
- **YouTube**: in automatic captions "on all videos, including Shorts"
- **Chrome and Google Antigravity**, Google's coding tool: rolling out
- **Developers**: through the Gemini API and Google AI Studio

## What it can do

**Gemini Transcribe 1** is built for recorded audio:

- Recordings of **up to 8 hours** in one request. Google demoed a 6-hour, 37-minute recording
- **Word-level timestamps**, so you can jump to the exact moment something was said
- **Up to 8 speakers** told apart, but only on recordings under 15 minutes
- **Custom vocabulary** of up to 1,000 terms, like drug names, people or products, so they're spelled right
- **Automatic language detection**, no need to pick a language first
- Google says it processes recordings about 30% faster than its predecessor, Gemini 3.5 Transcribe, released in August

**Gemini Transcribe Live 1** is for live transcription: voice assistants, phone calls, including the compressed audio of a regular phone line, and short replies with background noise. It supports 88 languages.

## And Hebrew?

**Hebrew (he-IL)** is on the supported-language list in Google's developer documentation. That matters, because plenty of transcription tools still treat Hebrew as a second-tier language.

What's still unclear: Google didn't say which Gemini app features use the new model, or whether YouTube's automatic captions use it in every language yet. Google says that on FLEURS, a common speech-recognition benchmark, both models scored under 5% error in 19 of 25 major languages. It didn't list which ones, so there's no Hebrew figure yet.

## How accurate is it

Google says Gemini Transcribe 1's error rate on Artificial Analysis dropped to 2.2%, from 2.6% for the previous model, and that Transcribe Live 1 ranked first for streaming on Voice Arena. Those are benchmarks Google chose to highlight, with no separate Hebrew number, so it's worth testing on a Hebrew recording of your own.

## Who will use it

- **Students**: a 90-minute lecture turned into timestamped text, so you can find the part you missed
- **Meetings and interviews**: with speaker labels, as long as the recording is under 15 minutes
- **Podcasts and creators**: captions and transcripts for long episodes
- **Anyone drowning in voice notes**: save a long voice message as a file and try transcribing it

## Before you upload

Transcribing in a Google app means the recording goes to Google's servers. Think twice before uploading anything sensitive, medical or legal, and if you're recording other people, tell them. As with any AI tool, check the transcript before relying on it, especially names and numbers.

Looking for other Google tools that handle Hebrew well? We also covered [Google Translate's live translation](/techsite/en/posts/google-translate-live-translate-hebrew-guide/).
