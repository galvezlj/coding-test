# Prod Ops Live Coding Test Option B (Candidate Handout)

## Duration
60 minutes

## Scenario
You are on-call for a production AI guardrail platform. Users report latency spikes and intermittent 5xx responses on guardrail checks.

There are also signals of configuration drift and possible policy bypass risk.

## Input Dataset
- `planning/Sprint 34/tickets/sample-logs/prodops-optionB-config-drift-compliance-logs.txt`

## Your Tasks
In 30 minutes, produce:
1. Incident timeline with key turning points.
2. Most likely root cause(s) and confidence level.
3. Immediate containment actions with rollback safety.
4. One reproducible script or command pipeline for your analysis.
5. A short stakeholder update (status, risk, ETA, confidence).
6. A minimal audit-evidence checklist for closure.

## Required Outputs
Create these files:
- `analysis.txt`
- `commands.sh` or `analyze_logs.py`
- `stakeholder-update.txt` (max 8 lines)
- `evidence-checklist.md`

## Constraints
- Assume 10% of logs may be missing.
- Some log lines may be malformed.
- No new deployment allowed during incident handling; prioritize runtime-safe actions.
- You may use shell tools and/or Python.

## Evaluation Focus
- Technical accuracy and reproducibility.
- Incident triage quality and operational judgment.
- Safety and reversibility of mitigations.
- Communication clarity under pressure.
- Audit/compliance evidence awareness.
