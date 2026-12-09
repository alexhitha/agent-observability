---
title: Measuring Agents in Production
parent: Papers
nav_order: 12
---

# Measuring Agents in Production
{: .no_toc }

- **Authors:** Melissa Z. Pan, Negar Arabzadeh, et al. (UC Berkeley, Intesa Sanpaolo, UIUC, Stanford University, IBM Research)
- **Venue / Year:** ICML 2026
- **Link:** [arXiv 2512.04123](https://arxiv.org/abs/2512.04123)
- **Status:** Reading (pages 1–6 of 9)
- **Themes:** [Agents in production](../themes.html#agents-in-production)

> **One-line takeaway:** Production teams choose simplicity and control over capability, and reliability is their top problem.

1. TOC
{:toc}

---

## The paper

### Problem
How are LLM agents actually built, evaluated and run in production?

### Key idea
The first large study of deployed agents: 20 in-depth interviews with deployment teams and a survey covering 86 deployed systems across 26 domains.

### Key numbers
- 70% prompt off-the-shelf models, with no post-training.
- 80% of case studies use predefined workflows.
- 68% run at most 10 steps before a human steps in.
- 74% rely mainly on human evaluation; 75% use no formal benchmark.
- Reliability is the top challenge.

---

## My reflection

*So far, from my notes on pages 1–6.*

### What problem does it solve?
It replaces guesses about production agents with data from real teams.

### What I liked
- It is built on real deployed systems, which is rare in this field.
- Trading capability for control matches what I see in practice. Control is what makes agents reliable, and it keeps cost and model-migration effort low.
- Combining models for cost and modality (for example, speech plus an LLM) is common in practice too.

### What I didn't like
- The study ran from April to November 2025. I think it shows **early** agent patterns, which will change fast as cost, accuracy and reliability push teams.
- "Latency-tolerant" is a headline finding, but it doesn't fit real-time agents such as voice agents. Only 5 of the 20 cases needed real-time responses.
- Participation bias: teams that agree to be studied may not be typical.

### Where it could improve
- *To add after pages 7–9 (evaluation and challenges).*

### How they approached it
Interviews analyzed with grounded theory, plus a survey. I want to learn more about grounded theory as a method.

### My thoughts from practice
- Reliability being the bottleneck is the same as for any enterprise system. Finding and fixing agent failures is an engineering problem, not only a model problem.
- "Fragility from model upgrades" stood out: teams keep old models because new ones break workflows.
- Open question: why are research methods for finding failures not used much in production yet?

### Open questions while reading
- Are scarce, proprietary deployments still the main barrier to studying production agents?
- Agents used by other agents: the next wave?
- What exactly counts as "benchmarking" here, compared with A/B testing and expert feedback?

### Connections
- [MAST](mast.html): from the same Berkeley group.
- [Signals](signals.html): production triage, from an industry team.
