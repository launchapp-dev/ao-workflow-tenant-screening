# Tenant Screening Pipeline — Project Context

This is an AO workflow example that automates the end-to-end rental application screening lifecycle for property managers.

## What This Pipeline Does

Automates tenant evaluation from application receipt through document drafting:
1. Validates rental application completeness
2. Verifies employment and income from provided documents
3. Assesses rental history and reference quality
4. Produces a holistic risk score (0–100) using structured sequential reasoning
5. Generates a professional landlord-ready screening report
6. Routes conditional approvals to a landlord review gate
7. Drafts the appropriate legal document (lease, denial notice, or waitlist notice)

## Directory Structure

```
tenant-screening/
├── .ao/workflows/           # AO workflow configuration
│   ├── agents.yaml          # 6 specialized screening agents
│   ├── phases.yaml          # 8 phases (agents, commands, manual gate)
│   ├── workflows.yaml       # Pipeline with rework loops and decision routing
│   └── mcp-servers.yaml     # filesystem, sequential-thinking, memory
├── data/
│   ├── application.json           # INPUT: Applicant's rental application
│   ├── property-criteria.json     # INPUT: Screening criteria for this property
│   ├── validated-application.json # GENERATED: Parsed/validated application
│   ├── employment-verification.json # GENERATED: Employment verification results
│   ├── reference-report.json      # GENERATED: Rental history assessment
│   ├── risk-assessment.json       # GENERATED: Risk score and recommendation
│   └── landlord-decision.json     # MANUAL: Landlord's decision (conditional cases)
├── documents/
│   ├── screening-report.md        # GENERATED: Full landlord-ready screening report
│   ├── lease-agreement.md         # GENERATED: Draft lease (approved)
│   ├── denial-notice.md           # GENERATED: FCRA adverse action notice (denied)
│   └── waitlist-notice.md         # GENERATED: Waitlist acknowledgment
├── supporting-documents/          # Applicant-provided documents
│   ├── pay-stub-jan-2026.md
│   ├── pay-stub-feb-2026.md
│   ├── employment-verification-letter.md
│   └── landlord-reference-maple-ridge.md
└── templates/
    └── lease-template.md          # Base template for lease drafting
```

## Running the Pipeline

```bash
cd examples/tenant-screening
ao daemon start
ao workflow run tenant-screening
```

Or queue via the parent repo:
```bash
ao queue enqueue --title "tenant-screening" --workflow-ref tenant-screening
```

## Fair Housing Compliance

**CRITICAL**: All agents in this pipeline are instructed to evaluate ONLY objective, documented criteria:
- Income-to-rent ratio
- Employment stability and tenure
- Rental history and eviction record
- Document completeness and consistency
- Property-specific criteria (pets, occupancy, lease terms)

**NEVER** reference or consider race, color, national origin, religion, sex, familial status, disability, or any other protected class characteristic. Any adverse action notices must cite specific, objective, documented reasons only.

## Decision Flow

```
receive-application
    ↓ complete
verify-employment ←────────────────┐
    ↓ verified          rework     │
check-references                   │
    ↓                              │
score-risk ────────────────────────┘
    ↓ approved/conditional/denied
generate-report
    ↓ conditional       ↓ approved/denied
landlord-review    draft-documents
    ↓ (all verdicts)
draft-documents
```

Failure path: verify-employment → fail → reject-application (command phase, logs rejection)

## Customizing for Your Property

1. Update `data/property-criteria.json` with your property's actual criteria
2. Replace `data/application.json` with real application data
3. Add actual applicant documents to `supporting-documents/`
4. Adjust income thresholds, pet policy, and lease terms in property-criteria.json

## Agent Model Selection

- **Haiku**: application-intake, reference-checker, report-generator, lease-drafter — validation and document tasks
- **Sonnet**: employment-verifier, risk-scorer — complex reasoning, income analysis, holistic risk assessment
