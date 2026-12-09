---
layout: page
title: PageNest
description: A reading-focused standalone WordPress theme for technical notes, topics, and long-form writing
img: assets/img/projects/pagenest_home.png
importance: 3
category: engineering
related_publications: false
---

**PageNest** is an independent, reading-focused WordPress theme (v1.8.7) crafted for technical notes, structured topics, and long-form writing. It requires no parent theme and imports no unwanted demo clutter—bringing homepage curation, collapsible hierarchical outlines, and reader-side typography controls into a restrained, distraction-free interface.

- **GitHub Repository**: [https://github.com/wzf2000/PageNest](https://github.com/wzf2000/PageNest) · **Releases**: [`pagenest-*.zip`](https://github.com/wzf2000/PageNest/releases)
- **Optional Companion Plugin**: [PageNest-Compatibility](https://github.com/wzf2000/PageNest-Compatibility) (series navigation, comment notifications, Markdown & math compatibility)
- **Requirements**: WordPress 6.0+, PHP 8.0+ · **License**: GPL-2.0-or-later

---

### Interface Showcase

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_home.png" title="PageNest Homepage Preview" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_topic.png" title="PageNest Topic Overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Structured homepage curation (left) and topic overview page organizing multi-article series (right).
</div>

<div class="row">
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_reading_light.png" title="PageNest Light Reading View" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_reading.png" title="PageNest Dark Reading View" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-2 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pagenest_mobile.png" title="PageNest Mobile Dark Mode" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Long-form reading views in light mode (left), dark mode with collapsible hierarchical Table of Contents (center), and responsive mobile dark mode (right).
</div>

---

### Core Features & Architecture

- **Curated Homepage & Topics**: Configure hero introductions, curated topics, author highlights, and featured posts in card or compact list layouts via the native WordPress Customizer; unconfigured sections collapse cleanly.
- **Hierarchical Reading Navigation**: Tracks current section progress in a collapsible multi-level Table of Contents (auto-collapsed on mobile) and displays unified series navigation when paired with `PageNest-Compatibility`.
- **Reader Ergonomics & Color Presets**: Supports site-wide light, dark, and system themes, per-page layout presets (article / topic / tool), and reader-controlled font size, measure width, and warm-paper/dark reading palettes (persisted locally, with opt-in account sync via a versioned page protocol).
- **Consistent Editor Fidelity**: Centralizes color, font-size, line-height, and spacing tokens so the WordPress Gutenberg editor mirrors published typography.

| Component                  | Primary Responsibility                                                                                                                   | Required? |
| :------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- | :-------: |
| **PageNest Theme**         | Standalone templates (home, topics, articles, search, archives, 404, comments), hierarchical TOC, light/dark/warm-paper reading settings |    Yes    |
| **PageNest-Compatibility** | Unified series relationships, comment notifications, Markdown & math rendering bridge, opt-in cross-device preference sync               | Optional  |

---

### Installation & Quick Start

1. Download the release package `pagenest-<version>.zip` from [GitHub Releases](https://github.com/wzf2000/PageNest/releases) (use the release ZIP rather than GitHub's raw source archive).
2. In WordPress admin, navigate to **Appearance → Themes → Add New → Upload Theme**, upload the ZIP, and click **Activate**.
3. Assign your primary menu under **Appearance → Menus** and set site title/logo under **Site Identity**.
4. Open **Appearance → PageNest** to configure homepage sections, topics, layout presets, and typography tokens in the live Customizer preview, then publish.
