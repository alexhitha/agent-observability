---
title: TelemetrySuffBench
parent: Papers
nav_order: 22
---

# TelemetrySuffBench: Is Agent Telemetry Sufficient for Failure-Origin Diagnosis?
{: .no_toc }

- **Authors:** Yuxuan Zhu, Peng Pu
- **Venue / Year:** arXiv, 2026 (*preprint*)
- **Link:** [arXiv 2608.07899](https://arxiv.org/abs/2608.07899)
- **Status:** Read
- **Themes:** [What must be recorded](../themes.html#what-must-be-recorded)

> **One-line takeaway:** Telemetry that detects a failure almost never shows where it started.

1. TOC
{:toc}

---

## The paper

### Problem
Is the monitoring data teams collect enough to find where a failure began, not just that it happened?

### Key idea
Synthetic multi-step traces with planted silent faults (a valid-looking but wrong reference, so no tool errors). Models see different amounts of evidence, from coarse OpenTelemetry-style views to full traces with single fields removed. The fault moves through stages: origin → activation → first visible → symptom → terminal.

### Key numbers
- Coarse views: 99.5–100% detection, at most 0.5% origin accuracy. 98–99% of guesses name the symptom.
- Full telemetry: 33.8%–97.2% origin accuracy across 5 models.
- Hiding the decision content: 0% for every model.
- When evidence is ambiguous, most models guess instead of saying "can't tell." A prompt to rule out other origins first cut wrong guesses for 3 of 5 models, at the cost of more unnecessary "can't tell" answers.
- **Profile:** Known failure: no · Re-runs: no · Full trace: yes, plus reduced views · Production: no

---

## My reflection

### What problem does it solve?
It separates detection, localization, and "I don't know."

### What I liked
- It speaks the language of production observability.
- Careful science: fixed tests and a holdout.
- The lesson in one line: log who decided what, and what it pointed to.
- Hiding tool details sometimes helps. The right fields matter more than more logs.

### What I didn't like
- Synthetic traces, one fault family, few repeats.
- On real TraceElephant traces, full telemetry gets only 10–24%, vs. 97% on synthetic ones.

### Where it could improve
- Production traces (the authors' own future work).

### How they approached it
Controlled experiments: hold the fault fixed, change only what evidence the model sees.

### My thoughts from practice
Counts and totals tell you something is wrong. Only step and time detail tell you where. Testing finds failures; debugging finds faults.

### Connections
- [TraceElephant](traceelephant.html): full traces help; this paper says which fields.
- [AgentDebug](agentdebug.html): fault → error → failure.
