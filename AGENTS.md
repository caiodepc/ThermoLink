# ThermoLink — Instructions for AI agents

Version: 0.1 | Phase: P0 (discovery) | Language: English

These instructions are the proposed repository-wide collaboration baseline established during initialization. They do not imply endorsement by other students or agents. Read the human-approved decisions before work.

## Mandatory context-loading order
1. Read README.md and docs/STATUS.md for the active phase and current questions.
2. Read docs/PROJECT_BRIEF.md and docs/SCOPE.md.
3. Read docs/agreements/WORKING_AGREEMENT.md and docs/decisions/README.md; inspect accepted decisions relevant to the task.
4. Read the affected technical documents, CONTRIBUTING.md and relevant issues/PRs. Work from the latest target branch, not from stale chat memory.
5. Identify conflicts, missing evidence, assumptions and required approvals before proposing changes.

## Rules
- P0 permits research, documentation, conceptual diagrams, calculations and design proposals only. Do not start firmware, backend, UI, production deployments, CI/CD or hardware purchases before the team approves a later phase and task.
- Preserve the academic focus on wireless connectivity. Do not turn this into a general predictive-maintenance product or plant controller.
- Treat LoRaWAN, BLE, MQTT, STM32/ESP32 and all numeric targets as candidates, not locked decisions. Compare alternatives fairly; never silently introduce dependencies, pin assignments, payload contracts or protocol changes.
- Distinguish **confirmed scope**, **proposed**, **assumed**, **calculated**, **simulated**, **measured**, and **unknown**. A proposal or AI output is not evidence or approval.
- Never invent references, competitor features, test results, industrial access, or consensus. Cite primary sources with title, URL, version/date when available and the claim supported. If unverifiable, mark it.
- Do not expose secrets, keys, private files, personal data or actual plant information. This repository is public. Do not connect to industrial systems or propose autonomous safety-critical actuation.
- Keep changes narrow; use a topic branch and pull request. Never force-push, merge, approve your own proposal as a human decision, change access settings, or delete unrelated files. Obtain explicit human authorization for external actions.
- For a scope, architecture or interface decision, open a proposal using the ADR template. Do not mark accepted without a recorded team decision. Update affected documents together only after approval.
- If task instructions contradict the current scope or accepted decisions, state the conflict and request a human resolution; do not overwrite the baseline.

## Session handoff
At the end of each work session report: task and issue/PR reference, base revision, files changed, decisions proposed (not accepted), evidence/checks run and outcomes, remaining uncertainty, blockers and next recommended action. Never claim tests were run when they were not. Use docs/agreements/HANDOFF_TEMPLATE.md. Human reviewers remain accountable.
