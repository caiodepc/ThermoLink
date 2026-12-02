# Scope and candidate requirements

**Status:** proposed for review. IDs are stable discussion handles, not approved specifications.

## Scope boundary
Core concept: pump condition and water circulation/temperature, local feature extraction, wireless telemetry, remote visualization, connectivity study. Optional: BLE diagnostics, buffering, pressure, second node, thermal calculation and adaptive reporting prototype. Future only: ML fault classification, fan/cooling tower instrumentation, redundant gateways, SCADA integration research. No live plant connection, automatic control, alarm interlock or certification. No purchases or implementation in P0.

## Candidate requirements

| ID | Requirement | Proposed verification |
|---|---|---|
| R-01 | Observe vibration, flow and two water temperatures | Compare readings with safe bench references |
| R-02 | Extract local vibration indicators (RMS, optionally FFT peak) | Known signal and repeatability test |
| R-03 | Transmit compact time-associated telemetry | Decode known test vectors |
| R-04 | Display equipment state and data freshness separately | Simulate normal, abnormal and missing data |
| R-05 | Compare wireless options by coverage, reliability, latency, energy and complexity | Evidence-based matrix and link calculations |
| R-06 | Assess event-aware versus fixed periodic reporting | Identical workload, record messages and airtime |
| R-07 | Investigate offline buffering and duplicate handling | Controlled lab outage/recovery (if implemented) |
| R-08 | Investigate authorized local detailed retrieval | BLE or alternative comparison (optional) |
| R-09 | Protect data and device identities | Document threat assumptions, secure configuration, no committed secrets |
| R-10 | Preserve independent plant safety/control | Architecture review; monitoring only |

## Candidate quantitative targets (not agreed)
- Nominal PDR >= 95%; nominal scenario and sample size TBD.
- 100 m open-space demo range if practicable; not an industrial coverage guarantee.
- Compact payload around 20 bytes (application only; no binding format).
- Report end-to-end delay distribution, airtime and mean current; no critical deadline guarantees.
- Compare adaptive and periodic reporting with equivalent observation requirements. Quantify missed/delayed events, not only savings.
- Select actual reporting intervals after airtime, regional channel access and gateway constraints are checked.

## Phase gate
Before implementation the team records: agreed use cases, instrumentation, network choice and alternatives, available hardware/gateway, deployment region, data schema, test scope, budget, roles and acceptance criteria. Any change to scope or acceptance criteria requires a reviewed proposal. No individual or AI may silently promote a candidate requirement.
