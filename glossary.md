---
title: Glossary
nav_order: 7
---

# Glossary

Research terms in plain words.

| Term | Meaning | Example |
|---|---|---|
| **Fault attribution** | Finding which agent or step caused a failed run | "Step 7: the planner picked the wrong tool" |
| **Deterministic / non-deterministic** | Same input always gives the same output / not always | A rules step is deterministic; an LLM step often is not |
| **Flaky test** | A test that sometimes passes and sometimes fails on the same code | A test that fails only when the network is slow |
| **Race condition** | Two threads touch the same thing, and the result depends on which gets there first | Two updates to one record; sometimes one is lost |
| **Benchmark** | A fixed test set with known right answers, used to score methods | 200 failed agent runs, each labeled with the faulty step |
| **Trace** | The record of one agent run: messages, tool calls, results | A log of every LLM call and tool call in one task |
