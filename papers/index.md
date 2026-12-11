---
title: Papers
nav_order: 3
has_children: true
permalink: /papers/
---

# Papers

One note per paper: a summary, followed by a critical reflection.

Each method paper has a one-line **profile** with four questions: **Known failure?** (does it need to know the run failed) · **Re-runs?** (does it run the agent again) · **Full trace?** (does it need inputs and tool calls, or only outputs) · **Production?** (was it evaluated on deployed agents).

Papers marked *preprint* had not appeared at a peer-reviewed venue at the time of reading.
{: .note }

## Reading now

| Paper | Year | Status |
|---|---|---|
| [An Empirical Analysis of Flaky Tests](flaky-tests.html) | 2014 | Reading |

## Read

| Paper | Year | Key takeaway |
|---|---|---|
| [VerifyMAS](verifymas.html) | 2026 | Check error types one at a time; more errors found, but many false alarms |
| [Measuring Agents in Production](measuring-agents-in-production.html) | 2026 | Production teams trade capability for control; reliability is the top challenge |
| [Trajectory Analysis Survey](wang-trajectory-survey.html) | 2026 | Agents are harder to debug than normal software; step-level fault finding is still weak |
| [AgentOps Survey](agentops-survey.html) | 2025 | Run agents like any production system; don't blame the model too early |
| [Who&When](who-and-when.html) | 2025 | Defined the task; LLMs are bad at it |
| [MAST](mast.html) | 2025 | Shared names for multi-agent failures, like error codes |
| [AgentDebug](agentdebug.html) | 2025 | One early error cascades; find it, give feedback, re-run |
| [FAMAS](famas.html) | 2025 | Re-run 20 times; actions common in failing runs are suspicious |
| [CHIEF](chief.html) | 2026 | Rebuild the log as a causal graph; separate cause from symptom |
| [AgentRx](agentrx.html) | 2026 | Unit tests for one finished run; blame with evidence |
| [DoVer](dover.html) | 2026 | A blame is a hypothesis until you replay with a fix |
| [AgenTracer](agentracer.html) | 2026 | Train a small model on failures made to order |
| [TraceElephant](traceelephant.html) | 2026 | You can't find what you didn't record |
| [TelemetrySuffBench](telemetrysuffbench.html) | 2026 | Telemetry that detects a failure rarely shows where it started |
| [Signals](signals.html) | 2026 | Cheap signals pick which runs to review |
| [AgentDiagnose](agentdiagnose.html) | 2025 | Score how well the agent worked, with no answer key |
