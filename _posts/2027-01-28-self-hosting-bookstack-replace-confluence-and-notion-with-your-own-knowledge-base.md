---
layout: post
title: "Self-Hosting BookStack: Replace Confluence and Notion With Your Own Knowledge Base"
date: 2027-01-28
author: "ARDOT Consulting"
tags: [bookstack, knowledge-base, self-hosting, open-source, docker, documentation, confluence-alternative, notion-alternative]
excerpt: "Every business accumulates knowledge — onboarding docs, SOPs, meeting notes, project decisions — and most of it ends up scattered across Word files, shared drives, and someone's head. BookStack is a clean, open source wiki you can self-host to bring it all together. No per-user fees, no vendor lock-in, no data leaving your server. Here's how to set it up."
---

# Self-Hosting BookStack: Replace Confluence and Notion With Your Own Knowledge Base

Every business has the same problem: knowledge accumulates faster than anyone can organize it. The onboarding document that someone wrote three years ago. The standard operating procedure that lives in a Word file on a shared drive. The meeting notes from the project that wrapped up last quarter. The decision about why the pricing model changed, which is buried in an email thread that only two people were on.

When someone new joins, they spend their first two weeks asking the same questions everyone before them asked. When a key person goes on vacation, work stalls because only they know where things are. When an audit happens, you spend a week reconstructing processes from scattered documents.

The solution is a knowledge base — a single, searchable place where your business's knowledge lives. The problem is that the popular options come with trade-offs. Atlassian Confluence starts at $5.75 per user per month and climbs fast with features and storage. Notion's Business plan is $20 per user per month. For a 20-person team, that's $4,800 a year for what is essentially a structured wiki.

**BookStack** is an open source knowledge base platform you can self-host. It gives you a hierarchical, book-based structure, a WYSIWYG editor, full-text search, role-based permissions, and a clean interface — all running on your own server, with unlimited pages and unlimited users, for free. No per-seat pricing, no feature tiers, no data leaving your infrastructure.

Let's walk through what BookStack is, how it compares to the commercial alternatives, and how to get it running with Docker in under an hour.

---

## What Is BookStack?

BookStack is a self-hosted wiki and documentation platform, released under the MIT license and maintained by an active community. It's been around since 2015, is in active development, and is used by thousands of organizations — from small businesses to universities to government departments.

The core metaphor is simple and intuitive: your knowledge base is organized into **Books**, which contain **Chapters**, which contain **Pages**. If you've ever used a real book, the structure makes immediate sense. It's more structured than a flat wiki (like MediaWiki, where everything is a page in a namespace), but more flexible than a rigid folder hierarchy.

### Key Features

- **WYSIWYG editor** — write pages in a rich text editor, no Markdown or HTML required (though Markdown is supported if you prefer it)
- **Full-text search** — search across every page, book, and chapter; results are ranked and highlighted
- **Role-based permissions** — control who can view, edit, create, and delete at the book, chapter, or page level
- **Page revisions** — every edit is saved; you can compare versions and roll back to any point
- **Image and file management** — upload images and attachments directly into pages; they're stored and organized automatically
- **Drawing integration** — supports embedded diagrams via Draw.io (also open source)
- **Shelves** — group related books together on a shelf for cross-topic organization
- **API** — a full REST API for integrating with n8n, Ollama, or any other tool
- **Authentication** — supports LDAP, SAML, and OIDC for single sign-on (pairs well with Authentik, which we covered in a previous post)

The interface is clean and genuinely pleasant to use. This matters more than you'd think — the reason most internal wikies fail is that nobody wants to use them. If the tool is clunky, people will keep using Word documents and email instead.

---

## BookStack vs Confluence vs Notion

Let's be honest about where BookStack fits. It's not a feature-for-feature clone of either commercial tool. Here's how they actually compare:

| Feature | BookStack (Self-Hosted) | Confluence (Cloud) | Notion (Business) |
|---------|------------------------|--------------------|--------------------|
| **Cost (20 users)** | $0 + server (~$10/mo) | $115/mo ($1,380/yr) | $400/mo ($4,800/yr) |
| **User limit** | Unlimited | Per-seat | Per-seat |
| **Data location** | Your server | Atlassian's cloud | Notion's cloud |
| **Offline access** | Yes (it's on your network) | No | Limited |
| **Editor** | WYSIWYG + Markdown | WYSIWYG + Markdown | Block-based |
| **Permissions** | Book/chapter/page level | Space/page level | Page level |
| **Page revisions** | Yes, full history | Yes | Yes |
| **API** | REST API | REST API | REST API |
| **Database/table views** | No | Limited | Yes (core feature) |
| **Templates** | Yes | Yes | Yes |
| **SSO (SAML/OIDC)** | Yes | Yes (premium tier) | Enterprise only |
| **Setup time** | ~30 min with Docker | Instant | Instant |
| **Migration tools** | Markdown/HTML import | Native | Limited |

The trade-off is clear. Confluence and Notion are faster to start with — you create an account and you're writing in five minutes. They also offer more advanced features: Notion's database views are genuinely useful for project tracking, and Confluence's Jira integration is unmatched if you're already in the Atlassian ecosystem.

BookStack wins on three things that matter for small businesses: **cost** (it's free), **data ownership** (your knowledge base stays on your server), and **simplicity** (it does one thing — documentation — and does it well, without the feature bloat that makes Confluence and Notion overwhelming for new users).

If you need complex databases, project management, and sprint tracking in the same tool, Notion is the better choice. If you need deep Jira integration and your company is already standardized on Atlassian, Confluence makes sense. But if what you actually need is a place to put your SOPs, onboarding docs, meeting notes, and project documentation — and you don't want to pay $4,800 a year for it — BookStack does the job.

---

## When Self-Hosting BookStack Makes Sense

Self-hosting isn't the right answer for everyone. Here's when it's a good fit:

**You're already self-hosting other tools.** If you've followed our previous posts and have a server running n8n, Ollama, or Plausible, adding BookStack is a Docker container and a subdomain. The infrastructure cost is effectively zero because you're already paying for the server.

**You have sensitive documentation.** If your knowledge base contains client information, proprietary processes, financial data, or anything subject to HIPAA, GDPR, or industry-specific regulations, keeping it on your own server gives you control that a cloud SaaS can't match. Your data doesn't pass through a third party's servers, and you're not dependent on their security practices.

**You want predictable costs.** Per-seat pricing punishes growth. Every new hire, contractor, or intern who needs access is another monthly charge. With BookStack, you add a user account in the admin panel and it costs nothing.

**You want to avoid vendor lock-in.** BookStack stores pages in a standard MySQL/MariaDB database and supports Markdown export. If you ever decide to move to a different platform, your content isn't trapped in a proprietary format. Confluence and Notion both make export difficult by design.

### When It Doesn't Make Sense

If your team is fully remote and heavily reliant on real-time collaboration (multiple people editing the same page simultaneously), Notion and Confluence handle that better. BookStack has a simpler editing model — one person edits at a time, and others see the saved version. For most small business documentation, that's fine. For a fast-paced product team writing specs together in real time, it's a limitation.

If you have no IT capacity at all — no one who can run a Docker command or restart a container — a managed SaaS is genuinely the better choice. Self-hosting requires someone to handle updates, backups, and the occasional issue. It's not hard, but it's not zero-effort either.

---

## Setting Up BookStack with Docker

BookStack runs happily in Docker. You'll need a server with Docker and Docker Compose installed, and about 30 minutes.

### Step 1: Create the Docker Compose File

Create a directory for BookStack and add a `docker-compose.yml`:

```yaml
version: "3.8"

services:
  bookstack:
    image: lscr.io/linuxserver/bookstack:latest
    container_name: bookstack
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
      - APP_URL=https://wiki.yourdomain.com
      - DB_HOST=bookstack_db
      - DB_USER=bookstack
      - DB_PASS=your_secure_password_here
      - DB_DATABASE=bookstack
    volumes:
      - ./config:/config
    ports:
      - "6875:80"
    restart: unless-stopped
    depends_on:
      - bookstack_db

  bookstack_db:
    image: lscr.io/linuxserver/mariadb:latest
    container_name: bookstack_db
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
      - MYSQL_ROOT_PASSWORD=your_root_password_here
      - MYSQL_DATABASE=bookstack
      - MYSQL_USER=bookstack
      - MYSQL_PASSWORD=your_secure_password_here
    volumes:
      - ./db:/config
    restart: unless-stopped
```

Replace `your_secure_password_here` with actual strong passwords, and set `APP_URL` to the domain you'll use.

### Step 2: Start the Containers

```bash
docker compose up -d
```

Wait about 30 seconds for the database to initialize. Then check that both containers are running:

```bash
docker compose ps
```

### Step 3: Set Up the Reverse Proxy

You'll want to put BookStack behind a reverse proxy with HTTPS. If you're using Caddy (the simplest option for self-hosted HTTPS):

```caddyfile
wiki.yourdomain.com {
    reverse_proxy localhost:6875
}
```

Caddy automatically provisions and renews Let's Encrypt certificates. Reload Caddy and your BookStack instance is live at `https://wiki.yourdomain.com`.

If you're using Nginx Proxy Manager or Traefik, the setup is similar — point the proxy at port 6875 on the host.

### Step 4: Log In and Configure

The default admin credentials are:

- **Email:** `admin@admin.com`
- **Password:** `password`

**Change these immediately.** Go to Settings → Users, edit the admin account, and set a real password. Then create user accounts for your team and assign roles.

### Step 5: Configure Authentication (Optional but Recommended)

If you're already running Authentik or another OIDC provider (as we covered in our Authentik post), you can connect BookStack to it for single sign-on. Add these environment variables to your BookStack container:

```yaml
- AUTH_METHOD=oidc
- OIDC_NAME=ARDOT SSO
- OIDC_ENDPOINT=https://auth.yourdomain.com/application/o/bookstack/
- OIDC_CLIENT_ID=your_client_id
- OIDC_CLIENT_SECRET=your_client_secret
- OIDC_USER_TO_GROUPS=true
```

Restart the container and your team can log in with their existing SSO credentials — no separate passwords to manage.

---

## Structuring Your Knowledge Base

The biggest mistake teams make with a new knowledge base is dumping everything into it without structure. A week later, it's as chaotic as the shared drive it was supposed to replace. Here's a structure that works for small businesses:

### Recommended Book Structure

**Book 1: Company Handbook**
- Chapter: Onboarding (first-day checklist, tools setup, team intro)
- Chapter: Policies (time off, expenses, remote work)
- Chapter: Benefits and Payroll

**Book 2: Standard Operating Procedures**
- Chapter: Daily Operations (opening/closing, daily checklists)
- Chapter: Customer-facing (how to handle common requests, escalation)
- Chapter: Finance (invoicing, reconciliation, month-end close)

**Book 3: Projects**
- One chapter per active project, with pages for decisions, meeting notes, and status

**Book 4: Technical Documentation**
- Chapter: Infrastructure (server setup, backup procedures)
- Chapter: Tools (how-to guides for each tool your team uses)
- Chapter: Troubleshooting (common issues and fixes)

Use **Shelves** to group these if you have more than 5–6 books. For most small businesses, 3–5 books cover everything.

### Practical Tips

- **Create page templates** for meeting notes, project briefs, and SOPs. This saves time and ensures consistency.
- **Set permissions at the book level.** Most small businesses need two roles: editors (full access) and viewers (read-only). Keep it simple.
- **Assign an owner to each book.** One person responsible for keeping it updated. Knowledge bases die from neglect, not from bad tools.
- **Review quarterly.** Archive outdated pages, update stale procedures, and remove references to tools you no longer use.
- **Link, don't duplicate.** If the same information is needed in two places, put it in one page and link to it. Duplicated content inevitably drifts out of sync.

---

## Integrating BookStack with Your Automation Stack

BookStack has a full REST API, which means you can connect it to n8n and Ollama for some genuinely useful automations:

### Auto-Generate Documentation from Workflows

Use n8n to watch for changes in your n8n workflows or Odoo processes, then automatically create or update BookStack pages documenting what changed. This keeps your technical docs in sync without anyone having to remember to update them manually.

### AI-Powered Search

Point Ollama at your BookStack content (via the API) and build a simple chat interface that answers questions from your knowledge base. "How do I process a refund?" → Ollama retrieves the relevant page and gives a quick answer with a link. This is the same pattern we covered in our post on building a private AI search assistant — BookStack's API makes it a clean data source.

### Onboarding Automation

When a new hire is added to your identity provider, trigger an n8n workflow that creates a BookStack account, assigns the right role, and sends them a welcome email with links to the onboarding chapter. Zero manual setup.

### Meeting Notes Pipeline

Connect your meeting transcription tool (Whisper, also open source) to n8n, which formats the transcript and creates a BookStack page in the Projects book under the right chapter. Meeting notes filed automatically, no one has to remember to do it.

---

## Backing Up BookStack

Since your knowledge base lives on your server, backups are your responsibility. The good news: it's straightforward.

BookStack has two things to back up:

1. **The database** — all your pages, users, and settings
2. **The file storage** — uploaded images and attachments (in the `./config` volume)

A simple backup script run via cron:

```bash
#!/bin/bash
# Backup BookStack database
docker exec bookstack_db mariadb-dump -u bookstack -p'your_password' bookstack > /backups/bookstack-db-$(date +%Y%m%d).sql

# Backup file storage
tar -czf /backups/bookstack-files-$(date +%Y%m%d).tar.gz ./config/

# Keep only the last 30 days
find /backups/ -name "bookstack-*" -mtime +30 -delete
```

Run this nightly via cron, and copy the backup files to off-site storage (a second server, an S3-compatible bucket like MinIO, or even a USB drive taken home). If you followed our security checklist post, you already have a backup strategy — just add BookStack to it.

---

## The Bottom Line

A knowledge base is one of those tools that doesn't feel urgent until you need it — and by then, the information you need is already lost. The cost of not having one is invisible: hours spent answering the same questions, work stalled when someone is out, decisions forgotten and re-litigated, new hires taking weeks longer to get up to speed.

BookStack gives you a clean, capable, genuinely usable knowledge base for the cost of a Docker container on a server you may already be running. It's not the flashiest tool, and it won't impress anyone in a product demo. But it will quietly solve the documentation problem that every small business has, and it will do so without adding another line item to your monthly software bill.

If you've been meaning to get your business's knowledge out of scattered Word files and email threads, this is the weekend project that pays off for years.

---

*Need help setting up BookStack or connecting it to your existing automation stack? [Get in touch with ARDOT Consulting](/) — we specialize in open source infrastructure for small businesses.*