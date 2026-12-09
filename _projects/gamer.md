---
layout: page
title: GAMER
description: Generative temporal-hierarchical behavior modeling for sequential recommendation (AAAI 2027)
img: assets/img/publication_preview/GAMER.png
importance: 1
category: work
related_publications: true
---

Industrial recommender systems record rich multi-behavior user histories (such as plays, clicks, likes, and conversions), yet the **core behavior** (e.g., purchases or ad conversions) is typically very sparse. Training solely on core behaviors produces overly short sequences, whereas mixing all shallow auxiliary behaviors can dilute the primary recommendation objective.

In **GAMER** {% cite wang2027understanding %}, we propose a generative pretraining framework over temporal-hierarchical behavior sequences:

- **Consolidated Chain States**: Collapses each local user-item interaction chain into its deepest observed behavior state while preserving chronological order.
- **Temporal-Hierarchical Attention (T-Hier Attention)**: Conditions causal sequence modeling on behavior hierarchy levels so the backbone leverages dense auxiliary interactions while prioritizing core behaviors.
- **Sequence Augmentation & ShortVideoAD Benchmark**: Introduces multi-level sequence augmentation and open-sources **ShortVideoAD**, a sessionized short-video advertising dataset with explicit behavior hierarchies and semantic IDs.

The source code and dataset instructions are publicly available at [https://github.com/wzf2000/GAMER](https://github.com/wzf2000/GAMER).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/GAMER.png" title="GAMER Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The overall architecture of GAMER {% cite wang2027understanding %}.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/GAMER_motivation.png" title="Temporal-Hierarchical Behavior Map" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Motivation: temporal-hierarchical user behavior modeling in multi-behavior sequential recommendation.
</div>
