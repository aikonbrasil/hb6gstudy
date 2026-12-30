---
title: "3GPP RAN1 6G Study: Design & Trade-off Handbook"
subtitle: "Position 1 — Detailed Chapter-by-Chapter Book Outline"
author: "Target Audience: PHY Engineers, Standards Delegates, Modem Architects"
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

This book outline structures a 10-chapter technical handbook anchored in *why* physical-layer options are being traded off in 3GPP Release 20's RAN1 6G study (`FS_6G_Radio`, documented in the working drafts of `TR 38.760-1` and framed by `TR 38.914` and ITU-R M.2160). By focusing on design rationale, evaluation methodology, and engineering trade-offs rather than treating draft text as frozen specifications, the book remains durable as the study transitions into Release 21 normative work.

---

# Part I: Framing, Requirements & Reading the Study {.unnumbered}

## Chapter 1: The 3GPP 6G Study Compass {.unnumbered}

**Learning Goals:**

- Navigate the 3GPP Release 20 study structure (`FS_6G_Radio`, `TR 38.914`, and `TR 38.760-1`) versus normative Release 21 Work Items.
- Distinguish ITU-R M.2160 research targets from 3GPP's minimum technical performance requirements (TPRs).
- Read working-draft TRs accurately (version numbering, `FFS` items, editor's notes, and interim agreements).

**Core Sections:**

1. From IMT-2020 to IMT-2030: the six new capabilities alongside the nine evolved ones.
2. Release 20 timeline and milestones (completing `TR 38.914` in June 2026 and advancing `TR 38.760-x` into 2027).
3. How to parse 3GPP document status, CR categories, and TDoc debates.

**Key Trade-offs:**

- *Study-phase breadth vs. Release 21 normative focus:* documenting ambitious candidates versus pruning options early to avoid spec bloat and excessive device capability reporting.
- *Clean-slate aspiration vs. baseline continuity:* justifying every departure from 5G-Advanced with measurable TCO, power, or spectral-efficiency gains.

## Chapter 2: Scenarios, KPIs & Evaluation Baselines {.unnumbered}

**Learning Goals:**

- Map `TR 22.870` service requirements to `TR 38.914` deployment scenarios and quantitative KPIs.
- Set up apples-to-apples baseline comparisons (peak vs. 5th-percentile user throughput, area traffic capacity, and energy efficiency).

**Core Sections:**

1. Representative deployment scenarios (indoor hotspot, urban macro, rural/coverage-limited, and NTN-adjacent).
2. Minimum performance requirements in `TR 38.914` (e.g., 36 Gbit/s peak rate derived from 60 bit/s/Hz across 600 MHz vs. IMT-2030's 50–200 Gbit/s examples).
3. Cross-cutting KPIs: network/device power reduction, cost savings, and system simplification from day one.

**Key Trade-offs:**

- *Peak spectral efficiency vs. cell-edge (5th-percentile) coverage:* aggressive bandwidth/MIMO assumptions inflate peak numbers while uplink-limited budgets dictate real-world site density.
- *Simulation tractability vs. deployment realism:* standardized calibration assumptions versus capturing real hardware impairments and traffic burstiness.

---

# Part II: Core Physical-Layer Air Interface Design {.unnumbered}

## Chapter 3: Spectrum, Bandwidths & Channel Modeling {.unnumbered}

**Learning Goals:**

- Understand how low-, mid-, and high-band spectrum targets shape 6G RAN1 channel bandwidth and propagation assumptions.
- Evaluate the implications of reusing existing 5G macro site grids on new mid-band allocations.

**Core Sections:**

1. Spectrum tiers from sub-1 GHz to above 100 GHz and the role of mid-band expansion.
2. Minimum and maximum channel bandwidths evaluated in `TR 38.760-1`.
3. Multi-RAT coexistence, site-grid reuse, and channel-model extensions for sensing and large arrays.

**Key Trade-offs:**

- *Wide contiguous carriers vs. RF front-end complexity:* higher maximum bandwidths simplify scheduling and peak rates but tighten PA efficiency, ADC/DAC power, and UE thermal envelopes.
- *Site-grid reuse vs. densification:* maintaining 5G macro spacing lowers operator CapEx but shifts pressure onto massive MIMO gain and uplink coverage.

## Chapter 4: Waveform, Numerology, Frame Structure & Synchronization {.unnumbered}

**Learning Goals:**

- Compare 5G-derived OFDM baselines against proposed 6G waveform and modulation enhancements.
- Analyze frame structure, subcarrier spacing (numerology), and synchronization signal periodicities under lean-carrier goals.

**Core Sections:**

1. Interim RAN1 assessments on waveform, modulation, and multiple access beyond 5G.
2. Frame structure, slot lengths, and forward-compatible resource allocation.
3. Basic synchronization signal structure, discovery periodicity, and lean always-on signaling.

**Key Trade-offs:**

- *PAPR/coverage vs. MIMO/equalization simplicity:* single-carrier/low-PAPR options aid power-limited uplink and PA efficiency, while OFDM-family waveforms keep wideband equalization and multi-antenna processing simple.
- *Fast initial access vs. network energy saving:* shorter synchronization periodicities reduce access latency and mobility delay, while sparser periodicities let base stations sleep longer.

## Chapter 5: Channel Coding, Control Signaling & Duplexing {.unnumbered}

**Learning Goals:**

- Assess channel coding enhancements beyond 5G LDPC/Polar baselines for ultra-low latency, high throughput, and lower decoder power.
- Evaluate duplexing schemes (TDD, FDD, sub-band/in-band full duplex) for uplink-downlink balance and latency.

**Core Sections:**

1. Channel coding candidates: decoding complexity, block-length scaling, and energy per decoded bit.
2. Control-channel simplification: reducing configuration options, DCI overhead, and UE capability signaling.
3. Duplexing evolution: dynamic/sub-band TDD and in-band full-duplex interference challenges.

**Key Trade-offs:**

- *Coding gain vs. silicon area and power:* stronger error correction improves link margins by tenths of a dB, but area/latency/energy costs dominate at tens of Gbit/s.
- *Full-duplex spectral reuse vs. self-interference cancellation:* doubling theoretical resource utilization versus severe RF/digital isolation costs and cross-link interference management.

## Chapter 6: Multi-Antenna Systems & Massive MIMO Evolution {.unnumbered}

**Learning Goals:**

- Analyze advanced antenna array architectures, beam management, and CSI acquisition at scale.
- Quantify reference-signal overhead (SRS, CSI-RS) as antenna counts and bandwidths grow.

**Core Sections:**

1. Scaling MIMO from 5G-Advanced to 6G (distributed/multi-TRP, larger arrays, and near-field considerations).
2. CSI feedback, reciprocity-based vs. codebook-based operation, and beam-management overhead.
3. Multi-user MIMO scheduling robustness under mobility and imperfect channel state.

**Key Trade-offs:**

- *Array gain vs. pilot/feedback overhead:* more spatial streams and TRPs lift capacity, yet SRS/CSI-RS overhead eats into net payload efficiency and raises UE power drain.
- *Centralized vs. distributed processing:* coherent joint transmission across RUs maximizes throughput and sensing accuracy, while fronthaul (low-layer split) bandwidth and synchronization tolerances tighten.

---

# Part III: New 6G Paradigms in RAN1 {.unnumbered}

## Chapter 7: Native AI/ML for the Air Interface {.unnumbered}

**Learning Goals:**

- Identify where AI/ML provides defensible physical-layer gains in RAN1 (e.g., CSI compression, beam prediction, positioning).
- Frame standardization requirements for lifecycle management, generalization, and interoperability.

**Core Sections:**

1. AI/ML use cases studied in Release 20 and comparison against non-AI baselines.
2. Interoperability models: single-sided vs. two-sided (UE–aNB) model collaboration and signaling.
3. Monitoring, fallback mechanisms, reproducibility, and energy consumption of inference.

**Key Trade-offs:**

- *Model accuracy vs. cross-vendor interoperability:* vendor-proprietary models perform best on tuned channels but resist standardized validation and two-sided training/inference.
- *AI performance gain vs. compute energy:* shaving off feedback bits or pilot overhead only wins overall if inference power stays well below the RF/baseband energy saved.

## Chapter 8: Integrated Sensing and Communication (ISAC) {.unnumbered}

**Learning Goals:**

- Formulate how a 6G base station (`aNB`) and UE can jointly perform communication and radar-like sensing.
- Understand mono-static, bi-static, and multi-static sensing geometries within 3GPP's RAN architecture.

**Core Sections:**

1. IMT-2030 sensing KPIs (range/velocity/angle accuracy, detection probability, latency).
2. Sharing radio resources, waveforms, and reference signals between sensing and data.
3. Architecture hooks: new sensing interfaces between `aNB` and core network, plus distributed TRP/RU coordination.

**Key Trade-offs:**

- *Sensing resolution vs. communication throughput:* dedicating wider bandwidth, higher pilot density, or clean quiet periods sharpens sensing estimates at the expense of user payload capacity.
- *Coverage density vs. privacy and interference:* dense multi-TRP deployments improve positioning and sensing geometry, yet heighten inter-cell interference and data-governance concerns.

## Chapter 9: Ubiquitous Connectivity, TN–NTN Convergence & Sustainability {.unnumbered}

**Learning Goals:**

- Understand how terrestrial and non-terrestrial networks share PHY building blocks for seamless service continuity.
- Connect RAN1 physical-layer design choices directly to sustainability, resilience, and graceful degradation.

**Core Sections:**

1. Converged TN–NTN physical-layer considerations (Doppler, propagation delay, link-budget asymmetry).
2. Energy-saving mechanisms in time, frequency, spatial, and power domains for both network and UE.
3. Resilience under overload, disaster recovery, and security/PQC handoffs to upper layers.

**Key Trade-offs:**

- *Unified PHY design vs. link-specific optimization:* reusing one air interface across satellites and macro cells reduces modem cost, but large delays and Doppler shifts penalize purely terrestrial assumptions.
- *Aggressive sleep modes vs. latency/resilience:* deep hardware shutdowns deliver major energy savings, yet slow wake-up times complicate bursty traffic and emergency readiness.

---

# Part IV: Synthesis & Tracking the Road to Release 21 {.unnumbered}

## Chapter 10: From Release 20 Studies to Release 21 Work Items {.unnumbered}

**Learning Goals:**

- Translate `TR 38.760-1` study conclusions into concrete Release 21 Work Item Descriptions (WIDs).
- Build a repeatable workflow for tracking future RAN1 meetings, moderator summaries, and cross-WG dependencies.

**Core Sections:**

1. Anatomy of a study-to-normative decision: what survives, what is deferred to Rel-22+, and what is dropped.
2. Cross-WG boundary map: RAN1 handoffs to RAN2 (protocols/RRC), RAN3 (architecture/O-RAN LLS alignment), and RAN4 (RF requirements).
3. Reader's checklist for auditing future RAN1 contributions and IMT-2030 submission milestones toward 2030.

**Key Trade-offs:**

- *Time-to-market vs. technical completeness:* freezing a lean Release 21 core by 2030 ensures timely commercial deployment, while leaving complex options (e.g., advanced full duplex or multi-static ISAC) for later releases.