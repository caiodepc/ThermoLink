# Connectivity study plan

**Status: research agenda.** No protocol, hardware or supplier is selected.

## Options to evaluate

| Candidate | Why study it | Limitations to investigate |
|---|---|---|
| LoRaWAN (EU868 if tested in France) | Low-rate, wide-area telemetry; private network possible | Airtime, channel access, collisions, downlink windows, coverage survey |
| BLE | Local diagnostics, short bursts of richer data | Range, coexistence, authenticated access |
| Wi-Fi | IP-native, larger data transfer | Power, access point availability, coverage |
| Zigbee | Low-power mesh | Router placement, shared-band interference, maintenance |
| WirelessHART | Industrial mesh and scheduled communication | Hardware/access cost, commissioning, interoperability |
| NB-IoT / LTE-M | Operator-managed wide-area alternatives | Coverage, subscription, power/latency, site policy |
| Wired baseline | Existing industrial instrumentation reference | Retrofit and installation constraints |

The provisional hybrid LoRaWAN + BLE with IP backhaul is a hypothesis, not a decision. A single-radio prototype may be preferable if resources are limited.

## Competitive research
Investigate primary manufacturer documentation for Advantech WISE-2410 (wireless vibration monitoring), Emerson AMS Wireless Vibration Monitor and Plantweb Insight Cooling Tower (industrial condition and cooling monitoring). Confirm exact versions, connectivity, capabilities and limitations. Do not interpret undocumented features as absent. Compare application coverage, sensor types, topology, radio parameters, security, adaptive reporting, infrastructure, local diagnostics, and evidence quality. These are research leads, not verified claims in this repository.

## Radio and data analysis
- Link budget in dB/dBm: received power = TX power + antenna gains - propagation and other losses. Compare with receiver sensitivity and required margin; free-space model is a baseline only.
- FSPL = 32.44 + 20 log10(f_MHz) + 20 log10(d_km). Industrial metal, multipath and obstructions require separate assumptions or measured losses.
- Compare data rate, bandwidth, modulation, access mechanism, topology, uplink/downlink, frames, security and application overhead.
- For LoRaWAN, study spreading factor, bandwidth, coding rate, packet airtime, Class A reception windows and ADR. Distinguish link adaptation from application reporting adaptation. Validate regional regulatory constraints against current applicable sources before transmission.
- Quantify energy by phase: I_avg = sum(I_i * t_i) / T. Include sensing, processing, idle, radio and retries. Battery-life estimates require usable capacity and conditions.
- Define PDR as unique application packets received divided by packets sent. Distinguish packet loss from BER. Measure latency using a stated time reference and percentile statistics. Report RSSI/SNR with receiver and configuration.
- For adaptive reporting, compare fixed and event-aware policies on the same input trace. Include airtime, messages, delay, missed events, recovery and power; no guaranteed savings.

## Validation plan
Use only approved lab equipment and network. Establish nominal baseline, compare distance/obstacles, vary reporting mode, simulate loss of connectivity, observe safe physical changes. Document test configuration, sample counts, raw observations, exclusions and uncertainty. All target values and test results are TBD. No actual plant test is proposed.

## Sources to consult
- Course Session 1 (20 Nov 2026), Session 2 (2 Dec 2026), group-work instructions.
- LoRa Alliance specifications and regional parameters: https://resources.lora-alliance.org/
- Bluetooth SIG specifications: https://www.bluetooth.com/specifications/
- OASIS MQTT specifications: https://mqtt.org/mqtt-specification/
- Manufacturer datasheets for actual selected components and competitor documentation.
- Applicable French/EU radio rules for the final test region and sub-band.

Links are starting points, not proof of any unverified parameter. Record version and supported claim in the study.
