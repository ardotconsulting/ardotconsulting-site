---
layout: post
title: "Self-Hosting Your Research Stack: Replace Feedly and Pocket with Miniflux and Linkding"
date: 2026-12-19
author: "ARDOT Consulting"
tags: [miniflux, linkding, rss, bookmarks, self-hosting, research, open-source]
excerpt: "Replace Feedly and Pocket with two lightweight open source tools you host yourself: Miniflux for RSS feeds and Linkding for bookmarks."
---

Every business needs to stay informed. Industry news, competitor updates, regulatory changes, blog posts from vendors, product announcements. The tools most people reach for are Feedly for RSS subscriptions and Pocket for saving articles to read later. Both are good products. Both also sit between you and the information you collect, and both have pricing models that add up over time.

This post covers two open source replacements you can self-host: **Miniflux** for RSS feed reading and **Linkding** for bookmark management. Both are lightweight, both run in Docker, and both keep your reading data on your own server.

## The Problem with Cloud-Based Reading Tools

Feedly's free plan limits you to 100 feeds and three boards. The Pro plan at $9/month raises those limits and adds AI features. Pocket is free for basic use but has been part of Mozilla's ecosystem since 2017, and Mozilla announced in 2025 that Pocket would be shutting down. If you've been using Pocket to save articles, you need an export plan.

Beyond pricing and shutdown risk, there's a data issue. Your RSS subscriptions and saved articles reveal a lot about what you're researching: competitors you're tracking, markets you're exploring, vendors you're evaluating. That data lives on someone else's server, under someone else's terms of service.

Self-hosting your research tools solves all three problems. No per-seat fees, no shutdown risk, and your reading data stays on your infrastructure.

## Miniflux: A Minimalist RSS Reader

[Miniflux](https://miniflux.app/) is a self-hosted RSS and Atom feed reader written in Go. It's been around since 2017 and has over 10,000 stars on GitHub. It's licensed under the Apache License 2.0, which is an OSI-approved open source license.

The design philosophy is minimalism. There's no algorithmic timeline, no "Discover" feed, no social features. You subscribe to feeds, you read articles, you mark them as read. That's it. For business research, that focus is a feature, not a limitation.

### Key Features

- **Feed subscription and aggregation**: Supports RSS, Atom, and JSON Feed formats
- **Keyboard shortcuts**: Navigate entirely without a mouse
- **Filtering rules**: Automatically mark articles as read or highlight them based on keywords
- **OPML import/export**: Migrate from Feedly, Inoreader, or any other RSS reader
- **REST API**: Integrate with other tools (more on this below)
- **PostgreSQL backend**: Stores everything in a standard database you control
- **Multi-user support**: Create separate accounts for team members
- **Lightweight**: The Docker image is about 20 MB and uses minimal RAM

### Docker Setup

Miniflux needs a PostgreSQL database and the Miniflux app itself. Here's a `docker-compose.yml` that gets you running:

```yaml
version: "3.8"

services:
  miniflux-db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: miniflux
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: miniflux
    volumes:
      - miniflux-db:/var/lib/postgresql/data
    restart: unless-stopped

  miniflux:
    image: miniflux/miniflux:latest
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://miniflux:${DB_PASSWORD}@miniflux-db/miniflux?sslmode=disable
      RUN_MIGRATIONS: "1"
      CREATE_ADMIN: "1"
      ADMIN_USERNAME: admin
      ADMIN_PASSWORD: ${ADMIN_PASSWORD}
    depends_on:
      - miniflux-db
    restart: unless-stopped

volumes:
  miniflux-db:
```

Bring it up with:

```bash
export DB_PASSWORD="your-secure-password"
export ADMIN_PASSWORD="your-admin-password"
docker compose up -d
```

Navigate to `http://your-server:8080`, log in with the admin credentials, and start adding feeds. To import from Feedly, export your OPML file from Feedly's settings and use Miniflux's import feature.

### Migrating from Feedly

Feedly lets you export your subscriptions as an OPML file from Settings > Export Subscriptions. Miniflux accepts OPML imports directly. The whole migration takes about five minutes, and you keep all your feed subscriptions and categories.

## Linkding: A Self-Hosted Bookmark Manager

[Linkding](https://github.com/sissbruecker/linkding) is a self-hosted bookmark manager written in Python. It has over 11,500 stars on GitHub and is licensed under the MIT License, the most permissive open source license available.

The name is a play on "link" and "ding" (the German word for "thing"). It's designed to be minimal, fast, and easy to set up with Docker. Think of it as Pocket without the cloud dependency.

### Key Features

- **One-click bookmarks**: Save links with a browser bookmarklet or web extension
- **Tagging**: Organize bookmarks with tags instead of folders
- **Full-text search**: Search across bookmark titles, descriptions, and archived page content
- **Archive snapshots**: Save a static copy of the page alongside the bookmark
- **RSS feeds for tags**: Subscribe to specific tags via RSS (useful for team sharing)
- **Multi-user support**: Separate accounts with shared or private bookmarks
- **Browser extensions**: Available for Firefox and Chrome
- **SQLite backend**: No separate database server needed

### Docker Setup

Linkding is even simpler than Miniflux because it uses SQLite by default, no separate database container:

```yaml
version: "3.8"

services:
  linkding:
    image: sissbruecker/linkding:latest
    ports:
      - "9090:9090"
    environment:
      LD_SUPERUSER_NAME: admin
      LD_SUPERUSER_PASSWORD: ${ADMIN_PASSWORD}
    volumes:
      - linkding-data:/etc/linkding/data
    restart: unless-stopped

volumes:
  linkding-data:
```

```bash
export ADMIN_PASSWORD="your-admin-password"
docker compose up -d
```

Navigate to `http://your-server:9090`, create an account, and install the browser bookmarklet from the settings page. Saving a bookmark is one click from any page.

### Migrating from Pocket

Pocket lets you export your saved articles as an HTML file from your account settings. Linkding doesn't have a direct HTML importer, but you can convert the Pocket export to a CSV and use Linkding's bookmarklet or API to bulk-import. There are several open source conversion scripts on GitHub that handle this.

## Try It Live

We're running a live demo of Linkding on our lab infrastructure:

- **Try the demo:** [linkding.poc.ardotconsulting.com](https://linkding.poc.ardotconsulting.com) — the login screen and bookmark manager, served from a single container
- **Source code:** [github.com/ardotconsulting/poc-linkding](https://github.com/ardotconsulting/poc-linkding) — Dockerfile and startup config

The demo runs as one container with an SQLite database on a persistent volume (fine for a demo; the steps above use the same setup, and PostgreSQL is an option for larger teams). Email is not configured, so password-reset emails are not sent.

---

## Comparison: Self-Hosted vs Cloud

| Feature | Feedly Pro | Miniflux | Pocket | Linkding |
|---------|-----------|----------|--------|----------|
| Monthly cost | $9/user | $0 (self-hosted) | Free (shutting down) | $0 (self-hosted) |
| Data location | Feedly servers | Your server | Mozilla servers (closing) | Your server |
| License | Proprietary | Apache 2.0 | Proprietary | MIT |
| Feed limit | 1,000+ | Unlimited | N/A | N/A |
| Bookmark limit | N/A | N/A | Unlimited | Unlimited |
| API access | Limited (Pro) | Full REST API | Deprecated | Full REST API |
| Self-hosting | No | Yes | No | Yes |
| Multi-user | Team plan ($18+/mo) | Free | No | Free |
| Setup time | 5 minutes | 15 minutes | 5 minutes | 10 minutes |

The cost comparison is straightforward. A five-person team on Feedly Pro pays $45/month, $540/year. Self-hosting Miniflux and Linkding on a $5/month VPS costs $60/year total. The tradeoff is the 30 minutes of initial setup and ongoing maintenance (updates, backups).

## Putting Them Together: A Research Workflow

The real power of self-hosting both tools is connecting them. Here's a practical workflow for a small business research pipeline:

### 1. Subscribe to Industry Feeds in Miniflux

Add RSS feeds from industry publications, competitor blogs, regulatory bodies, and vendor announcements. Miniflux's filtering rules can automatically highlight articles mentioning your competitors or product names. Use keyboard shortcuts to scan 50+ feeds in 10 minutes during your morning routine.

### 2. Save Important Articles to Linkding

When you find an article worth keeping, save it to Linkding with tags. The browser extension lets you save from any page with one click. Use a consistent tagging scheme:

- `competitor-{name}` for competitor intelligence
- `regulatory` for compliance updates
- `vendor-{name}` for vendor announcements
- `{quarter}-research` for time-bounded research projects

### 3. Share Tag Feeds with Your Team

Linkding generates an RSS feed for each tag. Share these feeds with team members by adding them to their Miniflux accounts. For example, the `competitor-acme` tag feed becomes a shared subscription that updates automatically whenever someone on the team bookmarks a new article about that competitor.

This creates a lightweight, asynchronous research sharing system. No Slack notifications, no email forwards, no shared documents to maintain. Team members see new bookmarks in their feed reader alongside their other subscriptions.

### 4. Use the APIs for Automation

Both tools have REST APIs, which means you can connect them to automation platforms like n8n. Some practical automations:

- **Auto-tag in Miniflux**: When a feed article matches a keyword filter, send it to Linkding with a specific tag via the API
- **Weekly digest**: Use n8n to pull the week's bookmarks from Linkding, format them as a summary, and send to a Mattermost channel
- **Competitor monitoring**: Subscribe to a competitor's blog feed in Miniflux, filter for product announcement keywords, and auto-save matching articles to Linkding with a `competitor-{name}` tag

Here's a simple n8n workflow that connects Miniflux to Linkding:

```
[Miniflux Trigger: New article matching "product launch"]
  -> [HTTP Request: POST to Linkding API]
    -> Bookmark URL with tag "competitor-intel"
```

The Miniflux API is documented at `https://miniflux.app/docs/api.html` and the Linkding API at `https://github.com/sissbruecker/linkding#api`. Both support API token authentication.

## Backup and Maintenance

Both tools store data in Docker volumes, which makes backup straightforward:

```bash
# Back up Miniflux PostgreSQL database
docker exec miniflux-db pg_dump -U miniflux miniflux > miniflux-backup.sql

# Back up Linkding SQLite database
docker exec linkding cp /etc/linkding/data/bookmarks.db /backups/linkding-$(date +%F).db
```

Schedule these with a cron job and copy the backup files to off-site storage. For a full disaster recovery guide, see our earlier post on [backing up your self-hosted stack](https://www.ardotconsulting.com/blog/2026/11/17/backing-up-your-self-hosted-stack-a-practical-disaster-recovery-guide/).

Updates are simple: pull the latest Docker image and recreate the container. Both projects release regularly, and Miniflux handles database migrations automatically on startup.

## When Self-Hosting These Tools Is NOT Right

Being honest about limitations:

**Miniflux lacks AI features.** Feedly Pro offers AI-powered summarization, topic clustering, and sentiment analysis. Miniflux is a pure feed reader. If those AI features are important to your research workflow, you'd need to build them yourself using Ollama and the Miniflux API. That's doable but requires development effort.

**Linkding doesn't have a mobile app.** Pocket had excellent mobile apps with offline reading. Linkding's web interface works on mobile browsers, but there's no native app. If offline reading on mobile is critical, this is a gap.

**No built-in full-text search across feeds.** Miniflux searches article titles and descriptions but doesn't index full article content. If you need to search within articles, you'd need to archive them to Linkding first (which does full-text search on archived pages).

**You're responsible for uptime.** If your server goes down, your research tools go down. Feedly and Pocket (while it lasts) have redundant infrastructure. For a solo researcher this is fine. For a team that depends on these tools daily, consider running them on a managed VPS with monitoring via [Uptime Kuma](https://www.ardotconsulting.com/blog/2026/10/24/self-hosted-monitoring-stack-uptime-kuma-grafana-replace-statuspage-and-datadog/).

## Getting Started

If you already have a server running Docker (or have followed our earlier guides on self-hosting other tools), adding Miniflux and Linkding takes about 30 minutes total:

1. Create the two `docker-compose.yml` files from this post
2. Set up a reverse proxy with [Caddy](https://www.ardotconsulting.com/blog/2026/11/10/self-hosting-caddy-the-reverse-proxy-that-makes-https-effortless/) for HTTPS
3. Export your feeds from Feedly as OPML and import into Miniflux
4. Export your Pocket bookmarks and migrate them to Linkding
5. Install the Linkding browser extension and Miniflux bookmarklet
6. Set up the tag-feed integration to share research with your team

The total cost is your existing server, which is probably already running if you've been following this blog's self-hosting guides.

## Wrapping Up

Miniflux and Linkding are two of the simplest tools in the self-hosted ecosystem, and they solve a real problem: keeping your business research data under your control. Miniflux replaces Feedly with a faster, cleaner RSS reader. Linkding replaces Pocket with a taggable, searchable bookmark manager. Connected together, they form a lightweight research pipeline that costs nothing beyond the server you already have.

If you're just starting with self-hosting, these are good first projects. The Docker setups are minimal, there's no complex configuration, and you can migrate from existing tools in under an hour. If you're already running a self-hosted stack, they're natural additions that round out your productivity toolkit.

Want help setting up a self-hosted research stack for your business? [Reach out through our contact form](https://www.ardotconsulting.com/#contact) and we'll help you get Miniflux, Linkding, and the connecting automation workflow configured for your team.
