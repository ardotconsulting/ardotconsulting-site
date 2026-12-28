---
layout: post
title: "Self-Hosting RustDesk: Replace TeamViewer and AnyDesk With Your Own Remote Support Server"
date: 2027-01-05
author: "ARDOT Consulting"
tags: [rustdesk, remote-desktop, self-hosting, open-source, it-support, docker]
excerpt: "Run your own remote access server with RustDesk, the open source alternative to TeamViewer and AnyDesk, and stop paying per-seat fees for remote support."
---

Every small business hits the same moment. A customer calls because their printer will not talk to their POS system, a warehouse laptop has locked everyone out, or someone working from home needs a hand. The fix is five minutes of work, if you can see their screen. So you buy a remote desktop license, and the bill arrives.

If you have priced TeamViewer or AnyDesk lately, you know where this is going. TeamViewer's team plans start at US$120.90 per month, billed yearly, for 15 licensed users. AnyDesk's Solo plan for one person is $30.32 per month and its Standard plan for a small team is $51.12 per month, also billed annually. Those are entry prices before tax and add-ons. The free personal tiers are not licensed for commercial use.

There is another way. RustDesk is open source remote desktop software, and the piece that handles connections is a small server you can run yourself. This post covers why that matters, what it costs, and how to set it up in an afternoon.

## What RustDesk is

RustDesk is remote desktop software: you install a small client on each machine, and from another device you can see the screen, move the mouse, type, transfer files, and (on Windows) restart the machine. It runs on Windows, macOS, Linux, Android, and iOS, with a web client as well. The project lives at [github.com/rustdesk/rustdesk](https://github.com/rustdesk/rustdesk), is written in Rust, and is licensed under the GNU Affero General Public License v3, a genuine open source license. With over 138,000 GitHub stars, it is one of the most widely used open source business tools of any kind.

Out of the box, the client connects through RustDesk's public relay servers, which is fine for trying it out. For a business, you want to run the server yourself. That is the self-hosted part, and it is what turns a free app into something you control.

## Why run your own remote access server

**Your sessions never touch a third party's infrastructure.** Remote sessions expose a lot: accounting screens, customer records, payroll. With a self-hosted server, the handoff that introduces two machines happens on your server. RustDesk then connects them directly where possible and relays traffic through your server only when it is not. Either way, the infrastructure is yours.

**No per-seat pricing.** The open source server has no user count, no device count, no concurrent connection limit. Add the intern, the new shop across town, the owner's laptop. The license does not change.

**You decide who gets in.** Each client registers with your server using a key you generate. Without the key, a client cannot connect at all, a simple access control a shared public server cannot offer.

**You are not the product.** Self-hosted software has no upgrade prompts, no "commercial use detected" popups, and no account that can be suspended.

## RustDesk Server OSS versus Server Pro

RustDesk ships two server editions, and the difference matters for planning.

The **open source server** (RustDesk Server OSS) is two small programs: `hbbs`, which handles identity and connection setup, and `hbbr`, which relays traffic when a direct connection cannot be made. It is free, unlimited, and has no admin interface. You configure clients by hand or by script.

**RustDesk Server Pro** is a paid, self-hosted web console that adds user accounts, an address book, a custom client generator, audit logs, SSO via OIDC and LDAP, and centralised permission controls. It is software you run on your own server, a license rather than a SaaS subscription. At the time of writing it costs $11.88 per month for the Individual plan (one login user, 20 managed devices) or $23.88 per month for the Basic plan (10 login users, 100 managed devices), billed annually.

Many small businesses never need Pro. With up to thirty machines and one or two support people, the open source server covers it. Pro earns its fee when several technicians need a shared address book or per-machine access rules.

## Feature comparison

| Feature | TeamViewer (team plans) | AnyDesk (paid plans) | RustDesk OSS self-hosted | RustDesk Server Pro |
|---|---|---|---|---|
| Price for a small team | From $120.90/mo, billed yearly | From $51.12/mo, billed yearly | $0 (your server cost only) | From $11.88/mo |
| Licensed users | Per plan (15 or 30) | Per plan | Unlimited | Per plan |
| Devices you can reach | Per plan (300 or 500) | Per plan | Unlimited | Per plan |
| Where sessions are brokered | Vendor's cloud | Vendor's cloud | Your server | Your server |
| Web console and address book | Yes | Yes | No | Yes |
| Custom branded client | Add-on | Paid plans | No (manual or scripted config) | Yes |
| SSO (OIDC, LDAP) | Enterprise add-on | Available | No | Yes |
| Audit log | Add-on | Paid plans | No | Yes |
| Open source | No | No | Yes (AGPL-3.0) | No (commercial license, self-hosted) |
| Runs on your own hardware | No | Enterprise offering | Yes | Yes |

Prices are the vendors' published US prices at the time of writing, excluding tax. Check the current pages before building a business case around them.

## What you need to run it

The open source server is light; RustDesk's documentation says a basic cloud server or even a Raspberry Pi will do. The real variable is bandwidth.

When two machines cannot connect directly, traffic flows through your relay: roughly 30 KB/s to 3 MB/s per session depending on resolution and screen activity, and around 100 KB/s for typical office work, according to RustDesk's documentation. A few simultaneous sessions fit on any small server. Dozens of all-day full-screen sessions call for generous transfer.

| Scenario | Suggested server | Notes |
|---|---|---|
| Up to 5 support staff, occasional sessions | 1 vCPU, 1 GB RAM | Any small VPS or an existing on-prem host |
| 5 to 20 staff, regular sessions | 1 to 2 vCPU, 2 GB RAM | Watch relay bandwidth at peak hours |
| Many simultaneous, high-resolution sessions | 2 to 4 vCPU, 4 GB RAM, high-transfer plan | Set relay bandwidth limits |

A domain name is optional but handy: clients can point at `rd.yourcompany.com` instead of an IP address that changes when you move servers.

## Step-by-step: the server with Docker Compose

These steps assume a Linux server with Docker and Docker Compose installed. Total time is about 20 minutes.

**1. Open the firewall ports.** RustDesk uses a short range of ports. Port 21116 must be open for both TCP and UDP.

```bash
sudo ufw allow 21115:21119/tcp
sudo ufw allow 21116/udp
```

Skip ports 21118 and 21119 unless you use the browser-based web client. RustDesk's documentation warns that with those WebSocket ports exposed, the server trusts unvalidated forwarded-IP headers, so anyone reaching them directly can spoof an address and bypass IP-based rate limiting. Keep them closed, or put them behind a reverse proxy you control; see the [Caddy self-hosting guide](/blog/2026/11/10/self-hosting-caddy-the-reverse-proxy-that-makes-https-effortless/).

**2. Create a folder for the server and its data.**

```bash
mkdir -p ~/rustdesk/data && cd ~/rustdesk
```

**3. Create `docker-compose.yml`.**

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest
    command: hbbs
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

`network_mode: "host"` is the simplest option on Linux: the services see real client IP addresses rather than Docker's internal one, which matters for logging and rate limiting. Host networking is Linux-only.

**4. Start the server.**

```bash
docker compose up -d
docker logs hbbs
```

The first time `hbbs` starts, it generates an encryption key pair in the `data` folder. Look for a line in the logs that ends with a public key, a string of about 16 characters. Write that key down; you will type it into every client.

Two server settings are worth knowing. `ALWAYS_USE_RELAY=Y` under an `environment:` key for `hbbs` forces every session through your relay, which some businesses prefer for consistent logging at the cost of relay bandwidth. The relay also has caps, `SINGLE_BANDWIDTH` (default 128 Mb/s) and `TOTAL_BANDWIDTH` (default 1024 Mb/s); on a VPS with a transfer limit, set them so one long session cannot eat the allowance. The full list is in the [environment variables reference](https://github.com/rustdesk/rustdesk-server/blob/master/docs/environment-variables.md).

**5. Point a client at your server.** Install the RustDesk client on a machine you want to reach. Open Settings, click Network, then Unlock Network Settings, and fill in three fields:

- **ID Server:** your server's address, for example `rd.yourcompany.com`
- **Relay Server:** the same address, followed by the port, for example `rd.yourcompany.com:21117`
- **Key:** the public key from the previous step

Leave the API server field blank; it is only for Server Pro. Click Apply, and the status bar at the bottom of the window should show a green "Ready" indicating successful registration.

**6. Repeat on each machine.** For a handful, typing the settings takes a few minutes each. For more, the client accepts configuration from the command line, so you can roll it out with a script or your device management tool; the [client deployment docs](https://rustdesk.com/docs/en/self-host/client-deployment/) have PowerShell, batch, and shell examples.

**7. Test from outside.** Connect from a laptop on a phone hotspot to an office machine. If it works, you have a self-hosted remote support system.

## Security checklist

Remote access software is powerful, and a poorly configured instance is a liability whether it is open source or not. These are the settings that matter most.

- **Use permanent passwords only on machines that need unattended access.** For a one-off session, the one-time password on the client's main screen is enough. Permanent passwords belong on servers and kiosks, not every workstation.
- **Set the key on every client.** It is what stops strangers from registering with your server.
- **Restrict permissions per machine.** In the client's Security settings, choose what an incoming connection may do: keyboard and mouse, clipboard, file transfer, audio, terminal. A reception machine may allow full control; a bookkeeping machine, viewing only.
- **Keep ports 21118 and 21119 shut** unless you use the web client.
- **Open only the RustDesk ports.** Remote machines need to reach these ports to find your server; nothing else on that host should be exposed.
- **Back up the `data` folder.** It holds the key pair and registration database. Lose it and every client needs reconfiguring.
- **Update the container regularly.** `docker compose pull && docker compose up -d` takes a minute. Do it on the same schedule you patch the rest of your servers.

The wider [self-hosted security checklist](/blog/2027/01/26/the-self-hosted-security-checklist-12-steps-to-lock-down-your-stack/) covers the rest of the stack this server will live next to.

## What it costs over three years

Take a ten-person company with two support staff and 40 machines. Figures use the published prices above.

| Cost | TeamViewer Premium | AnyDesk Standard | RustDesk OSS self-hosted |
|---|---|---|---|
| License, year 1 | $1,450.80 | $613.44 | $0 |
| License, 3 years | $4,352.40 | $1,840.32 | $0 |
| Server, 3 years (small VPS at about $6/mo) | Included | Included | $216 |
| Adding 10 more devices | Next plan up | Add-on connections | Nothing |
| Three-year total | $4,352 and up | $1,840 and up | About $216 |

The open source path is not free. You supply the server, the setup time, and a monthly update. But the gap is wide enough that a few hours of setup pays for itself in the first month, and the price no longer moves when your headcount does. If you later want Server Pro's address book and web console, the $23.88 Basic plan is still a fraction of the SaaS prices and runs on the same server.

## When it might not be right

Self-hosting is not the answer for every business, and RustDesk has real limitations.

- **Somebody has to own the server.** If that person leaves, someone else must learn it. Write down where the server lives, how to restart it, and where the `data` folder is backed up.
- **No central admin in the open source edition.** Without Server Pro there is no page listing your machines and no "disable this device" button. Revoking access means removing the client's password or uninstalling it on that machine.
- **Your internet link is part of the product.** If the server sits in the office and the office link goes down, remote access stops too. A small VPS avoids that for a few dollars a month.
- **Relay bandwidth can surprise you.** Networks that block direct connections push everything through your server. Watch the numbers in the first weeks.
- **No vendor support line.** Support is the documentation, GitHub, and the community Discord. A phone number to call is what the commercial products sell.

## Where it fits in a self-hosted stack

RustDesk is a natural companion to other self-hosted tools. If you run Nextcloud (see our [self-hosting guides](https://www.ardotconsulting.com/blog/)) for files and [Mattermost](/blog/2026/10/08/self-hosting-mattermost-replace-slack-with-your-own-team-chat-platform/) for chat, RustDesk completes the picture for a distributed team: files, conversations, and remote help, all on infrastructure you administer.

An IT support provider can go further. Pair RustDesk with [Uptime Kuma and Grafana](/blog/2026/10/24/self-hosted-monitoring-stack-uptime-kuma-grafana-replace-statuspage-and-datadog/) to learn when a client machine goes offline, and with n8n to open a help desk ticket when a support session ends. If you followed the [Authentik single sign-on guide](/blog/2026/11/28/self-hosting-authentik-replace-okta-and-auth0-with-your-own-identity-provider/), Server Pro's OIDC support lets technicians log in with the same accounts they use everywhere else.

## A two-week transition plan

You do not have to switch overnight; keep the commercial license until the new system has proven itself.

1. **Days 1 to 2:** Set up the server on a small VPS. Connect one test machine and one laptop.
2. **Days 3 to 5:** Install and configure the client on five to ten machines that generate the most support requests. Use them for real work.
3. **Days 6 to 9:** Add the rest of the fleet, with a script if you have more than about fifteen machines. Tighten the permissions per machine.
4. **Days 10 to 12:** Set a calendar reminder for monthly container updates. Document the server location and the backup of the `data` folder.
5. **Days 13 to 14:** Cancel the commercial license at its renewal date.

## Getting started

The client is at [github.com/rustdesk/rustdesk](https://github.com/rustdesk/rustdesk), the server you self-host is at [github.com/rustdesk/rustdesk-server](https://github.com/rustdesk/rustdesk-server), and the documentation is at [rustdesk.com/docs](https://rustdesk.com/docs/en/self-host/).

The worst case is that you spend an afternoon and learn your network cannot sustain the relay traffic, then return to the subscription you already have. The best case is that remote support stops being a monthly line item, sessions stay on your own server, and the next machine costs five minutes of setup.

If you would like help planning a self-hosted remote support setup, or a security review of one you have already built, [contact us](https://www.ardotconsulting.com/#contact). We help small businesses move routine tools to infrastructure they control.
