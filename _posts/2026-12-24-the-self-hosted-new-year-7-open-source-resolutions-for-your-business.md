---
layout: post
title: "The Self-Hosted New Year: 7 Open Source Resolutions for Your Business"
date: 2026-12-24
author: "ARDOT Consulting"
tags: [new-year, open-source, self-hosting, resolutions, automation, small-business]
excerpt: "Seven practical New Year's resolutions for taking control of your business software in 2027, each built around a proven open source tool you can self-host."
---

Every January, business owners make the same promises: get organized, cut costs, understand the numbers, stop letting things slip through the cracks. Most of those resolutions die by February because they're vague. "Be more organized" isn't something you can do on a Monday morning.

This year, we're proposing something different. Seven resolutions, each tied to one specific open source tool, each small enough to finish in a weekend, and each one that permanently removes a subscription fee, a data-sharing arrangement, or a single point of failure from your business.

None of these tools are new. We've written full step-by-step guides for every one of them over the past few months, and the links are below. What's new is the framing: instead of asking "which SaaS should I replace first?", pick a resolution that matches a problem you already know you have.

## Why resolutions beat migrations

Most self-hosting articles frame this as a migration project: export your data, stand up a server, import, test, cut over. That's the right way to do a single tool, but it's a terrible way to think about a whole year. Migration projects have a start date and an end date, and when they end, you stop.

A resolution is different. It's a commitment to a *capability*: "In 2027, my business will own its own web analytics." Once you have the capability, you keep it. The specific tool can change; the fact that you run it yourself doesn't.

We've ordered these from easiest to hardest. The first one can be live in under an hour. The last one is a month-long habit, not a weekend project. Do them in order or pick the one that hurts most.

## Resolution 1: Own your web analytics

**Replace:** A big-tech analytics suite or a per-month analytics subscription
**Tool:** [Plausible](https://plausible.io) or [Umami](https://umami.is) — both AGPL-3.0

If you're still running an ad-company analytics script, you're handing your visitors' browsing behavior to an advertising business, and you're probably not even using most of what it collects. Most small business owners look at exactly two numbers: how many people visited, and which pages they read. Plausible and Umami give you those in a single screen, without cookies, without a consent banner, and without sending data anywhere you didn't choose.

Both are AGPL-3.0 licensed (we verified the LICENSE files in both repositories) and both run from a small Docker Compose file. Here's Plausible's minimal setup:

```bash
mkdir plausible && cd plausible
curl -o compose.yml https://raw.githubusercontent.com/plausible/docs/master/compose.yml
# edit compose.yml to set your domain and a random SECRET_KEY_BASE
docker compose up -d
```

Then add one script tag to your site pointing at your new domain, and you're done. If you'd rather not configure a database, Umami is a simpler single-container option. Our guides cover both: [Self-Hosting Plausible](/blog/2026/08/26/self-hosting-plausible-analytics-a-step-by-step-docker-guide/) and [Self-Hosting Umami](/blog/2026/12/11/self-hosting-umami-privacy-first-web-analytics-without-google-analytics/).

**The honest trade-off:** you lose historical data unless you export it first, and you lose the advertising integrations that only matter if you're running ads (which you shouldn't be doing with a tool that shares your data anyway).

## Resolution 2: Stop losing documents

**Replace:** the filing cabinet, the shared drive full of scanned PDFs, the "where is that contract?" problem
**Tool:** [Paperless-ngx](https://docs.paperless-ngx.com) — GPL-3.0

Every business has a pile: signed contracts, insurance certificates, tax documents, vendor agreements, receipts. Most of them end up in a folder on someone's laptop with a name like `scan_0043_final_FINAL.pdf`. Six months later, nobody can find anything.

Paperless-ngx turns that pile into a searchable archive. You feed it PDFs (or scans), it runs OCR on them, extracts dates and correspondents, and lets you search the full text of every document. Tags and saved views mean "show me every unpaid invoice from Acme Corp" is a click, not an afternoon. It's GPL-3.0, and it's one of the most actively maintained projects in this space, with roughly 50,000 GitHub stars.

The quickest way to try it is the Docker Compose file from the official docs. The default setup needs a database, Redis, and the web server, but it's a single `docker compose up -d`. The full walkthrough, including how to set the OCR language for your documents, is here: [Going Paperless with Paperless-ngx](/blog/2026/10/02/going-paperless-with-paperless-ngx-open-source-document-management/).

**The honest trade-off:** OCR on poor-quality scans is imperfect. If your documents are photos taken on a phone at an angle, expect to correct some of them by hand. Paperless is excellent at making documents *findable*; it doesn't magically fix bad input.

## Resolution 3: Know where the hours go

**Replace:** Toggl, Harvest, or a spreadsheet nobody updates
**Tool:** [Kimai](https://www.kimai.org) — AGPL-3.0

If you bill by the hour, or you've ever wondered whether a particular client is actually profitable, you need time tracking. The problem with most time trackers is that nobody fills them in until Friday afternoon, and by then they're guessing.

Kimai is a self-hosted time tracker with a start/stop button, project and customer records, and exportable timesheets. Because it's yours, you can add it to the intranet your team already has open, which makes "start the timer" a single click from the page they're already on. That small reduction in friction is what makes the data actually get recorded. Kimai is AGPL-3.0, and it's a PHP application that runs happily on a small server or in Docker.

Our guide, [Self-Hosting Kimai](/blog/2026/11/27/self-hosting-kimai-replace-toggl-and-harvest-with-your-own-time-tracking-platform/), covers installation, setting up customers and projects, and exporting a monthly timesheet as PDF or CSV for invoicing.

**The honest trade-off:** Kimai's interface is functional rather than beautiful. If your team expects a polished mobile app with widgets, they'll notice the difference. The data, however, is just as good.

## Resolution 4: Get told when something breaks

**Replace:** StatusPage, PagerDuty, or "a customer emailed to say the website is down"
**Tool:** [Uptime Kuma](https://github.com/louislam/uptime-kuma) — MIT

The worst way to find out your website, your email, or your payment processor is down is from a customer. Uptime Kuma is a single-container monitoring tool that pings whatever you point it at (HTTP, TCP, DNS, a database port) on a schedule you choose, and notifies you through email, a Mattermost or Slack-compatible webhook, or dozens of other channels when a check fails.

It's MIT-licensed, extremely popular (nearly 100,000 GitHub stars), and takes about two minutes to deploy:

```bash
docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:1
```

Open the web UI, add your first monitor, and you've closed the biggest gap in a small business's operations: not knowing. Pair it with Grafana for historical data and you've replaced an entire monitoring subscription. Our full guide is here: [Building a Self-Hosted Monitoring Stack with Uptime Kuma and Grafana](/blog/2026/10/24/self-hosted-monitoring-stack-uptime-kuma-grafana-replace-statuspage-and-datadog/).

**The honest trade-off:** if Uptime Kuma runs on the same server as the things it monitors, a server outage takes the monitor down with it. Run it on a separate cheap VPS, or at minimum on a different machine from your main services.

## Resolution 5: Give every employee their own password manager

**Replace:** LastPass, 1Password, or the shared spreadsheet called passwords.xlsx
**Tool:** [Vaultwarden](https://github.com/dani-garcia/vaultwarden) — AGPL-3.0

Shared passwords are the most common security weakness in small businesses, and the usual reason is convenience: a password manager for ten people costs money, and the free versions don't do sharing. So people share one login, write it on a sticky note, or keep a spreadsheet in a shared drive.

Vaultwarden is a lightweight, self-hosted server compatible with the Bitwarden clients. Your team installs the normal Bitwarden browser extension and mobile app, points it at your server, and gets a full-featured password manager with secure sharing between colleagues, at no per-seat cost. Because it's written in Rust and uses very little memory, it runs comfortably on a small VPS alongside other tools. It's AGPL-3.0 licensed.

Setup is one Docker container plus an HTTPS reverse proxy (we recommend [Caddy](/blog/2026/11/10/self-hosting-caddy-the-reverse-proxy-that-makes-https-effortless/) for this, since it handles certificates automatically). The complete guide, including how to enable two-factor authentication, is [Self-Hosting Vaultwarden](/blog/2026/10/16/self-hosting-vaultwarden-replace-lastpass-with-your-own-password-manager/).

**The honest trade-off:** you are now responsible for the availability of your team's passwords. Back up the Vaultwarden data directory, and make sure at least one other person has an admin account. Losing access to this server is a bad day.

## Resolution 6: Stop mailing documents for signature

**Replace:** DocuSign, Adobe Sign, or printing and scanning
**Tool:** [Documenso](https://documenso.com) — AGPL-3.0

E-signature services charge per envelope or per seat, and every signed contract passes through a third party. For a business that signs a handful of documents a month, that's a cost with little corresponding value, and for a business that signs many, it's a real line item.

Documenso is an AGPL-3.0 licensed e-signature platform that runs on your own server. Upload a PDF, drop signature and date fields, add the signers' email addresses, and Documenso emails them a link to sign. You get a signed copy, an audit trail, and templates for documents you send repeatedly. We run it ourselves, and our guide walks through the Docker setup and the one step that trips most people up (the Prisma database migration on first boot): [Self-Hosting Documenso](/blog/2026/11/11/self-hosting-documenso-replace-docusign-with-your-own-document-signing-platform/).

**The honest trade-off:** e-signature law varies by jurisdiction. Documenso produces a sound audit trail, but if you're in a regulated industry, confirm with your counsel that a self-hosted signature platform meets your specific requirements before moving everything over.

## Resolution 7: Own your email list

**Replace:** Mailchimp, Constant Contact, or a marketing platform that charges by subscriber count
**Tool:** [Listmonk](https://listmonk.app) — AGPL-3.0

An email list is one of the few marketing assets a business truly owns, unless it lives inside a SaaS platform that can change its prices or suspend your account. Mailchimp's pricing, for example, scales with list size, which means the penalty for *growing* your audience is a higher bill.

Listmonk is a self-hosted newsletter and mailing list manager. It handles subscriber management, list segmentation, templates, and the actual sending, either through an SMTP relay you already have or a transactional service. It's AGPL-3.0, has about 25,000 GitHub stars, and is actively maintained. The web interface handles the whole workflow: compose a campaign, pick a segment, schedule it, and watch the open and click statistics. Our guide includes the Docker Compose file and the SMTP settings that determine whether your emails land in inboxes or spam folders: [Self-Hosting Listmonk](/blog/2026/10/30/self-hosting-listmonk-replace-mailchimp-with-your-own-newsletter-platform/).

**The honest trade-off:** deliverability is the hard part, and it's mostly about your sending reputation, not the tool. Use a reputable SMTP relay rather than sending directly from your own server, warm up your IP gradually, and make sure your SPF, DKIM, and DMARC records are correct. This is the one resolution where the setup is easy but the ongoing hygiene takes real attention.

## Putting it together: a comparison

| Resolution | Tool | License | Weekend effort | Replaces |
|-----------|------|---------|---------------|----------|
| Own your analytics | Plausible / Umami | AGPL-3.0 | 1–2 hours | Big-tech analytics, analytics SaaS |
| Stop losing documents | Paperless-ngx | GPL-3.0 | 2–4 hours | Filing cabinets, PDF folders |
| Know where hours go | Kimai | AGPL-3.0 | 2–3 hours | Toggl, Harvest |
| Get told when things break | Uptime Kuma | MIT | 30 minutes | StatusPage, PagerDuty |
| Give everyone a password manager | Vaultwarden | AGPL-3.0 | 2–3 hours | LastPass, 1Password |
| Stop mailing for signatures | Documenso | AGPL-3.0 | 3–4 hours | DocuSign, Adobe Sign |
| Own your email list | Listmonk | AGPL-3.0 | 2–3 hours | Mailchimp, Constant Contact |

A note on the license column. Every tool in this table is released under a license the Open Source Initiative recognizes as open source. That's deliberate. Several popular "open source" automation and database tools actually use source-available licenses that restrict how you can use the product; n8n, for example, is a fine tool we recommend often, but its Sustainable Use License is not an open source license. We think it's worth knowing which is which, because "open source" is a legal term, not a marketing one.

## The glue: what connects these tools

Seven separate tools is a lot to keep track of, and on their own they don't talk to each other. That's where the two tools we've written about more than any others come in.

**n8n** (source-available, free to self-host) is the workflow engine that connects them. When Paperless-ngx receives a new invoice, n8n can read it, extract the amount and due date, and create a task. When Uptime Kuma detects a failure, n8n can post the alert to your Mattermost channel and open a ticket. If you're new to it, start with [How to Build Your First AI Automation Workflow with n8n](/blog/2026/08/17/how-to-build-your-first-ai-automation-workflow-with-n8n/) and then [From Zero to Automated: A Beginner's Guide to n8n Workflow Design Patterns](/blog/2026/11/18/from-zero-to-automated-a-beginners-guide-to-n8n-workflow-design-patterns/).

**Ollama** (MIT) runs large language models on your own hardware, so that the "AI" part of your automation doesn't require sending customer data to an outside API. It's the reason a workflow can summarize a document or classify an email without the data leaving your building. Our practical guide covers installation and model selection: [Running Local LLMs with Ollama](/blog/2026/08/20/running-local-llms-with-ollama-a-practical-guide-for-businesses/).

A reasonable first quarter looks like this: stand up Uptime Kuma in January (it's the thirty-minute one), add Paperless-ngx and Vaultwarden in February, then in March connect them with n8n. By April you'll have a monitoring stack, a searchable document archive, and a password system that scales, all for the cost of a small server.

## Two resolutions that aren't tools

Two things matter more than any individual tool, and neither is a download.

**Back everything up.** A self-hosted stack is only as reliable as its backups. Before you put real business data into any of these tools, decide where the backups go, how often they run, and, most importantly, practice restoring one. An untested backup is a hope, not a plan. Our guide walks through the strategy: [Backing Up Your Self-Hosted Stack](/blog/2026/11/17/backing-up-your-self-hosted-stack-a-practical-disaster-recovery-guide/).

**Lock the front door.** Each of these tools is a web application on your server. HTTPS everywhere, strong admin passwords, two-factor authentication on every admin account, and a reverse proxy in front. We put together a checklist that covers the twelve things that matter most: [The Self-Hosted Security Checklist](/blog/2027/01/26/the-self-hosted-security-checklist-12-steps-to-lock-down-your-stack/).

## Start with one

The biggest mistake with resolutions is trying to keep all seven at once. You'll have four half-configured tools by the second weekend and none of them will be in daily use.

Pick the one that solves a problem you complained about in the last month. If a customer told you your site was down, start with Uptime Kuma. If you spent an afternoon looking for a contract, start with Paperless-ngx. If you're embarrassed by the password spreadsheet, start with Vaultwarden.

Get that one running, use it for two weeks, and let the next problem pick the next tool.

And if you'd rather not spend your January learning Docker, [reach out to us](/#contact). We help small businesses choose, deploy, and maintain open source automation, and we only recommend tools we run ourselves.

Happy New Year. Make it one where you own the software your business runs on.
