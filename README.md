# Tenant Screening Pipeline

Automates the end-to-end rental application screening lifecycle — from application intake through employment verification, rental history review, holistic risk scoring, landlord-ready report generation, and lease or adverse action notice drafting.

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TENANT SCREENING PIPELINE                        │
└─────────────────────────────────────────────────────────────────────┘

 data/application.json ──► RECEIVE-APPLICATION (application-intake)
 data/property-criteria.json    │ haiku
                                │ complete ──────────────────────────┐
                                │ incomplete ──► loop (max 3x)       │
                                                                      │
         ┌────────────────────────────────────────────────────────────┘
         │
         ▼
    VERIFY-EMPLOYMENT (employment-verifier)
    sonnet + sequential-thinking MCP
         │
         ├─ verified ──────────────────────────────────────────────────┐
         ├─ rework ──► RECEIVE-APPLICATION (re-request docs, max 2x)  │
         └─ fail ───► REJECT-APPLICATION (command: log rejection)      │
                                                                       │
         ┌─────────────────────────────────────────────────────────────┘
         │
         ▼
    CHECK-REFERENCES (reference-checker)
    haiku
         │
         ▼
    SCORE-RISK (risk-scorer)
    sonnet + sequential-thinking + memory MCP
         │
         ├─ approved ──────────────────────────────────────────────────┐
         ├─ conditional ───────────────────────────────────────────────┤
         ├─ denied ────────────────────────────────────────────────────┤
         └─ rework ──► VERIFY-EMPLOYMENT (re-verify, max 2x)          │
                                                                       │
         ┌─────────────────────────────────────────────────────────────┘
         │
         ▼
    GENERATE-REPORT (report-generator)
    haiku
    writes: documents/screening-report.md
         │
         ├─ approved/denied ───────────────────────────────────────────┐
         └─ conditional ──► LANDLORD-REVIEW (manual gate)             │
                                 │                                     │
                                 │ approved/denied/waitlisted          │
                                 │                                     │
         ┌───────────────────────┘─────────────────────────────────────┘
         │
         ▼
    DRAFT-DOCUMENTS (lease-drafter)
    haiku
         │
         ├─ approved ──► documents/lease-agreement.md
         ├─ denied ────► documents/denial-notice.md (FCRA-compliant)
         └─ waitlisted ► documents/waitlist-notice.md
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **application-intake** | claude-haiku-4-5 | Validates application completeness, inventories documents, writes validated-application.json |
| **employment-verifier** | claude-sonnet-4-6 | Cross-references pay stubs, employment letters, and tax docs; calculates income-to-rent ratio |
| **reference-checker** | claude-haiku-4-5 | Reviews rental history, landlord references, eviction record against property criteria |
| **risk-scorer** | claude-sonnet-4-6 | Holistic 5-factor risk assessment (0–100 score) using sequential-thinking MCP |
| **report-generator** | claude-haiku-4-5 | Produces landlord-ready screening report with findings, score, and recommendation |
| **lease-drafter** | claude-haiku-4-5 | Drafts lease agreement, FCRA denial notice, or waitlist notice based on final decision |

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Multi-agent pipeline** | 6 specialized agents, each with a focused role |
| **Decision contracts** | verify-employment (verified/rework/fail), score-risk (approved/conditional/denied/rework), generate-report (approved/conditional/denied) |
| **Manual approval gate** | landlord-review phase for conditional approvals |
| **Rework loops** | receive-application ↔ verify-employment, verify-employment ↔ score-risk |
| **Phase routing (on_verdict)** | approved/denied skip landlord-review; fail routes to reject-application |
| **Command phase** | reject-application logs rejection to JSON for audit trail |
| **Multi-model routing** | Haiku for validation/docs, Sonnet for complex reasoning |
| **Sequential-thinking MCP** | Structured multi-factor risk scoring in score-risk phase |
| **Memory MCP** | Application pipeline state tracking and waitlist management |
| **max_rework_attempts** | Prevents infinite loops on document resubmission |
| **Compliance-by-design** | Fair housing guardrails baked into every agent's system prompt |

## Quick Start

```bash
# From the ao-examples root
cd examples/tenant-screening

# Start the AO daemon
ao daemon start

# Run the screening pipeline (uses data/application.json as input)
ao workflow run tenant-screening

# Watch progress
ao daemon stream --pretty
```

### Customizing the Input

Replace the sample data with real applicant data:

```bash
# Edit the application
vim data/application.json

# Edit the property criteria (income threshold, pet policy, etc.)
vim data/property-criteria.json

# Add applicant-provided documents
cp /path/to/paystubs.pdf supporting-documents/
```

## Requirements

### No External API Keys Needed

All MCP servers in this example are free and require no authentication:

| MCP Server | Package | Purpose |
|---|---|---|
| filesystem | `@modelcontextprotocol/server-filesystem` | Read/write all data and document files |
| sequential-thinking | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for risk scoring |
| memory | `@modelcontextprotocol/server-memory` | Pipeline state and waitlist tracking |

### Prerequisites

- Node.js 18+ (for npx)
- AO daemon installed
- Claude API key (set in environment as `ANTHROPIC_API_KEY`)

## Decision Routing Explained

### Standard Flow (approved)
application → verify → references → **score: approved** → report → **skip landlord-review** → lease

### Conditional Flow
application → verify → references → **score: conditional** → report → **landlord-review** → lease or denial

### Denial Flow
application → verify → references → **score: denied** → report → **skip landlord-review** → denial notice

### Document Fraud Flow
application → verify → **fail** → **reject-application** (command phase, logs to data/rejection-log.json)

### Rework Flow (missing docs)
application → **verify: rework** → receive-application (re-request docs) → verify (up to 2x)

## Fair Housing Compliance

This pipeline is built with fair housing compliance as a first-class concern:
- Every agent's system prompt explicitly prohibits consideration of protected class characteristics
- Denial notices use only objective, documented criteria (income ratio, eviction history, etc.)
- All decisions are logged with reasoning for 7-year audit retention
- FCRA adverse action notice language is required in all denial documents
- Consistent criteria are applied equally to all applicants

## Data Model

### application.json
Key fields: `applicant`, `employment` (employer, salary, start_date), `rental_history[]`, `eviction_history`, `pets`, `references[]`, `supporting_documents_provided[]`

### property-criteria.json
Key fields: `income_requirements.minimum_income_to_rent_ratio`, `rental_history_requirements.eviction_lookback_period_years`, `pet_policy`, `occupancy_limits.maximum_occupants`, `lease_terms`

### risk-assessment.json (generated)
Key fields: `overall_risk_level`, `risk_score` (0–100), `factor_scores`, `disqualifying_conditions[]`, `recommendation`, `reasoning`, `conditions_if_conditional[]`
