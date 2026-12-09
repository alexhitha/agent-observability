---
title: Home
layout: home
nav_order: 1
---

# AI Agent Observability: Reading Notes
{: .fs-9 }

Notes and critical reflections on research in observing, evaluating, and debugging LLM-based agents.
{: .fs-6 .fw-300 }

## Abstract

LLM-based agents are increasingly deployed in production, yet their failures remain difficult to diagnose. Executions are non-deterministic, traces are long natural-language records rather than structured events, and an error introduced early in a run frequently propagates silently before it manifests as an observable failure. This site presents structured notes and critical reflections on the research literature concerned with observing, evaluating, and debugging such agents. Each paper is summarized and then assessed for its problem formulation, methodology, strengths, limitations, and applicability to production systems. The reflections draw on extensive experience troubleshooting large-scale production software systems.

## Scope

- **In scope:** failure taxonomies; failure attribution (fault localization) at the agent and step level; the evidence and telemetry that diagnosis requires; production triage; evaluation without ground truth; and non-deterministic behavior. Classic software engineering work is included where agent methods build on it.
- **Out of scope:** adversarial attacks on agents (prompt injection, jailbreaking), guardrails that block unsafe actions, and capability benchmarks that report only task success.

## Organization

| Page | Contents |
|---|---|
| [Weekly Log](weekly-log.html) | A chronological record of papers read |
| [Papers](papers/) | One note per paper: summary and critical reflection |
| [Themes](themes.html) | A synthesis of the literature by research question |
| [Reading Queue](reading-queue.html) | Papers in progress and planned |
| [References](references.html) | Full citations for all works discussed |
| [Glossary](glossary.html) | Definitions of key terms |

## Structure of each paper note

1. **Summary:** the key takeaway, problem, approach, and key results, with a four-question profile for method papers.
2. **Critical reflection:** the problem addressed, strengths, limitations, opportunities for improvement, methodology, a practitioner perspective, and relation to other work.

Each note carries a status: *Reading* (in progress) or *Read* (summary and reflection complete).
