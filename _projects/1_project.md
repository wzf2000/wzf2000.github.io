---
layout: page
title: MACRec
description: A multi-agent collaboration framework for recommender systems (SIGIR 2024)
img: assets/img/MACRec.png
importance: 4
category: research
related_publications: true
mermaid:
  enabled: true
  zoomable: false
---

LLM-based agents have shown strong planning and reasoning capabilities for complex decision-making tasks, yet prior recommendation studies primarily used agents for user/item simulation rather than direct task execution. **MACRec** {% cite wang2024macrec %} introduces a modular multi-agent collaboration framework that coordinates specialized LLM agents to solve diverse recommendation tasks—including **rating prediction**, **sequential recommendation**, **conversational recommendation**, and **explanation generation**.

- **Paper (SIGIR 2024 Demo)**: [ACM PDF](https://dl.acm.org/doi/pdf/10.1145/3626772.3657669) · [arXiv:2402.15235](https://arxiv.org/abs/2402.15235)
- **GitHub Repository**: [https://github.com/wzf2000/MACRec](https://github.com/wzf2000/MACRec) (`120+` stars)
- **Interactive Demo**: Built-in Streamlit Web UI (`web_demo.py`) & [Video Demo](https://cloud.tsinghua.edu.cn/f/bb41245e81f744fcbd4c/?dl=1)

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/MACRec.png" title="MACRec Architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The overall architecture of MACRec {% cite wang2024macrec %}.
</div>

---

### Multi-Agent Collaboration Workflow

`CollaborationSystem` orchestrates five specialized agent roles through configurable JSON workflows, supporting both commercial APIs and open-source LLMs as well as PPO-based Reflector training:

```mermaid
flowchart LR
    U["User Query / RecSys Task"] --> INT["Task Interpreter"]
    INT --> MGR["Manager Agent (Planning & Coordination)"]
    MGR <--> ANA["User / Item Analyst"]
    MGR <--> SRC["Searcher Agent (External Tools)"]
    MGR <--> REF["Reflector Agent (Critique & Refinement)"]
    MGR --> OUT["Rating / Ranking / Dialogue / Explanation"]
```

| Agent Role              | Responsibility                                                                                                          |
| :---------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| **Manager**             | Decomposes the recommendation objective, schedules specialist agents, and synthesizes the final prediction or response. |
| **User / Item Analyst** | Profiles user preferences and item attributes from historical interaction logs.                                         |
| **Searcher**            | Retrieves supplementary external or catalog knowledge via tool calls.                                                   |
| **Reflector**           | Critiques intermediate outputs and guides iterative self-correction (also supports RLHF/PPO fine-tuning).               |
| **Task Interpreter**    | Translates free-form conversational user intent into structured recommendation subtasks.                                |

---

### Quick Start: CLI Evaluation & Interactive Web Demo

```bash
git clone https://github.com/wzf2000/MACRec.git && cd MACRec
pip install -r requirements.txt

# 1. Download and preprocess datasets (MovieLens-100k, Amazon Beauty)
bash ./scripts/preprocess.sh

# 2. Evaluate sequential recommendation on MovieLens-100k via CollaborationSystem
python main.py --main Evaluate \
  --data_file data/ml-100k/test.csv \
  --system collaboration \
  --system_config config/systems/collaboration/reflect_analyse_search.json \
  --task sr

# 3. Launch the interactive Streamlit web demo (http://localhost:8501/)
streamlit run web_demo.py
```
