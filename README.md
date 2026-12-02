# ThermoLink

**Wireless IoT monitoring for thermal power plant cooling systems**

Academic engineering project — ISMIN, Mines Saint-Étienne — Wireless Communication Solutions for IoT (2026–2027).

**Current phase: P0 — shared understanding and scope definition.** No implementation or hardware stack has been approved. The repository is a collaboration workspace for four students and their AI assistants.

## The concept

ThermoLink studies a distributed, non-critical monitoring layer for cooling-water circulation equipment. It aims to correlate mechanical (vibration), hydraulic (flow, optionally pressure) and thermal measurements to support maintenance decisions. A recirculating water loop with a pump, condenser and cooling tower is the initial reference scenario, not a confirmed plant design.

The research focus is wireless connectivity: compare technologies, characterize exchanged data and evaluate reliability, energy, coverage, latency and adaptive transmission. A safe, small-scale laboratory demonstrator may be built if required.

## Start here

- [Project brief](docs/PROJECT_BRIEF.md) — problem, users, value and research question.
- [Scope and requirements](docs/SCOPE.md) — boundaries, candidate requirements and acceptance criteria.
- [Concept architecture](docs/CONCEPT_ARCHITECTURE.md) — functional layers, data flows and open design options.
- [Connectivity study](docs/CONNECTIVITY_STUDY.md) — comparison plan and validation method.
- [Academic deliverables](docs/ACADEMIC_DELIVERABLES.md) — the four required study stages.
- [Project status and questions](docs/STATUS.md) — current phase and next group decisions.
- [Contribution guide](CONTRIBUTING.md) and [AI agent instructions](AGENTS.md) — read before making changes.
- [Decision register](docs/decisions/README.md) — proposals and accepted decisions.
- [Team and AI working agreement](docs/agreements/WORKING_AGREEMENT.md) — collaboration rules for review.

## Important boundaries

ThermoLink is a monitoring and maintenance-support concept, not a safety system or plant controller. No live industrial deployment, operational technology access, credentials, real plant layouts or automatic equipment actuation are in scope. All performance targets and architectures are provisional until reviewed by the team; no experimental results exist yet.

Repository working language: English. The instructor's required deliverable language is a separate matter.

See the status page before starting any work. The group, not an AI assistant, approves implementation decisions.
