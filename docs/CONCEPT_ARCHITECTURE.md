# Concept architecture

**Status: proposed, not an implementation specification.**

## Physical process (illustrative)
```mermaid
flowchart LR
  Turbine -->|Steam| Condenser
  Condenser -->|Hot cooling water| Tower[Cooling tower]
  Tower -->|Cooled water| Reservoir
  Reservoir --> Pump[Circulation pump]
  Pump -->|Cooling water| Condenser
  Condenser -->|Condensate to steam cycle| Return[Feedwater system]
  Pump -.-> M[Vibration sensor]
  Pump -.-> H[Flow sensor]
  Condenser -.-> T[Inlet and outlet temperatures]
```

This is a conceptual reference loop, not a real plant layout. The steam/condensate circuit is separate from the cooling-water circuit.

## Functional data path
```mermaid
flowchart TD
  S[Mechanical, hydraulic and thermal sensors] --> E[Edge acquisition and features]
  E --> B[Local buffer and reporting policy]
  B -->|Candidate: LoRaWAN| G[Gateway]
  G --> N[Network and application services]
  N -->|Candidate: MQTT over IP| A[Analytics and storage]
  A --> D[Dashboard and maintenance notifications]
  B <-->|Candidate: BLE| L[Authorized local diagnostic client]
```

The proposed LoRaWAN path uses a gateway, network and application server. A private gateway and Ethernet/IP backhaul are candidates. MQTT is an application-layer integration protocol, not the radio link. LoRa point-to-point is not equivalent to LoRaWAN; if used for a demo, explicitly identify the difference. BLE may support detailed local data access; it does not automatically provide remote connectivity.

## Edge computation
Acquire samples with documented units, timestamp and sensor calibration; remove DC/gravity as appropriate before vibration RMS; use a windowed spectrum if FFT is investigated. Report feature values and quality flags. Three 16-bit axes at 1 kHz produce 48 kbit/s of raw data, or 1.8 MB in five minutes (decimal units), before overhead. A 20-byte summary is illustrative and cannot reconstruct raw waveforms.

Estimate thermal transfer under suitable near-steady conditions: Q_dot = rho * V_dot * cp * (T_out - T_in), where flow is in m^3/s and the temperatures refer to the same component and flow direction. Temperature difference alone does not establish efficiency or equipment failure.

## Reporting behavior
```mermaid
stateDiagram-v2
  [*] --> Normal
  Normal --> Degradation: sustained deviation
  Degradation --> Normal: recovery with hysteresis
  Degradation --> Anomaly: persistent or severe deviation
  Normal --> Anomaly: severe threshold
  Anomaly --> Degradation: sustained recovery
```
Normal: infrequent summaries. Degradation: more frequent or richer reports. Anomaly: prioritized event subject to radio limits, not guaranteed immediate delivery. Connection health is a separate state; a disconnected sensor does not imply a failed or healthy pump. Store and recover timestamped records with bounded capacity and deduplication if implemented.

## Candidate information model
Device/asset identity, observation time, sequence, feature type and unit, scaled value, state, quality flags, battery and optional radio metadata. Gateway RSSI/SNR are received-link metadata, not necessarily application payload. Schema version, endianness, scaling, missing values, security and time synchronization remain open. Cross-node correlation requires defined time alignment.

## Prototype concept
A small low-voltage pump, reservoir, tubing, flow sensor, two temperature sensors and accelerometer; optional radiator/fan or safe controlled thermal source. Start with one node and add a second if useful for radio evaluation. Use safe external vibration stimuli and valve settings within pump limits; never induce destructive faults. Board, firmware framework, protocol stack, gateway, dashboard and exact wiring are not selected.
