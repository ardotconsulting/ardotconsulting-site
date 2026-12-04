---
layout: post
title: "Building a Customer Feedback Loop with Open Source Tools"
date: 2026-12-04
author: "ARDOT Consulting"
tags: [customer-feedback, automation, open-source, n8n, ollama, directus, analytics]
excerpt: "Collecting customer feedback is easy. Acting on it before it goes stale is the hard part. Here's how to build an automated feedback loop with open-source tools that turns survey responses into routed tasks — no SaaS subscription required."
---

# Building a Customer Feedback Loop with Open Source Tools

Every business collects feedback. Most businesses are bad at doing anything with it.

You send a survey after a purchase. A customer leaves a review on your site. Someone emails a complaint. Someone else mentions you on a forum. The feedback trickles in from five different places, lands in five different inboxes, and sits there until someone has time to read it — which is usually never.

The problem isn't collection. The problem is the gap between when feedback arrives and when someone acts on it. A customer who reports a broken checkout flow on Monday deserves a response before Friday. A pattern of complaints about shipping delays should trigger a process review the same week, not three months later when someone finally scrolls through a spreadsheet.

The fix is a feedback loop — a system that collects, categorizes, routes, and tracks customer feedback automatically. Not a $200/month CX platform. A set of open-source tools that run on a small server and handle the repetitive parts so your team can focus on the actual response.

This guide walks through how to build one.

## What a Feedback Loop Actually Does

Before we get to tools, let's define what we're building. A functional customer feedback loop has four stages:

1. **Collection** — Feedback comes in from multiple channels (surveys, email, reviews, support tickets) into one place.
2. **Categorization** — Each piece of feedback is tagged by type (bug, feature request, complaint, praise, question) and severity.
3. **Routing** — Categorized feedback is sent to the right person or team automatically.
4. **Tracking** — Every item has a status (open, in progress, resolved) so nothing falls through the cracks.

Most businesses do stage 1 manually and then stop. The automation happens in stages 2 through 4 — and that's where the time savings come from.

## The Tool Stack

Here's what we'll use. All open source, all self-hostable, no per-seat licensing:

| Stage | Tool | What It Does |
|-------|------|-------------|
| Collection | **OpnForm** | Open-source form builder — creates surveys and feedback forms |
| Storage | **Directus** | Headless data platform — stores feedback in a structured database |
| Categorization | **Ollama** | Local LLM — reads feedback text and assigns categories/tags |
| Routing + orchestration | **n8n** | Workflow automation — connects everything and triggers actions |
| Tracking | **Kanboard** (or Directus) | Kanban board — tracks feedback items through resolution |
| Notification | **Mattermost** or email | Alerts the right team member when action is needed |

Total cost: the server it runs on. If you already have a self-hosted stack (n8n, Directus, Ollama), you're most of the way there.

## Step 1: Set Up Your Feedback Collection Points

Start with **OpnForm**, an open-source form builder that's a drop-in replacement for Typeform or Google Forms. Deploy it with Docker:

```yaml
# docker-compose.yml (OpnForm)
services:
  opnform:
    image: jhumanj/opnform:latest
    ports:
      - "8080:80"
    environment:
      - APP_URL=https://forms.yourbusiness.com
      - DB_HOST=db
    depends_on:
      - db
  db:
    image: postgres:16
    environment:
      - POSTGRES_DB=opnform
      - POSTGRES_PASSWORD=changeme
```

Create two forms to start:

- **Post-purchase survey** — Triggered after an order completes. Three questions: How was your experience? What could we do better? Would you recommend us? (Keep it short. Response rates drop off a cliff after three questions.)
- **General feedback form** — Linked from your website footer and your email signature. Open-ended: "Tell us what's on your mind."

The key principle: make giving feedback frictionless. No login required. No ten-page questionnaire. A customer should be able to submit feedback in under 60 seconds.

If you receive feedback via email (and you will), that's fine — we'll pull that in through n8n later. The forms are for structured collection; email is for the unstructured stuff.

## Step 2: Centralize Everything in Directus

**Directus** is a headless data platform that wraps a SQL database with a clean admin UI and an API. Think of it as Airtable, but self-hosted and yours.

Create a `customer_feedback` collection with these fields:

| Field | Type | Purpose |
|-------|------|---------|
| id | auto-increment | Primary key |
| source | string | Where it came from (survey, email, review, manual) |
| customer_name | string | Optional — if provided |
| customer_email | string | Optional — for follow-up |
| feedback_text | text | The actual feedback content |
| category | string | bug, feature-request, complaint, praise, question |
| severity | string | low, medium, high, critical |
| sentiment | string | positive, neutral, negative |
| assigned_to | string | Team member responsible |
| status | string | new, open, in-progress, resolved, archived |
| created_at | timestamp | When feedback was received |
| resolved_at | timestamp | When it was closed |

Every piece of feedback — regardless of channel — lands in this one collection. That's your single source of truth. No more checking five different tools to figure out what customers are saying.

Set up Directus with Docker:

```yaml
services:
  directus:
    image: directus/directus:latest
    ports:
      - "8055:8055"
    environment:
      - KEY=your-secret-key
      - SECRET=your-secret
      - ADMIN_EMAIL=admin@yourbusiness.com
      - ADMIN_PASSWORD=changeme
      - DB_CLIENT=pg
      - DB_HOST=db
      - DB_NAME=directus
      - DB_USER=directus
      - DB_PASSWORD=changeme
    depends_on:
      - db
  db:
    image: postgres:16
    environment:
      - POSTGRES_DB=directus
      - POSTGRES_USER=directus
      - POSTGRES_PASSWORD=changeme
```

## Step 3: Categorize Feedback Automatically with Ollama

This is where the magic happens. When feedback comes in, a human shouldn't have to read it, decide what category it belongs to, and route it manually. A local LLM can do that in seconds.

**Ollama** runs language models on your own hardware. No data leaves your server. For feedback categorization, even a small model like Llama 3.2 (8B) or Qwen 2.5 (7B) handles this easily.

Install Ollama and pull a model:

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2
```

Create a categorization prompt that the LLM will process for each new feedback item:

```
You are a customer feedback classifier. Read the following feedback
and return a JSON object with these fields:

- category: one of [bug, feature-request, complaint, praise, question]
- severity: one of [low, medium, high, critical]
- sentiment: one of [positive, neutral, negative]
- summary: a one-sentence summary of the feedback

Feedback:
"{feedback_text}"

Respond with valid JSON only.
```

This prompt takes raw feedback text and returns structured data your system can act on. No manual triage. No reading every single response yourself.

## Step 4: Build the Orchestration Workflow in n8n

**n8n** is the glue. It watches for new feedback, sends it to Ollama for categorization, stores the result in Directus, and routes it to the right person.

Here's the workflow:

### Trigger: New Feedback Arrives

Set up **Webhook nodes** for each channel:

1. **OpnForm webhook** — fires when someone submits a survey
2. **Email polling node** — checks a feedback@ inbox via IMAP every 15 minutes
3. **Manual entry** — Directus admin UI for feedback collected in person or by phone

### Step 1: Send to Ollama for Categorization

Use n8n's **HTTP Request node** to call the Ollama API:

```json
{
  "method": "POST",
  "url": "http://ollama:11434/api/generate",
  "body": {
    "model": "llama3.2",
    "prompt": "You are a customer feedback classifier...",
    "stream": false,
    "format": "json"
  }
}
```

Ollama returns the category, severity, sentiment, and summary in JSON. Parse it.

### Step 2: Store in Directus

Use n8n's **Directus node** (or HTTP Request) to create a new record in the `customer_feedback` collection with all the fields populated — including the AI-generated category, severity, and sentiment.

### Step 3: Route Based on Category and Severity

Add a **Switch node** with these branches:

| Condition | Action |
|-----------|--------|
| category = bug AND severity = critical | Send Mattermost alert to #engineering + create Kanboard ticket |
| category = bug AND severity = high | Create Kanboard ticket + email engineering lead |
| category = complaint AND severity = high | Send Mattermost alert to #support + create Kanboard ticket |
| category = complaint AND severity = medium | Create Kanboard ticket for support queue |
| category = feature-request | Log to Directus, tag for monthly review |
| category = praise | Log to Directus, optionally post to #wins in Mattermost |
| category = question | Auto-respond with FAQ link if confidence is high, else route to support |

The routing rules are the heart of the loop. They ensure that a critical bug gets immediate attention while a feature request gets queued for review — without a human making that triage decision every time.

### Step 4: Notify the Right Person

Use n8n's **Mattermost node** (or email node) to send a notification:

```
New {category} feedback (severity: {severity})
From: {customer_name}
Summary: {ai_summary}
Link: https://directus.yourbusiness.com/admin/content/customer_feedback/{id}
```

The team member clicks the link, reads the full feedback, and starts working on it. The status in Directus updates from `new` to `open` to `in-progress` to `resolved`.

## Step 5: Close the Loop with Customers

The final — and most overlooked — step is going back to the customer. When feedback is resolved, n8n can automatically send a follow-up:

> Hi {customer_name},
>
> You recently shared feedback about {summary}. We wanted to let you know we've addressed it: {resolution_note}.
>
> Thanks for helping us improve.
>
> — The Team

This is what "closing the loop" means. The customer raised an issue. You fixed it. You told them you fixed it. That cycle — collect, act, respond — is what turns one-time feedback into ongoing trust.

Set this up in n8n with a trigger on Directus status changes (when `status` changes to `resolved`), a short delay (1 hour), and an email node that sends the follow-up if the customer provided an email address.

## Step 6: Review Trends Monthly

Individual feedback items are useful, but patterns are where the real value is. Once you have a few hundred categorized items in Directus, you can spot trends:

- **Category distribution** — Are 60% of your feedback items bugs? That's a product quality signal.
- **Severity trends** — Are critical items increasing month over month?
- **Sentiment over time** — Is overall sentiment trending positive or negative?
- **Resolution time** — How long does it take to close items by category?

Directus has built-in dashboard capabilities, or you can connect **Metabase** (open-source analytics) to the same database for richer reporting. Set up a monthly summary that n8n compiles and emails to the leadership team:

```
Customer Feedback Summary — November 2026

Total feedback received: 47
  - Bugs: 18 (3 critical, 5 high, 10 low)
  - Complaints: 12 (2 high, 10 medium)
  - Feature requests: 9
  - Praise: 5
  - Questions: 3

Average resolution time: 2.3 days
Critical bugs resolved: 3/3 (100%)

Top 3 themes:
1. Checkout page errors (7 items)
2. Shipping delays (5 items)
3. Dark mode request (4 items)
```

That's a feedback loop. Not a survey tool. Not a ticketing system. A loop — feedback comes in, gets categorized, gets routed, gets resolved, and the customer hears back. Automatically.

## What This Costs

Let's be transparent about the investment:

| Item | Cost |
|------|------|
| VPS (4GB RAM, 2 vCPU) | $8–20/month |
| Domain + SSL (Caddy handles HTTPS) | $10/year |
| OpnForm, Directus, n8n, Ollama, Kanboard | $0 (open source) |
| Llama 3.2 8B model (runs on the VPS) | $0 |
| Electricity for a self-hosted mini PC (if you go local) | ~$3–5/month |

**Total: under $25/month**, or near-zero if you already run a self-hosted stack.

Compare that to a commercial CX platform like Qualtrics ($1,500+/year) or Zendesk Suite ($49–99/seat/month) and the economics speak for themselves. The open-source stack does 80% of what those tools do, costs 95% less, and keeps every piece of customer data on infrastructure you control.

## Common Pitfalls

**Don't over-automate the response.** The categorization and routing should be automated. The actual human response to a complaint should be written by a human. Customers can tell when they get a templated "we hear you" email. Use automation for triage, not for empathy.

**Don't ignore the model's accuracy.** Llama 3.2 at 8B parameters is good but not perfect. It will occasionally miscategorize feedback. Build in a weekly review where a human scans the categorized items and corrects any obvious mislabels. Over time, refine the prompt to improve accuracy. If you have a GPU available, upgrade to a larger model (Llama 3.1 70B or Qwen 2.5 32B) for noticeably better categorization.

**Don't collect feedback you can't act on.** If you set up a survey asking "How can we improve?" but have no process for reviewing and acting on responses, you're creating false expectations. A feedback loop that goes nowhere is worse than no feedback system at all. Build the routing and tracking first. Then add collection.

**Don't forget about review sites.** If customers leave feedback on external platforms (Google Reviews, Trustpilot, industry-specific directories), pull those in too. n8n can scrape or use APIs to check for new reviews and feed them into the same Directus collection. Everything in one place.

## Getting Started

You don't need to build all of this in a weekend. Start small:

1. **Week 1:** Deploy OpnForm and create one post-purchase survey. Start collecting feedback.
2. **Week 2:** Set up Directus and create the `customer_feedback` collection. Connect OpnForm to Directus via webhook.
3. **Week 3:** Install Ollama and set up the categorization prompt. Test it manually with sample feedback.
4. **Week 4:** Build the n8n workflow — webhook trigger, Ollama categorization, Directus storage, routing rules.
5. **Week 5:** Add notifications (Mattermost or email) and the customer follow-up step.
6. **Week 6:** Review the first batch of categorized feedback. Refine routing rules. Adjust the prompt if needed.

By week six, you have a working feedback loop that runs itself. New feedback comes in, gets categorized by AI, routes to the right person, and tracks through to resolution — with the customer notified when it's done.

---

Customer feedback is one of the most valuable assets your business generates. But only if you act on it while it's fresh. A self-hosted feedback loop ensures that every complaint, suggestion, and compliment gets the attention it deserves — without adding to your team's manual workload.

If you want help setting up a customer feedback loop for your business — from tool selection to workflow design to deployment — [get in touch](/#contact). We specialize in practical automation with open-source tools, and we'd be happy to help you build a system that fits how your business actually works.
