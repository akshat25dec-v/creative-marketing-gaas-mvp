# Creative-Focused Marketing GaaS (v1.0 MVP)

> **Governance & NDA Note:** Proprietary client campaigns and historical agency datasets are omitted under NDA. All sample outputs and workflows in this repository were executed against a public B2B benchmark (Basecamp) to demonstrate system capabilities.

## 1. The Operational Bottleneck
B2B marketing teams and performance agencies spend hours manually auditing prospect websites, isolating core value propositions, and drafting initial paid-social ad variations. Meanwhile, traditional marketing SaaS platforms charge recurring per-seat fees while still leaving execution and creative synthesis to manual labor.

## 2. The Solution: Agentic AI as a Service (GaaS)
This prototype shifts delivery from software seats to finished marketing outcomes. Given any B2B company domain, the autonomous pipeline extracts positioning data and generates three structured, conversion-focused Meta (Facebook) ad variations (Hook, Primary Text, and Headline) in under 60 seconds—without requiring sensitive client ad-account credentials upfront.

## 3. System Architecture
The workflow orchestrates local web ingestion, LLM reasoning, and automated file formatting across four modular nodes:

`Manual Trigger` -> `HTTP Request (Web Ingestion)` -> `Local LLM Inference (Ollama / Qwen 2.5 14B)` -> `Deliverable Export (.txt)`

![System Architecture](architecture.png)

### Repository Artifacts
* `workflow.json` — Exportable n8n pipeline configuration ready for one-click import.
* `sample_deliverable.txt` — Unedited commercial ad copy generated from a live B2B benchmark run.
* `architecture.png` — Visual execution trace of the 4-node local pipeline.

## 4. Unit Economics & Data Governance
* **$0 Marginal Inference Cost:** Executed 100% locally on Apple Silicon hardware via Docker (OrbStack) and Ollama, eliminating per-token cloud API expenses and protecting agency margins.
* **Strict Data Privacy:** Zero external API calls ensure prospect research and proprietary prompt engineering remain completely air-gapped on local infrastructure.
* **Low-Friction GTM ("Wizard of Oz" Pilot):** Designed to generate immediate, tangible creative samples for prospective B2B clients prior to onboarding or platform integration.

## 5. Product Roadmap (v2.0)
* **Batch Prospect Processing:** Swap single-URL input for CSV/Google Sheets ingestion to generate customized outbound creative pitch packs for 25+ B2B accounts in a single run.
* **Self-Critique QA Agent:** Introduce a secondary local LLM node acting as a performance-marketing editor to audit drafts for character limits, compliance, and differentiation before export.
* **Multi-Channel Launch Suite:** Expand output templates from Meta lead-generation ads to simultaneous LinkedIn Sponsored Content and Google Search responsive headlines.
