---
layout: page
title: GAMER & SeqRec
description: "Understanding the Core: Generative Temporal-Hierarchical Behavior Modeling & the Modular SeqRec Framework (AAAI 2027)"
img: assets/img/publication_preview/GAMER.png
importance: 1
category: work
related_publications: true
---

**GAMER** is the official implementation of our AAAI 2027 paper, _Understanding the Core: Generative Temporal-Hierarchical Behavior Modeling for Recommendation_ {% cite wang2027understanding %}, together with **`SeqRec`**—a general-purpose, modular PyTorch and Hugging Face toolkit for generative, sequential, multi-behavior, and ranking recommendation research.

The source code, pretrained configurations, and **ShortVideoAD** benchmark are publicly available at [https://github.com/wzf2000/GAMER](https://github.com/wzf2000/GAMER) (with the CVR/CTR ranking adaptation suite on the [`ranking`](https://github.com/wzf2000/GAMER/tree/ranking) branch).

### Method Highlights: Core-Centric Behavior Modeling (GAMER)

Industrial recommender systems log rich multi-behavior histories (such as plays, clicks, likes, and conversions), yet the **core behavior** (e.g., purchases or ad conversions) is sparse. Modeling core behaviors alone produces overly short sequences, whereas mixing all shallow auxiliary actions dilutes the primary objective. **GAMER** organizes heterogeneous interactions into a **temporal-hierarchical** sequence for generative pretraining:

- **Consolidated Chain-State Serialization**: Collapses each local user-item behavior chain (e.g., _play → click → conversion_) into its deepest observed state and serializes states chronologically, preventing autoregressive target leakage from shallower stages while retaining dense temporal context.
- **Replacement-Style T-Hier Attention & Position-Routed FFNs**: Replaces selected middle Transformer layers (layers 2–5 in an 8-layer Qwen3 backbone) with behavior-type Q/K/V projections, token-wise SiLU gating, and a lightweight frozen **Soft Hierarchy Prior**, paired with behavior-aware position-routed FFNs.
- **Unified Multi-Task Backbone & Strong Gains**: Trained once with full-sequence causal LM and sparse-history augmentation (`10.5×` faster pretraining than MBGen on 8 GPUs: `9.53h` vs. `100.46h`), GAMER directly supports **Core-Behavior Item Retrieval** (`+22.13%` HR@10 and `+33.73%` NDCG@10 over MBGen on ShortVideoAD), **Behavior-Conditioned Item Generation**, and **User Response Prediction (CVR / CTR)** (`0.8129` AUC on ShortVideoAD). In online A/B tests serving hundreds of millions of users, it delivered **+2.107% conversions** and **+2.189% ad spend**.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/GAMER_motivation.png" title="Temporal-Hierarchical Behavior Sequence" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Temporal-hierarchical view of multi-behavior user histories: consolidating each local user-item behavior chain into its deepest observed state preserves both dense temporal coverage and engagement depth.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/GAMER.png" title="Overview of the GAMER Framework" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of the GAMER framework: sparse-history augmentation, replacement-style T-Hier Attention with behavior-aware position-routed FFNs, and unified adaptation across retrieval, behavior-conditioned generation, and response prediction {% cite wang2027understanding %}.
</div>

### Practicality as a General-Purpose Research Framework (`SeqRec`)

Beyond reproducing GAMER, the repository is engineered as a standalone, reusable research workbench (**`SeqRec`**) designed so researchers can quickly benchmark, customize, and extend sequential and generative recommender systems under one consistent protocol:

- **Multi-Paradigm Unified Stack & 15+ Model Zoo**: Supports **Generative Decoder-Only** (`GAMER` family, `Qwen3*`, `Llama*`), **Generative Encoder-Decoder** (`TIGER`, `PBATransformer`), **Discriminative Sequential & Multi-Behavior** (`GRU4Rec`, `SASRec`, `BERT4Rec`, `PBAT`, `MBHT`, `MBSTR`, `END4Rec`), and **User Response Prediction / CVR-CTR** (`DIN`, `DIEN`, `DSIN`, `BST`, `HSTU`, and GAMER cold-start / frozen-probe / full fine-tune) within one unified codebase.
- **Three Behavior Regimes Out of the Box**: Native training and evaluation pipelines for **Single-Behavior**, **Multi-Behavior**, and **Session-Wise Multi-Behavior** recommendation with session-held-out evaluation.
- **End-to-End Item Tokenization & Constrained Decoding**: Covers raw item metadata → PLM/LLM semantic embeddings (`SemEmb`) → **RQ-VAE** (with Sinkhorn collision resolution and CF alignment), **RQ-Kmeans**, zero-side-info **Chunked Item IDs (CID)**, **Random IDs (RID)**, or pretrained **SIDs**, paired with **Trie-constrained beam decoding**.
- **Pluggable Augmentation & Registry-Driven Extensibility**: Provides a declarative `SequenceAugmentationPolicy` engine (`time_decay`, session-level, dataset-proportion, user-adaptive, target-conditioned, and hybrid multi-view policies) alongside lazy model and task registries (`main.py`), allowing new backbones, tasks, or datasets to be plugged in with minimal boilerplate.
- **Production-Ready Tooling & Diagnostics**: Built natively on Hugging Face `transformers`, `accelerate`, `deepspeed`, auto-scaled `torchrun` DDP, and `wandb`; exports per-user metric vectors for significance testing and includes built-in diagnostic pipelines (`analyze_behavior_dropout`, `analyze_sparse_behavior`).
- **Ready-to-Run Benchmarks**: Open-sources the full **ShortVideoAD** benchmark (48,779 users, 168,530 items, 7.88M interactions, pretrained semantic IDs via Git LFS), a lightweight zero-LFS **`ShortVideoAD-demo`** subset (~5 MB) for a 5-minute single-GPU smoke test, and V3 hierarchy-separated **Tmall** and **JData** datasets.
