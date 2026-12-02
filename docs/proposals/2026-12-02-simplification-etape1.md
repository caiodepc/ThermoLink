# Proposal: simplify the dossier and rewrite Stage 1 (parts 1 and 2)

**Status:** Proposed — pending team review. Not an accepted decision.
**Date:** 2026-12-02
**Applies to:** ThermoLink study dossier (LaTeX) and `docs/SCOPE.md` / `docs/CONCEPT_ARCHITECTURE.md` if accepted.
**Origin:** AI-assisted draft (Claude), reviewed by one team member. Requires agreement from the rest of the group.

## Proposed changes

1. **BLE becomes an optional extension**: short section in Stage 4 only; RF04 and UC4 become optional.
2. **Remove local buffering/recovery**: keep only "stale data is flagged".
3. **Remove optional pressure and Zigbee.**
4. **Health score 0–100 % per node**: drives the three states (normal ≥ 80 %, degraded 50–80 %, anomaly < 50 %); the server combines nodes into a global index.
5. **Realistic rates**: normal 1 per hour, degraded every 10–15 min, anomaly immediate (instead of 600 s / 120 s).
6. **New result**: trade-off curve "battery life vs detection delay", fixed rates vs adaptive policy (replaces "≥ 50 % airtime saved").
7. **The adaptive policy controls measurement as well as transmission.**
8. **Originality**: competitors use a rate fixed at configuration; ThermoLink's rate follows equipment health (to be verified).

All numeric values are **proposed** design targets, not measurements. Health-score thresholds are **assumed** and must be set from bench reference measurements.

---

## Stage 1 – Part 1: Application

- A thermal power plant's cooling circuit removes heat from the condenser using a circulation pump.
- If the pump degrades or the flow drops, cooling gets worse.
- Adding wired sensors to an existing installation is expensive.
- ThermoLink installs battery-powered wireless nodes, with no new cabling.
- One node measures pump vibration; another measures water flow and temperatures.
- Each node computes a health score from 0 to 100 %, which sets its reporting rate: once per hour when normal, every 10–15 min when degraded, an immediate alert on an anomaly.
- Data travels over a private LoRaWAN network to a dashboard for maintenance teams.
- It is complementary monitoring: the plant's protection remains wired.

## Stage 1 – Part 2: Competitors

- **Emerson (WirelessHART)**: 10 years of battery life when reporting every 2 h, 3–4 years when reporting every 30 min [1].
- **Advantech WISE-2410 (LoRaWAN)**: 2 years of battery life when reporting every 15 min [2].
- **Yokogawa XS770A (LoRaWAN)**: 4 years of battery life when reporting once per hour [3].
- **Tractian (LTE)**: 3–5 years of battery life [4].
- **Common point**: the reporting rate is fixed at configuration, and the faster it is, the shorter the battery life.
- **ThermoLink**: the reporting rate adapts automatically to the equipment's health (originality to be verified).

### Sources (manufacturer pages, consulted 2026-12-02)

1. Emerson, *CSI 9420 Wireless Vibration Transmitter* product data sheet (via DirectIndustry) — battery life vs update rate (10 years at 2 h, 3–4 years at 30 min default). https://pdf.directindustry.com/pdf/csi-technologies/csi-9420-wireless-vibration-transmitter/113065-435271.html
   Related: Emerson AMS Wireless Vibration Monitor user guide — default update rate 60 min, faster not recommended for battery life. https://www.manualslib.com/manual/2151198/Emerson-Ams.html
2. Advantech, *WISE-2410-NB Smart Vibration Sensor* — LoRaWAN, up to 5 km line of sight, 2 years battery with one packet every 15 min. https://buyemt.advantech.com/I-O-Devices-Communication/Wireless-IoT-Sensors-Wireless-I-O-Modules/model-WISE-2410-NB.htm
3. Yokogawa, *XS770A Wireless Vibration Sensor* — LoRaWAN, typical battery life 4 years with 1-hour update period. https://www.yokogawa.com/solutions/products-and-services/information/asset-management/asset-performance-management/sushi-sensor/wireless-vibration-sushisensor/
4. Tractian, *Wireless vibration sensor* — LTE, vibration/temperature/runtime/RPM, battery life 3–5 years. https://tractian.com/en/monitored-assets

Figures are manufacturer claims under their stated conditions, not independent measurements.

## Open questions for the team
- Agree or amend changes 1–8.
- Confirm the health-score thresholds approach (single score vs separate thresholds).
- Confirm that the Emerson Plantweb Insight and Advantech data-center case rows from the current dossier stay in the competitor table.
