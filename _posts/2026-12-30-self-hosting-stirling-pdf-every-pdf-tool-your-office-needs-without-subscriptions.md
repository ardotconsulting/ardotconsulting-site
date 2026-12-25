---
layout: post
title: "Self-Hosting Stirling PDF: Every PDF Tool Your Office Needs, Without the Subscriptions"
date: 2026-12-30
author: "ARDOT Consulting"
tags: [stirling-pdf, pdf, ocr, redaction, self-hosting, open-source, docker, document-management]
excerpt: "Merge, sign, OCR, and redact PDFs on your own server with Stirling PDF, an open-core toolkit with no per-seat fees and no files leaving your network."
---

Most offices pay for PDF software in small, almost invisible slices. A subscription to edit contracts here, a web upload tool for merging files there, a separate e-signature service, and a monthly fee for OCR on scanned paperwork. None of them cost much on their own. Together, they add up to a line item nobody questions, and every one of them involves handing your documents to someone else's server.

A contract, a loan application, a personnel file, or a medical record is not the kind of document you want to upload to a free PDF website with a privacy policy you have never read. Yet people do it every day because the free tools are convenient and the licensed alternatives are expensive.

There is a third option. Stirling PDF is a self-hosted, browser-based PDF toolkit that runs on your own server. It bundles 50-plus PDF operations (merge, split, edit, sign, redact, OCR, compress, convert) behind one web interface. Your files never leave your network, and the core of the project is MIT-licensed open source.

This post walks through what it does, how it is licensed, how to deploy it with Docker, and where the honest trade-offs are.

## What Stirling PDF Actually Does

Stirling PDF started in 2023 as an open source side project and has grown into one of the most starred PDF projects on GitHub, with roughly 100,000 stars and a Docker image that has been pulled more than 22 million times. It is written mostly in TypeScript and Java, and the maintainers ship releases weekly.

Once it is running, staff open a web page and see a grid of tools. The operations a typical small business cares about:

- **Organize:** merge, split, rotate, reorder, and extract pages.
- **Convert:** PDF to and from Word, images, HTML, and PowerPoint.
- **OCR:** turn scanned documents into searchable text using Tesseract, with additional languages available as optional downloads.
- **Edit:** add text, images, shapes, and annotations; fill and flatten forms.
- **Sign:** apply digital signatures and certificates, and request signatures from others.
- **Redact:** permanently delete sensitive text or regions, not just paint a black box over them.
- **Compress and optimize:** shrink large scans so they can be emailed.
- **Security:** add or remove passwords, set permissions, and sanitize metadata.
- **Automation:** watch a folder, run pipelines, call the REST API, or use the built-in MCP server so an AI assistant or a tool like n8n can drive PDF tasks.

The "redact" tool deserves a closer look because it is the one most businesses get wrong. Drawing a black rectangle over a bank account number in a typical editor leaves the text underneath, recoverable in seconds. Stirling PDF's redaction removes the text. It can also convert redacted pages to images so no hidden text layer survives. It includes regex presets for common personal data such as card numbers, IBANs, and US Social Security numbers, and it can apply redaction across several files at once.

## What "Open-Core" Means Here, and Why It Matters

Stirling PDF is not simply "MIT licensed," and it is worth being precise about why.

The repository's LICENSE file declares the MIT License for the project, then carves out specific directories that carry their own terms: `app/proprietary/`, `app/saas/`, `engine/`, `frontend/src/editor/proprietary/`, and a few others. In practice, the self-hosted server you download is the MIT-licensed core, and the paid plans unlock enterprise features inside that same server. The GitHub repository page shows the license as "Other" for exactly this reason. It is a mixed-licensed, open-core project rather than a pure MIT one.

That is a different situation from a source-available product that forbids commercial use. Here, the free core is genuinely open source and the paid tier is optional. But you should know what you are getting.

## The Free Server vs. the Paid Plans

Stirling PDF's pricing model is unusual and, for a small business, quite favorable. The self-hosted server is free, including every manual PDF tool, OAuth2/OIDC single sign-on, and server certificate signing. There are no per-seat fees on the free plan, which allows up to 5 users.

What is metered is **automation**: pipelines, folder scanning, AI features, and REST API calls. These consume "credits." One credit covers a file of up to 25 pages or 5 MB. An unlinked server receives 1,000 credits per month at no cost. Using the tools by hand never uses credits.

Here is the plan comparison, taken from the vendor's pricing page:

| Feature | Free | Team ($1/user/month or $10/user/year) | Enterprise (quote) |
|---|---|---|---|
| All PDF tools (manual use) | Yes | Yes | Yes |
| Users | 5 | As many as you buy | Set by contract |
| Credits per month | 1,000 | 2,500 | Set by contract |
| OAuth2 / OIDC single sign-on | Yes | Yes | Yes |
| Server certificate signing | Yes | Yes | Yes |
| External database and clustering | No | Yes | Yes |
| S3 or database file storage | No | Yes | Yes |
| Encryption at rest for stored files | No | Yes | Yes |
| Prometheus metrics | No | Yes | Yes |
| SAML2 single sign-on | No | No | Yes |
| Audit logging and usage analytics | No | No | Yes |
| Offline licence activation | No | No | Yes |

When the free credits run out, automation, AI, and API calls pause until the next month. Manual tools keep working, so nobody is ever locked out of editing a PDF. Pay-as-you-go is available through the vendor's "Processor" plan if you need more.

The important caveat: an Enterprise licence can be activated offline with a certificate file, but the Team plan requires linking your server to a Stirling Cloud account. The vendor states that linking sends your server's name, address, user count, credits used, and instance ID, and that no PDFs, filenames, or user lists are transmitted. If the idea of your server phoning home at all is unacceptable, stay on the free plan or use the Enterprise offline licence.

## Deploying It with Docker

Docker is the recommended installation method, and the whole deployment fits in one small file.

**Step 1: Create the compose file.**

```yaml
services:
  stirling-pdf:
    image: docker.stirlingpdf.com/stirlingtools/stirling-pdf:latest
    container_name: stirling-pdf
    ports:
      - "8080:8080"
    volumes:
      - ./stirling-data/configs:/configs
      - ./stirling-data/logs:/logs
      - ./stirling-data/customFiles:/customFiles
      - ./stirling-data/pipeline:/pipeline
      - ./stirling-data/storage:/storage
      - ./stirling-data/tessdata:/usr/share/tessdata
    mem_limit: 4g
    restart: unless-stopped
```

**Step 2: Start it.**

```bash
docker compose up -d
```

Open `http://<server-ip>:8080` and the setup wizard starts. On the first run you create the admin account. Restart the container when the wizard asks you to.

The six volumes keep your settings, logs, saved files, and OCR language data outside the container, so upgrades never touch your data. The container runs as UID and GID 1000 by default; set `PUID` and `PGID` environment variables if your host folders belong to a different user.

**Choosing an image tag.** Three tags are published, all built for amd64 and arm64:

| Tag | Memory | What is included |
|---|---|---|
| `latest` | 4 GB | Every tool except PDF to CBR. Tesseract, OCRmyPDF, Ghostscript, QPDF. |
| `latest-fat` | 6 GB+ | Everything in `latest` plus a bundled AI engine, off until you enable it |
| `latest-ultra-lite` | 2 GB | Core PDF tools and conversions. No OCR, no CJK fonts for Office conversion |

Start with `latest`. For a controlled upgrade path, pin a specific version tag such as `3.6.3` instead of `latest`, and move versions deliberately.

**Step 3: Put HTTPS in front of it.** A PDF server holding contracts should not be served over plain HTTP. The usual pattern in this blog series applies: run Caddy as a reverse proxy and let it obtain a certificate automatically.

```
pdf.yourcompany.com {
    reverse_proxy 127.0.0.1:8080
}
```

**Step 4: Turn on login.** By default the server runs without authentication, which is fine for a test and wrong for production. Set the environment variable `SECURITY_ENABLELOGIN=true` (or edit `/configs/settings.yml`), create your users, and then connect the OIDC single sign-on included on the free plan if you already run an identity provider such as authentik or Keycloak.

Updating is a two-command operation:

```bash
docker compose pull
docker compose up -d
```

Back up the `/configs` folder before a major upgrade. It holds `settings.yml`, the built-in database, and generated keys.

## Three Practical Workflows

**Accounts payable without the upload site.** Supplier invoices arrive as scanned PDFs in a shared folder. Stirling PDF's OCR tool turns them into searchable text, and its REST API lets an n8n workflow pull that text, extract the invoice number and total with Ollama, and push the result into ERPNext or Invoice Ninja. No invoice ever touches a third-party server.

**Contracts that leave the building clean.** Before sending a signed agreement to a counterparty, open it in the redact tool, choose Automatic, and add the patterns for account numbers and personal identifiers. Apply redactions, save, and send. The hidden text layer is gone, not hidden.

**The one-off task, done privately.** Merge five quotations into one file for a board pack, compress a 40 MB scan so it can be emailed, or convert a Word document to PDF. Each is a manual tool, so none of them consume credits. Staff stop hunting for a free website every time they need to rotate a page.

## Honest Trade-Offs

No tool in this series is right for everyone, and Stirling PDF has real limits.

- **It is not a word processor.** Stirling PDF edits PDFs; it does not replace Microsoft Word or LibreOffice for authoring documents. Treat it as the document-finishing layer, not the writing layer.
- **Java memory.** The recommended image wants about 4 GB of RAM. It runs fine on a modest virtual private server, but it is heavier than a typical static tool. Use `latest-ultra-lite` if you are memory constrained and can live without OCR.
- **Automation has a meter.** Manual tools are unlimited. Pipelines and API calls are not. If you plan to process thousands of documents a month automatically, budget for the Team plan or the Processor pay-as-you-go tier, and calculate the credits before you commit. One 60-page file costs three credits.
- **The free plan caps users at five.** A solo practice or a small back office fits. A 30-person firm will need the Team plan, which at $1 per user per month is still a rounding error compared to most PDF subscriptions.
- **Fast-moving releases.** Weekly releases are healthy for a project and inconvenient for an operator. Pin your version tag and upgrade on your schedule, not theirs.
- **It is not a full document management system.** Stirling PDF handles PDF operations, not versioning, retention policies, or audit trails on documents. Pair it with Paperless-ngx for organizing a document archive.

## How It Fits in a Self-Hosted Stack

Stirling PDF fills a specific gap in the stacks covered in this series. Paperless-ngx stores and indexes your documents. Documenso handles formal signatures with a tamper-evident audit trail. ERPNext or Invoice Ninja manages invoices. Stirling PDF is where a document goes when it needs to be merged, split, converted, compressed, OCR'd, or cleaned before it enters one of those systems, or before it leaves your company.

Because it exposes a REST API and an MCP server, n8n can call it as a step inside a larger workflow. A pipeline that reads an emailed PDF, extracts the text with Stirling's OCR, classifies it with Ollama, and files it in Paperless-ngx is a few hours of work, not a project.

## Getting Started

1. Provision a server or VM with at least 4 GB of free memory, or use an existing Docker host.
2. Copy the compose file above and start the container.
3. Run the setup wizard, create the admin account, and enable login.
4. Place Caddy in front of the service with a real hostname.
5. Pick one recurring task, such as compressing scanned invoices or redacting contracts, and move it to Stirling PDF for a week.
6. Only then look at automation and credits.

## Ready to Stop Renting Your PDF Tools?

At ARDOT Consulting, we help businesses replace subscription software with open source tools they own. Whether you want to deploy Stirling PDF, connect it to your document workflow, or build a complete self-hosted document stack with Paperless-ngx and n8n, we can handle the deployment and the integration.

[Contact us through the form on our homepage](/) to schedule a consultation. We will review what you currently pay for, recommend what to keep and what to replace, and set it up so your team can focus on the work.

*No per-seat fees on the free plan. No files on someone else's server. Just your documents, on your hardware.*
