# MEDDPICC Deal Qualifier Pilot

An evidence-based sales qualification tool that evaluates B2B sales opportunities using the MEDDPICC framework.

## Features

- Evaluates all 8 MEDDPICC qualification pillars.
- Uses a 100-point scoring rubric.
- Provides evidence-based scoring.
- Identifies missing qualification evidence and deal risks.
- Generates 3 targeted discovery questions for the next sales call.
- Classifies opportunities as Commit, Upside, or At Risk.

## MEDDPICC Scoring

| Pillar | Maximum Points |
|---|---:|
| Metrics | 15 |
| Economic Buyer | 15 |
| Decision Criteria | 10 |
| Decision Process | 10 |
| Paper Process | 15 |
| Implied Pain | 15 |
| Champion | 10 |
| Competition | 10 |
| **Total** | **100** |

## Forecast Classification

- **Commit:** 80–100 points
- **Upside:** 55–79 points
- **At Risk:** Below 55 points

## Repository Structure

```text
meddpicc-deal-qualifier-pilot/
├── README.md
├── plugin.json
├── .codex-plugin/
│   └── plugin.json
└── skills/
    └── meddpicc-sales/
        ├── SKILL.md
        └── references/
            └── MEDDPICC_Scoring_Rubric.md
```

## How to Use

1. Provide a sales call transcript or deal notes.
2. The plugin evaluates the opportunity against all 8 MEDDPICC pillars.
3. Review the evidence and scores.
4. Identify qualification gaps and deal-closing risks.
5. Use the 3 targeted discovery questions in the next sales call.

## Scoring Principles

- Award points only when supported by explicit evidence.
- Mark missing information clearly.
- Do not invent evidence or assumptions.
- Follow the authoritative MEDDPICC scoring rubric.

## Privacy

This project is intended for private use. Do not upload confidential customer information or sensitive sales transcripts to an unauthorized repository.
