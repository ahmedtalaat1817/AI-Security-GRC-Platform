# AI Security GRC Platform

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57)
![GRC](https://img.shields.io/badge/Security-GRC-334155)
[![Python tests](https://github.com/ahmedtalaat1817/AI-Security-GRC-Platform/actions/workflows/tests.yml/badge.svg)](https://github.com/ahmedtalaat1817/AI-Security-GRC-Platform/actions/workflows/tests.yml)

An academic Governance, Risk and Compliance (GRC) platform that transforms organizational data into tailored security policies, quantitative risk assessments, compliance mappings and access-control evaluations.

Developed as a collaborative university project for **Security Policy (CET331)** at El Sewedy University of Technology.

**Highlights:** 47 passing automated tests · 3 compliance frameworks · quantitative risk modeling · policy generation · 8 application screenshots.

[Explore the demo](#platform-demonstration) · [Architecture](#architecture) · [Run locally](#quick-start)

## Security capabilities

| Domain | Implementation |
| --- | --- |
| Risk assessment | 5×5 risk matrix, probability models, financial exposure and residual risk |
| Security controls | Budget-constrained control selection and effectiveness assessment |
| Compliance | ISO/IEC 27001:2022, NIST CSF 2.0 and Egyptian PDPL mapping |
| Policy automation | Risk-driven security policies and operational procedures with human review |
| Access governance | Role/resource access matrix and automated access-rule checks |
| Incident readiness | Simulated incident-response timeline and awareness quiz |
| AI integration | Optional OpenAI or Gemini for data structuring and drafting; offline deterministic fallback |

## Demonstration results

The following results were observed locally using the fictional **NileCart E-Commerce** sample, not a real-world security assessment.

| Metric | Demo result |
| --- | ---: |
| Average inherent / residual risk | 13 / 5.6 |
| Calculated risk reduction | 56.9% |
| Annual loss expectancy | EGP 465,000 |
| Security controls selected | 6 (EGP 29,000 of EGP 30,000) |
| Compliance mappings | 31 across 3 frameworks |
| Generated policy documents | 4 |
| Access-rule checks | 6/6 passed |

## Platform demonstration

Real screenshots from the local application using fictional sample data.

### Risk and probability engine

Quantitative risk assessment, risk matrix, financial exposure and budget-aware control selection.

![Risk and probability engine](docs/screenshots/03-risk-engine.png)

### Data ingestion and security context

Structured organizational data, asset classification, identified risks and access roles.

<details>
<summary>View data ingestion and asset analysis</summary>

![Data cleaning](docs/screenshots/01-data-cleaning.png)

![Assets, risks and roles](docs/screenshots/02-assets-risks-roles.png)

</details>

### Compliance mapping

![ISO 27001 mapping](docs/screenshots/04-iso-mapping.png)

<details>
<summary>View NIST CSF and Egyptian PDPL mappings</summary>

![NIST and PDPL mappings](docs/screenshots/05-nist-pdpl.png)

</details>

### Security policy generation

![Generated security policy pack](docs/screenshots/06-policy-pack.png)

### Access governance and incident readiness

![Access control tests and incident simulation](docs/screenshots/07-access-incident.png)

<details>
<summary>View awareness quiz and report exports</summary>

![Security awareness and exports](docs/screenshots/08-awareness-export.png)

</details>

## Test verification

Local run on Windows, Python 3.12.10, December 16, 2026: **47 passed in 3.95 seconds** (0 failures). These tests cover risk calculations, policy generation, compliance mapping, access rules and report exports. See the live CI status badge above for automated runs.

## Architecture

```mermaid
flowchart TD
    A[Organization data] --> B[AI or offline data cleaning]
    B --> C[Human schema review]
    C --> D[Deterministic risk engine and control selection]
    D --> E[Compliance mapping]
    E --> F[Security policy pack]
    F --> G[Access checks, incident simulation and exports]
```

**Security design boundary:** AI assists with structuring and drafting; quantitative risk calculations and compliance scoring remain deterministic Python logic. Designed for local academic demonstrations using fictional data. Use authorized, non-sensitive inputs when enabling external AI providers.

## The 5-Stage Pipeline

1. **Data Upload & AI Cleaning** — upload JSON/CSV/XLSX/TXT/PDF/DOCX/YAML.
   An optional AI provider (OpenAI / Gemini) or a built-in **deterministic
   offline cleaner** structures the messy data into ONE unified schema
   (Organization, Assets, Data Flows, Roles, Risks, Budget). A human reviews
   and approves the schema.
2. **Risk & Probability Engine** — deterministic Python computes the 5×5 risk
   matrix, likelihood/impact, Poisson / PERT / Monte Carlo probability, and
   financial risk (SLE, ARO, ALE), then selects the optimal set of controls
   within the **EGP 30,000** budget (0/1 knapsack).
3. **Compliance Mapping** — maps risks and chosen controls to **ISO/IEC
   27001:2022**, **NIST CSF 2.0**, and **Egyptian PDPL (Law 151/2020)** with
   traceable, evidence-backed mappings (minimum 6).
4. **Policy Pack Generator** — generates 1 High-Level Information Security
   Policy, 2 supporting policies chosen from the org's top risks, and 1
   operational procedure. Each has Owner, Scope, Policy Statements, Related
   Risks/Controls, ISO/PDPL references, KPIs, and a human review status
   (Draft → Reviewed → Approved).
5. **Access Tests, Incident & Export** — an editable 4×5 access-control matrix
   (4 roles × 5 resources, 3 logic rules) with 6 automated Pass/Fail tests, a
   mock incident-response timeline, a 5-question awareness quiz, and an export
   engine (DOCX, PDF, XLSX, JSON).



## Quick Start

### Prerequisites
- Python 3.11+

### Install & run
```bash
pip install -r requirements.txt
python run.py
```
Open http://127.0.0.1:8000 — no login required.

### Try it
On the **Overview** tab, click **NileCart E-Commerce** or **NileCare Clinics**
to load a sample, or upload your own files on the **Data Upload & AI Cleaning**
tab. Switching organizations recalculates every risk number and generates a
different policy pack.

### Tests
```bash
python -m pytest tests/ -v
```

## Optional AI provider
Set an environment variable to use a real LLM for cleaning/drafting (offline
deterministic cleaner is used otherwise, and always as a fallback):

```bash
# Windows PowerShell
$env:AI_PROVIDER="openai"; $env:OPENAI_API_KEY="sk-..."
# or
$env:AI_PROVIDER="gemini"; $env:GEMINI_API_KEY="..."
```

AI is used ONLY for cleaning/structuring data and drafting policy text. It
**never** computes risk scores, probabilities, financial math, or compliance
scores — those are always deterministic Python in `backend/risk_engine/`.

## Project Structure

```
AI-Security-GRC-Platform/
├── backend/
│   ├── main.py               # FastAPI app (pipeline endpoints)
│   ├── config.py             # Configuration (frameworks, scales, budget)
│   ├── database.py           # SQLite state store
│   ├── ai/                   # Provider (OpenAI/Gemini/local) + schema + cleaner
│   │   ├── provider.py       #   AI provider + deterministic fallback
│   │   ├── schema.py         #   Unified JSON schema + aliases
│   │   ├── extract.py        #   File extraction (csv/json/yaml/txt/pdf/docx/xlsx)
│   │   └── cleaner.py        #   Raw -> unified schema
│   ├── risk_engine/          # Pure-Python math (scoring, financial, poisson,
│   │                         #   pert, monte_carlo, residual_risk, control_effectiveness)
│   └── pipeline/             # Stage 2-5 orchestration + exports
│       ├── controls.py       #   Control catalog + budget optimizer
│       ├── risk.py           #   Stage 2 engine
│       ├── compliance.py     #   Stage 3 mappings
│       ├── policy.py         #   Stage 4 policy pack
│       ├── access.py         #   Stage 5 access/incident/quiz
│       └── exports.py        #   DOCX/PDF/XLSX/JSON export
├── frontend/
│   ├── index.html            # 6-tab sidebar
│   └── assets/{css/styles.css, js/app.js}
├── data/samples/             # nilecart_ecommerce.json, nilecare_clinics.csv
├── tests/                    # test_risk_engine.py, test_pipeline.py
└── requirements.txt
```

## Risk Engine (all deterministic Python)

- **Risk Score** = Likelihood × Impact (1–5, 5×5 matrix)
- **SLE** = Asset Value × Exposure Factor
- **ALE** = SLE × ARO
- **Poisson** P(≥1 event) = 1 − exp(−λ)
- **PERT** Expected = (O + 4M + P) / 6
- **Monte Carlo** seeded simulation with P90/P95 percentiles
- **Control effectiveness** = f(design, implementation, operating, evidence)
- **Residual risk** = inherent × control reductions (overlap-aware, damped)
- **Budget optimizer** = 0/1 knapsack selecting the best controls within budget

## Sample data

Two fictional organizations ship in `data/samples/`:
- `nilecart_ecommerce.json` — e-commerce (payment/PII/web risks)
- `nilecare_clinics.csv` — healthcare clinics (messy CSV: typos, mixed case,
  inconsistent department names, patient-data risks)

All sample data is fictional and for educational purposes only. Egyptian PDPL
requirements are derived from a verified English translation of Law No. 151 of
2020 (ILO NATLEX EGY111246) — this is an academic aid, not legal advice.

## Contributors & attribution

This repository publishes a collaborative academic project. Ahmed Ehab Talaat contributed as a member of the development team. Original team repository: [PM-CyberSec/PolicyGenerator](https://github.com/PM-CyberSec/PolicyGenerator) (access may be restricted).

## Project status

Educational prototype. Automated tests passed in the documented local run above. Compliance mappings are learning aids, not certification or legal advice.
