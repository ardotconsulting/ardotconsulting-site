---
layout: post
title: "Self-Hosting ntfy: Push Notifications That Never Leave Your Own Server"
date: 2027-01-09
author: "ARDOT Consulting"
tags: [ntfy, push-notifications, self-hosting, open-source, docker, automation, n8n, monitoring, mobile]
excerpt: "When a workflow fails, a server goes down, or an important order comes in, somebody needs to know right now — not the next time they check a dashboard. Most businesses solve this with a hosted push service, which means every alert about your operations passes through someone else's servers. ntfy is an open source push notification server you can self-host: send a notification with a single HTTP request, receive it on any phone or desktop, and keep the whole path on infrastructure you control. Here's how to set it up and wire it to your automation stack."
---

# Self-Hosting ntfy: Push Notifications That Never Leave Your Own Server

Here's a scenario that plays out in small businesses every day. An automation fails overnight — a sync between your store and your inventory system breaks at 2 a.m. — and nobody notices until a customer calls asking where their order is. Or a server runs out of disk space on a Friday afternoon, and the first sign of trouble is Monday morning, when half the team can't log in.

The failure wasn't the automation. It was the **notification**. Something went wrong, and the information didn't reach a human in time to do anything about it.

Most tools have some way of telling you when things break. The problem is where those messages go. Email gets buried. Dashboard alerts only work if someone is looking at the dashboard. And the push notification services most people reach for — the ones that make your phone buzz — are hosted by someone else, which means every alert about your operations takes a detour through a third party's servers before it reaches you.

**ntfy** (pronounced "notify") takes a different approach. It's an open source push notification server that you run yourself. You send a notification by making a simple web request to your own server — nothing more than a single line in a terminal or a step in a workflow — and the message appears on your phone or desktop a second later. No account to create. No API keys to manage in five different tools. No alert data leaving your infrastructure.

We've written a lot about monitoring, backups, and automation on this blog. This post covers the piece that connects all of it to the person who needs to act: the alert.

## Why hosted push services are a fragile dependency

To be fair, the hosted options work fine. Pushover charges a small one-time fee per platform and has been reliably delivering alerts for over a decade. Pushbullet offers a free tier and a pro subscription. For personal projects, they're reasonable choices.

For a business, there are three problems worth thinking about.

**Your alerts describe your business.** "Invoice #4471 paid," "Server web-02 is down," "Low stock: SKU 8821," "Backup failed on NAS-01." Each message is small, but together they're a picture of how your operation runs — what you sell, when you're busy, which systems you depend on, and where things break. With a hosted service, every one of those messages is processed, stored, and forwarded by a company whose business is not yours.

**You don't control the path.** When the push service has an outage, changes its API, drops a feature, or shuts down, your alerts stop — and usually stop silently. You find out it broke at exactly the moment you needed it most.

**Every tool needs its own integration.** Uptime monitoring wants one app. Your automation platform wants another. Your backup scripts want a third. Each one has its own account, key, and billing — and the more of them you have, the more places your operational data ends up.

ntfy fixes this with a design that is almost embarrassingly simple: notifications are just web requests to a server **you** run. Every tool that can make a web request — which is essentially every automation and monitoring tool made in the last ten years — can send an alert through it.

## What ntfy actually does

ntfy is a publish–subscribe notification server. The idea is "topics." A topic is a named channel, like `server-alerts` or `new-orders`. Phones and desktops subscribe to topics. Anything that can make a web request can publish to them.

Sending a notification looks like this:

```bash
curl -d "Backup failed on nas-01 — disk 2 unreadable" https://notify.yourcompany.com/server-alerts
```

That's the entire integration. One request to your server. Every device subscribed to `server-alerts` gets a push notification within a second or two — no app to configure per tool, no SDK, no key exchange unless you decide to require it.

Receiving is just as simple. The ntfy app is available for Android and iOS, and there are desktop clients and a web interface you can keep open in a browser tab. Subscribe to a topic on each device you want to reach, and you're done. A small team can be fully set up in about ten minutes.

Since it's just web requests, everything else comes for free:

- **Any tool can send.** Shell scripts, cron jobs, n8n, Uptime Kuma, Grafana, Git hooks, webhook-enabled apps, a Python snippet in a report — anything that can make an HTTP request.
- **Access control when you want it.** Topics can be public (anyone who knows the name can post) or protected with a username and password. You can run a mixed setup: internal-only topics for sensitive alerts, read-only public topics for things like a status page.
- **Priority and formatting.** Messages can carry a priority level so a "server down" alert can be set to *max* — which on most phones overrides Do Not Disturb — while routine notifications arrive quietly.
- **Attachments, action buttons, and delayed delivery.** You can attach a file, add buttons that open a link or trigger a webhook when tapped, and schedule a message to arrive at a specific time.
- **Message history.** The server can keep messages for a configurable period, so a new phone subscribing to a topic can catch up on recent alerts.

ntfy is open source (Apache 2.0 and GPLv2 licensed, your choice of license), actively maintained, and has been around since 2021. It ships as a single Go binary or a Docker image — there's no database server to babysit unless you enable one.

## What it costs to run

There's a free public server at ntfy.sh, which is fine for testing and for notifications you genuinely don't care about keeping private. For anything about your business, run your own. The server is lightweight: a tiny virtual machine — the kind that costs a few dollars a month — is more than enough for a small business, and it will happily run alongside the rest of your self-hosted stack on hardware you already have.

Compared with a few dollars a month, that sounds like a wash. The difference isn't the price. It's that the messages never leave your infrastructure, the service can't be discontinued out from under you, and adding a new alerting tool costs nothing — because there's nothing to sign up for.

## Setting up ntfy with Docker Compose

The whole server is one service. Here's a `docker-compose.yml` you can run with in about ten minutes:

```yaml
services:
  ntfy:
    image: binwiederhier/ntfy:latest
    restart: unless-stopped
    command: serve
    ports:
      - "80:80"
    environment:
      - NTFY_BASE_URL=https://notify.yourcompany.com
      - NTFY_CACHE_FILE=/var/cache/ntfy/cache.db
      - NTFY_ATTACHMENT_CACHE_DIR=/var/cache/ntfy/attachments
      - NTFY_AUTH_DEFAULT_ACCESS=deny-all
      - NTFY_ENABLE_LOGIN=true
      - NTFY_BEHIND_PROXY=true
    volumes:
      - ntfy-cache:/var/cache/ntfy

volumes:
  ntfy-cache:
```

A few notes on these settings:

- `NTFY_BASE_URL` must be the address your phones will use from outside. Put a reverse proxy such as Caddy or Traefik in front of the container and let it handle HTTPS — ntfy's mobile apps, like anything that talks to the public internet, should be reached over HTTPS.
- `NTFY_AUTH_DEFAULT_ACCESS=deny-all` combined with `NTFY_ENABLE_LOGIN=true` turns on authentication. With this in place, you create users and per-user permissions for reading and writing to each topic. Without it, anyone who guesses a topic name can post to it — fine for a demo, not what you want for "the alarm system is offline."
- `NTFY_BEHIND_PROXY=true` makes ntfy trust the forwarded headers from your reverse proxy so it logs real client addresses instead of the proxy's.
- The cache file keeps recent messages on disk so devices that reconnect can pick up anything they missed while offline.

Start it with `docker compose up -d`, create an admin user with the built-in `ntfy user add` command inside the container, and subscribe to a test topic from the phone app. Send yourself a message. That's the whole install.

## Wiring it into the tools you already run

This is where self-hosting a notification server stops being a nice idea and starts being useful. A few common patterns:

**Uptime and health checks.** Uptime Kuma, Grafana, Healthchecks, and most other monitoring tools can call a webhook when something changes. Point that webhook at `https://notify.yourcompany.com/server-alerts` and you'll get a push within seconds of a site going down or a scheduled job failing to check in.

**n8n workflows.** Add an HTTP Request node anywhere in a workflow. For an error path, put one in the workflow's error handler so that a failure anywhere in the flow sends you a message with the error details — rather than failing quietly at 2 a.m.

**Scripts and cron jobs.** Any shell script on any machine can add one line: `curl -d "Nightly import finished: 1,204 rows" https://notify.yourcompany.com/jobs`. Backup scripts are the classic case — a backup that completes is worth knowing about, and a backup that *fails* is something you need to know about the same night, not next week.

**Business events.** Because sending a notification is a single web request, your own applications and internal tools can use it too: a new large order, a signed contract, a support ticket that's been open too long. These are the alerts that used to require an email no one reads.

A practical word on **priority**. If everything buzzes at the same level, people learn to ignore buzzes. Set the "pager-level" priority for things that genuinely need immediate action — a server outage, a failed payment run, a security alert — and let routine confirmations arrive quietly or only in the app's history. ntfy supports this per message, so you can tune it per alert instead of per tool.

## Keeping it reliable

An alerting system has one job, so it's worth a small amount of paranoia.

- **Run it somewhere other than the thing it's watching.** If ntfy runs on the same server as your main applications, a failure of that server takes the alert system down with it. A tiny separate VM — or your NAS, or a small box at a second location — is enough.
- **Back up the cache and user database.** The data is small; include it in the backup routine you (hopefully) already have from our disaster recovery guide.
- **Add a heartbeat.** Have a monitoring tool check ntfy's own health endpoint and alert through a *different* path — even an email — if the notification server itself stops responding. The one thing worse than no alerts is thinking you have alerts.
- **Watch the public topic names.** If you leave any topics public for convenience, pick names that aren't guessable, and keep anything sensitive behind authentication.

## Who this is for

Self-hosting ntfy makes sense when at least one of these is true:

- You already run self-hosted tools — n8n, Uptime Kuma, Nextcloud, a NAS — and you want one notification channel instead of five.
- Your alerts contain information about customers, orders, finances, or infrastructure that you'd rather not send through a third party.
- You've been bitten by a service changing or shutting down, and you want the alert path under your own control.
- You want *more* notifications, not fewer — because the easier and more private it is to send them, the more things you'll reasonably start alerting on.

It's less compelling if you have exactly one tool that needs to send alerts and no other reason to run a server. Even then, ntfy is a ten-minute install, and the ten minutes buy you a notification channel that every future tool can use for free.

## The bottom line

Most small businesses don't lack information about their own operations — they lack a reliable way to get the important parts of it in front of a person at the right moment. A notification server you run yourself is a small piece of infrastructure, but it's the piece that turns monitoring, backups, and automation from "things that happened" into "things someone can act on."

ntfy does that with a design simple enough to explain in one sentence — publish to a topic with a web request, subscribe from your phone — and an ownership model that keeps every alert about your business inside your business.

If you're already self-hosting, this is one of the smallest additions with the largest practical payoff. And once it's in place, you'll find yourself adding notifications to things you never bothered to before, because the cost of doing so has dropped to one line in a script.

---

*Need help setting up ntfy, or connecting your monitoring and automation stack to alerts that actually reach you? [Get in touch with ARDOT Consulting](/#contact) — we specialize in open source infrastructure for small businesses.*
