---
layout: page
title: PageNest Drive
description: "Self-hosted modern file & knowledge workbench (Go + React) · Live at pan.wzf2000.top"
img: assets/img/projects/pagenest_drive_hero.png
importance: 1
category: engineering
related_publications: false
---

**PageNest Drive** is a lightweight, single-binary self-hosted cloud drive and reading workbench built with **Go** and **React**—crafted with editorial typography, keyboard-first ergonomics, zero commercial paywall stubs, and production-grade operations tooling.

- **Live Production Site**: [https://pan.wzf2000.top](https://pan.wzf2000.top)
- **GitHub Repository**: [https://github.com/wzf2000/pagenest-drive](https://github.com/wzf2000/pagenest-drive)

### Key Features

- **Editorial Workspace & Reading Ergonomics**: Features warm-paper light mode (`#F7F6F2`) and low-fatigue dark mode, a global `⌘K` Command Palette, resizable Split Inspector (EXIF, SHA-256, active shares, versions), `Space` Quick Look, clipboard paste uploads, and integrated Markdown, PDF, and EPUB readers with outline extraction and reading progress persistence.
- **Collaboration, Collection & Share Delivery**: Supports write-only **File Requests (Dropboxes)** (`/collect/:token`), role-isolated **Shared Spaces** (`viewer` / `editor` / `manager`), **Share Delivery v2** (Default / Gallery / Reading modes, dynamic SVG watermarks, burn-after-reading, and access analytics), restricted shares, and HMAC-SHA256 signed **Webhooks** with SSRF protection.
- **Zero-Dependency Full-Text Search & Smart Views**: Embeds SQLite FTS5 and MariaDB/MySQL InnoDB `FULLTEXT` indexing with pure-Go Markdown, code/text, and PDF text-layer extractors—requiring no external search daemon—paired with dynamic **Smart Views**.
- **Single-Binary Production Ops & Open CLI**: Ships as one Go binary with embedded SPA, OIDC SSO, fine-grained Personal Access Tokens (PATs), Prometheus `/metrics`, Docker/GHCR images, and a dedicated open-source developer CLI.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_drive_hero.png" title="PageNest Drive" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    PageNest Drive — self-hosted file and knowledge workbench, live at <a href="https://pan.wzf2000.top">pan.wzf2000.top</a>.
</div>
