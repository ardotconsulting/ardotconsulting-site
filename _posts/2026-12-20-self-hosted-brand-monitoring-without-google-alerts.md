---
layout: post
title: "Know When People Talk About Your Business: Self-Hosted Brand Monitoring Without Google Alerts"
date: 2026-12-20
author: "ARDOT Consulting"
tags: [brand-monitoring, open-source, self-hosting, n8n, ollama, miniflux, reputation]
excerpt: "Find out when someone mentions your business, your competitors, or your industry — using self-hosted open source tools instead of Google Alerts or a pricey media-monitoring subscription."
---

A customer posts about a bad experience with your company at 9:14 a.m. You find out three days later, when a friend sends you a link. By then, forty people have replied, and your reply looks like an afterthought — because it was.

Most small businesses find out about online mentions by accident. The people who pay attention pay for it: media-monitoring services like Brand24 or Mention charge monthly fees that climb with every keyword and team member. Brand24's entry plan is $199 per month billed annually for three keywords and a single user. That's $2,388 a year to know what people are saying about you.

There's a middle path. With three open source tools, you can build a mention-monitoring system that runs on your own server: it watches news sites, blogs, forums, review pages and competitor websites, summarizes what it finds with a local AI model, and sends you one tidy digest each morning. This guide walks through how.

## What a Monitoring System Actually Does

Before the tools, it helps to be clear about the job. A good monitoring setup does four things:

1. **Watches** a list of sources for new content.
2. **Filters** it for your keywords — your business name, your competitors' names, the problems you solve.
3. **Sorts** the signal from noise, so you aren't reading fifty irrelevant posts to find the two that matter.
4. **Delivers** the result somewhere you'll actually see it.

Google Alerts does a simplified version of this for free. But it's vague about where it searches, it misses most of social media, and it sends your business name and interests through a service whose business model is built on knowing as much about you as possible. If you'd rather keep your competitive-intelligence queries to yourself — which keywords you track says a lot about your strategy — self-hosting is the answer.

## The Tool Stack

| Tool | What it does | License |
|------|--------------|---------|
| **changedetection.io** | Watches any web page for changes — competitor pricing, review pages, even pages built with JavaScript | Apache 2.0 |
| **RSSHub** | Turns sites without feeds (news outlets, forums, social platforms) into RSS feeds you can subscribe to | AGPL-3.0 |
| **Miniflux** | A minimal feed reader that collects all those feeds in one place | Apache 2.0 |
| **n8n** | Connects everything: checks feeds, applies filters, runs the AI, sends the digest | Sustainable Use License |
| **Ollama** | Runs a local AI model that summarizes and classifies each mention | MIT |

One honest note on licensing. Four of these are OSI-approved open source. n8n is "source-available" under the Sustainable Use License — you can self-host it free for internal business use, but it isn't open source by the strict definition. RSSHub is genuinely open source, but its AGPL-3.0 license means that if you modify it and offer it to others as a service, you must share your changes. For a business running these tools internally, both licenses are fine.

## Step 1: Create Feeds for the Sites That Don't Have Them

RSS is a simple, decades-old format for publishing updates. Many blogs still offer it. News sites, forums and social platforms often don't — which is where RSSHub comes in.

RSSHub describes thousands of routes that turn a page on a site into a feed. You point it at a route and it returns a feed of new items. Running it on your own server keeps the list of what you're tracking private.

If you already run Docker, the quickest way to try it is to pull the image and start it with a port mapping:

```bash
docker pull diygod/rsshub
docker run -d --name rsshub -p 1200:1200 diygod/rsshub
```

Then open `http://your-server:1200` in a browser to confirm it's running. From then on, each feed you want is a URL on your own server. The exact route paths are in RSSHub's documentation — look up the site you want, and you'll find the pattern.

Be realistic about limits. Some sites actively block automated access, and social platforms in particular change their rules frequently. Treat social feeds as "best effort," and keep a couple of pages watched directly with changedetection.io as a backup.

## Step 2: Collect Everything in Miniflux

Miniflux is a feed reader with no clutter: it polls your feeds on a schedule, stores every new item, and exposes an API so other tools can read what it collected. It's a single binary with one dependency (a PostgreSQL database), which makes it one of the easier self-hosted apps to run.

Its Docker Compose setup runs Miniflux alongside PostgreSQL with a few environment lines. Once it's up, you log in through the web interface, open Settings and create an API key — a password for programs rather than people. Keep that key; n8n will use it later.

Miniflux also removes known tracking pixels and strips tracking parameters from article links. For brand monitoring, that's a small bonus: the newsletters and aggregator sites you're watching don't get told every time you read something.

Add every feed you made in Step 1 to Miniflux. You now have one inbox with all the new content from every source you care about.

## Step 3: Watch Specific Pages with changedetection.io

Some sources aren't feeds at all. Most competitor pricing pages, review sites, and local-business listings don't publish one.

changedetection.io solves this. You give it a URL, and it re-fetches the page on a schedule and tells you when something changed. Its start command binds the web interface to localhost by default:

```bash
docker run -d --restart always -p "127.0.0.1:5000:5000" \
  -v datastore-volume:/datastore --name changedetection.io \
  docker.io/dgtlmoon/changedetection.io
```

Put a reverse proxy with HTTPS in front of it before exposing it more widely — Caddy (Apache 2.0) is the simplest option.

Three features make it useful for brand monitoring:

- **Visual Selector.** Click the part of the page you care about — the price, the star rating, the first review — and ignore the rest. This stops you getting alerts every time a site rotates a banner ad.
- **Browser rendering.** For pages built on the fly with JavaScript, you can connect a browser instance so it sees the page the way a human visitor does.
- **Notifications everywhere.** It sends alerts through Apprise, which supports email, Telegram, Slack-compatible webhooks, and dozens more. It also has a full REST API, so n8n can manage watches programmatically.

A practical starter set of watches: each competitor's pricing page, your listing on the two review sites your customers actually use, and your own homepage (to catch unintended changes).

## Step 4: Filter and Summarize with Ollama

Here's where it gets interesting. Your Miniflux account will collect a lot — and most of it won't be about you. A local AI model running in Ollama can read each new item and answer three questions:

1. Does this mention your business, a competitor, or your industry?
2. Is it positive, negative, or neutral?
3. What's the one-sentence summary?

Because the model runs on your own hardware, the content never leaves your server. You're not sending a competitor's press release or a customer's complaint to a third-party AI company. A model in the 7-to-8-billion-parameter range handles this kind of classification well on a machine with 8GB of memory available.

## Step 5: Tie It Together in n8n

n8n is where the pieces connect into a system. Here's a workflow that produces a daily digest:

1. **Schedule Trigger** — run once a day, at a time that suits you (7 a.m. is a good start).
2. **RSS Read** — pull new items from your Miniflux feeds.
3. **Code** — a small step that removes items older than 24 hours and deduplicates by link.
4. **Ollama** — classify and summarize each item with a local model.
5. **Filter** — keep only items tagged as relevant, or everything that mentions your business name.
6. **Send** — deliver to email via your own SMTP server, a Telegram message, or a channel in your self-hosted Mattermost team chat).
7. **Uptime Kuma** (optional but recommended) — point it at your n8n and Miniflux URLs. If the digest stops arriving, you'll know whether the system is down or just quiet. Uptime Kuma is MIT-licensed and takes minutes to set up.

Keep the digest small on purpose. A list of five relevant mentions you'll read beats a list of fifty you'll ignore.

## What This Won't Do

Being straight with you about the limits:

- **It's not a replacement for a paid monitoring service's breadth.** Those services crawl huge volumes of the web and social platforms under commercial agreements. Your system watches the sources you point it at.
- **Social media is the hardest part.** Platforms fight automated access. Some feeds will break and need re-checking; RSSHub routes go stale as sites change. Budget a little ongoing attention.
- **AI classification isn't perfect.** The model will occasionally flag an irrelevant article or miss a sarcastic one. Human judgment still applies before you act on anything.
- **You have to maintain it.** Docker images need updating. A route breaks. This is the trade-off you accept with any self-hosted system.

If monitoring is core to how you win business — a PR agency, for example — a paid service may still be worth the money. For most small businesses, it's a nice-to-have that doesn't justify $2,388 a year.

## A Realistic Cost Comparison

| | Paid monitoring service | Self-hosted stack |
|---|---|---|
| Software | $199–$299/month | $0 |
| Server | Included | $10–20/month VPS |
| Keywords | 3 on the entry plan | Unlimited |
| Users | 1 | Unlimited |
| Who sees your tracking list | The provider | Only you |

Break-even comes in the first month. The server runs about $120–240 a year, against $2,388 for the entry-tier subscription. After that, the only cost is your time — an afternoon to set up, perhaps an hour a month to maintain.

## A Practical First Week

**Day 1:** Get Miniflux running and add a handful of feeds from blogs you already read.
**Day 2:** Stand up RSSHub and create feeds for two news sources in your industry.
**Day 3:** Add five watches in changedetection.io — competitors' pricing pages and your review listings.
**Day 4:** Install Ollama, pull a model, and test the classification prompt on ten sample articles.
**Day 5:** Build the n8n workflow and send the first digest to yourself.
**Day 6–7:** Read the digests. Tune the prompt. Remove sources that produce noise.

Within a week, you'll know what people are saying about your business the day they say it — not three days later, and not for $2,388 a year.

## The Bottom Line

You don't need a media-monitoring subscription to find out when your business gets mentioned online. A feed generator, a feed reader, a change watcher, a workflow tool and a local AI model — all running on a server you control — will deliver a daily digest of what matters, for the price of a small virtual server.

Start with your own name and your two closest competitors. That's a list of sources small enough to build in an afternoon and valuable enough to check every morning.

*If you'd like help setting up a self-hosted monitoring system for your business — from choosing a server to building the n8n workflows that tie it all together — [get in touch through our contact form](/#contact). ARDOT Consulting designs and deploys open source automation stacks for small businesses, and we'll help you build one that fits.*

---

*Licenses verified December 20, 2026 via the GitHub API: changedetection.io (Apache 2.0), RSSHub (AGPL-3.0), Miniflux (Apache 2.0), n8n (Sustainable Use License — source-available), Ollama (MIT), Caddy (Apache 2.0), Uptime Kuma (MIT). Brand24 pricing from brand24.com/pricing on the same date.*
