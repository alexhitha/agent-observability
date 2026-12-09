---
title: Measuring Agents in Production
parent: Papers
nav_order: 12
---

# Measuring Agents in Production
{: .no_toc }

- **Authors:** Melissa Z. Pan, Negar Arabzadeh, et al. (UC Berkeley, Intesa Sanpaolo, UIUC, Stanford University, IBM Research)
- **Venue / Year:** International Conference on Machine Learning (ICML), 2026
- **Link:** [arXiv 2512.04123](https://arxiv.org/abs/2512.04123)
- **Status:** Read
- **Themes:** [Agents in production](../themes.html#agents-in-production)

> **Key takeaway.** Production teams deliberately trade capability for control, and reliability is their principal challenge.

1. TOC
{:toc}

---

## Summary

### Problem
How are LLM agents built, evaluated, and operated in production settings?

### Approach
A mixed-methods field study: 20 in-depth interviews with deployment teams, analyzed using grounded theory, and a survey covering 86 deployed systems across 26 domains.

### Key results
- 70% of teams prompt off-the-shelf models without post-training.
- 80% of case studies use predefined workflows.
- 68% of agents execute at most 10 steps before human intervention.
- 74% rely primarily on human evaluation; 75% use no formal benchmark.
- Reliability is reported as the top deployment challenge.

---

## Critical reflection

### Problem addressed
It replaces assumptions about production agents with empirical evidence from deployment teams.

### Strengths
- It is grounded in deployed systems, which remain rare in this literature.
- The finding that teams prefer controllability to capability is consistent with industrial practice: control underpins reliability and reduces cost and model-migration effort.
- Model composition for cost and modality (for example, speech models combined with an LLM) reflects common production architectures.

### Limitations
- Data were collected between April and November 2025. The patterns likely reflect an early stage of adoption and may shift as cost, accuracy, and reliability requirements evolve.
- The headline finding that agents are latency-tolerant does not generalize to real-time applications such as voice agents; only 5 of the 20 case studies required real-time responses.
- Participation bias: teams willing to be studied may not be representative.

### Opportunities for improvement
- A follow-up study as practices mature, since the data reflect an early stage of adoption (2025).
- More real-time and client-facing deployments, which are under-represented.
- Analysis of production traces themselves: the study observes production through interviews and surveys, not logs.

### Methodology
Interviews coded with grounded theory, complemented by a survey for breadth.

### Practitioner perspective
Teams appear to keep agents simple and short deliberately because failures are hard to diagnose: a longer run offers more places for a fault to hide and a larger gap between fault and failure. That reliability is the bottleneck mirrors enterprise software generally: diagnosing and correcting agent failures is an engineering problem as much as a modeling problem. The reported fragility under model upgrades, which leads teams to retain older models, is notable. An open question is why research methods for failure attribution see little production use.

### Open questions
- Are scarce and proprietary deployments still the main barrier to studying production agents?
- Will agents serving other agents, rather than humans, be the next deployment pattern?
- How does the paper distinguish formal benchmarking from A/B testing and expert feedback?

### Relation to other work
- [MAST](mast.html): from the same research group.
- [Signals](signals.html): production triage from an industry team.

---

**Cite as:** Pan, M. Z., Arabzadeh, N., et al. (2026). Measuring agents in production. In *Proceedings of the International Conference on Machine Learning (ICML)*. arXiv:2512.04123.
