---
layout: post
title: "Self-Hosting Open WebUI: A Private, ChatGPT-Style Assistant for Your Whole Team"
date: 2026-12-22
author: "ARDOT Consulting"
tags: [open-webui, ollama, self-hosting, ai, privacy, docker]
description: "Give everyone on your team a friendly chat assistant that runs on your own server, with models and data you control — no per-seat subscription, no conversations leaving your business."
excerpt: "Give everyone on your team a friendly chat assistant that runs on your own server, with models and data you control — no per-seat subscription, no conversations leaving your business."
---

A customer contract ends up in a public chat tool because someone needed a quick summary. A draft email with salary details gets pasted into a free AI assistant to "make it sound better." Nobody did anything malicious — they just used the tool that was easiest to reach.

This is the real problem with consumer AI tools in a small business. It isn't the quality of the answers. It's that using them means handing your business data to someone else's servers, one copy-paste at a time, with no record of what went where.

The usual alternatives are unattractive. Ban the tools, and people use them anyway. Buy a team subscription, and you pay a monthly fee per person, forever, while your data still lives on someone else's infrastructure.

There's a third option that more small businesses are choosing: run the assistant yourself. In an earlier post, we covered [running local AI models with Ollama](/blog/2026/08/20/running-local-llms-with-ollama-a-practical-guide-for-businesses/). This post covers the piece that makes that practical for a whole team — a self-hosted web interface called **Open WebUI** that gives everyone a familiar chat window, backed by models that run on hardware you control.

## What Open WebUI Actually Is

Ollama on its own is a command-line tool. It's excellent at its job — downloading and running models — but asking your office manager to use a terminal is not a serious plan.

Open WebUI is the friendly layer on top. It's a web application you run on your own server that provides:

- **A chat interface** people already know how to use — a text box, a conversation list, and a response area.
- **Accounts for your team**, with an admin panel and roles, so you control who can log in and what they can do.
- **Model selection.** Users can pick from any model you've made available in Ollama, and you can wrap a model with instructions — "you are a drafting assistant for our firm" — and publish it under a name like "Email Drafter."
- **Document uploads.** Staff can attach a file and ask questions about it — useful for summarizing a long PDF or pulling figures out of a report.
- **Chat history** stored on your server, in a single database file you can back up like any other file.

One point worth being clear about: Open WebUI also supports connecting to commercial AI providers through their APIs. That's a legitimate choice if you decide some data is fine to send off-site — but the default setup described here connects only to Ollama on your own hardware, so conversations never leave your network.

## The Stack

| Tool | What it does | License |
|------|--------------|---------|
| **Docker** | Runs the whole stack in containers, so installation is the same on any Linux server | Apache 2.0 |
| **Ollama** | Downloads and runs the AI models | MIT |
| **Open WebUI** | The web interface your team actually uses | Open WebUI License (BSD-3-Clause with a branding clause) |
| **Caddy** (optional) | Puts the whole thing behind HTTPS with a real certificate | Apache 2.0 |

On hardware: a small office server or a spare workstation with 16 GB of memory runs a compact model comfortably for a handful of users. A machine with a mid-range graphics card serves a larger team and a more capable model. If you'd rather not buy hardware, a virtual private server works too — choose one with enough memory, and expect slower responses from CPU-only machines.

## Step 1: Run Ollama and Pull a Model

Ollama installs with a single command on Linux, or as a download for Windows and macOS. Once it's installed, pulling a model is one more command:

```bash
ollama pull llama3.2:3b
```

That's a compact general-purpose model — roughly 2 GB — that handles drafting, summarizing and question-answering well enough for daily use and runs on modest hardware. If your server has a decent graphics card, pull a larger model as well and offer both: the small one for quick questions, the bigger one for work that needs more nuance.

Test it with `ollama run llama3.2:3b` and a sample question. When you get a sensible reply, the model layer is done.

## Step 2: Start Open WebUI

The simplest reliable setup is Docker Compose with two services. Save this as `docker-compose.yml` in its own folder:

```yaml
services:
  ollama:
    image: ollama/ollama:latest
    volumes:
      - ollama:/root/.ollama

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    volumes:
      - open-webui:/app/backend/data
    depends_on:
      - ollama

volumes:
  ollama:
  open-webui:
```

Then start it:

```bash
docker compose up -d
```

Open `http://your-server:3000` in a browser and you'll see the sign-in screen. Two volumes are doing the important work here: `ollama` holds your downloaded models, and `open-webui` holds the database with every account, conversation and uploaded document. Back those up and you can rebuild the whole system on a new machine in minutes.

## Step 3: Create Accounts and Set Roles

The first account you create becomes the administrator. From the admin panel you can then:

- Create accounts for your team, or let people register themselves if you prefer.
- Set roles — **admin** for yourself or your IT person, **user** for everyone else.
- Choose which models appear in the model picker, so staff aren't faced with a dozen options they've never heard of.
- Review usage if you ever need to see who's been active.

This is the point where a self-hosted assistant becomes genuinely useful for a business rather than a toy: everyone gets the same tool, you control access the same way you control any other internal system, and when someone leaves the company you disable one account.

## Step 4: Add Your Own Knowledge

Uploading a document and asking questions about it is the feature most people use first — and the one that most often disappoints, so it's worth understanding how it works.

Open WebUI doesn't feed your document into the model's "brain." When you attach a file, the system breaks it into chunks, stores them, and retrieves the relevant passages for each question, passing them to the model along with your query. In practice this works well for:

- Summarizing a long report or contract.
- Finding where a specific clause or figure appears.
- Answering factual questions that the document directly addresses.

It works less well for questions that require reasoning across the whole document, or when the wording of your question doesn't resemble the wording of the relevant passage. Treat the answers as a first draft from a competent but literal-minded assistant: useful, fast, and worth checking against the source before you rely on it.

For company knowledge that people ask about repeatedly — policies, product specs, pricing rules — it's worth building a small, curated set of documents rather than letting everyone upload whatever they find. Cleaner input produces noticeably better answers.

## What You Get Compared to a Subscription

| | Team plan from an AI vendor | Self-hosted Open WebUI + Ollama |
|---|---|---|
| Monthly cost | Per-person fee, forever | Server cost only — roughly $10–20/month for a small VPS, or nothing if you reuse existing hardware |
| Who sees your conversations | The provider | Only you |
| Works with local models | No | Yes — that's the default |
| Works with commercial models if you choose | Yes | Yes, optionally |
| Number of users | Priced per seat | Unlimited |
| Control over access | Vendor's settings | Your own roles and account policies |

A ten-person team on a typical per-seat plan spends thousands of dollars a year. A self-hosted setup costs the price of a small server and an afternoon of setup. The gap only grows with team size.

## The Honest Limitations

A post that only lists benefits isn't worth reading, so here's what you give up:

- **The best commercial models are still better than local ones.** For demanding writing and complex reasoning, the largest cloud models outperform anything you can run on office hardware. The local option trades some quality for privacy and cost.
- **Response speed depends on your hardware.** On a CPU-only server, longer answers take patience. A graphics card fixes this, and is the single best upgrade if the tool catches on.
- **You do the maintenance.** Updates, backups and the occasional broken container are your responsibility. Budget an hour a month.
- **The license has one condition worth knowing.** Open WebUI's license is BSD-3-Clause with an added branding clause: you may not remove or change the "Open WebUI" name and logo unless you have written permission, an enterprise license, or fewer than fifty users in a rolling thirty-day period. Running it internally with the branding intact — the normal case — is completely fine. Just don't plan to rebrand it as your own product without talking to the project first.

## Keep It Secure

A tool holding company conversations deserves the same care as any other internal system:

- **Put it behind HTTPS.** Once you point a domain at it, [Caddy](/blog/2026/11/10/self-hosting-caddy-the-reverse-proxy-that-makes-https-effortless/) obtains and renews certificates automatically — the easiest way to stop staff sending credentials over plain HTTP.
- **Restrict access.** Host it on your office network, or expose it only through a VPN if people work remotely.
- **Keep the two data volumes backed up.** They're the entire system.
- **Update monthly.** `docker compose pull && docker compose up -d` takes a minute.
- **Set expectations.** Tell people what's appropriate to paste into the assistant and what isn't — the same policy you'd apply to any AI tool, now enforced by the fact that the data stays with you.

## A Practical First Week

**Day 1:** Install Docker and Ollama; pull the compact model; test it from the command line.
**Day 2:** Bring up Open WebUI with the Compose file above; create your admin account.
**Day 3:** Add three or four colleagues as users. Ask each to use it for one real task.
**Day 4:** Collect feedback. If answers feel weak, try a larger model. If it feels slow, note the hardware question.
**Day 5:** Set up HTTPS with Caddy and, if useful, upload a handful of company documents to test the knowledge feature.
**End of week:** Decide what to keep. The most common outcome: the team keeps it for drafting and summarizing, and you've stopped paying for seats you don't need.

## The Bottom Line

A team chat assistant is no longer something you have to rent per person from a company that also reads the conversations. With Ollama providing the models and Open WebUI providing the interface, you can run the whole thing on a server you control — familiar to use, closed to outsiders, and priced like infrastructure rather than like seats.

Start with one model, three users and a week of real work. That's enough to know whether it belongs in your business.

## Try It Live

We're running a live demo of Open WebUI on our lab infrastructure:

- **Try the demo:** [open-webui.poc.ardotconsulting.com](https://open-webui.poc.ardotconsulting.com) — sign in to chat with the bundled `gemma3:1b` model (a small model that runs on CPU, so replies take a little while). Ask us for the demo login; public sign-up is turned off, as it is in the setup described above.
- **Source code:** [github.com/ardotconsulting/poc-open-webui](https://github.com/ardotconsulting/poc-open-webui) — Dockerfile and configuration

The demo runs on a single container with Open WebUI, Ollama and one small model inside it, and SQLite for storage (fine for a demo; for a team, run Ollama on its own machine with a GPU as described above).

---

*If you'd like help setting up a private AI assistant for your team — choosing hardware, deploying the stack, or connecting it to your documents and workflows — [get in touch through our contact form](/#contact). ARDOT Consulting designs and deploys open source automation stacks for small businesses.*

---

*Licenses verified December 21, 2026 via the GitHub API: Open WebUI (Open WebUI License — BSD-3-Clause with branding clause), Ollama (MIT), Docker Compose (Apache 2.0), Caddy (Apache 2.0). Hardware guidance reflects published Ollama model memory requirements.*
