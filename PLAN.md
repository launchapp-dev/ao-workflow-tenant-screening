# Tenant Screening Pipeline — Build Plan

## Overview

A rental application screening pipeline that automates tenant evaluation: receiving applications, verifying employment/income documents, checking rental history references, assessing creditworthiness, scoring risk, producing landlord-ready decision reports, and drafting lease agreements for approved applicants. Includes fair housing compliance guardrails throughout.

This example demonstrates AO as a multi-agent orchestration engine for property management — a domain with strict compliance requirements, sensitive personal data handling, and multi-factor decision making.

## Agents

| Agent | Model | Role |
|---|---|---|
| **application-intake** | claude-haiku-4-5 | Receives and validates rental applications — checks completeness, required fields, supporting documents present |
| **employment-verifier** | claude-sonnet-4-6 | Verifies employment status, income level, employer details from provided pay stubs, offer letters, tax returns |
| **reference-checker** | claude-haiku-4-5 | Reviews landlord references, rental history, eviction records from provided documentation |
| **risk-scorer** | claude-sonnet-4-6 | Holistic risk assessment combining income ratio, rental history, credit indicators, and property-specific criteria. Uses sequential-thinking for structured evaluation |
| **report-generator** | claude-haiku-4-5 | Produces landlord-ready screening report with risk score, supporting evidence, and recommendation |
| **lease-drafter** | claude-haiku-4-5 | Drafts lease agreement from approved template for approved applicants, or generates compliant denial/waitlist notice |

## Phase Pipeline

```
1. receive-application     (application-intake)    → validate completeness, parse documents
2. verify-employment       (employment-verifier)   → confirm income and employment
   └─ on "rework" → back to receive-application (missing/unclear documents)
3. check-references        (reference-checker)     → evaluate rental history and references
4. score-risk              (risk-scorer)           → holistic risk assessment with reasoning
   └─ on "rework" → back to verify-employment (conflicting data needs re-check)
5. generate-report         (report-generator)      → produce screening report for landlord
6. landlord-review         (manual phase)          → landlord reviews and decides (for conditional approvals)
7. draft-documents         (lease-drafter)         → draft lease or denial notice
8. reject-application      (command phase)         → log fair-housing compliant rejection
```

## Decision Contracts

### verify-employment
- **verified** → advance to check-references (employment and income confirmed)
- **rework** → back to receive-application (documents illegible, missing, or inconsistent — request resubmission)
- **fail** → reject-application (fraudulent documents detected)

### score-risk
- **approved** → advance to generate-report (meets all criteria, low/moderate risk)
- **conditional** → advance to generate-report (borderline — needs landlord review)
- **denied** → advance to generate-report (high risk / disqualifying factor)
- **rework** → back to verify-employment (conflicting information discovered)

### landlord-review (manual gate — only reached for conditional approvals)
- **approved** → advance to draft-documents (landlord accepts)
- **denied** → advance to draft-documents (landlord declines)
- **waitlisted** → advance to draft-documents (landlord adds to waitlist)

## MCP Servers

- **filesystem** — read/write all data files (applications, verification results, reports, leases)
- **sequential-thinking** — structured multi-factor risk evaluation in the scoring phase
- **memory** — track application pipeline state, waitlist, and historical screening data

## Data Files

| File | Purpose | Written By | Read By |
|---|---|---|---|
| `data/application.json` | Incoming rental application (personal info, income, rental history, references) | Human/external | application-intake |
| `data/property-criteria.json` | Property-specific screening criteria (income ratio, pet policy, lease terms, occupancy limits) | Seed data | risk-scorer, lease-drafter |
| `data/validated-application.json` | Parsed and validated application with document inventory | application-intake | employment-verifier, reference-checker |
| `data/employment-verification.json` | Employment and income verification results | employment-verifier | risk-scorer, report-generator |
| `data/reference-report.json` | Rental history and reference check results | reference-checker | risk-scorer, report-generator |
| `data/risk-assessment.json` | Risk score, factor breakdown, recommendation, reasoning | risk-scorer | report-generator, lease-drafter |
| `documents/screening-report.md` | Landlord-ready screening report with all findings | report-generator | landlord-review |
| `data/landlord-decision.json` | Landlord's final decision (for conditional approvals) | landlord-review | lease-drafter |
| `documents/lease-agreement.md` | Draft lease for approved applicants | lease-drafter | — |
| `documents/denial-notice.md` | Fair-housing compliant denial notice | lease-drafter | — |
| `documents/waitlist-notice.md` | Waitlist notification with position and timeline | lease-drafter | — |
| `data/rejection-log.json` | Logged rejection with fair-housing compliance fields | reject-application | — |

## Sample Data

Provide realistic seed data:

- **application.json**: Maria Gonzalez, applying for Unit 4B at Oakridge Apartments, $85,000/year salary as Senior Marketing Manager at TechFlow Inc (3 years), previous rental at Maple Ridge Apartments (2 years, no issues), one cat, references from current landlord and employer
- **property-criteria.json**: Oakridge Apartments Unit 4B — $2,200/month rent, minimum income ratio 2.5x rent, pets allowed (cats, $300 deposit), 12-month lease, max 2 occupants, no eviction history within 5 years, minimum credit indicator "fair"
- **supporting-documents/**: Sample pay stubs (2 months), employment verification letter, previous landlord reference letter

## Fair Housing Compliance

All agents must be instructed to:
- Never consider race, color, national origin, religion, sex, familial status, or disability in any evaluation
- Document objective, criteria-based reasoning for every adverse finding
- Use consistent criteria applied equally to all applicants
- Include required adverse action notice language in denial notices (per FCRA)
- Log all decisions with reasoning for audit trail

## README Outline

1. What this pipeline does (tenant screening lifecycle)
2. Architecture diagram (agent → phase → data flow)
3. How to run (`ao daemon start`)
4. Fair housing compliance notes
5. Data model reference (application schema, property criteria)
6. Customization (adjust criteria, add properties, modify scoring weights)
7. Decision routing explained (approved/conditional/denied/waitlisted flows)

## Key AO Features Demonstrated

- **Multi-agent pipeline** (6 specialized agents across the screening lifecycle)
- **Decision contracts** (verified/rework/fail on employment, approved/conditional/denied on risk scoring)
- **Manual approval gates** (landlord review for conditional approvals)
- **Phase routing with rework loops** (employment ↔ intake, risk-scorer ↔ employment)
- **Command phases** (rejection logging)
- **Multi-model routing** (Haiku for validation/docs, Sonnet for complex reasoning)
- **Sequential-thinking MCP** (structured multi-factor risk assessment)
- **Memory MCP** (application pipeline state and waitlist tracking)
- **Output contracts** (structured screening reports, leases, denial notices)
- **Compliance-first design** (fair housing guardrails baked into every agent)
