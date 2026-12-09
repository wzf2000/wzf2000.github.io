---
layout: page
title: PageNest Gallery
description: "Self-hosted PHP 8.2 + SQLite image & media gallery (Zero-Build Native ESM) · Live at img.wzf2000.top"
img: assets/img/projects/pagenest_gallery_hero.svg
importance: 2
category: engineering
related_publications: false
---

**PageNest Gallery** is a lightweight, private-by-default self-hosted image host and media gallery built with pure **PHP 8.2**, **SQLite**, and **zero-build native ES modules**—requiring neither Composer nor a frontend bundler.

- **Live Production Site**: [https://img.wzf2000.top](https://img.wzf2000.top)
- **GitHub Repository**: [https://github.com/wzf2000/pagenest-gallery](https://github.com/wzf2000/pagenest-gallery)

### Key Features

- **Photo-First Wall, Lightbox & 360° Viewer**: Responsive multi-column square and natural aspect image walls, SQL-indexed pagination, instant search, an in-place native `<dialog>` lightbox preserving scroll and keyboard focus, and an interactive 360° equirectangular panorama viewer.
- **Multi-Mode Uploads & Media Intelligence**: Supports drag-and-drop, clipboard paste, resumable chunked uploads, SSRF-guarded remote URL ingestion, embeddable upload widgets, and classic `/api/1/upload` + ShareX integration—alongside EXIF privacy stripping, owner deduplication, expiration controls, and `ffmpeg`/`ffprobe` video poster extraction.
- **Private-by-Default Security & Access Control**: Keeps SQLite databases, keys, and credentials outside `public/`; supports private site gates with unlisted album exceptions, nested & password-protected albums, Argon2id accounts, GitHub OAuth, TOTP 2FA with recovery codes, Bearer API keys, moderation queues, and rate limits.
- **Private Object Storage & Atomic Releases**: Works with local storage, S3-compatible buckets, and Aliyun OSS via ACL-gated short-lived signed redirects (`GET`/`HEAD`) and 4-tier responsive WebP previews (`320 / 480 / 768 / 1024`), deployed with atomic `releases/<version>` + `current` symlinks.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_gallery_hero.svg" title="PageNest Gallery" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    PageNest Gallery — lightweight self-hosted image & media gallery, live at <a href="https://img.wzf2000.top">img.wzf2000.top</a>.
</div>
