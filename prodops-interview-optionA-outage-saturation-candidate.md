# Prod Ops Live Coding Test (Candidate Handout)

## Duration
60 minutes

## Scenario
You are on-call for a production platform. Users report intermittent 5xx errors and slow requests.

You have one mixed-format log dataset and must provide a fast, reliable incident assessment under time pressure.

## Input Dataset
- `planning/Sprint 34/tickets/sample-logs/prodops-optionA-outage-saturation-logs.txt`

## Your Tasks
In 30 minutes, produce:
1. Incident timeline (key events by timestamp).
2. Most likely root cause(s) with confidence level.
3. Immediate containment plan (safe first actions).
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
- You may use shell tools and/or Python.
- Optimize for operational safety and speed.

## Evaluation Focus
- Technical accuracy and reproducibility.
- Incident triage quality and operational judgment.
- Communication clarity under pressure.
- Practicality of mitigation and evidence capture.

## Deliverable Quality Bar
- Separate evidence from assumptions.
- Prioritize blast-radius reduction first.
- Keep recommendations safe and reversible.
- Make outputs understandable by another on-call engineer.
