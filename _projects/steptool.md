---
layout: page
title: StepTool
description: Enhancing multi-step tool usage in LLMs via step-grained reinforcement learning (CIKM 2025)
img: assets/img/publication_preview/StepTool.png
importance: 5
category: work
related_publications: true
---

Conventional supervised fine-tuning (SFT) approaches treat LLM tool learning as static text imitation over expert trajectories, overlooking the sequential decision-making dynamics required in multi-step tool interactions.

**StepTool** {% cite yu2025steptool %} formulates multi-step tool usage as a Markov Decision Process and introduces a step-grained reinforcement learning framework:

- **Step-Grained Reward Shaping**: Assigns fine-grained intermediate rewards to each tool-calling step based on invocation correctness and contribution toward final task completion.
- **Step-Grained Policy Optimization**: Applies step-level policy gradient optimization (PPO) across multi-step tool trajectories so LLMs learn effective planning and discover better tool-use strategies.

The source code and training pipeline are publicly available at [https://github.com/yuyq18/StepTool](https://github.com/yuyq18/StepTool).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/StepTool.png" title="StepTool Framework" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of the StepTool step-grained reinforcement learning framework {% cite yu2025steptool %}.
</div>
