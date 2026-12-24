---
layout: post
title: "Meeting Notes That Write Themselves: Transcribe and Summarize Meetings with Whisper and Ollama"
date: 2026-12-28
author: "ARDOT Consulting"
tags: [whisper, ollama, transcription, meeting-notes, n8n, privacy, automation]
description: "Turn meeting recordings into searchable transcripts, short summaries, and action lists with open source tools that run on your own hardware — no per-minute fees, and your conversations never leave your business."
excerpt: "Turn meeting recordings into searchable transcripts, short summaries, and action lists with open source tools that run on your own hardware — no per-minute fees, and your conversations never leave your business."
---

Every week your team sits through meetings, and every week the same question comes up afterward: who was taking notes, and where did they go?

Sometimes the notes exist but are a jumble of half-sentences. Sometimes the person who was "taking notes" was also the one presenting, so the notes are three bullet points and a doodle. And almost always, the action items drift. Someone was supposed to send the revised quote, follow up with the vendor, and check on the delivery date. Two of those three get done.

Cloud transcription services exist to solve this, and many work well. The catch is what you have to hand over to use them: a complete recording of every conversation your business has, uploaded to someone else's servers, billed per person or per minute, for as long as you want to keep using it. For a sales call, a salary discussion, a client's legal problem, or a performance review, that's a lot to give away for a summary.

There is another way. Two open source tools — **Whisper** for turning speech into text, and **Ollama** for turning that text into a summary — can run on a machine you already own. Combined with an automation tool like n8n, they turn a recording into a transcript, a summary, and an action list, and file it where your team can find it, with nothing sent to a third party.

This post explains what each piece does, what it needs, and how to set up the pipeline for a small business.

## What Whisper Is, and What It Isn't

Whisper is a speech recognition model that OpenAI released as open source in 2022. Because it's open source, anyone can download it and run it on their own computer. When it runs on your hardware, the audio never goes anywhere. You speak into a file, the file stays on your server, and the text comes out.

A few things worth knowing before you plan around it:

**It handles more than English.** Whisper was trained on roughly 100 languages. If your team or your customers switch between languages, it copes far better than older tools that needed a separate model per language.

**It comes in different sizes.** The models are named by size: tiny, base, small, medium, and large (plus a faster "turbo" variant of the large model). Bigger models are more accurate and slower. Tiny and base will run comfortably on an ordinary office computer's processor. Medium and large want a graphics card, the kind found in a decent desktop or a small dedicated server.

**It doesn't know who was speaking.** Whisper produces text with timestamps but no speaker labels. Out of the box you get a script, not "Ryan said this, Priya said that." Speaker identification is possible (more on that later) but it's the hardest part of the whole pipeline and the one most worth thinking about before you start.

**It's not magic on bad audio.** A decent microphone matters more than the model size. A recording from a laptop speaker across the room will produce muddled text no matter how large the model is.

For most small businesses, the practical starting point is the small or base model on a regular computer. If the accuracy isn't good enough, move up to a larger model on better hardware.

## What the Pipeline Looks Like

The goal is a system that takes a recording and produces three things:

1. A **transcript** — the full text, searchable, so you can find "what did we decide about the pricing tier?"
2. A **summary** — a short paragraph or set of bullets for people who missed the meeting
3. **Action items** — who, what, and by when, in a form you can put in your task tracker

Here is the flow:

```
Recording (MP3, M4A, WAV)
      |
      v
Whisper (on your server)  -->  full transcript with timestamps
      |
      v
Ollama (local AI model)  -->  summary + action items
      |
      v
n8n files it: knowledge base / shared folder / chat notification
```

n8n is the glue. It watches for new recordings, sends them to Whisper, passes the transcript to Ollama with a prompt like "summarize this meeting and list the action items," and saves the results. We covered [building your first n8n workflow](/blog/2026/08/17/how-to-build-your-first-ai-automation-workflow-with-n8n/) in an earlier post; this one assumes you have n8n running and shows the transcription-specific parts.

## Step 1: Run Whisper as a Service

The easiest way to make Whisper available to other tools is to run it in Docker as a small web service. The project `whisper-asr-webservice` packages Whisper (using the faster-whisper implementation, which is significantly quicker than the original on the same hardware) behind a simple web API.

A `docker-compose.yml` that runs Whisper and Ollama together looks like this:

```yaml
version: "3.8"

services:
  whisper:
    image: onerahmet/whisper-asr-webservice:latest
    environment:
      - ASR_MODEL=base
      - ASR_ENGINE=faster_whisper
    ports:
      - "9000:9000"
    volumes:
      - whisper-cache:/root/.cache
    restart: unless-stopped

  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama-models:/root/.ollama
    restart: unless-stopped

volumes:
  whisper-cache:
  ollama-models:
```

Run `docker compose up -d` and Whisper is listening on port 9000 of the machine. You send it an audio file and it returns the text as JSON. Change `ASR_MODEL` to `small` or `medium` when you have the hardware for it.

Next, pull a model into Ollama for the summary step:

```bash
docker exec -it <ollama-container> ollama pull llama3.1
```

Any general-purpose model of 7–8 billion parameters or larger will summarize a meeting transcript well on a machine with 16 GB of memory. Larger models produce more careful summaries; smaller models are faster and run on weaker hardware.

## Step 2: Get Recordings Into It

Where your recordings come from decides the rest of the setup.

**Recorded calls and video meetings.** If your meetings happen on a self-hosted platform like [Jitsi Meet](/blog/2026/10/18/self-hosting-jitsi-meet-replace-zoom-with-your-own-video-conferencing-platform/), it can record to a file automatically. Point n8n at that folder.

**Phone calls and voice memos.** Many office phone systems can save call recordings as audio files. Voice memos from a phone can be uploaded to a shared folder in your own [Nextcloud](/blog/2026/12/21/self-hosting-nextcloud-replace-google-workspace-and-dropbox-with-your-own-cloud/).

**A shared folder anyone can drop a file into.** The simplest start: a folder called "to-transcribe." Whoever has a recording drags it in. n8n picks it up within a minute.

In n8n, the trigger is a folder watch: "when a new file appears in this folder." The next node sends the file to Whisper's API at `http://whisper:9000/asr`. The response is the transcript, with a timestamp for each chunk of speech.

## Step 3: Summarize With Ollama

The transcript from Whisper can be several thousand words for an hour-long meeting. Nobody reads that. This is where the local AI model earns its keep.

The n8n node calls Ollama with a prompt. Here's a prompt that works well for business meetings:

```
You will receive a transcript of a business meeting.
Produce the following, in plain language, with no invented details:

1. SUMMARY: 5-7 sentences covering what was discussed and what was decided.
2. ACTION ITEMS: a list. Each item has a task, an owner (if stated), and a deadline (if stated).
   If the owner or deadline is not mentioned, write "unassigned" or "no date".
3. OPEN QUESTIONS: anything that was raised but not resolved.

Only use information from the transcript. If something is unclear, say so.

TRANSCRIPT:
{the transcript text}
```

The instruction to "only use information from the transcript" matters. AI models have a habit of filling gaps with plausible-sounding guesses. A meeting summary that invents a deadline is worse than no summary, because people will believe it. Telling the model to say "unassigned" rather than guessing keeps the output honest, and it tells you exactly which action items need a human decision.

Long meetings may exceed the amount of text the model can read at once. If so, have n8n summarize in chunks (first half, second half) and then summarize the two summaries. Most 8-billion-parameter models handle about an hour of meeting text in one pass; the chunking approach covers the rest.

## Step 4: Put the Results Where People Will Find Them

The final n8n nodes deliver the output. Common patterns:

- **Save the full transcript** as a text file alongside the recording, in a folder organized by date. This becomes your searchable memory of past decisions.
- **Post the summary and action items** to a channel in your team chat. We've covered [self-hosting Mattermost](/blog/2026/10/08/self-hosting-mattermost-replace-slack-with-your-own-team-chat-platform/) as a replacement for Slack; n8n has a Mattermost node that posts a message in one step.
- **Create tasks** for each action item in your project tool, if it has an API. [Kanboard](/blog/2026/11/26/self-hosting-kanboard-replace-trello-with-your-own-kanban-board/), which we covered earlier, is one option that n8n can create cards in.
- **File the summary in your knowledge base** — [BookStack](/blog/2026/10/04/building-an-internal-knowledge-base-with-bookstack-and-ai/) or [Outline](/blog/2026/12/25/self-hosting-outline-replace-notion-with-your-own-team-knowledge-base/) both work — so that six months from now someone can search "pricing decision December" and find it.

Start with one destination. Posting the summary to chat is usually enough for the first month; adding tasks and knowledge-base entries comes later.

## The Hard Part: Who Said What

As mentioned, Whisper gives you a script without speaker names. For a summary and an action list, that's often fine — "someone will send the revised quote by Friday" is useful even without a name, and whoever was in the meeting knows who it was.

If you need speaker labels, there are two routes:

**Manual.** The meeting chair says names at the start: "Present: Ryan, Priya, Sam." When the transcript shows a change of speaker (Whisper's timestamps show gaps), a person labels the speakers once. Five minutes for an hour-long meeting.

**Automatic.** An open source tool called pyannote.audio identifies separate voices in a recording and can label them Speaker 1, Speaker 2, and so on. It adds processing time and needs a bit more setup (it downloads its models from Hugging Face, which requires a free account). It tells you there were three speakers and which lines belong to each; it doesn't tell you their names — matching "Speaker 1" to "Priya" is still a human step, done once per recording.

Our advice: start without speaker labels. Add them only if you find you actually need them.

## What It Costs and What to Watch For

**Hardware.** The base or small Whisper model and a 7–8 billion-parameter Ollama model run on a computer with 16 GB of memory and no graphics card. Transcription of an hour-long recording takes roughly real time on a processor (about an hour) with the small model, and a few minutes with a graphics card. Since nobody is waiting at the desk for the result, slow is usually fine.

**Money.** After the hardware, nothing. No per-minute charges, no per-seat subscriptions, no storage limits other than your own disk.

**Consent and law.** Recording a conversation has legal rules that vary by country and, in the United States, by state — some require every party to agree. Tell everyone at the start of a meeting that it's being recorded and why. Self-hosting keeps the recording private once it exists; it doesn't change the rules about making it.

**Accuracy.** Whisper is very good with clear speech and common accents. It struggles with heavy background noise, people talking over each other, unusual product names, and industry jargon. Read the action items before sending them out. A two-minute check catches the occasional mistake.

**Retention.** Decide how long you keep recordings and transcripts, and have n8n delete older files automatically. Keeping everything forever creates a liability, not an asset.

## Getting Started This Week

1. **Day 1:** Install Docker on a spare computer and start the Whisper and Ollama containers above. Run one existing recording through Whisper by hand and read the transcript. Judge whether the quality is good enough for your audio.
2. **Day 2:** Pull a model into Ollama and paste one transcript into it with the prompt above. See what the summary looks like.
3. **Day 3:** Build the n8n workflow: folder in, transcript out, summary to a chat channel. Use it for one real meeting.

If the first three meetings go well, extend it: tasks for action items, filing in the knowledge base, speaker labels if needed.

## What You End Up With

After an afternoon of setup, every meeting with a recording produces a transcript you can search, a summary people will actually read, and an action list with the gaps marked — all on hardware you own, with no monthly bill and no copy of your conversations sitting on a third party's servers.

For meetings where nothing sensitive is said, that's a convenience. For sales calls, hiring discussions, and client matters, it's the difference between being able to use a modern tool and having to tell your team not to.

If you'd like a hand setting up a transcription pipeline for your own meetings, or figuring out which parts of your meeting routine are worth automating in the first place, [get in touch](/#contact). We help small businesses put open source automation to work in weeks, not months.
