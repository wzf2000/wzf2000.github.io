---
layout: page
title: PageNest Gallery
description: "Self-hosted PHP 8.2 + SQLite image & media gallery (Zero-Build Native ESM) · Live at img.wzf2000.top"
img: assets/img/projects/pagenest_gallery_hero.svg
importance: 2
category: engineering
related_publications: false
mermaid:
  enabled: true
  zoomable: false
---

**PageNest Gallery** is a lightweight, private-by-default self-hosted image host and media gallery built with pure **PHP 8.2**, **SQLite**, and **zero-build native ES modules**—requiring neither Composer nor a frontend bundler. Every media read enforces item- and album-level ACLs before issuing short-lived signed URLs to private object storage.

- **Live Production Site**: [https://img.wzf2000.top](https://img.wzf2000.top)
- **GitHub Repository**: [https://github.com/wzf2000/pagenest-gallery](https://github.com/wzf2000/pagenest-gallery)
- **API & Deployment Docs**: [`API-CONTRACT.md`](https://github.com/wzf2000/pagenest-gallery/blob/main/docs/API-CONTRACT.md) · [`DEPLOYMENT.md`](https://github.com/wzf2000/pagenest-gallery/blob/main/docs/DEPLOYMENT.md)

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_gallery_hero.svg" title="PageNest Gallery" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    PageNest Gallery — zero-build PHP 8.2 + SQLite image & media gallery, live at <a href="https://img.wzf2000.top">img.wzf2000.top</a>.
</div>

---

### Private-by-Default Security & Delivery Architecture

Only `public/` is exposed as the web root; SQLite databases, encryption keys, and raw media stay outside `public/`. Every `/media/:id/:variant` request verifies both image and ancestor album visibility before redirecting to a short-lived signed object URL (`60s` default) or serving a responsive WebP preview tier:

```mermaid
flowchart LR
    C["Client / Upload Widget / ShareX"] --> P["PHP 8.2 Router (public/)"]
    P --> ACL["Item & Ancestor Album ACL + Rate Limit"]
    ACL --> DB["SQLite (var/, outside public/)"]
    ACL --> SIGN["Short-Lived Signed Redirect (60s GET/HEAD)"]
    SIGN --> OBJ["Private Storage (Local / S3 / Aliyun OSS)"]
    OBJ --> WEBP["4-Tier Responsive WebP (320 / 480 / 768 / 1024)"]
```

---

### Feature Matrix

| Area                                        | Capabilities                                                                                                                                                                                                                                                                                                        |
| :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Gallery, Lightbox & 360° Viewer**         | Responsive 6/5/4/3/1-column square & natural aspect walls; 24-item SQL-indexed pagination; instant search across images, albums, and users; native `<dialog>` in-place lightbox preserving DOM/scroll/focus; built-in **360° equirectangular panorama viewer**.                                                     |
| **Multi-Mode Uploads & Media Intelligence** | Drag-and-drop, clipboard paste, resumable chunked uploads (`/api/uploads`), SSRF-guarded remote URL ingestion (`/api/images/from-url`), embeddable `/upload-plugin` widget, and classic `/api/1/upload` + ShareX export; EXIF privacy stripping, owner deduplication, expiration, and `ffmpeg` video poster frames. |
| **Accounts, Albums & Moderation**           | Private site login gate with unlisted album link exceptions; nested & password-protected albums; Argon2id passwords, GitHub OAuth, TOTP 2FA with recovery codes, Bearer API keys; moderation queue, CIDR allow/deny rules, and Turnstile/hCaptcha/reCAPTCHA v3 support.                                             |
| **Private Object Storage & Atomic Ops**     | Supports Local disk, S3-compatible buckets, and Aliyun OSS with persistent cleanup queues, custom media CDN origins (`APP_MEDIA_ORIGINS`), content-hashed static builds (`bin/build-assets.php`), and atomic `releases/<version>` + `current` symlink deployments.                                                  |

---

### Quick Start & API Usage

#### 1. Local Development Server (Zero Composer / Zero Bundler)

```bash
git clone https://github.com/wzf2000/pagenest-gallery.git
cd pagenest-gallery

# Start built-in dev server on http://127.0.0.1:18762 (ephemeral state in ./var/)
./bin/serve

# Or override branding and home mode via environment variables
APP_VAR_DIR=/tmp/gallery-sandbox \
APP_PORT=18764 \
APP_SITE_PRIVATE=0 \
APP_HOME_MODE=split \
APP_SITE_NAME="My Gallery" \
./bin/serve
```

#### 2. Programmatic Upload via Bearer API Key (`/api/1/upload` or `/api/images`)

```bash
# Classic v1 upload endpoint (ShareX-compatible)
curl -X POST "https://img.wzf2000.top/api/1/upload" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "source=@./photo.png" \
  -F "format=json"
```
