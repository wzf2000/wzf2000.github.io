---
layout: page
title: WP XP Core
description: Event-ledger experience points, configurable level curves, and bounded activity rewards for WordPress
img: assets/img/projects/wpxp_hero.svg
importance: 6
category: engineering
related_publications: false
mermaid:
  enabled: true
  zoomable: false
---

**WP XP Core** (v2.2.1) is a standalone WordPress plugin for building transparent, abuse-resistant user growth systems with an append-only event ledger, visually configurable 1–100 level curves, tasks, achievements, and bounded activity rewards—with zero dependency on legacy plugins such as myCRED.

- **GitHub Repository**: [https://github.com/wzf2000/wp-xp-core](https://github.com/wzf2000/wp-xp-core) · **Releases**: [v2.2.1 ZIP](https://github.com/wzf2000/wp-xp-core/releases)
- **Requirements**: WordPress 6.0+, PHP 8.0+ · **License**: GPL-2.0-or-later

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/wpxp_hero.svg" title="WP XP Core Banner" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    WP XP Core — reward site participation with an auditable experience ledger and configurable level curves.
</div>

---

### Event Ledger & Progression Flow

Every XP grant passes through eligibility, dwell-time/cap checks, and idempotent deduplication before appending to the ledger—ensuring duplicate requests never double-award points and balances remain auditable:

```mermaid
flowchart LR
    ACT["Site Activity (Check-in / Reading / Post / Comment / Milestones)"] --> GATE["Eligibility, Daily Cap & Idempotency Guard"]
    EXT["Trusted Extensions (bbPress / Server-Verified Games)"] --> GATE
    GATE --> LEDGER["Append-Only XP Event Ledger"]
    LEDGER --> CURVE["Configurable 1–100 Level Curve & Achievements"]
    CURVE --> UI["[reader_experience] Dashboard, Widgets & Leaderboards"]
```

---

### Default Experience Rules & Integrations

| Activity                                | Default Rule                                            |
| :-------------------------------------- | :------------------------------------------------------ |
| **Daily Check-in**                      | `+2 XP`, once per day                                   |
| **Valid Reading**                       | Minimum `15s` dwell time, `+1 XP`, up to `3` awards/day |
| **First Article Publication**           | `+20 XP` per published article                          |
| **Eligible Comment**                    | `+2 XP` per comment, up to `3` awards/day               |
| **Author View Milestones**              | `100 / 500 / 1,000` views → `+5 / +10 / +20 XP`         |
| **Author Like Milestones** _(optional)_ | `10 / 30 / 100` likes → `+5 / +10 / +20 XP`             |

Beyond built-in rules, **Settings → WP XP Core** includes tabs for **Ledger & Diagnostics** (filter events, reasoned manual adjustments/reversals, dry-run simulation without writes), **Tasks & Achievements** (one-time/daily/weekly/monthly tasks and badge honors), **Composable Private Widgets** (5 shortcodes/blocks for summary, tasks, achievements, notifications, and growth path), and optional **Trusted Integrations** (bbPress, server-verified game APIs, and `PageNest-Compatibility` notifications).

---

### Quick Start & Shortcode Usage

1. Download `wp-xp-core-<version>.zip` from [GitHub Releases](https://github.com/wzf2000/wp-xp-core/releases) and install via **Plugins → Add New → Upload Plugin**.
2. Open **Settings → WP XP Core** to review or tailor daily caps, author milestones, and 1–100 level thresholds (defaults work out of the box).
3. Create a WordPress page (e.g., _My Experience_), insert a **Shortcode** block with `[reader_experience]`, publish it, and bind it in plugin settings.
4. Optionally embed weekly or monthly net-XP leaderboards anywhere using shortcodes:

```text
[reader_experience]
[xp_leaderboard period="week" limit="10"]
[xp_leaderboard period="month" limit="10"]
```
