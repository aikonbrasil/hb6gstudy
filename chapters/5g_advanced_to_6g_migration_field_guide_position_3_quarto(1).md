---
title: "5G-Advanced to 6G Migration Field Guide"
subtitle: "Position 3 — Detailed Chapter-by-Chapter Book Outline"
author: "Target Audience: CTOs, RAN Planners, RF/Product Leads, Engineering Managers"
date: "2026-12"
date-format: "MMMM YYYY"
format:
  html:
    toc: true
    toc-depth: 3
    number-sections: false
  pdf:
    pdf-engine: pdflatex
    documentclass: article
    papersize: a4
    geometry:
      - margin=2.5cm
    toc: true
    colorlinks: true
---

> **Release 20 Study Phase** (`FS_6G_Radio`, `TR 38.914`, `TR 38.760-1`)

## Abstract {.unnumbered}

This 8-chapter book outline translates 3GPP Release 20's RAN1 6G study (`FS_6G_Radio`, tracked in draft `TR 38.760-1` and framed by `TR 38.914` v20.1.0) into deployment realities, CapEx/OpEx impacts, site-grid reuse, and hardware migration paths toward Release 21 commercial deployments around 2030.

---

# Part I: Strategic Reality & Coexistence {.unnumbered}

## Chapter 1: From 5G-Advanced to 6G — The Operator's Compass {.unnumbered}

**Learning Goals:**

- Separate Release 20 **5G-Advanced normative work** from Release 20 **6G study reports** (`TR 38.914` and the `TR 38.760-x` series).
- Map 3GPP's Release 21 freeze timeline (Stage 2 in June 2028, Stage 3 in December 2028, commercial launches ~2030) to vendor RF/ASIC development cycles and operator RFP windows.

**Core Sections:**

1. Why 6G is an evolution from day one: avoiding the painful early-5G fragmentation.
2. Reading `TR 38.914` v20.1.0 and draft `TR 38.760-1` as investment signals rather than frozen specs.
3. Standalone (SA) vs. simplified migration options and core-network readiness (handoffs to `TR 23.801-01`).

**Key Trade-offs:**

- *Wait for Release 21 vs. invest in late 5G-Advanced (Rel-19/20):* holding CapEx risks capacity crunches in dense urban cores, while buying non-upgradable 5G-Advanced hardware strands radio-unit investments.
- *Clean-slate 6G vs. legacy interoperability:* removing legacy baggage lowers RAN complexity and UE capability signaling, but complicates smooth user fallback onto existing 5G footprints.

## Chapter 2: Mid-Band (FR3) Spectrum & 5G Macro Site-Grid Reuse {.unnumbered}

**Learning Goals:**

- Evaluate the propagation, link-budget, and coverage implications of upper mid-band spectrum (~6.4–7.1 GHz / FR3 and 10–10.5 GHz, linked to `TR 38.921`).
- Quantify whether existing 5G C-band (`n78`) macro sites can be reused without costly site densification.

**Core Sections:**

1. Spectrum tiers from sub-1 GHz to above 100 GHz and multi-band aggregation reality.
2. Co-siting 6G macro radios on 5G grids: uplink coverage limits, indoor penetration loss, and tower-load limits.
3. Dynamic Spectrum Sharing (DSS) lessons learned from 4G to 5G and how 3GPP aims to improve 5G–6G coexistence.

**Key Trade-offs:**

- *Site-grid reuse vs. network densification:* reusing 5G macro spacing slashes civil-works CapEx and permitting time, but shifts heavy pressure onto massive MIMO beamforming gain and uplink link budgets.
- *Wide contiguous carriers vs. RF front-end efficiency:* larger maximum channel bandwidths unlock peak throughput, yet drive up Power Amplifier (PA) energy draw, thermal loads, and antenna-panel weights on rooftops.

---

# Part II: Hardware, Energy & Lean Air-Interface Decisions {.unnumbered}

## Chapter 3: The Lean, Simplified Air Interface (TCO & Complexity Reduction) {.unnumbered}

**Learning Goals:**

- Translate RAN1's "system simplification" mandate—fewer configuration options, reduced always-on signaling, and streamlined UE capability reporting—into real operational cost savings.
- Identify which 5G-Advanced features are likely to be pruned rather than carried forward.

**Core Sections:**

1. Why 5G NR's configuration sprawl drove up RAN testing, tuning, and chipset validation costs.
2. Sparse synchronization signals, lean carrier design, and on-demand reference signaling.
3. Waveform and duplexing pragmatism: what sub-band/dynamic TDD means for interference planning between adjacent operators.

**Key Trade-offs:**

- *Peak flexibility vs. operational simplicity:* offering multiple numerologies, frame patterns, and waveform modes maximizes theoretical adaptability, whereas a lean baseline cuts lab-testing cycles, OPEX, and device BOM costs.
- *Fast initial access vs. deep network sleep:* shorter synchronization periodicities improve handover and access latency, while sparser periodicities let base stations shut down RF chains longer during empty and partial load.

## Chapter 4: Network & Device Energy Efficiency as a First-Class KPI {.unnumbered}

**Learning Goals:**

- Apply `TR 38.914`'s shift toward quantitative energy-efficiency KPIs—explicitly evaluating **empty-load and partial-load** regimes rather than only peak throughput.
- Build a realistic power-budget model spanning Radio Units (RUs), baseband compute, and UE batteries.

**Core Sections:**

1. Where operator energy actually goes: 24/7 idle/low-load power vs. busy-hour peaks.
2. Time-, frequency-, spatial-, and power-domain sleep modes at the radio unit.
3. UE battery preservation under high bandwidths and large antenna counts.

**Key Trade-offs:**

- *Aggressive energy saving vs. latency and SLA resilience:* deep hardware shutdowns cut electricity OpEx dramatically, yet wake-up delays complicate bursty traffic, ultra-low-latency slices, and emergency readiness.
- *Capacity headroom vs. power proportionality:* provisioning massive antenna arrays for peak busy hours inflates idle static power unless hardware can gracefully turn off sub-arrays and transceivers.

## Chapter 5: Scaling Massive MIMO, Distributed Sites & Fronthaul {.unnumbered}

**Learning Goals:**

- Assess the deployment readiness of larger antenna arrays, multi-TRP coordination, and cell-free/distributed MIMO architectures.
- Size transport and fronthaul (low-layer split) networks for 6G traffic and sensing loads.

**Core Sections:**

1. Moving beyond 32T/64T C-band panels: physical aperture, wind loading, and thermal envelopes on urban macros.
2. CSI acquisition and beam-management overhead at scale—how much bandwidth is left for paying traffic?
3. Centralized baseband vs. distributed RU processing and synchronization tolerances (including GNSS-free timing needs).

**Key Trade-offs:**

- *Array gain vs. pilot/feedback overhead:* more spatial streams and TRPs raise capacity, yet SRS/CSI-RS overhead and UE reporting eat into net throughput and battery life.
- *Coherent joint transmission vs. fronthaul cost:* coordinating neighboring sites boosts cell-edge rates and sensing precision, but demands tighter fiber latency, bandwidth, and timing budgets.

---

# Part III: New Revenue Services & Convergence {.unnumbered}

## Chapter 6: Pragmatic AI/ML in the RAN — Hype vs. Field Value {.unnumbered}

**Learning Goals:**

- Distinguish high-ROI, RAN1-backed AI/ML use cases (e.g., CSI compression, beam prediction, mobility) from marketing hype.
- Plan for multi-vendor interoperability, model lifecycle management, and fallback modes in a live network.

**Core Sections:**

1. Transitioning from 5G-Advanced single-sided ML features to 6G's common data-collection, inference, and monitoring framework.
2. Two-sided (UE–base station) model collaboration: validation burdens and multi-vendor testing.
3. Compute energy accounting: proving AI inference consumes less power than the RF/baseband resources it saves.

**Key Trade-offs:**

- *Proprietary performance vs. cross-vendor interoperability:* vendor-specific models perform best in controlled trials, while standardized two-sided interfaces slow innovation but prevent vendor lock-in.
- *Automation gains vs. explainability and fallback:* AI-driven scheduling/beamforming cuts manual optimization work, yet operators still require deterministic non-AI fallbacks when environments shift unexpectedly.

## Chapter 7: ISAC & TN–NTN Convergence — New Footprints and Business Cases {.unnumbered}

**Learning Goals:**

- Understand what Integrated Sensing and Communication (ISAC) adds to a macro grid (detection, ranging, localization) and where it hits physical or regulatory limits.
- Evaluate Terrestrial–Non-Terrestrial Network (TN–NTN) convergence for rural coverage, maritime/aviation, and disaster resilience.

**Core Sections:**

1. ISAC deployment topologies (mono-static vs. multi-static) and reusing commercial spectrum for sensing.
2. Privacy, regulatory guardrails, and spectrum-sharing overhead for dual-purpose networks.
3. Unified TN–NTN modem and air-interface goals vs. satellite-specific link-budget realities.

**Key Trade-offs:**

- *Sensing accuracy vs. paying communication capacity:* dedicating wider bandwidth, denser pilots, or quiet periods sharpens sensing estimates at the direct expense of user throughput.
- *Unified TN–NTN hardware vs. link-specific efficiency:* reusing one chipset/air interface across LEO satellites and urban macros lowers device costs, while huge propagation delays and Doppler shifts penalize purely terrestrial assumptions.

---

# Part IV: Execution & Vendor Procurement {.unnumbered}

## Chapter 8: The 2026–2030 Migration Playbook & Vendor Checklist {.unnumbered}

**Learning Goals:**

- Translate Release 20 study outputs into actionable hardware RFP questions, spectrum-auction readiness checks, and transport upgrade plans.
- Track cross-working-group handoffs (RAN1 to RAN2/RAN3/RAN4) so network plans do not hit surprises in Release 21.

**Core Sections:**

1. Phased modernization checklist (2026–2028 Rel-20/21 tracking; 2029–2030 commercial pilots).
2. Questions to ask RAN and chipset vendors today (FR3 panel readiness, idle power curves, AI fallback architecture, fronthaul headroom).
3. Risk matrix: what is likely to ship in Release 21 day one vs. what slips to Release 22+.

**Key Trade-offs:**

- *First-mover positioning vs. ecosystem maturity:* launching early Release 21 footprints builds brand leadership in dense metros, while waiting for Release 22+ yields cheaper, lower-power UEs and mature multi-vendor interoperability.