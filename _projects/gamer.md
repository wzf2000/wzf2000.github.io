---
layout: page
title: GAMER & SeqRec
description: "Understanding the Core: Generative Temporal-Hierarchical Behavior Modeling & the Modular SeqRec Framework (AAAI 2027)"
img: assets/img/publication_preview/GAMER.png
importance: 1
category: research
related_publications: true
---

**GAMER** is the official implementation of our AAAI 2027 paper, _Understanding the Core: Generative Temporal-Hierarchical Behavior Modeling for Recommendation_ {% cite wang2027understanding %}, together with **`SeqRec`**—a general-purpose, modular PyTorch and Hugging Face toolkit for generative, sequential, multi-behavior, and ranking recommendation research.

- **Paper (arXiv)**: [arXiv:2511.03155](https://arxiv.org/abs/2511.03155) (AAAI 2027)
- **GitHub Repository**: [https://github.com/wzf2000/GAMER](https://github.com/wzf2000/GAMER) (CVR/CTR ranking suite on [`ranking`](https://github.com/wzf2000/GAMER/tree/ranking) branch)
- **Benchmarks Included**: Full `ShortVideoAD` (Git LFS) + zero-LFS `ShortVideoAD-demo` (~5 MB) + V3 hierarchy-separated `Tmall` and `JData`

---

### Method Highlights: Core-Centric Behavior Modeling (GAMER)

Industrial recommender systems log rich multi-behavior histories (such as plays, clicks, likes, and conversions), yet the **core behavior** (e.g., purchases or ad conversions) is sparse. Modeling core behaviors alone produces overly short sequences, whereas mixing all shallow auxiliary actions dilutes the primary objective. **GAMER** organizes heterogeneous interactions into a **temporal-hierarchical** sequence for generative pretraining:

- **Consolidated Chain-State Serialization**: Collapses each local user-item behavior chain (e.g., _play → click → conversion_) into its deepest observed state and serializes states chronologically, preventing autoregressive target leakage from shallower stages while retaining dense temporal context.
- **Replacement-Style T-Hier Attention & Position-Routed FFNs**: Replaces selected middle Transformer layers (layers 2–5 in an 8-layer Qwen3 backbone) with behavior-type Q/K/V projections, token-wise SiLU gating, and a lightweight frozen **Soft Hierarchy Prior**, paired with behavior-aware position-routed FFNs.
- **10.5× Faster Pretraining & Unified Transfer**: Trained once with full-sequence causal LM and sparse-history augmentation (`9.53h` vs. `100.46h` for MBGen on 8 GPUs), then directly serves **Core-Behavior Item Retrieval**, **Behavior-Conditioned Item Generation**, and **User Response Prediction (CVR / CTR)**.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/GAMER_motivation.png" title="Temporal-Hierarchical Behavior Sequence" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Motivation: consolidating each local user-item behavior chain into its deepest observed state preserves both dense temporal coverage and engagement depth.
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/GAMER.png" title="Overview of the GAMER Framework" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of GAMER: sparse-history augmentation, replacement-style T-Hier Attention with behavior-aware position-routed FFNs, and multi-task adaptation {% cite wang2027understanding %}.
</div>

---

### Headline Experimental Results

| Benchmark / Task                              |              Best Baseline               |                 **GAMER**                  |         Relative Gain         |
| :-------------------------------------------- | :--------------------------------------: | :----------------------------------------: | :---------------------------: |
| **ShortVideoAD — Conversion Retrieval (SID)** | `0.1622` HR@10 / `0.0673` N@10 _(MBGen)_ |     **`0.1981` HR@10 / `0.0900` N@10**     |   **`+22.13%` / `+33.73%`**   |
| **JData — Purchase Retrieval (CID)**          |      `0.6522` HR@10 / `0.4800` N@10      |     **`0.7261` HR@10 / `0.5503` N@10**     |   **`+11.33%` / `+14.65%`**   |
| **Tmall — Alipay Retrieval (CID)**            |      `0.5810` HR@10 / `0.4688` N@10      |     **`0.5851` HR@10 / `0.4864` N@10**     |    **`+0.71%` / `+3.75%`**    |
| **ShortVideoAD — User Response (CVR)**        |  `0.7331` AUC / `0.2157` PR-AUC _(BST)_  |     **`0.8129` AUC / `0.2960` PR-AUC**     |   **`+10.89%` / `+37.23%`**   |
| **Online Production A/B Test**                |           Production Baseline            | **+2.107% Conversions / +2.189% Ad Spend** | Hundreds of millions of users |

---

### Practicality as a General-Purpose Research Framework (`SeqRec`)

Beyond reproducing GAMER, this repository is engineered as a **standalone, modular PyTorch & Hugging Face toolkit (`SeqRec`)** for sequential, multi-behavior, generative, and ranking recommendation research:

- **Multi-Paradigm Unified Stack & 15+ Model Zoo**: Run **Generative Decoder-Only** (`GAMER` family, `Qwen3*`, `Llama*`), **Generative Encoder-Decoder** (`TIGER`, `PBATransformer`), **Discriminative Sequential & Multi-Behavior** (`GRU4Rec`, `SASRec`, `BERT4Rec`, `PBAT`, `MBHT`, `MBSTR`, `END4Rec`), and **CVR/CTR Ranking** (`DIN`, `DIEN`, `DSIN`, `BST`, `HSTU`, plus GAMER adaptation) under one protocol.
- **Three Behavior Regimes Out of the Box**: Native pipelines for **Single-Behavior** (`train_decoder`), **Multi-Behavior** (`train_MB_decoder`), and **Session-Wise Multi-Behavior** (`train_SMB_decoder`, `train_SMB_rec`).
- **End-to-End Tokenization & Constrained Decoding**: Raw metadata → LLM semantic embeddings → **RQ-VAE** (Sinkhorn + CF alignment), **RQ-Kmeans**, zero-side-info **Chunked Item IDs (CID)**, **Random IDs (RID)**, or pretrained **SIDs**, paired with **Trie-constrained beam decoding**.
- **Registry-Driven Extensibility & Diagnostics**: Pluggable `SequenceAugmentationPolicy` engine (`time_decay`, session-level, user-adaptive, hybrid multi-view), lazy model/task registries (`main.py`), auto-scaled `torchrun` DDP / DeepSpeed / WandB support, per-user metric exports for significance tests, and built-in `analyze_behavior_dropout` / `analyze_sparse_behavior` diagnostics.

---

### Quick Start (5-Minute Single-GPU Smoke Test, Zero LFS)

```bash
git clone https://github.com/wzf2000/GAMER.git && cd GAMER
pip install -r requirements.txt

# 1. Train GAMER on the lightweight 5 MB ShortVideoAD-demo subset
dataset=ShortVideoAD-demo original=1 batch_size=64 tasks=smb_explicit_decoder_4 \
gpu=0 backbone=Qwen3TemporalHierarchicalFixedSoft \
bash ./scripts/train_SMB_decoder.sh --max_his_len 100 --num_train_epochs 2 --debug

# 2. Evaluate Core-Behavior Retrieval & Behavior-Conditioned Generation (beam size 20)
dataset=ShortVideoAD-demo original=1 batch_size=64 tasks=smb_explicit_decoder_4 \
gpu=0 backbone=Qwen3TemporalHierarchicalFixedSoft \
bash ./scripts/test_SMB_decoder.sh --max_his_len 100

# 3. Inspect any registered pipeline via the unified SeqRec CLI
python main.py --help
```
