# R²AF: Reliable Enterprise-Report Generation via Structured LLM Workflows and Deterministic Computation

[![Conference](https://img.shields.io/badge/Accepted-COMPSAC%202026-blue)](https://ieeecompsac.computer.org/)
[![Platform](https://img.shields.io/badge/Deployment-Jianmu%20Platform-success)](#)

Welcome to the project repository for **R²AF** (Reliable Report Artifact Framework). This repository contains the architectural specifications, workflow definitions, and empirical evaluation data for deploying automated, template-aware enterprise reporting pipelines utilizing Large Language Models (LLMs).

## Abstract

Enterprise reports are often produced from heterogeneous materials such as tables, logs, and prior reports, and must be delivered in fixed layouts for review and audit. While LLMs excel at reading and summarizing such materials, using an LLM to generate an end-to-end report is often unreliable in practice due to evidence inconsistency, unstable arithmetic, and drift from strict templates (i.e., hallucination problems).

R²AF is a reliability-oriented framework for enterprise-report generation that constrains LLM-heavy steps with explicit structure, deterministic computation, and template-aware delivery. R²AF follows a strict "read-structure-compute-render-package" workflow. By partitioning responsibilities across stages and imposing validation gates into node prompts and interface contracts, the workflow enhances the accuracy of final reports and improves the feasibility of local deployment using smaller open-source models.

---

## Framework Architecture

The framework utilizes a modular pipeline to separate semantic extraction from mathematical aggregation, ensuring intermediate artifacts are checkable and traceable. The execution is guided by a **ReportSpec**, an abstract contract defining required fields, standard questions, schemas, policies for handling missing values, and template mappings.

![R2AF Framework Details](./assets/fig1_framework.png)
*Fig. 1: Framework Details outlining the Modular Pipeline, Validation Gates, and Knowledge Base integration.*

### 1. The Modular Pipeline
The core processing chain consists of five sequential stages:

1. **LLM Extractor**: Retrieves raw data from a Retrieval-Augmented Generation (RAG) Knowledge Base. Given retrieved context and standard questions from the ReportSpec, it extracts relevant snippets, table rows, and key values in parallel batches.
2. **LLM Cleaner/Structurer**: Converts extracted contents into strict schema-aligned JSON. It performs standard data cleaning (removing units, normalizing numbers/dates, preserving valid zeros) to reduce ambiguity for downstream stages.
3. **Tool Operator**: Performs deterministic computations (e.g., sums, averages using Python) specified in the ReportSpec. This stage intentionally avoids using LLMs for arithmetic to maintain reproducible and verifiable metrics.
4. **LLM Report Assembler**: Produces report tables and sections by rendering the structured data and tool-computed outputs. It operates under a strict *render-only* constraint (no recomputation or inventing missing numbers).
5. **LLM Serializer & Template Filler**: Packages the assembled outputs into a template-ready format (key-value pairs and standardized table strings). A Template Filler then maps these structured inputs into the exact placeholders of Word/PDF/HTML deliverables.

### 2. Validation & Audit Trail Mechanism
To limit error propagation, R²AF enforces three strict stage-boundary validation gates:
* **Gate 1 (Evidence Rules)**: Requires that missing information be made explicit rather than inferred, conflicts across sources be handled according to policy, and table fidelity requirements be satisfied.
* **Gate 2 (Schema Rules)**: Verifies that the JSON is parseable, schema-complete, and satisfies key constraints (e.g., numeric-only fields).
* **Gate 3 (Computation Rules)**: Verifies that values originate from deterministic tool execution, are reproducible, and align with expected types and ranges.

Outputs are recorded in a **Provenance & Trace Log**, which links the final value to its supporting evidence, the rules/tools applied, and the specific generating node. A **Post-Report QA Agent** utilizes this log to answer follow-up queries (e.g., "where did this number come from") without rerunning the workflow.

---

## Case Study: Operational Report Generation on Jianmu

R²AF was validated through a runnable workflow on **Jianmu**, an LLM application DevOps platform designed for enterprise applications. The case study automated monthly operations and maintenance reports for a computing center. 

**Input Materials Ingested:** Formal contracts, computing power usage logs (AICC and HPC), maintenance support data, and electricity consumption receipts.

![Operational Workflow on Jianmu](./assets/fig2_workflow_design.png)
*Fig. 2: Operational Report Generation Workflow executing on the Jianmu Platform.*

### Empirical Evaluation

#### A. Human Effort and Data Accuracy
The R²AF workflow converted a multi-step manual process into a single-action pipeline, substantially reducing time costs and eliminating transcription errors.

| Metric | Manual Processing | Workflow Automation (R²AF) |
| :--- | :--- | :--- |
| **End-to-end time (per report)** | 2 hours | 8-10 minutes |
| **Human steps to finish** | 18 | 1 (upload + run) |
| **Documents/tables processed** | 8 | 0 (LLMs perform) |
| **Manual copy/paste operations** | 25 | 0 |
| **Errors per run** | 3-4 | 0-1 |

#### B. Token Optimization and Cost-Effectiveness
Token usage analysis demonstrated that enterprise reporting workflows under R²AF are highly **input-dominant**. The extraction, structuring, and assembly stages utilize 88-91% of tokens for context interpretation, while the Output Serializer requires a larger output share (27%) to emit the template-ready package.

![Token Usage by Node](./assets/fig6_token_usage.png)
*Fig. 6: Token usage breakdown by workflow node.*

By decomposing end-to-end reasoning into well-scoped, batchable tasks guided by structured artifacts, R²AF enables small, locally-deployed models to match the accuracy of large commercial APIs. In our evaluation, the locally deployed **Qwen2.5-72B** produced identical report accuracy to **GPT-5.2**.

**Weekly Cost Comparison (Estimated at $X=100$ calls):**
* **Large (API) Model (GPT-5.2)**: Pay-per-call ($0.30/call). Weekly cost: ~$30.
* **Small (Local) Model (Qwen2.5-72B)**: Local server deployment ($2,000 one-time infrastructure cost, $0.00/call). 

The local deployment achieves break-even at approximately 67 weeks while providing superior operational stability and keeping sensitive organizational materials completely on-premise.

---
