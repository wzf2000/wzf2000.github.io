---
layout: page
title: WP XP Core
description: Event-ledger experience points, configurable level curves, and bounded activity rewards for WordPress
img: assets/img/projects/wpxp_hero.svg
importance: 6
category: engineering
related_publications: false
---

**WP XP Core** is a standalone WordPress plugin for building transparent, abuse-resistant user growth systems with an append-only event ledger, configurable level progression, and bounded activity rewards—with zero dependency on legacy plugins such as myCRED.

### Key Features

- **Auditable Event Ledger & Idempotency**: Records every XP grant in a dedicated event ledger with deduplication and per-day caps so repeated requests never double-award points.
- **Configurable Daily & Author Rewards**: Supports daily check-ins, dwell-time-verified article reading, post publishing, qualified commenting, and customizable author view/like milestones directly from the admin panel.
- **Custom 1–100 Level Curves**: Lets site administrators edit level thresholds visually without writing code, while giving logged-in members a clean `[reader_experience]` dashboard showing current XP, level progress, check-in status, and private activity history.
- **Extensible Trusted Integrations**: Optionally connects with trusted external activities and companion plugins (such as `PageNest-Compatibility`) while keeping core XP accounting completely standalone.

Source code and documentation are available at [https://github.com/wzf2000/wp-xp-core](https://github.com/wzf2000/wp-xp-core).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/wpxp_hero.svg" title="WP XP Core Banner" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    WP XP Core: auditable experience ledger and configurable progression for WordPress communities.
</div>
