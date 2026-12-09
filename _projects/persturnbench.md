---
layout: page
title: PersTurnBench
description: Personalized turn-level user conversation satisfaction evaluator and benchmark (arXiv 2026)
img: assets/img/publication_preview/PersTurnBench.png
importance: 2
category: research
related_publications: true
---

User satisfaction with conversational AI assistants is inherently personalized: the exact same response can delight one user while disappointing another depending on individual expectations, constraints, and interaction history. Conventional automatic evaluation metrics score generic response quality rather than user-specific, turn-level satisfaction.

**PersTurnBench** {% cite wang2026personalized %} provides a verified personalized satisfaction evaluator, a controlled fixed-state replay benchmark, and an open anonymized multi-user conversation dataset.

- **Paper (arXiv)**: [arXiv:2605.29711](https://arxiv.org/abs/2605.29711)
- **GitHub Repository**: [https://github.com/wzf2000/PersTurnBench](https://github.com/wzf2000/PersTurnBench)
- **Dataset Release (Zenodo)**: [zenodo.org/records/20391777](https://zenodo.org/records/20391777)

---

### Framework & Benchmark Highlights

- **Memory-Augmented Turn-Level Evaluator**: Builds compact, structured user memories—capturing individual score distributions, comparative satisfaction thresholds, and personal constraints from profiles and historical dialogues—and pairs them with target-turn context to predict turn-level satisfaction scores and dissatisfaction rationales.
- **Reference-CDF Score Calibration**: Applies post-hoc score calibration so predicted satisfaction scores remain comparable and well-calibrated across users and candidate models.
- **Fixed-State Replay Benchmark**: Evaluates and compares generic LLMs against memory-augmented personalized assistants under identical conversation replay states, eliminating the need for fresh human annotations for every new candidate model.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/PersTurnBench.png" title="PersTurnBench Framework" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of the memory-augmented turn-level satisfaction evaluator and the PersTurnBench fixed-state replay benchmark {% cite wang2026personalized %}.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/persturnbench_results.png" title="PersTurnBench Pairwise Comparison" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Pairwise model comparison on PersTurnBench under fixed personalized conversation replay prefixes.
</div>

---

### Repository Layout & Quick Start

The repository organizes data loaders, user memory construction, evaluator inference, baselines (generic LLM-as-a-judge, history retrieval, SPUR-style evaluation), and replay pipelines under `detection/`:

```bash
# 1. Clone repo and unpack the anonymized Zenodo dataset next to detection/
git clone https://github.com/wzf2000/PersTurnBench.git && cd PersTurnBench
pip install -r requirements.txt
tar -xzf persturnbench_data_release_20260526.tar.gz
mv persturnbench_data_release_20260526/data ./data

# 2. Collect candidate model responses on fixed replay prefixes
cd detection
candidate_model=gpt-5.5 bash scripts/collect_static_replay.sh

# 3. Score replay responses with the frozen Qwen3-8B personalized evaluator
input_jsonl=outputs/static_replay/gpt-5.5_test_hard_responses.jsonl \
judge_model=Qwen/Qwen3-8B vllm_base_url=http://localhost:8000/v1 \
bash scripts/score_static_replay.sh

# 4. Compute reference-CDF calibrated benchmark metrics
bash scripts/calibrate_static_replay_reference.sh
bash scripts/eval_static_replay.sh
```
