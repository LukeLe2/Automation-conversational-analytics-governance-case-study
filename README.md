# Conversational Analytics & BI Governance

> Sanitized architecture case study on natural-language SQL generation, warehouse cost guardrails, and dual-reviewer BI quality assurance[cite: 15, 16].

📄 **[Download Architecture Brief (PDF)](./docs/conversational-analytics-architecture-brief.pdf)**[cite: 15, 16]

---

## Overview

This repository outlines a self-service conversational analytics workflow that turns business questions into read-only warehouse queries and instant BI visuals[cite: 15, 16]. Rather than treating AI output as ground truth, the design pairs prompt orchestration with hard scan limits, audit logging, and human quality checks so teams can move faster without losing cost control or reporting accuracy[cite: 15, 16].

## Architecture & Governance Flow

![End-to-End Architecture and Governance Pipeline](./assets/architecture-governance-pipeline.png)

* **Prompt & Orchestration:** Scoped dataset selection, role-based token quotas, and schema context injection before query synthesis[cite: 15, 16].
* **Read-Only Execution:** Warehouse queries run against approved views with pre-execution scan checks (hard cap at `1 TB` per query)[cite: 15, 16].
* **Audit & Logging:** Every prompt, generated SQL statement, chart spec, and execution metric is recorded for traceability[cite: 15, 16].
* **Dual-Reviewer QA:** Two independent reviewers score outputs (`OK / KO`) on grain, filters, units, sorting, and numerical tolerance before feeding semantic and prompt tuning[cite: 13, 15, 16].

## Self-Service Workspace Preview

![Conversational Analytics Workspace Preview](./assets/conversational-workspace-preview.png)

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
