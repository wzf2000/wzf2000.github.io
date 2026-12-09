---
layout: page
title: Human vs. Agent
description: Systematic comparison of real human users and LLM-simulated users in task-oriented conversations (SIGIR-AP 2025)
img: assets/img/publication_preview/HumanVsAgent.png
importance: 3
category: work
related_publications: true
---

Large language models are increasingly deployed as simulated users to generate synthetic dialogue data and evaluate conversational systems, yet how closely LLM-simulated users mirror real human behavior remains poorly understood.

In **Human vs. Agent in Task-Oriented Conversations** {% cite wang2025human %}, we conduct a systematic comparison between real human users and LLM-based user simulation agents under identical task conditions:

- **Multi-Dimensional Analysis Framework**: Evaluates user behavior across 3 core aspects (**Conversation Strategy**, **Interaction Style**, and **Conversation Evaluation**) and 10 fine-grained behavioral dimensions.
- **Empirical Findings**: Uncovers substantial discrepancies between LLM agents and real users in problem-solving strategies, engagement, context dependency, feedback polarity, language style, and hallucination awareness, while identifying dimensions where they align.
- **Open Dataset & Simulator Framework**: Releases real-human and LLM-agent conversation datasets along with the `RecUserSim` framework at [https://github.com/wzf2000/RecLLMSim/tree/Human_Vs_Agent](https://github.com/wzf2000/RecLLMSim/tree/Human_Vs_Agent).

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/publication_preview/HumanVsAgent.png" title="Human vs. Agent Comparison Overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Overview of the multi-dimensional comparison between real human users and LLM-simulated users {% cite wang2025human %}.
</div>
