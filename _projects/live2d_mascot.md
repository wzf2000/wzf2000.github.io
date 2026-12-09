---
layout: page
title: WordPress Live2D Mascot
description: Switchable, interactive, reading-aware Live2D mascot plugin for WordPress
img: assets/img/projects/live2d_hero.svg
importance: 5
category: engineering
related_publications: false
---

**WordPress Live2D Mascot** (v3.13.5) lets WordPress site owners host user-supplied Cubism Live2D characters with interactive motions, favorites, and customizable canvas positioning—while automatically yielding screen space during focused reading and maintaining strict third-party asset licensing boundaries.

- **GitHub Repository**: [https://github.com/wzf2000/wordpress-live2d-mascot](https://github.com/wzf2000/wordpress-live2d-mascot) · **Releases**: [v3.13.5 ZIP](https://github.com/wzf2000/wordpress-live2d-mascot/releases)
- **Requirements**: PHP 8.2+, `ZipArchive`, writable `uploads/` (GD optional for thumbnails)

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/live2d_hero.svg" title="WordPress Live2D Mascot Showcase" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Character preview and interactive mascot showcase (models are supplied separately by site administrators).
</div>

---

### Reading-Aware Interaction Lifecycle

The plugin follows a consent-first, reading-aware workflow: administrators import licensed runtime and model packages, visitors opt in to display and preview characters, and the mascot automatically pauses/hides when dialogs, comment panels, or immersive reading chapters open:

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/live2d_flow.svg" title="Reading-Aware Interaction Flow" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    End-to-end lifecycle: licensed asset import → visitor consent → preview & switch → automatic pause during focused reading.
</div>

---

### Feature Highlights

| Experience                             | Details                                                                                                                                                                                                                                             |
| :------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Character Discovery & Favorites**    | Search, preview-before-switch, local favorites, random favorite selection, recent character history, and per-character pinned quick actions (up to 3 shortcuts stored locally).                                                                     |
| **Canvas Positioning & Accessibility** | Drag via off-canvas handle, snap to left/right screen edges or place freely, resize, and move/reset via keyboard; graceful failure diagnostics with one-click texture reload and fallback recovery.                                                 |
| **Reading-Aware Auto-Hide & Themes**   | Adapts to standalone WordPress and PageNest light/dark themes; automatically collapses during PageNest reading chapters, dialogs, comment drawers, and compact landscape viewports.                                                                 |
| **Performance & Admin Lifecycle**      | Externalizes static character catalogs to content-hashed `uploads/wzf-mascot/catalog-*.json` files (with automatic inline fallback); provides versioned same-ID updates, rollback, recycle bin, storage quotas, and opt-in account preference sync. |

---

### 4-Step Setup Guide

1. **Install Plugin**: Download `wordpress-live2d-mascot-<version>.zip` from [Releases](https://github.com/wzf2000/wordpress-live2d-mascot/releases) and upload via **WordPress Admin → Plugins → Add New**.
2. **Import Cubism Core**: Open **Settings → Live2D Mascot**, obtain the official **Live2D Web 5 R5 Core** (`live2dcubismcore.min.js`) from the Live2D SDK site, upload it, and confirm usage rights (verified against a fixed release checksum).
3. **Import Character Models**: Package a single Cubism `model3` runtime ZIP from official samples or your own licensed models, then import it with ID, name, attribution, and source metadata.
4. **Verify on Frontend**: Click **Show Mascot → Accept & Display**, test character preview and quick actions, and optionally configure default edge-snapping or mobile opt-in rules.
