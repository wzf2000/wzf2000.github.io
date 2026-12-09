---
layout: page
title: MarkBridge
description: Bidirectional Markdown and WordPress Gutenberg block editor bridge with paired revisions and MathJax
img: assets/img/projects/markbridge_hero.svg
importance: 4
category: engineering
related_publications: false
mermaid:
  enabled: true
  zoomable: false
---

**MarkBridge** (v3.13.0) unifies Markdown authoring and WordPress Gutenberg visual editing inside one safe, round-trip workflow. Instead of letting Markdown sources and Gutenberg blocks drift into separate versions, MarkBridge converts between them, shows explicit diffs and previews, and saves both formats together as paired revisions.

- **GitHub Repository**: [https://github.com/wzf2000/MarkBridge](https://github.com/wzf2000/MarkBridge) · **Documentation**: [Wiki](https://github.com/wzf2000/MarkBridge/wiki)
- **Requirements**: WordPress 7.1, PHP 8.2+ · **License**: GPL-3.0-or-later

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/markbridge_hero.svg" title="MarkBridge Banner" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    MarkBridge — write in Markdown, refine in Gutenberg blocks, and keep both representations in sync.
</div>

---

### Bidirectional Editing Workflow

Unsupported constructs are flagged explicitly before saving—preventing silent formatting loss or accidental overwrites:

```mermaid
flowchart LR
    M["Markdown Source (.md / ZIP)"] <-->|"Convert & Validate"| B["WordPress Gutenberg Blocks"]
    M --> P["Diff & Live Preview"]
    B --> P
    P --> S["Confirmed Save"]
    S --> R["Paired Content & Synchronized Revisions"]
```

---

### Visual Walkthrough

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/markbridge_import.png" title="MarkBridge Markdown Import Dialog" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/markbridge_preview.png" title="MarkBridge Diff and Live Preview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Importing Markdown/image archives (left) and inspecting live conversion previews before committing changes (right).
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/markbridge_blocks.png" title="MarkBridge Gutenberg Block Sync" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/markbridge_math.png" title="MarkBridge Self-Hosted MathJax Rendering" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Seamless Gutenberg block representation after conversion (left) and self-hosted inline/display MathJax equation rendering (right).
</div>

---

### Key Capabilities

- **Paired Revisions & Safe Recovery**: Import `.md` or image ZIP archives, switch freely between Markdown and blocks, review diffs before saving, and rely on paired server-side backups plus opt-in local draft recovery and three-way merge.
- **Self-Hosted MathJax & Semantic Formula Reading**: Supports inline/display TeX and aligned blocks while preserving literal `$` inside code spans; readers can click or use keyboard shortcuts to zoom equations and copy raw TeX.
- **Technical Writing & Teaching Blocks**: Supports complex HTML tables (`<caption>`, `<thead>`, `<tfoot>`, `rowspan`/`colspan`), collapsible blocks, tabbed/line-linked code blocks, static `code-runner` models (JavaScript, Python, C++), curated **Collections** with immutable snapshot downloads, and Markdown comments.
- **File-Backed Workflows & Bounded Assets**: Connects trusted file-backed posts with permission- and version-checked writeback, versioned component catalogs, and same-origin bounded asset loading.

---

### Quick Start

1. Install the MarkBridge release ZIP via **WordPress Admin → Plugins → Add New → Upload Plugin** and activate it.
2. Open any post in the WordPress editor and launch **MarkBridge** from the editor toolbar to write Markdown, import a `.md` / image ZIP bundle, or extract Markdown from existing blocks.
3. Inspect the side-by-side preview and conversion diagnostics, then click **Apply / Save** to persist both Markdown and Gutenberg blocks as a synchronized revision pair.
