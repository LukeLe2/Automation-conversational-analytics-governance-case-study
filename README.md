# Conversational Analytics & BI Governance

> Sanitized architecture case study on natural-language SQL generation, warehouse cost guardrails, and dual-reviewer BI quality assurance[cite: 15, 16].

[Conversational Analytics & BI Governance Architecture Brief.pdf](https://github.com/user-attachments/files/36900720/Conversational.Analytics.BI.Governance.Architecture.Brief.pdf)


---

## Overview

This repository outlines a self-service conversational analytics workflow that turns business questions into read-only warehouse queries and instant BI visuals[cite: 15, 16]. Rather than treating AI output as ground truth, the design pairs prompt orchestration with hard scan limits, audit logging, and human quality checks so teams can move faster without losing cost control or reporting accuracy[cite: 15, 16].

## Architecture & Governance Flow

<img width="2688" height="1512" alt="Gemini_Generated_Image (7)" src="https://github.com/user-attachments/assets/56f0f7b8-2b4b-49b7-b79a-4a3aff6cf6c7" />


* **Prompt & Orchestration:** Scoped dataset selection, role-based token quotas, and schema context injection before query synthesis[cite: 15, 16].
* **Read-Only Execution:** Warehouse queries run against approved views with pre-execution scan checks (hard cap at `1 TB` per query)[cite: 15, 16].
* **Audit & Logging:** Every prompt, generated SQL statement, chart spec, and execution metric is recorded for traceability[cite: 15, 16].
* **Dual-Reviewer QA:** Two independent reviewers score outputs (`OK / KO`) on grain, filters, units, sorting, and numerical tolerance before feeding semantic and prompt tuning[cite: 13, 15, 16].

## Self-Service Workspace Preview

<img width="2688" height="1512" alt="Gemini_Generated_Image (8)" src="https://github.com/user-attachments/assets/1bbad280-cea0-47cd-8b06-cbc4ef59f2e1" />


* **Guided Entry:** Suggested business prompts alongside custom questions to lower BI bottlenecks[cite: 15, 16].
* **Upfront Cost Visibility:** Dry-scan estimates surfaced before execution so analysts can spot heavy queries early[cite: 15, 16].
* **Standardized Visual Output:** Direct chart rendering with explicit units, period labels, and exportable audit context[cite: 13, 15, 16].

## Benchmark & Guardrail Summary

| Control / Test | Scope | Verification Rule | Outcome |
| :--- | :--- | :--- | :--- |
| **Metric Query (`T-001`)** | Annual cash flow by fiscal year | Grain, ascending sort, units, `<= 0.1%` tolerance | Pass (`OK / OK`) |
| **Ranking Query (`T-002`)** | Top-5 accounts by net revenue | Strict top-N, net of returns, visible labels | Flagged defect (`OK / KO`) |
| **Query Scan Cap** | Multi-year raw partitions | Pre-run dry-scan block above `1 TB` | Enforced |
| **User Quotas** | Business & analytics roles | Baseline allocation + higher tier for core ops teams | Logged |

## Scope & Confidentiality

Sanitized portfolio summary prepared for GitHub review[cite: 16]
