---
layout: post
title: "The Self-Hosted Security Checklist: 12 Steps to Lock Down Your Stack"
date: 2027-01-26
author: "ARDOT Consulting"
tags: [security, self-hosting, docker, open-source, firewalls, ssh, backups, hardening, checklist]
excerpt: "You replaced a dozen SaaS subscriptions with self-hosted open source tools. Now make sure you haven't accidentally left the front door open. Here's a practical 12-step security checklist — no jargon, no enterprise consultants, just the fixes that matter."
---

# The Self-Hosted Security Checklist: 12 Steps to Lock Down Your Stack

If you've been following this blog, you've probably built up a respectable self-hosted stack by now. n8n for automation. Ollama for local AI. Nextcloud for file sync. Vaultwarden for passwords. Maybe Ghost for your blog, Plausible for analytics, NocoDB for your databases. Each one running in a Docker container on a server you control, quietly replacing a pile of monthly SaaS subscriptions.

That's the good news. The trade-off of owning your infrastructure is that you're also responsible for securing it. When you used SaaS tools, the vendor handled security (for better or worse). When you self-host, the firewall rules, the SSH configuration, the access controls, the updates — those are all yours.

Most self-hosting guides stop at "run `docker compose up`" and skip the security part entirely. That's understandable — security isn't exciting the way a new automation workflow is. But a single exposed database or a default admin password can undo months of careful work in an afternoon. The internet is full of automated scanners that find and exploit exposed services within minutes of them coming online. Not because someone is targeting you specifically — because there are bots that do nothing but scan IP ranges for vulnerable services, 24 hours a day.

This post is a practical security checklist. Twelve concrete steps, ordered roughly by impact. No enterprise security frameworks, no compliance jargon, no "hire a consultant for a penetration test." Just the fixes that actually matter for a small business running a handful of self-hosted tools on one or two servers. Work through them in order. Each one takes between five minutes and an hour. By the end, your stack will be more secure than 90% of self-hosted setups on the internet.

---

## Step 1: Close Every Port You Don't Need

This is the single most important step, and it takes ten minutes.

When you install a new self-hosted tool, the default Docker setup often exposes ports to the public internet. NocoDB wants port 8080. Plausible wants 8000. Metabase wants 3000. If your server's firewall allows these ports (and many do by default), each one is a potential entry point for an attacker.

The fix: only expose ports 80 (HTTP) and 443 (HTTPS) to the public internet. Everything else should be internal only.

If you're using UFW (Ubuntu's default firewall):

```bash
# Allow SSH (do this first or you'll lock yourself out)
sudo ufw allow 22/tcp

# Allow HTTP and HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Enable the firewall
sudo ufw enable

# Check the status
sudo ufw status verbose
```

After this, every other port — your database ports, your internal tool ports, your admin interfaces — is blocked from the outside. Your tools still work because they're accessed through a reverse proxy (we'll cover that in Step 2) that listens on 80 and 443 and routes traffic internally.

**The test:** from a different network (your phone on cellular, a friend's computer), try to access `http://your-server-ip:8080`. It should fail. If it loads, your firewall isn't doing its job.

---

## Step 2: Put Everything Behind a Reverse Proxy

A reverse proxy sits in front of your self-hosted tools and handles incoming web traffic. Instead of accessing n8n at `http://your-server:5678` and Nextcloud at `http://your-server:8080`, you access them at `https://n8n.yourcompany.com` and `https://files.yourcompany.com`. The proxy routes each subdomain to the right internal port.

We recommend [Caddy](https://caddyserver.com/) — it's open source, simple to configure, and handles HTTPS certificates automatically. We've covered it in detail in our [Caddy guide](/blog/2026/11/10/self-hosting-caddy-the-reverse-proxy-that-makes-https-effortless/), but here's the core idea.

A minimal Caddyfile:

```
n8n.yourcompany.com {
    reverse_proxy localhost:5678
}

files.yourcompany.com {
    reverse_proxy localhost:8080
}

analytics.yourcompany.com {
    reverse_proxy localhost:8000
}
```

That's it. Caddy automatically obtains and renews Let's Encrypt certificates for each subdomain. Your tools get HTTPS without any manual certificate management. And because all traffic flows through Caddy on ports 80 and 443, you don't need to expose any other ports to the internet.

**Why this matters for security:** a reverse proxy centralizes your attack surface. Instead of securing twelve different ports on twelve different services, you secure two ports on one proxy. It also gives you a single place to add rate limiting, access controls, and logging.

---

## Step 3: Lock Down SSH

SSH is how you administer your server. It's also how attackers try to get in. The default SSH configuration on most Linux distributions is more permissive than it needs to be.

Three changes make a dramatic difference:

**Disable password authentication.** Use SSH keys instead. Passwords can be guessed; keys can't.

Edit `/etc/ssh/sshd_config`:

```
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
```

Then restart SSH:

```bash
sudo systemctl restart sshd
```

**Before you do this**, make sure you have SSH key authentication working in a second terminal. Don't close your current session until you've confirmed you can connect with the new configuration. Otherwise you'll lock yourself out.

**Change the default SSH port.** This doesn't provide real security (a targeted scan will find SSH on any port), but it dramatically reduces the noise from automated bot scans that only check port 22. Change `Port 22` to something like `Port 22222` in your sshd_config, and update your firewall:

```bash
sudo ufw allow 22222/tcp
sudo ufw delete allow 22/tcp
```

**Use fail2ban.** This tool monitors SSH logs and temporarily bans IPs that fail to authenticate multiple times. It's open source and takes five minutes to install:

```bash
sudo apt install fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

The default configuration bans an IP for 10 minutes after 5 failed attempts. That's enough to stop brute-force attacks dead.

---

## Step 4: Use Strong, Unique Admin Passwords

Every self-hosted tool has an admin account. The default credentials are often `admin` / `admin` or `admin` / `password`. Automated scanners know this. If you haven't changed the default password on every single tool you've deployed, you have an open door.

Go through every tool in your stack right now and check:

- **n8n:** Change the owner account password. Enable SSO if you have an identity provider (we'll cover that in Step 9).
- **Nextcloud:** The admin account created during setup — is the password strong? Is it different from every other password you use?
- **Vaultwarden:** The admin panel (usually at `/admin`) should be disabled or protected with a strong password stored in the vault itself.
- **Ghost:** The owner account — change the password and enable two-factor authentication if available.
- **Plausible, Metabase, NocoDB, Uptime Kuma:** Every one of these has admin access. Check each one.

**The rule:** every admin password should be randomly generated, at least 16 characters, and stored in your password manager (Vaultwarden, in our recommended stack). No reused passwords. No passwords you can remember. If you can remember it, it's not strong enough.

This takes maybe 20 minutes for a typical stack. It's the highest-impact security change you can make after closing ports.

---

## Step 5: Keep Everything Updated

Outdated software is the most common way servers get compromised. Every security update for Docker, your tools, and your operating system patches vulnerabilities that attackers know about and actively exploit.

The boring but essential practice:

**Update the operating system weekly:**

```bash
sudo apt update && sudo apt upgrade -y
```

**Update Docker images regularly.** For each tool, pull the latest image and recreate the container:

```bash
cd /opt/docker/n8n
docker compose pull
docker compose up -d
```

The `pull` command fetches the latest image. `up -d` recreates the container with the new image if one was pulled. Your data (in Docker volumes) is preserved.

**Automate OS updates.** On Ubuntu, enable unattended-upgrades for security patches:

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

This installs security updates automatically as they're released. You still want to manually run full system updates periodically, but this ensures critical security patches don't sit waiting for weeks.

**A practical schedule:** check for Docker image updates every two weeks. Set a calendar reminder. It's not glamorous, but it's the difference between a secure stack and a vulnerable one.

---

## Step 6: Enable Automatic Backups (And Test Them)

We've written an entire post on [backing up your self-hosted stack](/blog/2026/11/17/backing-up-your-self-hosted-stack-a-practical-disaster-recovery-guide/), so we won't repeat the full guide here. But from a security perspective, backups are your last line of defense. If an attacker gets in, deletes your data, or encrypts it with ransomware, a tested backup is what saves your business.

The security-relevant points:

- **Backups must be off-site.** If backups live on the same server as your data, an attacker who compromises the server can delete both.
- **Backups must be encrypted.** Use Restic or Borg — both encrypt client-side by default.
- **Backups must be tested.** A backup you've never restored is a hope, not a backup.
- **Backup credentials must be separate.** If your backup script's credentials are stored on the server and the server is compromised, the attacker can delete the backups too. Store backup credentials in your password manager, not in a plaintext file on the server.

If you haven't set up backups yet, stop reading this post and go read the backup guide. Security hardening is important, but a working backup is more important. You can recover from a breach. You can't recover from data loss.

---

## Step 7: Use Docker Networks for Isolation

By default, Docker containers can talk to each other on the default bridge network. That means if an attacker compromises one container (say, an outdated web app), they can reach every other container on the same network (say, your database).

The fix: create separate Docker networks for each tool, and only connect containers that need to communicate.

```yaml
# docker-compose.yml for n8n
services:
  n8n:
    image: n8nio/n8n
    networks:
      - n8n_internal
      - web
    ports:
      - "127.0.0.1:5678:5678"  # only accessible via reverse proxy

  n8n-db:
    image: postgres:16
    networks:
      - n8n_internal  # NOT on web — can't be reached from outside

networks:
  n8n_internal:
    internal: true  # no external access at all
  web:
    external: true  # shared with Caddy for proxying
```

The `internal: true` flag on `n8n_internal` means containers on that network can't reach the internet at all. The database can only be accessed by n8n, not by the outside world, not by other tools, and not by the internet even if it's compromised.

**The principle:** every container should have the minimum network access it needs to function. Nothing more.

---

## Step 8: Secure Your Environment Files

Every self-hosted tool uses a `.env` file to store secrets — database passwords, API keys, encryption keys. These files are the keys to your entire stack, and they're often sitting in plaintext on your server with overly permissive file permissions.

Three fixes:

**Restrict file permissions:**

```bash
chmod 600 /opt/docker/*/.env
```

This ensures only the file owner can read or write it. No other user on the system can access your secrets.

**Never commit `.env` files to Git.** Add `.env` to your `.gitignore` immediately. We've seen too many secrets leaked to public GitHub repositories because someone committed a `.env` file by accident.

**Use Docker secrets where possible.** For tools that support it, Docker secrets are more secure than environment variables — they're stored in an encrypted swarm and only exposed to the containers that need them. Not every tool supports this, but when it does, prefer it over `.env` files.

**Audit your secrets regularly.** Every API key in your `.env` files should be identifiable — what service does it connect to? Who has access? If a key is compromised, can you rotate it quickly? Keep a document (in your password manager, not on the server) listing every secret and what it's for.

---

## Step 9: Add Single Sign-On (SSO)

If you're running more than two or three self-hosted tools, managing separate logins for each one becomes a security problem. Users reuse passwords, forget to update them, and leave stale accounts when they leave the company. Single sign-on solves this: one identity provider, one login, one place to disable access when someone leaves.

We recommend [Authentik](https://goauthentik.io/) — it's open source, self-hosted, and integrates with most tools via SAML, OAuth2, or LDAP. We've written a full guide on [self-hosting Authentik](/blog/2026/11/28-self-hosting-authentik-replace-okta-and-auth0-with-your-own-identity-provider/) to replace Okta and Auth0.

Once Authentik is set up, you configure each tool to delegate authentication to it. When a user tries to access n8n, they're redirected to Authentik's login page. After authenticating, they're sent back to n8n already logged in. When an employee leaves, you disable their Authentik account once and they instantly lose access to every connected tool.

**The security benefits:**
- One password per user instead of twelve
- Centralized access control and audit logging
- Two-factor authentication enforced at the identity provider level
- Immediate revocation across all tools when someone leaves

If you're not ready for full SSO yet, at minimum enable two-factor authentication on every tool that supports it. n8n, Nextcloud, Ghost, and Vaultwarden all support 2FA natively.

---

## Step 10: Set Up Monitoring and Alerts

Security isn't a one-time setup — it's an ongoing practice. You need to know when something unusual is happening on your server. Two open source tools cover this:

**Uptime Kuma** monitors whether your services are up. We covered it in our [monitoring stack guide](/blog/2026/10/24/self-hosted-monitoring-stack-uptime-kuma-grafana-replace-statuspage-and-datadog/). Set up monitors for each tool's public URL and configure alerts (via Mattermost, email, or whatever you use). If a service goes down — whether from an attack, a crash, or a config mistake — you know within minutes.

**Fail2ban** (which we set up in Step 3) monitors SSH and other authentication logs for brute-force attempts and bans offending IPs. Check its status periodically:

```bash
sudo fail2ban-client status sshd
```

This shows how many IPs are currently banned and how many attempts have been logged. If you see hundreds of bans, that's normal — the internet is full of bots. If you see zero attempts, either your SSH port change worked very well or fail2ban isn't running. Verify with `sudo systemctl status fail2ban`.

**Optional but valuable:** set up log-based alerts. If you're using Docker, you can use [Loki](https://grafana.com/loki/) with Grafana to collect and search container logs. Alert on unusual patterns: repeated authentication failures in any tool, unexpected container restarts, spikes in network traffic. This is more setup than the other steps, but for a business-critical stack, it's worth it.

---

## Step 11: Disable Unused Features and Services

Every feature your tools expose is a potential attack surface. The features you don't use provide no value but still carry risk. Go through your stack and disable what you don't need.

**In n8n:** if you're not using the public webhook nodes, disable them. If you don't need the built-in static data feature, disable it. Review your enabled nodes — n8n supports dozens of integrations, and you probably use five or six.

**In Nextcloud:** disable apps you don't use. The default installation includes calendar, contacts, photos, and many others. If your team only uses file sync, disable the rest. Fewer apps means fewer potential vulnerabilities.

**In your Docker setup:** remove stopped containers and unused images. They don't pose a direct security risk, but they clutter your system and make it harder to notice when something unexpected is running.

```bash
docker system prune -a
```

This removes all stopped containers, unused images, and unused networks. Review what it plans to remove before confirming.

**On the server itself:** disable any services you don't need. Check what's running:

```bash
sudo ss -tulpn
```

This lists every service listening on a port. If you see something you don't recognize, investigate it. A clean server should only have SSH, Docker, and your reverse proxy listening.

---

## Step 12: Document Your Setup (So You Can Rebuild It)

This step is last because it's the one people skip. But it's what separates a secure stack from a fragile one.

If your server died right now and you had to rebuild everything on a new machine, how long would it take? If the answer is "days" or "I'm not sure," you have a documentation problem.

**What to document:**

- **Your `docker-compose.yml` files** should be in a private Git repository. Not on the server — in a separate repo (we use Gitea, which we covered in our [self-hosting Git guide](/blog/2027/01/22-self-hosting-gitea-your-own-git-hosting-for-private-code-and-documents/)). If the server dies, the configs survive.
- **A markdown file** listing every tool, its purpose, its URL, and its admin account (reference the password manager entry, don't write the password itself).
- **Your backup strategy** — what's backed up, where, how often, and how to restore. We covered this in our [backup guide](/blog/2026/11/17/backing-up-your-self-hosted-stack-a-practical-disaster-recovery-guide/).
- **Your security configuration** — firewall rules, SSH settings, fail2ban configuration, any custom hardening you've done.

**Why this is a security step:** when you need to rebuild quickly (after a breach, a hardware failure, or a migration), documented configs let you recreate a secure setup fast. Without documentation, you'll rebuild in a hurry, skip the security steps, and end up more vulnerable than before.

---

## The Full Checklist

If you've worked through all twelve steps, here's what you should be able to check off:

- [ ] **Only ports 80 and 443 are exposed to the internet** (Step 1)
- [ ] **All tools are behind a reverse proxy with HTTPS** (Step 2)
- [ ] **SSH uses key authentication, password login is disabled, fail2ban is running** (Step 3)
- [ ] **Every tool has a strong, unique admin password stored in a password manager** (Step 4)
- [ ] **OS and Docker images are updated regularly, security patches are automatic** (Step 5)
- [ ] **Encrypted off-site backups are running and have been tested** (Step 6)
- [ ] **Docker containers are on isolated networks with minimal access** (Step 7)
- [ ] **`.env` files have restricted permissions and are not in Git** (Step 8)
- [ ] **Single sign-on is configured (or 2FA is enabled on every tool)** (Step 9)
- [ ] **Uptime monitoring and fail2ban alerts are active** (Step 10)
- [ ] **Unused features and services are disabled** (Step 11)
- [ ] **Configs are in a private Git repo and the setup is documented** (Step 12)

Twelve steps. Most of them take under an hour. A few take five minutes. Together, they take a self-hosted stack from "probably fine" to "genuinely secure" — more secure than most small business SaaS setups, honestly, because you control every layer and you know exactly what's running.

---

## What This Costs

Security shouldn't be expensive. Here's the cost breakdown for the tools in this checklist:

| Component | Cost | Notes |
|-----------|------|-------|
| UFW (firewall) | $0 | Built into Linux |
| Caddy (reverse proxy) | $0 | Open source |
| fail2ban | $0 | Open source |
| Restic or Borg (backups) | $0 | Open source |
| Off-site backup storage (100GB) | ~$0.50/month | Backblaze B2 or Wasabi |
| Authentik (SSO) | $0 | Open source, self-hosted |
| Uptime Kuma | $0 | Open source, self-hosted |
| Gitea (config repo) | $0 | Open source, self-hosted |
| **Total** | **~$0.50/month** | Just the backup storage |

Fifty cents a month. The most expensive part of this checklist is the time it takes to implement — and that's a few hours total, spread across an afternoon.

---

## The Honest Truth About Security

Perfect security doesn't exist. If someone with enough resources and motivation targets your business specifically, they'll probably find a way in eventually. That's true whether you use SaaS or self-hosted tools. The goal isn't perfection — it's making yourself a hard enough target that opportunistic attackers move on to easier victims.

The vast majority of breaches aren't targeted. They're automated scans that find exposed databases, default passwords, and unpatched vulnerabilities. The twelve steps in this checklist close exactly those holes. After implementing them, you're no longer the low-hanging fruit. You're not the server with port 3306 open to the world running a database with the root password "password." You're not the n8n instance with default credentials accessible at a raw IP address on port 5678.

You're the server with two exposed ports, HTTPS everywhere, key-based SSH, isolated containers, monitored services, and tested backups. That's a fundamentally different security posture, and it's achievable in an afternoon.

Start with Step 1. Close the ports. Everything else builds on that.

---

## Ready to Secure Your Stack?

If you've been self-hosting your business tools and want a professional security review — or if you're planning a self-hosted setup and want security built in from the start — we can help. ARDOT Consulting designs, secures, and maintains self-hosted infrastructure for small businesses. No enterprise contracts, no fear-mongering, just practical security that works.

[Get in touch](/#contact) and we'll help you lock down your stack.
