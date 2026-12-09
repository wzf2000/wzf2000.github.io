---
layout: page
title: PageNest Drive
description: "Self-hosted modern file & knowledge workbench (Go + React) · Live at pan.wzf2000.top"
img: assets/img/projects/pagenest_drive_hero.png
importance: 1
category: engineering
related_publications: false
mermaid:
  enabled: true
  zoomable: false
---

**PageNest Drive** is a lightweight, single-binary self-hosted cloud drive and reading workbench built with **Go** and **React** (derived from Cloudreve 4.3.0 GPLv3 community edition with zero commercial paywall stubs). It transforms a traditional file list into a calm, keyboard-first **file and knowledge workspace** with embedded full-text search, collaboration spaces, share delivery modes, and production operations tooling.

- **Live Production Site**: [https://pan.wzf2000.top](https://pan.wzf2000.top)
- **GitHub Repository**: [https://github.com/wzf2000/pagenest-drive](https://github.com/wzf2000/pagenest-drive)
- **Developer CLI Docs**: [`docs/CLI.md`](https://github.com/wzf2000/pagenest-drive/blob/main/docs/CLI.md) · **License**: GPL-3.0-only

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_drive_hero.png" title="PageNest Drive" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    PageNest Drive — self-hosted editorial file & knowledge workbench, running live at <a href="https://pan.wzf2000.top">pan.wzf2000.top</a>.
</div>

---

### Architecture & Workflow Overview

Everything—embedded React SPA, SQLite FTS5 / MariaDB `FULLTEXT` search, streaming ZIP, OIDC SSO, Webhooks, and Prometheus `/metrics`—ships inside a **single CGO-free Go binary** with zero external search daemons:

```mermaid
flowchart LR
    U["Browser SPA (Editorial UI, ⌘K, Quick Look)"] --> API["Single Go Binary (:5212)"]
    CLI["pagenest-cli (Scoped Fine-Grained PAT)"] --> API
    EXT["External Submitters (/collect/:token)"] --> API
    API --> DB["SQLite WAL + FTS5 / MariaDB FULLTEXT"]
    API --> ST["Storage Backends (Local / S3 / OSS + Dedup)"]
    API --> WH["HMAC-SHA256 Webhooks & Prometheus /metrics"]
```

---

### Feature Matrix

| Area                                  | Capabilities                                                                                                                                                                                                                                                                                                                                                       |
| :------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Editorial Workspace & Reading**     | Warm-paper light (`#F7F6F2`) & slate-pine dark (`#141816`) themes; global `⌘K` Command Palette; resizable **Split Inspector** (preview, EXIF, SHA-256, active shares, versions); `Space` Quick Look; global clipboard paste upload (`Cmd/Ctrl+V`); integrated **Markdown, PDF, and EPUB readers** with outline extraction and reading progress persistence.        |
| **Collaboration & Share Delivery v2** | Write-only **File Requests (Dropboxes)** (`/collect/:token` with expiry, password, and extension/size limits); role-isolated **Shared Spaces** (`viewer` / `editor` / `manager`); **Default / Gallery / Reading** share delivery modes with tiled SVG dynamic watermarks, burn-after-reading, and access analytics; HMAC-SHA256 **Webhooks** with SSRF protection. |
| **Zero-Dependency Search & Dedup**    | Built-in `SearchProvider` powered by SQLite FTS5 / InnoDB `FULLTEXT` (with CJK fallback) plus pure-Go Markdown, text/code, and PDF text-layer extractors; reusable **Smart Views**; SHA-256 deduplication and duplicate cleaner.                                                                                                                                   |
| **Security, Ops & Open CLI**          | Native OIDC SSO, audit logs, storage scrub, Prometheus `/metrics`, and **Fine-Grained PATs** (`pn_pat_*`) strictly scoped by virtual directory prefix (`path_prefix`) and least-privilege scopes (`files:*`, `shares:*`, `spaces:*`, `search:read`, `requests:write`).                                                                                             |

---

### Quick Start & CLI Usage

#### 1. Deploy with Docker Compose or Single Binary

```bash
# Option A: Docker Compose (multi-arch GHCR image)
curl -O https://raw.githubusercontent.com/wzf2000/pagenest-drive/main/docker-compose.yml
docker compose up -d

# Option B: Prebuilt single binary (zero-config SQLite + FTS5 on :5212)
tar -xzf pagenest-drive_v1.0.0_linux_amd64.tar.gz
./pagenest-drive
```

#### 2. Scriptable File Sync & Sharing with `pagenest-cli`

Create a directory-scoped token in **Settings → Access Tokens**, then automate uploads, syncs, and reading-mode shares from the terminal:

```bash
# Build pure-Go stdlib CLI
go build -mod=readonly -o pagenest-cli ./cmd/pagenest-cli

# Authenticate against your instance (e.g., https://pan.wzf2000.top)
pagenest-cli login --url https://pan.wzf2000.top --token pn_pat_xxxxxxxx_...
pagenest-cli whoami

# Preview directory sync and create an expiring reading-mode share
pagenest-cli sync ./notes /docs/notes --dry-run
pagenest-cli share /docs/notes/guide.md --mode reading --expires 7d
```
