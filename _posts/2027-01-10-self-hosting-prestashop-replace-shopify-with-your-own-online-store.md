---
layout: post
title: "Self-Hosting PrestaShop: Replace Shopify With Your Own Online Store"
date: 2027-01-10
author: "ARDOT Consulting"
tags: [prestashop, e-commerce, shopify, self-hosting, open-source, docker, online-store, woocommerce, medusa]
excerpt: "An open source online store you run on your own server: what PrestaShop does, what it costs next to Shopify, and how to launch it with Docker Compose."
---

# Self-Hosting PrestaShop: Replace Shopify With Your Own Online Store

A Shopify Basic plan costs $29 a month if you pay yearly, $39 month to month. That number gets quoted a lot, and for a brand-new store it is reasonable. But it is not what a Shopify store costs. It is where the cost starts.

On top of the subscription, Shopify Payments takes 2.9% + 30¢ on every Basic-plan transaction, and a third-party gateway carries an additional platform fee. Then come the apps: email marketing, reviews, bundles, shipping rules. Each is a small monthly fee, and a typical store runs five to fifteen of them. Grow, the plan for "small teams," is $79 a month billed annually and $105 month to month. By the time a store does real volume, the platform bill is often a few hundred dollars a month before a single unit of inventory is paid for.

None of this is unfair. Shopify builds and maintains a lot of software and the price reflects that. The question is whether you need to rent that software, or whether you can own something that does the same job.

## What you give up when you rent your storefront

Monthly cost is the obvious trade-off, but it is not the one that bites hardest. Three others matter more over time.

**Transaction fees scale with your success.** A fixed subscription is a cost you can budget around. A percentage of revenue is different: the better your store does, the more you pay, forever, for the same software. On $30,000 a month in sales, 2.9% + 30¢ per order is roughly $1,000 in processing fees. The processor's share is unavoidable; the platform's premium on top of it is a choice.

**Your data lives in someone else's system.** Customer records, order history, and product data sit inside the platform. You can export them, but in the platform's format, and some things, such as customer passwords, do not travel. Moving a mature store off a hosted platform is a project, not an afternoon.

**Features and policies change without your input.** Plan limits shift, apps get acquired and re-priced, checkout rules change. A merchant with one sales channel absorbs that. A business with its own warehouse processes, pricing rules, and back-office integrations feels it ripple, and finds out when it lands.

Self-hosting addresses each: a fixed infrastructure price, a database you back up yourself, and the version you chose to run.

## What PrestaShop actually is

PrestaShop is an open source e-commerce platform, first released in 2007 and maintained by the PrestaShop project with a community of contributors. The current release line is PrestaShop 9 (9.2.2 as of December 2026). In plain terms, it is a complete store, written in PHP, that you install on a server and customize.

The license is worth being precise about, because "open source" gets used loosely in this space. PrestaShop Core is licensed under the Open Software License 3.0 (OSL-3.0), and the project's own modules under the Academic Free License 3.0 (AFL-3.0). Both are OSI-approved. You can run the software commercially, modify it, and deploy it for clients without buying a license. The OSL carries obligations about preserving notices and licensing derivative works the same way, which matters only if you redistribute a modified version. Running a store requires nothing of the kind.

In practical terms, a PrestaShop installation gives you:

- **A product catalog** with variants (they are called "combinations"), categories, manufacturers, suppliers, attributes, features, and stock levels managed per combination.
- **A storefront theme** that is responsive out of the box. Version 9 ships with the Hummingbird theme, a modern rewrite of the front end.
- **A checkout** with cart rules (discounts, free shipping thresholds, vouchers), carriers and shipping zones, tax rules by country and state, and multi-currency support.
- **A back office** for orders, customers, catalog, shipping, pricing, localization, and design, with a role-based employee permission system.
- **A REST API** at `/api/` covering products, combinations, categories, customers, carts, orders, carriers, and the rest, plus a new Symfony-based Admin API introduced in version 9.
- **Multi-store management**, so one installation can run several storefronts with shared or separate catalogs.
- **A module system** and a large ecosystem of extensions, from the official PrestaShop Addons marketplace and from third-party developers, covering payment gateways, shipping integrations, marketing, and more.

PrestaShop 9 moved the codebase to Symfony 6.4 long-term support and replaced much of the legacy back-office plumbing with a modern API layer. You do not need to care about that as a store owner, but it means the platform is being actively modernized rather than kept alive on old code.

## How it compares to the other options

PrestaShop is not the only way to own your storefront.

| | PrestaShop | WooCommerce | Medusa | Shopify (hosted) |
|---|---|---|---|---|
| **What it is** | Complete store out of the box | WordPress plugin | Headless commerce engine (Node.js) | Hosted SaaS |
| **License** | OSL-3.0 core / AFL-3.0 modules | GPL-2.0 | MIT core, commercial Enterprise Edition | Proprietary |
| **You get** | Catalog, back office, checkout, theme | Catalog and checkout in WordPress | API and admin, no theme | Everything, hosted |
| **Best for** | Merchants who want a full store they own | Sites already on WordPress | Teams building a custom storefront | Teams who want zero server work |
| **Steepness** | Moderate: a real app to run | Lower if you know WordPress | High: developer-oriented | Lowest |

If your business is already on WordPress, WooCommerce is the natural fit. If you have developers and want a custom front end over an API, Medusa is built for that. If you want a complete store with a back office, a theme, and a decade of extensions, on your own server, that is PrestaShop's territory.

## What it costs to run

The software is free; the server is not. Here is a realistic monthly picture for a small store on a typical VPS, with a payment processor you connect yourself. These are planning figures, not quotes.

| Item | Monthly | Notes |
|---|---|---|
| VPS (2 vCPU, 4 GB RAM) | $12–$30 | Small catalog, modest traffic |
| Off-site backup storage | $1–$5 | Database and files |
| Payment processor | Per transaction | Roughly 2.9% + 30¢, as with Shopify Payments |
| Domain | ~$1 | Annual fee divided by 12 |
| Your time | 1–3 hours | Updates, backups, occasional troubleshooting |
| **Fixed platform cost** | **~$15–$35** | Versus $29–$39 and up for Shopify Basic, before apps |

The processor's percentage is the same either way, so compare the fixed numbers. At the Basic level, self-hosting is roughly a wash. It diverges at Grow and beyond: a store paying $79–$105 a month plus app fees pays $1,000–$1,500 a year more for the platform than for a server, and the gap grows with every plan step and app.

The counterweight is that Shopify's price includes infrastructure, security patching, and support. Self-hosting trades that for a fixed cost and control, and you are the support staff. That trade makes sense when someone on your team, or a partner, is comfortable maintaining a Linux server.

## Setting up PrestaShop with Docker Compose

The project publishes an official Docker image at `prestashop/prestashop`, with 8.6 million pulls and builds for amd64 and arm64. Docker Compose is the quickest way to get a store running on a server you control. PrestaShop needs a web server, PHP (8.5 recommended, 8.1 through 8.5 supported), and MySQL 5.7 or MariaDB 10.2 at minimum. The image handles the first two; you add the database.

Here is a `docker-compose.yml` for a store with automatic installation:

```yaml
services:
  db:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: change-me-root-password
      MYSQL_DATABASE: prestashop
    volumes:
      - db-data:/var/lib/mysql

  prestashop:
    image: prestashop/prestashop:9.2.x-apache
    restart: unless-stopped
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      DB_SERVER: db
      DB_NAME: prestashop
      DB_USER: root
      DB_PASSWD: change-me-root-password
      DB_PREFIX: ps_
      PS_INSTALL_AUTO: "1"
      PS_DOMAIN: localhost:8080
      PS_LANGUAGE: en
      PS_COUNTRY: US
      PS_ENABLE_SSL: "0"
      ADMIN_MAIL: you@yourdomain.example
      ADMIN_PASSWD: choose-a-real-password
    volumes:
      - ps-data:/var/www/html

volumes:
  db-data:
  ps-data:
```

Run it with:

```bash
docker compose up -d
```

The container installs PrestaShop on first start using your values, and the store is reachable at `http://<server-ip>:8080`. The admin panel lives at `/admin`; rename it with `PS_FOLDER_ADMIN` before going live, since every bot knows the default. After installation, remove `PS_INSTALL_AUTO` so a restart can never re-run the installer.

A few things to get right before the store takes real orders:

- **Put a reverse proxy in front.** Terminate TLS and forward to port 8080. Caddy does this in a few lines.
- **Set `PS_DOMAIN` to your real domain** during installation. PrestaShop stores the shop URL in its configuration, and changing it later means editing the database too.
- **Limit admin access by IP** where your team works from fixed locations, and run the container as a non-root user where possible.
- **Set PHP `memory_limit` to at least 512M**, as the project recommends; large catalogs and exports fail on less.

The official compose example uses `prestashop/prestashop:latest`. Pin the version instead: `latest` will jump major versions under you, and a major PrestaShop upgrade is a migration, not an update.

## Making it your store

A fresh install is a working store with sample categories. Making it yours happens in the back office.

**Catalog and inventory.** Products, combinations, and stock live under Catalog, with stock levels per combination and a multi-warehouse stock manager if you need it. If you already run inventory in Odoo or ERPNext, the REST API's `stock_availables` resource lets an automation push quantities into the store instead of your team typing them twice.

**Shipping and tax.** Carriers, shipping zones, and weight or price ranges are configured under Shipping. Tax rules are grouped by country, with localized rule groups you can import. This is the part most people underestimate; budget an afternoon to set zones and rates correctly.

**Payments.** PrestaShop does not process payments itself. You install a module for your gateway; modules exist for Stripe, PayPal, and most regional processors. The gateway takes its usual fee, and the platform adds nothing on top.

**Theme.** Version 9's Hummingbird theme is a modern front end built on Twig. Customize it in the back office, install a theme from the Addons marketplace, or have one built. Because the theme is code on your server, nothing changes under you unless you update.

**Modules.** The Addons marketplace has thousands of modules, free and paid. You choose which to install and they run on your server; a free module for email, reviews, or SEO is one less monthly fee.

## Connecting it to the rest of your stack

The REST API turns PrestaShop from a standalone store into part of your operations. Enable it under Advanced Parameters in the back office, generate a key with per-resource permissions, and call it over HTTP.

An order placed in the store can trigger a workflow in n8n: create an invoice in Invoice Ninja, add the customer to a Listmonk mailing list, post a notification to Mattermost, or create a picking task in your warehouse system. None of that needs a paid integration app, because the integration is an HTTP call you own.

The API accepts `GET` to read orders and products, `POST` to create records, `PUT` to update stock, and `DELETE` to remove them, so a scheduled automation can keep the catalog in sync with a supplier feed or an ERP. n8n's HTTP Request node is enough; there is no PrestaShop-specific node needed.

## Keeping it running

A self-hosted store is a production system, and a short routine keeps it boring.

**Back up files and database, separately.** Save the store folder and dump the database: `mysqldump` for the `db-data` volume, `tar` for `ps-data`. Run both on a schedule, copy the results off the server, and test a restore once. An untested backup is a hope, not a plan.

**Update deliberately.** PrestaShop has a back-office updater and a CLI updater. Back up first, update on a staging copy where you can, and read the release notes. Pin your Docker tag and move it on your schedule.

**Watch it, and keep the admin panel quiet.** Point Uptime Kuma at the storefront; a store that is down is not earning. Rename the admin folder, use strong passwords, limit admin access by IP, and remove the installer directory after installation.

## Who this is for

Self-hosting PrestaShop is a good fit when:

- Someone on your team, or a partner you hire, is comfortable managing a Linux server. This is the main requirement.
- Your platform bill is past the entry tier, or you are paying for apps you would rather replace with free modules.
- You want your customer and order data in a database you control and can move.
- You have a warehouse, ERP, or accounting system the store should talk to without a paid integration app.

It is a poor fit when:

- Nobody on your team wants to own a server. Shopify exists for this and is good at it.
- You expect a hosted app store's "click and it works" experience for every feature. Self-hosted modules vary in quality.
- You have no interest in backups, staging copies, or release notes. An unmaintained storefront breaks at the worst time.
- Your volume is tiny and your margin is thin. A $29 plan with zero server work can be the better decision at that stage; the math changes as the store grows.

## The bottom line

Shopify's price is not unfair for what it does. It is a rental, and rentals are fine until the rent scales with your revenue and the landlord changes the terms.

PrestaShop is the open source answer for a business that wants to own its storefront: a complete store under an OSI-approved license, on a server you pay a fixed price for, with a REST API that lets it join the rest of your operations. The cost is a few hours a month of maintenance and a server bill, and for a store past the entry tier it usually pays for itself.

Start it on a VPS with the compose file above, put a test catalog through it, and see whether the back office fits how your business works. If it does, you have a storefront nobody can re-price out from under you.

---

*Want help planning a storefront migration, or wiring a self-hosted store into your inventory, invoicing, and accounting systems? [Get in touch with ARDOT Consulting](/#contact). We build open source infrastructure for small businesses.*
