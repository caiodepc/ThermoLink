# Project brief

**Status:** concept baseline, pending team review | 2 December 2026

## Context
Steam-cycle thermal power plants reject heat from the condenser to a cooling system. For this study, assume a recirculating water loop with a circulation pump, heat exchanger/condenser, cooling tower and reservoir. Other plant configurations exist; no real facility is selected.

Equipment degradation can impair circulation or heat removal. Retrofitting wired sensors may be inconvenient in dispersed or obstructed locations. Wireless monitoring may supplement existing instrumentation without replacing plant control or protection.

## Proposed service
ThermoLink is a distributed wireless condition-monitoring concept for maintenance teams. It observes pump vibration and cooling-water flow and temperature, optionally pressure, equipment temperature and fan vibration. Local processing produces compact indicators; a platform correlates observations, flags anomalies and presents trends and communication health. A technician may retrieve more detailed data locally.

Primary users: maintenance technicians and reliability engineers. Benefits to investigate: visibility of gradual degradation, targeted inspection, reduced unnecessary radio traffic and practical retrofit. No claims of avoided downtime, savings or diagnostic accuracy are established.

## Research question
How can a wireless sensor network adapt its transmissions to the mechanical, hydraulic and thermal state of a cooling circuit while balancing reliability, latency, coverage and energy consumption?

## Differentiation hypothesis
Combine multiparameter condition assessment with risk-aware reporting (normal, degradation, anomaly) and optional local high-detail retrieval. Compare it with fixed periodic reporting under the same conditions. Similar industrial products already exist: originality must be demonstrated by evidence, not asserted.

## Use cases
- UC-01: observe normal pump/circuit state and trends.
- UC-02: detect an unusual vibration or reduced flow and notify maintenance.
- UC-03: correlate timestamped observations into a preliminary diagnostic hypothesis.
- UC-04: identify stale data and recover buffered records after a simulated outage.
- UC-05: retrieve detailed vibration data during a local maintenance session (optional).
- UC-06: compare reporting strategies in a controlled laboratory setting.

An anomaly indication is not a confirmed fault classification. Operating point, pump speed, thermal load and sensor uncertainty may affect readings. No prediction of remaining useful life is promised.

## Deliverable
An engineering study focused on connectivity, with an optional safe laboratory proof of concept if requested. See [academic deliverables](ACADEMIC_DELIVERABLES.md) and [scope](SCOPE.md).
