---
layout: page
title: PersTurnBench
description: Personalized turn-level user conversation satisfaction evaluator and benchmark (arXiv 2026)
img: assets/img/publication_preview/PersTurnBench.png
importance: 2
category: work
related_publications: true
---

User satisfaction with conversational AI assistants is inherently personalized: the exact same response can delight one user while disappointing another depending on individual expectations, constraints, and interaction history. Existing automatic evaluation metrics mostly score generic response quality rather than user-specific, turn-level satisfaction.

**PersTurnBench** {% cite wang2026personalized %} provides an evaluator, benchmark, and open dataset for personalized turn-level conversation satisfaction:

- **Memory-Augmented Satisfaction Evaluator**: Combines compact user memories (extracted from user profiles and historical interactions) with score calibration to predict turn-level satisfaction scores and dissatisfaction rationales.
- **Fixed-State Replay Benchmark**: Evaluates and compares candidate generation models—including generic LLMs and memory-augmented personalized assistants—under controlled personalized conversation replay states.
- **Open Code & Data Release**: The code is available at [https://github.com/wzf2000/PersTurnBench](https://github.com/wzf2000/PersTurnBench), and the anonymized dataset is released on [Zenodo](https://zenodo.org/records/20391777).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/PersTurnBench.png" title="PersTurnBench Framework" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of the personalized turn-level satisfaction evaluator and PersTurnBench replay framework {% cite wang2026personalized %}.
</div>
