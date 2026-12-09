---
layout: page
title: MarkBridge
description: Bidirectional Markdown and WordPress Gutenberg block editor bridge with paired revisions and MathJax
img: assets/img/projects/markbridge_hero.svg
importance: 2
category: engineering
related_publications: false
---

**MarkBridge** brings Markdown authoring and WordPress Gutenberg visual editing into a single synchronized workflow: convert between formats, inspect diffs and live previews, and save both representations together so neither source drifts out of sync.

### Key Features

- **Safe Bidirectional Conversion & Paired Revisions**: Import `.md` files or image ZIPs, edit in Markdown, or derive Markdown from existing Gutenberg blocks. Both Markdown and block content are saved and restored in pairs, with explicit warnings for unsupported constructs and optional three-way merge.
- **Self-Hosted MathJax & Semantic Formula Reading**: Renders inline and display LaTeX equations with self-hosted MathJax while preserving literal `$` inside code blocks; supports interactive formula zoom and one-click TeX copying.
- **Technical & Teaching Components**: Supports complex merged-cell HTML tables, collapsible sections, tabbed/highlighted code blocks with line links, static `code-runner` blocks (JavaScript, Python, C++), curated collections with immutable snapshot exports, and Markdown comments.
- **File-Backed Workflows & Bounded Assets**: Supports trusted source-file binding with permission/version-checked writeback and bounded same-origin asset loading for fast page loads.

Source code and documentation are available at [https://github.com/wzf2000/MarkBridge](https://github.com/wzf2000/MarkBridge).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/markbridge_hero.svg" title="MarkBridge Banner" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    MarkBridge: write in Markdown, refine in Gutenberg, and keep both representations synchronized.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/markbridge_preview.png" title="MarkBridge Editor Preview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Side-by-side Markdown conversion and preview workflow inside WordPress.
</div>
