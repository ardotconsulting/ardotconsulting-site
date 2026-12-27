---
layout: post
title: "Self-Hosting Snipe-IT: Open Source IT Asset Management Without the Subscription"
date: 2027-01-03
author: "ARDOT Consulting"
tags: [snipe-it, asset-management, self-hosting, open-source, docker, inventory, automation]
description: "Most small businesses track laptops, phones, and equipment in a spreadsheet until something goes missing. Snipe-IT is a free, open source asset management platform you self-host — check-in/check-out, barcode labels, maintenance schedules, and a REST API for automation. No per-asset fees. Here's how to set it up."
excerpt: "Most small businesses track laptops, phones, and equipment in a spreadsheet until something goes missing. Snipe-IT is a free, open source asset management platform you self-host — check-in/check-out, barcode labels, maintenance schedules, and a REST API for automation. No per-asset fees. Here's how to set it up."
---

# Self-Hosting Snipe-IT: Open Source IT Asset Management Without the Subscription

Every business owns things. Laptops, monitors, phones, tools, cameras, projectors, the label printer in the warehouse that only one person knows how to use. For a long time, a spreadsheet is enough. You list what you bought, who has it, and what it cost.

Then someone leaves the company and takes a laptop with them. Or a projector disappears between two offices and nobody can say who last had it. Or your insurer asks for an inventory of equipment at each location and you discover the spreadsheet was last updated eleven months ago. At that point, the spreadsheet isn't an asset register. It's a guess with formatting.

**Snipe-IT** is the open source answer. It's a free, self-hosted asset management platform built specifically for tracking who has what, where it is, and when it's due back. Check-out and check-in with a scan. Barcode and QR labels you print yourself. Maintenance schedules, depreciation, audit trails, and a REST API so your automations can talk to it. You run it on your own server, and your asset data never leaves it.

Here's what it does, how it compares to the paid alternatives, and how to get it running in about an hour.

## What Spreadsheets Can't Do

A spreadsheet is fine for a list. It falls apart as a *system*, for three reasons.

**Nobody updates it.** The person who cares about the spreadsheet is usually the person who built it. Everyone else emails them when something changes, and those emails pile up.

**It has no state.** "Dan has the projector" is a fact, but a spreadsheet can't tell you whether the projector is *checked out*, *overdue*, *in repair*, or *retired*. It can't tell you the projector was due back last Tuesday. It can't send Dan a reminder.

**It has no audit trail.** When something goes missing, you need to know who had it before, when it changed hands, and who approved it. A spreadsheet with a "last updated" column tells you none of that.

Snipe-IT replaces the spreadsheet with a database built for exactly this. Every asset has an owner, a location, a status, and a history. Every check-out, check-in, update, and note is recorded with a name and a timestamp.

## What Snipe-IT Actually Does

Snipe-IT calls itself "a free open source IT asset management system." That undersells it slightly, because "IT assets" turns out to include almost anything a business wants to assign to a person or a place.

- **Assets.** Laptops, phones, monitors, tools, vehicles, keys, licenses. Each asset gets a record with a tag, serial number, model, purchase date, cost, supplier, warranty, and depreciation.
- **Check-out and check-in.** Assign an asset to a person, set an expected return date, and get it back with a scan. Overdue items are flagged automatically.
- **Licenses and consumables.** Track software seats, count consumables like toner or cable, and see what's checked out and what's left on the shelf.
- **Accessories and components.** Keyboards, chargers, RAM sticks — the small things that vanish. Attach them to assets or hand them out.
- **Barcode and QR labels.** Print your own labels from asset tags and scan them with a phone camera or a cheap USB scanner. No proprietary hardware.
- **Maintenance and audits.** Schedule recurring maintenance, log what was done, and run an audit so your records match reality.
- **Custom fields.** Every business tracks something odd — a vehicle registration number, a calibration certificate, a grant code that paid for the equipment. Add the fields you need without touching code.
- **Users and permissions.** Staff see what they're allowed to see. Admins see everything.
- **REST API and webhooks.** Every record and every action is available over the API, which is what turns an asset register into part of your automation stack.

One thing worth saying plainly: Snipe-IT is not a discovery tool. It won't automatically find every device on your network. You tell it what you own. That's a feature, not a bug — a registry you control is a registry you can trust, and it's also why it works for non-networked things like tools and furniture.

## Snipe-IT vs the Paid Alternatives

There are two comparisons worth making, and they're both simple.

**Snipe-IT self-hosted vs Snipe-IT hosted.** The software itself is free and always will be — the company behind it makes money on hosting and support. Their hosted plans start at $39.99/month for basic hosting and go up through $99.99/month for small business hosting to $249.99/month for a dedicated instance. What you're paying for is the server, upgrades, and backups being someone else's problem. If you already run a server, or you're following the self-hosting posts on this blog and building a stack anyway, that's $480–$3,000 a year you can keep.

**Snipe-IT vs commercial asset management SaaS.** Most commercial platforms charge per asset, per user, or both, and the entry tiers are usually capped in ways that get expensive as you grow. Snipe-IT has no caps. Unlimited assets, unlimited users, on your own hardware.

The trade-off is honest: you handle the server, the backups, and the upgrades. If that's not something your business can do, hosted Snipe-IT is a reasonable middle ground — same software, same data model, someone else maintains it.

## What You'll Need

- A server (or VPS) with Docker and Docker Compose installed. A 2 GB machine is plenty for a small business.
- A domain name or subdomain if you want HTTPS (for example, `assets.yourcompany.com`).
- About an hour.

Snipe-IT ships an official Docker Compose setup with two services: the application and a MariaDB database. Both store their data in Docker volumes, which is what makes backups and upgrades manageable.

## Setting Up Snipe-IT with Docker

The official method uses two files from the Snipe-IT repository: `docker-compose.yml` and a `.env` file that holds your settings. Download both into a working directory.

### Step 1: Get the files

```bash
mkdir snipeit && cd snipeit
curl -O https://raw.githubusercontent.com/snipe/snipe-it/master/docker-compose.yml
curl -o .env https://raw.githubusercontent.com/snipe/snipe-it/master/.env.docker
```

The `.env` file is where all your configuration lives. The compose file is best left alone unless you know what you're changing.

### Step 2: Edit the settings that matter

Open `.env` and set these first:

```ini
APP_URL=https://assets.yourcompany.com
APP_PORT=8000
DB_PASSWORD=a-long-random-password
MYSQL_ROOT_PASSWORD=a-different-long-random-password
MAIL_HOST=your-smtp-server
MAIL_PORT=587
MAIL_USERNAME=you@example.com
MAIL_PASSWORD=your-smtp-password
MAIL_FROM_ADDR=assets@yourcompany.com
MAIL_FROM_NAME='Asset Tracker'
```

`APP_URL` is the address people will type to reach the system. Set it now — it's used in emails and links. Email settings matter more than you'd think, because check-out confirmations, overdue reminders, and password resets all depend on them.

### Step 3: Generate the app key

Snipe-IT encrypts some data at rest, and it needs an application key to do it. Generate one:

```bash
docker compose run --rm app php artisan key:generate --show
```

Copy the string it prints and paste it into `.env` as `APP_KEY`. Do this once, keep it safe, and don't lose it — it's what protects encrypted fields in your database.

### Step 4: Start it

```bash
docker compose up -d
```

The first start takes a couple of minutes while the database initializes. Then open your `APP_URL` and you'll see the setup screen: create the first admin account, name the site, and you're in.

### Step 5: Put it behind a reverse proxy

If you're running other self-hosted tools, add Snipe-IT to your existing reverse proxy just like the others. If you're using Caddy, the config is short:

```
assets.yourcompany.com {
    reverse_proxy localhost:8000
}
```

Caddy handles the TLS certificate automatically. One extra setting: because Snipe-IT is now behind a proxy, tell it which addresses to trust so it reads real visitor IP addresses correctly:

```ini
APP_TRUSTED_PROXIES=172.16.0.0/12
```

That range covers the default Docker networks. Restart the container after changing it.

## Getting Your Assets In

The setup is the easy part. The value comes from getting your actual inventory into the system, and Snipe-IT gives you three ways to do it.

**CSV import.** If you have an existing spreadsheet, export it as CSV and use the built-in importer. Map your columns to Snipe-IT's fields, preview, and import. A few hundred assets take an afternoon, most of it spent cleaning up the spreadsheet you already had.

**Manual entry.** For new purchases, add the asset when it arrives. Two minutes per item.

**API.** If your purchasing system or accounting platform already knows what you bought, push records into Snipe-IT over the API instead of typing them twice. This is where the automation starts.

Once assets exist, print labels. Snipe-IT generates barcode and QR sheets from asset tags; print them on standard label stock, stick them on the equipment, and from then on check-out and check-in is a scan rather than a typing exercise. A basic USB barcode scanner costs about the same as a month of a mid-tier SaaS asset plan and works with any computer.

## Automating It with n8n

This is the part that turns a register into a system that works while nobody is watching.

Every Snipe-IT installation has a full REST API. Create an API token for a user account, and you can read and write assets, users, check-outs, maintenance records, and more. Combine that with n8n and you get workflows like these:

- **New asset from purchase.** When an order is approved in your purchasing workflow, n8n creates the asset record automatically, so the register never lags behind reality.
- **Check-out alerts.** When equipment is checked out, post a message to your team chat (Mattermost or similar) naming the item and the person. When it's checked back in, post that too. Visibility without a meeting.
- **Overdue follow-up.** Each morning, n8n asks the API for items past their expected return date and emails the people holding them. No more chasing.
- **Offboarding checklist.** When HR marks someone as leaving, n8n looks up every asset assigned to them and adds each item to the offboarding task list. Nothing walks out the door with a departed employee.
- **Warranty and refresh reminders.** Monthly, query assets by purchase date or warranty expiry and generate a replacement list for the next budget cycle.

A minimal n8n workflow to fetch overdue check-outs is just an HTTP Request node pointed at your Snipe-IT URL with a header of `Authorization: Bearer YOUR_TOKEN`, followed by whatever you want to do with the results.

## Backups and Upgrades

Two Docker volumes hold everything: the database and the file storage (uploaded receipts, images, backups of the app itself). Back up the database with a nightly `mysqldump` — the same pattern we covered in our disaster recovery guide — and include the storage volume in your normal file backups. Test a restore once. An asset register you can't restore is a liability, not an asset.

Upgrades are a deliberate, boring process, which is exactly what you want. Pin a version in `.env`, read the release notes, back up, then pull the new image and restart. Don't run `latest` in production — set `APP_VERSION` to a specific release so updates happen when you decide, not when Docker does.

## The Cost Picture

- Software: $0. Free and open source, unlimited assets and users.
- Server: $5–$20/month for a small VPS, or $0 if you already run one.
- Domain and TLS: a few dollars a year; certificates are free with Caddy or Let's Encrypt.
- Labels and a scanner: roughly $50–$150 once.

Against hosted Snipe-IT at $480/year on the lowest tier, or a commercial SaaS platform charging per asset, self-hosting pays for itself in the first year. The real cost is a few hours of setup plus the discipline to back up and upgrade on a schedule.

## Common Questions

**Is it only for IT departments?** No. The "IT" in the name is historical. Any business that assigns equipment to people or tracks inventory by location can use it, including tools, vehicles, and gear.

**Does it track where things are physically, like GPS?** No. It tracks assignment and location as records you maintain. If you need live location tracking, that's a different product category.

**Can my staff use it without training?** For the basics, yes. Checking something out to yourself or reporting something broken is a form and a scan. Admin features need a little orientation.

**Is my data private?** It's on your server. Asset names, serial numbers, costs, and user details stay in your database, which matters if your equipment list would be useful to a competitor or a thief.

## Getting Started

Start with the smallest useful version. Install it, import the spreadsheet you already have, and print labels for the twenty items most likely to walk away. Use it for a month. Add automations once the records are trustworthy, not before.

The pattern is the same one we recommend for every self-hosted tool: begin with a real problem, get a working system, then connect it to the rest of your stack.

If you want help setting up Snipe-IT, connecting it to your existing workflows, or building the offboarding and check-out automations around it, [get in touch](/#contact). We help businesses build practical, self-hosted systems that replace subscriptions with tools they own — no hype, just infrastructure that works.
