---
layout: post
title: "Self-Hosting Cal.com: Replace Calendly With Your Own Appointment Scheduling Platform"
date: 2027-01-30
author: "ARDOT Consulting"
tags: [cal-com, scheduling, self-hosting, open-source, docker, automation, calendly-alternative, appointments]
excerpt: "Every business that books appointments pays Calendly a monthly fee for what is essentially a calendar widget with timezone math. Cal.com is a fully open source scheduling platform you can self-host — unlimited event types, unlimited bookings, team scheduling, and webhooks that connect directly to your automation stack. No per-seat pricing, no booking data leaving your server. Here's how to set it up."
---

# Self-Hosting Cal.com: Replace Calendly With Your Own Appointment Scheduling Platform

If your business books appointments — consultations, demos, service calls, intake meetings, anything — you've probably used Calendly. It's the default. You create an account, connect your calendar, share a link, and people book time with you. It works. It's also $10–$16 per user per month for the features most businesses actually need, and every booking — your clients' names, email addresses, phone numbers, meeting topics, and availability patterns — flows through Calendly's servers.

For a 10-person team on Calendly's Teams plan, that's $1,920 per year. For what? A scheduling interface, calendar sync, automated reminders, and a few integrations. All of which are available in an open source tool you can host yourself.

**Cal.com** is a fully open source appointment scheduling platform. It's the self-hosted alternative to Calendly — same core features, same user experience, but it runs on your own server. Unlimited event types, unlimited bookings, team scheduling with round-robin and collective availability, automated email reminders, calendar integration, and a webhook system that connects directly to n8n for downstream automation. No per-seat pricing. No booking data passing through a third party. No vendor lock-in.

We've referenced Cal.com in half a dozen previous posts — for healthcare scheduling, legal intake, dental reminders, property management, non-profit volunteer coordination, and hospitality. This post is the dedicated setup guide we should have written months ago.

Let's walk through what Cal.com is, how it compares to Calendly, and how to get it running with Docker in under an hour.

---

## What Is Cal.com?

Cal.com is an open source scheduling platform, released under the MIT license and maintained by an active development team. It started as a fork of Calendly's concept — make scheduling frictionless by letting people book time with you without the back-and-forth — but built from scratch as an open, self-hostable application.

The core experience is identical to what you're used to: you create event types (e.g., "30-minute consultation," "60-minute demo," "15-minute intro call"), connect your calendar so Cal.com knows when you're free, and share a booking link. Clients visit the link, see your available time slots in their timezone, pick one, and the meeting lands on both calendars automatically. Reminders go out by email. Cancellations and rescheduling are self-service.

### Key Features

- **Unlimited event types** — create as many booking types as you need, each with its own duration, availability, buffer time, and booking questions
- **Calendar integration** — connects to CalDAV-compatible calendars (Nextcloud, Radicale, Baikal) and supports Google Calendar and Microsoft 365 if you use them
- **Team scheduling** — round-robin assignment (distribute bookings evenly across a team), collective events (everyone attends), and managed event types (an admin controls a team member's availability)
- **Automated reminders** — customizable email reminders before meetings, sent through your own SMTP server
- **Booking questions** — collect information from clients at booking time (name, phone, reason for visit, anything you need)
- **Webhooks** — fire events on booking creation, cancellation, rescheduling, and completion — this is what connects Cal.com to n8n
- **Timezone detection** — automatically detects the client's timezone and shows slots accordingly
- **No-show protection** — optional payment requirement at booking time (integrates with Stripe)
- **Embeddable widgets** — embed the booking interface directly on your website
- **Full REST API** — manage event types, bookings, and users programmatically

The interface is clean and genuinely polished. Clients don't see any difference between booking through your self-hosted Cal.com and booking through Calendly — the experience is smooth either way.

---

## Cal.com vs Calendly: The Honest Comparison

| Feature | Cal.com (Self-Hosted) | Calendly (Teams) |
|---------|----------------------|-------------------|
| **Cost (10 users)** | $0 + server (~$10/mo) | $160/mo ($1,920/yr) |
| **User limit** | Unlimited | Per-seat |
| **Event types** | Unlimited | Unlimited (Teams) |
| **Booking data location** | Your server | Calendly's servers |
| **Calendar integration** | CalDAV, Google, MS365 | Google, MS365, iCloud |
| **Team scheduling** | Round-robin, collective, managed | Round-robin, collective, managed |
| **Reminders** | Email (your SMTP) | Email, SMS (paid add-on) |
| **Webhooks** | Yes, full event system | Yes (Teams and up) |
| **API** | Full REST API | REST API (Teams and up) |
| **Payment integration** | Stripe | Stripe, PayPal |
| **Embeddable** | Yes | Yes |
| **Setup time** | ~45 min with Docker | Instant |
| **Custom domain** | Yes (it's your server) | $12/mo per user (Teams) |
| **Branding control** | Full (it's your server) | Limited (hide Calendly branding on Teams+) |

The feature gap is narrow. Calendly has two genuine advantages: SMS reminders (Cal.com handles email natively but SMS requires connecting your own provider through webhooks and n8n) and the zero-setup convenience of a cloud service. If you need SMS reminders badly, you can build them with Cal.com's webhooks → n8n → an SMS provider, but it's extra work.

Cal.com wins on cost (dramatically, at scale), data ownership (critical for healthcare, legal, and any business with privacy obligations), and branding control (your booking page lives on your domain with your logo, not Calendly's).

The convenience gap is real but shrinking. If you're already self-hosting other tools — n8n, Ollama, BookStack, anything from our previous posts — adding Cal.com is one more Docker container on a server you're already paying for. The marginal cost is zero.

---

## When Self-Hosting Cal.com Makes Sense

**You book appointments with clients.** This is the obvious case. Consultants, lawyers, accountants, therapists, trainers, photographers, tutors, home service businesses — anyone whose business involves scheduling time with clients benefits from self-serve booking. The alternative is phone tag and email chains, which waste everyone's time.

**You're in a regulated industry.** Healthcare, legal, finance — if you have obligations around how client data is stored and who can access it, running scheduling on your own server eliminates a third party from the data flow. No BAA to negotiate with Calendly, no wondering where your clients' contact information is stored, no dependency on a vendor's security practices.

**You want scheduling to trigger automation.** This is where Cal.com shines. When a client books a meeting, Cal.com fires a webhook. That webhook can trigger an n8n workflow that creates a CRM record, sends a confirmation email with a pre-meeting questionnaire, generates a Jitsi meeting link, drafts an agenda with Ollama, and posts a notification in Mattermost — all automatically. Calendly has webhooks too, but when the scheduling platform and the automation platform are both on your server, the integration is tighter, faster, and doesn't depend on two cloud services staying connected.

**You have a team and want round-robin scheduling.** Cal.com's team scheduling is fully featured — distribute incoming bookings evenly across your team, set up collective events where multiple people attend, and let an admin manage team members' availability. No per-seat cost means adding a new team member is just creating an account, not another monthly charge.

### When It Doesn't Make Sense

If you're a solo operator who books fewer than 10 appointments a month and has no other self-hosted infrastructure, Calendly's free plan is genuinely the simpler choice. The setup effort isn't worth it for a single user with light scheduling needs.

If your team relies heavily on SMS reminders and you don't want to build that integration yourself, Calendly's built-in SMS is easier. Cal.com can do SMS, but it requires connecting an SMS provider through webhooks or n8n.

---

## Setting Up Cal.com with Docker

Cal.com is a Node.js application with a PostgreSQL database. The official Docker setup handles both. You'll need a server with Docker and Docker Compose, and about 45 minutes.

### Step 1: Create the Docker Compose File

Create a directory for Cal.com and add a `docker-compose.yml`:

```yaml
version: "3.8"

services:
  calcom:
    image: calcom/cal.com:latest
    container_name: calcom
    environment:
      - DATABASE_URL=postgresql://calcom:your_secure_password@calcom_db:5432/calcom
      - NEXTAUTH_SECRET=your_nextauth_secret_here
      - CALENDSO_ENCRYPTION_KEY=your_encryption_key_here
      - NEXT_PUBLIC_WEBAPP_URL=https://schedule.yourdomain.com
      - NEXT_PUBLIC_LICENSE_CONSENT=agree
      - PORT=3000
    volumes:
      - ./config:/calcom/config
    ports:
      - "3000:3000"
    restart: unless-stopped
    depends_on:
      - calcom_db

  calcom_db:
    image: postgres:16-alpine
    container_name: calcom_db
    environment:
      - POSTGRES_DB=calcom
      - POSTGRES_USER=calcom
      - POSTGRES_PASSWORD=your_secure_password
    volumes:
      - ./db:/var/lib/postgresql/data
    restart: unless-stopped
```

You'll need to generate two secrets. Run these on your server:

```bash
openssl rand -hex 32   # use this for NEXTAUTH_SECRET
openssl rand -hex 16   # use this for CALENDSO_ENCRYPTION_KEY
```

Replace the placeholder values with the generated secrets and your actual domain.

### Step 2: Start the Containers

```bash
docker compose up -d
```

The first startup takes a minute or two — Cal.com runs database migrations on initial boot. Check the logs to confirm it's ready:

```bash
docker compose logs -f calcom
```

When you see the startup complete message, Cal.com is running on port 3000.

### Step 3: Set Up the Reverse Proxy

Put Cal.com behind a reverse proxy with HTTPS. Using Caddy (the simplest option — we covered it in our Caddy post):

```caddyfile
schedule.yourdomain.com {
    reverse_proxy localhost:3000
}
```

Caddy handles Let's Encrypt certificates automatically. Reload Caddy and your Cal.com instance is live at `https://schedule.yourdomain.com`.

### Step 4: Create Your Admin Account

Visit your Cal.com URL in a browser. The first-run wizard walks you through creating an admin account, connecting your calendar, and setting up your first event type. The wizard is straightforward — name, email, password, timezone, and calendar connection.

For calendar, if you're self-hosting Nextcloud with CalDAV (as we covered in our Nextcloud post), connect via CalDAV. If you use Google Calendar or Microsoft 365, those integrations work too — Cal.com supports OAuth for both.

### Step 5: Create Your First Event Type

Once your calendar is connected, create an event type. For example:

- **Event name:** 30-Minute Consultation
- **Duration:** 30 minutes
- **Availability:** Monday–Friday, 9:00 AM – 5:00 PM (your timezone)
- **Buffer time:** 15 minutes before and after
- **Minimum booking notice:** 24 hours
- **Booking questions:** Name (required), Email (required), Phone (optional), "What would you like to discuss?" (required, text)

Save the event type and you get a booking link: `https://schedule.yourdomain.com/your-name/30min`. Share it with clients, embed it on your website, or add it to your email signature.

### Step 6: Configure Email Reminders (SMTP)

Cal.com sends booking confirmations and reminders through your SMTP server. In the admin settings, configure SMTP with your email provider's details. If you're self-hosting email (or using a service like Postmark, Mailgun, or Amazon SES), enter the SMTP credentials there.

Test by booking a meeting with yourself — you should receive a confirmation email within seconds.

### Step 7: Set Up Authentication (Optional but Recommended)

If you're running Authentik (our covered identity provider), you can connect Cal.com to it for SSO. Cal.com supports SAML and OIDC. This means your team logs in with their existing credentials rather than separate Cal.com passwords.

The exact configuration depends on your Authentik setup, but the key settings in Cal.com are under Settings → Authentication, where you enter your SAML/OIDC endpoint, entity ID, and certificate.

---

## Connecting Cal.com to Your Automation Stack

This is where self-hosted Cal.com pulls ahead of Calendly. When both your scheduling platform and your automation engine are on the same server, the integrations are tight, fast, and reliable.

### Webhook → n8n: The Booking Automation Pattern

Cal.com fires webhooks on every scheduling event:

- `BOOKING_CREATED` — a client booked a meeting
- `BOOKING_CANCELLED` — a client cancelled
- `BOOKING_RESCHEDULED` — a client rescheduled
- `MEETING_COMPLETED` — the meeting ended

In n8n, create a Webhook node that listens for these events. Here's a practical workflow for `BOOKING_CREATED`:

```
Cal.com webhook
    ↓
Parse booking payload (name, email, meeting type, answers)
    ↓
Create or update CRM record (Odoo, SuiteCRM, or NocoDB)
    ↓
Generate Jitsi meeting link (via Jitsi API)
    ↓
Send confirmation email with meeting link + pre-meeting questionnaire
    ↓
Draft agenda with Ollama based on booking answers
    ↓
Post notification in Mattermost channel
```

This workflow replaces five manual steps that typically happen after someone books a meeting — and it runs in under 10 seconds.

### Automated Reminders with Custom Logic

Cal.com's built-in email reminders cover the basics. For more sophisticated reminder logic, use webhooks:

- **24 hours before:** Send an email reminder with the meeting agenda Ollama drafted
- **1 hour before:** Send an SMS reminder (through n8n connected to an SMS provider)
- **15 minutes before:** Post in the Mattermost channel for whoever has the meeting

n8n's Schedule Trigger node checks upcoming Cal.com bookings (via the API) and fires reminders at the right intervals.

### No-Show Follow-Up

When `MEETING_COMPLETED` fires, n8n can check whether the client actually attended (by checking the Jitsi attendance API or asking the host). If it was a no-show, trigger a follow-up sequence:

- Send a "sorry we missed you" email with a rescheduling link
- Log the no-show in your CRM for tracking
- If it's a repeat no-show, flag for manual follow-up

This turns no-shows from wasted time into a re-engagement opportunity — automatically.

### Team Round-Robin with Smart Routing

Cal.com's round-robin distributes bookings evenly, but you can make it smarter with n8n. Use the `BOOKING_CREATED` webhook to check the client's history in your CRM. If they're an existing client, route to their account manager. If they're new, use round-robin. If they're a high-value lead (based on form answers), route to your most senior team member.

This requires Cal.com's managed event types and a small n8n workflow — but the result is scheduling that adapts to your business logic, not just even distribution.

---

## Cost Comparison: The Real Numbers

Let's put real numbers on this for a 10-person team:

| Item | Calendly (Teams) | Cal.com (Self-Hosted) |
|------|------------------|----------------------|
| Monthly subscription | $160/mo ($16/user) | $0 |
| Server (if new) | — | ~$10/mo (shared with other tools) |
| Domain | Included | ~$1/mo (shared) |
| SMS reminders | $9/mo per user ($90/mo) | $0 (email) or SMS provider cost |
| **Year 1 total** | **$3,000** | **$132** (if you need a new server) |
| **Year 2+ total** | **$1,920/yr** | **$0–$120/yr** |

If you're already self-hosting other tools, the incremental cost of Cal.com is effectively zero — it's one more container on an existing server. The savings compound: a 20-person team saves $3,840/year. A 50-person team saves $9,600/year.

And that's before considering the value of keeping client booking data on your own infrastructure — which is hard to put a price on but easy to appreciate during a compliance audit.

---

## Backing Up Cal.com

Cal.com stores everything in PostgreSQL: event types, bookings, user accounts, settings, and booking question responses. Back up the database and the config volume.

```bash
#!/bin/bash
# Backup Cal.com database
docker exec calcom_db pg_dump -U calcom calcom > /backups/calcom-db-$(date +%Y%m%d).sql

# Backup config
tar -czf /backups/calcom-config-$(date +%Y%m%d).tar.gz ./config/

# Keep only the last 30 days
find /backups/ -name "calcom-*" -mtime +30 -delete
```

Run this nightly via cron and copy the backups off-site. If you followed our self-hosted security checklist, you already have a backup rotation — add Cal.com to it.

The encryption key (`CALENDSO_ENCRYPTION_KEY`) is critical. Store it in your password manager (Vaultwarden, which we covered). If you lose it, you can't decrypt connected calendar credentials. Treat it like any other infrastructure secret.

---

## Migration from Calendly

If you're moving from Calendly to self-hosted Cal.com, the migration is manual but straightforward:

1. **Export your event types.** Calendly doesn't have a clean export, so recreate your event types in Cal.com. This takes 10–15 minutes for most setups — event name, duration, availability, and booking questions.

2. **Update your booking links.** Replace Calendly links on your website, email signature, and anywhere else you share them. This is the most tedious part — find every place you've embedded a Calendly link and swap it.

3. **Notify recurring clients.** If clients book recurring appointments through Calendly, send a one-time email with the new booking link. Most clients won't notice the difference — the booking experience is similar.

4. **Keep Calendly active for 30 days.** Don't cancel immediately. Keep your Calendly account live for a month to catch any bookings made through old links, then cancel once no new bookings come through.

The migration isn't automated, but it's not painful either. Most businesses complete it in an afternoon.

---

## The Bottom Line

Scheduling is infrastructure. It's the front door of your business for anyone who wants to talk to you — and most businesses rent that front door from Calendly, paying per employee, every month, forever, with client data flowing through someone else's servers.

Cal.com gives you that same front door — polished, reliable, with team scheduling and automation hooks — for the cost of a Docker container on a server you may already be running. It's the scheduling platform we've referenced in posts about healthcare, legal, dental, property management, hospitality, and non-profits because it's the scheduling platform that fits the self-hosted, open source, own-your-data stack.

If your business books appointments and you're already self-hosting (or thinking about it), this is one of the highest-impact tools you can add. The setup takes an afternoon, the savings are immediate, and the automation possibilities — once Cal.com's webhooks meet your n8n workflows — are where the real value lives.

---

*Need help setting up Cal.com or connecting it to your automation stack? [Get in touch with ARDOT Consulting](/) — we specialize in open source infrastructure for small businesses.*
