---
layout: page
title: StepTool
description: Enhancing multi-step tool usage in LLMs via step-grained reinforcement learning (CIKM 2025)
img: assets/img/publication_preview/StepTool.png
importance: 5
category: research
related_publications: true
---

Conventional supervised fine-tuning (SFT) treats LLM tool learning as static text imitation over expert trajectories, overlooking the sequential decision-making dynamics of multi-step API interaction—where even a single intermediate formatting or planning mistake derails final task completion.

**StepTool** {% cite yu2025steptool %} formulates multi-step tool usage as a Markov Decision Process (MDP) and introduces a **step-grained reinforcement learning framework** that provides direct learning signals to every intermediate tool invocation.

- **Paper (CIKM 2025)**: [ACM PDF](https://dl.acm.org/doi/pdf/10.1145/3746252.3761391) · [arXiv:2410.07745](https://arxiv.org/abs/2410.07745)
- **GitHub Repository**: [https://github.com/yuyq18/StepTool](https://github.com/yuyq18/StepTool)

---

### Motivation, Framework & Case Study

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/steptool_motivation.png" title="StepTool Motivation" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Motivation: why sparse trajectory-level rewards and static SFT imitation fall short in multi-step tool learning compared with step-grained reinforcement learning.
</div>

- **Step-Grained Reward Shaping**: Evaluates each intermediate tool call along two axes—**invocation success** (syntax/format/execution validity) and **contribution toward the final answer**—combining rule-based checks and model-based process reward scoring.
- **Step-Grained Policy Optimization (PPO)**: Optimizes the LLM policy at step granularity (`StepPPOTrainer`) across multi-step trajectories, enabling open-source backbones (`ToolLLaMA`, `Qwen2`, `Llama-3.1`) to discover stronger, more reliable tool-use strategies rather than merely mimicking static trajectories.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/StepTool.png" title="StepTool Method Overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of the StepTool step-grained reinforcement learning framework {% cite yu2025steptool %}.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/steptool_case.png" title="StepTool Multi-Step Case Study" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Case study illustrating improved multi-step tool planning and recovery after step-grained RL optimization.
</div>

---

### Quick Start: Step-Grained PPO Training

```bash
git clone https://github.com/yuyq18/StepTool.git && cd StepTool
conda create -n steptool python=3.10 && conda activate steptool
pip install -r requirements.txt

# Configure backbone (toollama / qwen2 / llama3-1) in config/${MODEL_TYPE}/StepTool_ppo.json
# Step-grained PPO training & StableToolBench evaluation scripts are under scripts/ & scripts_eval/
bash scripts/train_ppo.sh
```
