---
layout: page
title: WordPress Live2D Mascot
description: Switchable, interactive, reading-aware Live2D mascot plugin for WordPress
img: assets/img/projects/live2d_hero.svg
importance: 5
category: engineering
related_publications: false
---

**WordPress Live2D Mascot** brings user-supplied Cubism Live2D characters to WordPress with rich interactive controls while respecting reading focus and asset licensing boundaries.

### Key Features

- **Character Switching & Interactive Controls**: Visitors can preview, switch, search, and favorite characters, trigger motions, expressions, and custom quick actions, drag or snap the canvas to screen edges, and adjust size via mouse or keyboard.
- **Reading-Aware Behavior**: Automatically pauses and hides the mascot and floating controls when readers open dialogs, comment panels, or immersive reading chapters so it never obstructs long-form content.
- **Voluntary Preference Sync & Performance**: Persists preferences locally by default with opt-in account sync and conflict resolution; externalizes static character catalogs to content-hashed JSON files to keep inline HTML lean and cacheable.
- **Clean Licensing & Admin Lifecycle**: Ships without bundled Cubism Core or third-party models; provides structured admin import, same-ID updates, version rollback, recycle bin, storage reports, and local diagnostics.

Source code and releases are available at [https://github.com/wzf2000/wordpress-live2d-mascot](https://github.com/wzf2000/wordpress-live2d-mascot).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/live2d_hero.svg" title="WordPress Live2D Mascot Showcase" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    WordPress Live2D Mascot character preview and interactive widget showcase.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/live2d_flow.svg" title="Reading-Aware Interaction Flow" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Consent-first display and reading-aware interaction lifecycle.
</div>
