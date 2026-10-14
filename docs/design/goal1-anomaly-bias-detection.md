# Goal 1 — Anomaly & Bias Detection: Design

← [Design overview](README.md) · Next: [Goal 2 — Confidence & Explainability](goal2-confidence-explainability.md)

## 1. What this goal must do

| Challenge requirement | Where it is designed |
|---|---|
| Monitor voltage, current, power quality, smart-meter readings | §2 ingestion, §5 features |
| Detect equipment faults, degraded sensors, biased readings, corrupted or falsified readings, natural equipment failures | §7 detectors, §10 coverage matrix |
| **Distinguish a genuine grid event from a data-quality problem** | §4 reference models, §6 evidence vector, §9 attribution |

**Output of Goal 1:** a stream of **incidents**. Each incident carries its detections, an **evidence vector** and a class from attribution: `GRID_EVENT`, `EQUIPMENT_FAULT`, `DATA_QUALITY`, `AMBIGUOUS` or `UNCLASSIFIED`.

```mermaid
flowchart LR
    A["Ingestion<br/>+ alignment"] --> B["Validation<br/>V-xx checks"]
    B --> C["Reference models<br/>expected values"]
    C --> D["Features<br/>multi-scale windows"]
    D --> E["Detectors<br/>D-RULE D-VRES D-DRIFT<br/>D-BAL D-PV D-IF D-SIG"]
    B -- "validation flags<br/>are evidence" --> E
    E --> F["Incident builder<br/>space x time grouping"]
    F --> G["Evidence vector"]
    G --> H["Attribution<br/>A / B / C + subtype"]
    H --> OUT["Incident + verdict draft<br/>to Goal 2"]
    PQ["Fast path<br/>TM-01 PQ events, last gasp"] --> F
```

---

## 2. Ingestion and alignment

| Element | Design |
|---|---|
| Input format | Long format `Reading{ts, sensor_id, quantity, value, unit, received_at}`. P1: Parquet batches. P2: replay of the same files as a stream. |
| Cycle frame | At each 15-min boundary *t*, build a frame of every sensor × quantity with the value for (t−15 min, t]. Transformer-meter 1-min data is aggregated to 15 min (mean V, mean I, energy-consistent P), and the 1-min data is kept for the fast path. |
| Watermark | The frame is closed at **t + 15 min + 5 min grace**. A reading still absent at the watermark counts as *missing at evaluation*, not *lost*. |
| Late data | A reading for an already-closed frame triggers **re-evaluation** of the incidents it touches. If their verdict changes, `VERDICT_REVISED` is written to the audit log. This matters because AMI data often arrives in batches. |
| Units | Voltages are converted to per-unit (V / 230 V). Power stays in kW, energy in kWh. |
| Time | All timestamps are UTC internally. Calendar features (hour, holidays, Ramadan) use local time (Africa/Tunis). |

## 3. Validation (data contracts)

Validation checks **format and plausibility**. Failing a check does **not** delete the reading: it creates a `ValidationFlag`, which becomes evidence for the detectors and for attribution.

| ID | Check | Rule | Typical cause |
|---|---|---|---|
| V-01 | Schema / type | Required fields present, numeric values | Corrupted message |
| V-02 | Known sensor | `sensor_id` exists in the metadata | Misconfiguration, spoofed device |
| V-03 | Timestamp sanity | No duplicates, not in the future, aligned to the 15-min grid within ±30 s | Clock fault, replay |
| V-04 | Hard physical limits | V ≥ 0; \|PF\| ≤ 1; I ≥ 0; V < 2 pu | Corruption |
| V-05 | Scale plausibility | P within [0, 3 × contracted power]; a ×1000 jump suggests a W/kW mix-up | Unit error (C3) |
| V-06 | Register monotonicity | Cumulative import register never decreases | Corruption, tampering |
| V-07 | Completeness at watermark | Reading present | Communication loss (C7) or outage (A3) |
| V-08 | Status flags | Last gasp, tamper, power-up or clock-reset flags are recorded | Device events |

Validation runs as a **pandera** schema [P1], extended with custom checks.

## 4. Reference models: the "expected world"

This is the core of the design. Each model predicts what a sensor **should** read from *other* information. The detectors then work on **residuals** (observed − expected) instead of raw values.

The key property: **during a genuine grid event, the expected values move too.** Neighbors and the transformer meter change together, so the residuals stay small. **During a data-quality problem, the expectation does not move**, so the residual of the faulty sensor grows.

| ID | Model | Formula | Fitted on | Used for |
|---|---|---|---|---|
| **R1** | Load profile | P̂ᵢ(t) = μᵢ(hour-of-week, season) + βᵢ · CDD(t), with CDD = max(0, T − 24 °C) | Per meter, training split | Consumption anomalies, theft (level change not explained by weather) |
| **R2** | **Virtual voltage sensor** | V̂ᵢ(t) = aᵢ + bᵢ · Ṽ_nbr(t) + cᵢ · V_TM,φ(t) − zᵢ · Iᵢ(t), where Ṽ_nbr is the median voltage of the meters on the same phase (excluding i) | Per meter, Huber robust regression | Bias, drift, gain, noise on voltage; separating real events from data problems |
| **R3** | Feeder energy balance | r_bal(t) = E_TM(t) − Σᵢ E_net,ᵢ(t) − L̂(t), with technical losses L̂ = λ₂ · E_TM(t)² + λ₀ | Per phase, clean training data | Under-reporting (C9), gain errors (C3), technical losses (B3) |
| **R4** | PV expectation | P̂_PG(t) = PRₖ · Cₖ · GHI(t) / 1000 (PR = learned performance ratio, C = installed capacity) | Per PV system, clear-sky days | Inverter failure (B1) vs PV meter fault (C) |
| **R5** | Physics identities | Apparent power check: √(P² + Q²) ≈ V · I. Register check: ΔE ≈ Σ P · Δt. | — (no fitting) | Gain / single-channel corruption (C3, C6) |
| **R6** | Apparent supply impedance | zᵢ re-estimated every day by regressing Vᵢ on Iᵢ over a 7-day window (the coefficient from R2) | Rolling | Loose or degrading connection (B2) |

**Residuals are standardized:** rᵢ(t) = (yᵢ(t) − ŷᵢ(t)) / σ̂ᵢ, where σ̂ᵢ = 1.4826 · MAD of the training residuals. A robust scale is used so that a few outliers in training do not inflate σ̂.

**Rules that protect the reference models:**

- **Robust neighbors.** Ṽ_nbr is a median and excludes meters that have an open `DATA_QUALITY` incident, so one bad meter cannot poison its neighbors' expectations.
- **Too few neighbors.** If fewer than 3 neighbors have valid data, R2 falls back to `V_TM` only, and the **evidence sufficiency** passed to Goal 2 is lowered.
- **Retraining hygiene.** Models are refitted monthly [P2] on data from which incident windows are excluded. Without this, a drifting sensor would slowly be learned as normal.

## 5. Features

Features are computed per sensor and per cycle, over three windows:

| Window | Length | Targets |
|---|---|---|
| W1 | 4 cycles (1 h) | Abrupt events: spikes, sags, outages |
| W24 | 96 cycles (1 day) | Daily shape: profile changes, time shifts |
| W7d | 672 cycles (7 days), evaluated daily | Slow change: drift, bias, impedance trends, energy balance |

| Family | Feature | Definition |
|---|---|---|
| Level | `v_pu`, `p_kw` | Current value |
| Residual | `vres_z` | rᵢ from R2 |
| | `pres_z` | Residual vs R1, standardized |
| Variability | `vres_std_w1`, `vres_std_w24` | Rolling std of the residual |
| | `noise_ratio` | `vres_std_w24` / training std |
| Change | `roc_v` | \|ΔV\| over one cycle, in pu |
| | `step_w24` | Difference between the residual means of the two halves of W24 |
| Persistence | `flat_len` | Number of consecutive identical values |
| Trend | `trend_slope_7d`, `trend_r2_7d` | Linear fit of the daily-mean residual over W7d |
| Spatial | `nbr_corr_w24` | Correlation of Vᵢ with Ṽ_nbr over W24 |
| | `dev_from_median` | Vᵢ − Ṽ_nbr |
| Physics | `phys_ratio` | \|√(P² + Q²) − V · I\| / (V · I) |
| | `reg_mismatch` | \|ΔE − Σ P · Δt\| / max(ΔE, ε) |
| Completeness | `miss_ratio_w1`, `miss_ratio_w24` | Fraction of expected readings missing |
| Context | `hour_sin`, `hour_cos`, `is_weekend`, `is_holiday`, `is_ramadan`, `temp_c`, `cdd`, `ghi` | — |
| PV | `pv_ratio` | P_PG / P̂_PG (computed only when GHI > 200 W/m²) |
| Impedance | `z_ratio` | zᵢ(today) / zᵢ(baseline) |
| Repetition | `replay_corr` | Max correlation of the raw W24 window with the same window lagged 1 day and 7 days |
| Lag | `best_lag` | Lag (in cycles) that maximizes the cross-correlation of the W24 window with Ṽ_nbr |

## 6. Evidence vector

When an incident exists, Goal 1 computes a fixed **evidence vector** E. Every component is dimensionless and normalized. This is deliberate:

- the evidence vector is the input to attribution;
- it is what Goal 2 explains;
- it is what Goal 4 shares between nodes, since it contains no raw consumption data.

| Component | Meaning | Computation |
|---|---|---|
| `e_spatial` | How widespread? | Fraction of meters on the same phase with a fired detection on the same quantity family in the same cycle(s) |
| `e_head` | Does the transformer meter confirm it? | min(1, \|z_TM\| / 3) if the TM deviation has the same sign, otherwise 0 |
| `e_vres` | How far from the physics-based expectation? | max \|rᵢ\| over the incident window (σ units) |
| `e_phys` | Does the meter violate its own physics? | max `phys_ratio` over the window |
| `e_bal` | Is energy missing at feeder level? | Mean r_bal / E_TM over the window (%) |
| `e_bal_link` | Is the missing energy linked to this meter? | Correlation between the r_bal series and the meter's expected profile P̂ᵢ over 7 days |
| `e_loss_fit` | Does the missing energy look like technical losses? | R² of regressing r_bal on E_TM² |
| `e_vi_incons` | Does local voltage drop contradict the reported current? | Correlation of (Ṽ_nbr − Vᵢ) with Iᵢ during the incident, compared with baseline (a drop in correlation means voltage sags without matching reported current) |
| `e_z` | Has the connection impedance changed? | `z_ratio` |
| `e_onset` | Abrupt or gradual? | max one-step change of the residual / total shift (≈ 1 for a step, ≈ 0 for a ramp) |
| `e_trend` | Linear drift? | `trend_r2_7d` (only if the slope is significant) |
| `e_flat` | Frozen value? | `flat_len` / window length |
| `e_noise` | More noise than usual? | `noise_ratio` |
| `e_miss` | Missing data? | Fraction of expected readings missing over the incident |
| `e_gasp` | Did the silent meters send a last gasp? | Fraction of missing meters that sent a last gasp |
| `e_head_alive` | Is the transformer meter energized? | 1 if V_TM > 0.5 pu, else 0 |
| `e_ctx` | Is the deviation explained by weather? | 1 − \|residual with context term\| / \|residual without it\|, clipped to [0, 1] |
| `e_meta` | Does it coincide with maintenance? | 1 if the onset is within ±1 day of a recorded calibration, replacement or intervention |
| `e_replay` | Is this a copy of a past period? | max `replay_corr` |
| `e_lag` | Is it time-shifted? | \|`best_lag`\| |
| `e_pv` | PV performance | `pv_ratio` during the incident |
| `e_mag`, `e_dur` | Size and duration | Max deviation in pu or % of the expectation; duration in hours |
| `e_sig` [P2] | Does it match a shared network signature? | Similarity to adopted Noosphere signatures (see §12) |

## 7. Detectors

Every detector outputs `Detection{sensor_id, ts, detector_id, score_pct, fired, reason_code, evidence{}}`.

**Score normalization.** The raw score of each detector is converted into a **percentile** (`score_pct` ∈ [0, 1]) of that detector's score distribution on *normal* validation data. A detector fires when `score_pct ≥ 1 − α_d`, where α_d is its false-alarm budget, tuned on validation. Percentiles make heterogeneous detectors comparable and are easy to explain ("more extreme than 99.8 % of normal readings").

| ID | Detector | Method | Input | Phase |
|---|---|---|---|---|
| **D-PQ** | Fast-path power-quality detector | IEEE 1159 / EN 50160 thresholds on TM 1-min RMS and on PQ event records: sag < 0.9 pu, swell > 1.1 pu, interruption < 0.1 pu. Last-gasp bursts. | TM-01, status flags | P1 |
| **D-RULE** | Deterministic rules | See the rule list below | Readings, flags, features | P1 |
| **D-VRES** | Residual outlier detector | Robust z-score on `vres_z` and `pres_z`: fires when \|r\| > θ_z (initially 4) for ≥ 1 cycle, or > θ_z / 2 for ≥ 4 cycles | Residuals | P1 |
| **D-DRIFT** | Slow-shift detector | Two-sided **CUSUM** on the **daily mean** residual: S⁺ = max(0, S⁺ + r − k), S⁻ = max(0, S⁻ − r − k); alarm when S > h (initial k = 0.5, h = 5). Page-Hinkley is evaluated as an alternative. | Daily residual | P1 basic, P2 tuned |
| **D-BAL** | Energy-balance detector | CUSUM on r_bal / E_TM per phase; on alarm, ranks meters by `e_bal_link` | R3 | P2 |
| **D-PV** | PV performance detector | `pv_ratio` < 0.3 for ≥ 2 cycles with GHI > 400 W/m² | R4 | P2 |
| **D-IF** | Isolation Forest | **Pooled** model across all meters (features normalized per meter, so one model fits all), on an 18-feature vector per meter and cycle. `n_estimators = 200`, `max_samples = 256`; contamination is not fixed, the threshold comes from α_d. Explained with TreeSHAP. | §5 features | P1 |
| D-OCSVM | One-Class SVM (comparison) | RBF kernel, ν tuned; trained on a subsample | Same as D-IF | P2 comparison |
| D-AE | Autoencoder (challenger) | Dense AE on W24 windows of the feature vector; score = reconstruction error, attributable per feature | Same | P2 challenger |
| **D-SIG** | Network signature matcher | Similarity between the incident's evidence vector and adopted Noosphere signatures | E + adopted signatures | P2 (see §12) |

**D-RULE rule list** (each rule maps to a reason code; see [Goal 2 §5](goal2-confidence-explainability.md#5-reason-code-catalogue)):

| Rule | Condition | Reason code |
|---|---|---|
| R-01 | V outside [0.9, 1.1] pu (EN 50160 band). This is a *grid* signal, not a data error. | RC-GE-10 |
| R-02 | `roc_v` > 0.08 pu in one cycle **and** `dev_from_median` > 0.05 pu (an isolated jump) | RC-DQ-09 |
| R-03 | `flat_len` ≥ 4 on V, or ≥ 8 on P, while neighbors vary | RC-DQ-03 |
| R-04 | V-06 failed, or `reg_mismatch` > 0.10 | RC-DQ-10 |
| R-05 | `phys_ratio` > 0.05 for ≥ 2 cycles | RC-DQ-04 |
| R-06 | Export reported by a meter without PV, or PV production when GHI < 10 W/m² | RC-DQ-11 |
| R-07 | V-07 (missing) for ≥ 2 cycles | RC-DQ-08 / RC-GE-03 (decided at attribution) |
| R-08 | Tamper flag raised | RC-SEC-02 |
| R-09 | `replay_corr` ≥ 0.999 | RC-DQ-07 |
| R-10 | \|`best_lag`\| ≥ 1 cycle sustained over W24 | RC-DQ-06 |

**Why each detector is there:**

- **Isolation Forest** finds unusual *combinations* but misses slow drift. **CUSUM** catches drift but not multivariate patterns.
- **Rules** catch physical impossibilities with perfect explainability. **Residual detectors** carry the real-vs-data logic.
- No single model covers every required anomaly type (see §10).

## 8. Incident builder

Detections are grouped into incidents so that one physical phenomenon produces **one** incident, not 55 alerts.

| Rule | Logic |
|---|---|
| IB-1: feeder-level grouping | In a cycle, if `D-PQ` fires on TM-01 **or** at least 30 % of the meters on a phase have fired voltage-family detections, open (or extend) **one feeder incident** for that phase. Individual meter detections are attached as children. |
| IB-2: sensor-level grouping | Detections on the same sensor and the same quantity family, separated by at most 2 cycles, extend the same incident. |
| IB-3: slow incidents | `D-DRIFT`, `D-BAL` and impedance-trend detections open *slow incidents* that persist until they are resolved by an action (recalibration, inspection) or by an operator. |
| IB-4: linking | A sensor incident that overlaps a feeder incident is linked to it. The link is evidence for `e_spatial`. |
| IB-5: closing | Abrupt incidents close after 8 quiet cycles (2 h). They are re-opened if detections resume within 24 h. |
| IB-6: re-evaluation | Late data or a newly linked incident triggers recomputation of the evidence and of the attribution. |

The full incident lifecycle, including the human states, is defined in [Goal 3 §6](goal3-escalation-governance.md#6-incident-lifecycle).

## 9. Attribution: grid event vs equipment fault vs data quality

### 9.1 P1 — Transparent decision table

The rules are evaluated **in order**; the first match wins. The θ thresholds are tuned on validation (initial values shown). Every row produces reason codes, and in Goal 2 every row gets a **validated hit rate**.

| Rule | Condition on the evidence vector | Class → subtype |
|---|---|---|
| AT-01 | `e_head_alive` = 0 and `e_spatial` ≥ 0.8 | GRID_EVENT → A3 outage (feeder) |
| AT-02 | `e_miss` ≥ 0.8 and `e_gasp` ≥ 0.5 | GRID_EVENT → A3 outage (branch) |
| AT-03 | `e_miss` ≥ 0.8, `e_gasp` < 0.1, `e_head_alive` = 1, and TM current shows the load continued | DATA_QUALITY → C7 communication loss |
| AT-04 | `e_replay` ≥ 0.999 | DATA_QUALITY → C10 replay (security) |
| AT-05 | `e_spatial` ≥ 0.3 and `e_head` ≥ 0.5, V below 0.9 pu, `e_onset` ≥ 0.7 | GRID_EVENT → A1 sag |
| AT-06 | `e_spatial` ≥ 0.3, V above 1.1 pu, GHI high, TM shows reverse flow | GRID_EVENT → A2 PV overvoltage |
| AT-07 | `e_spatial` ≥ 0.3, transformer loading ≥ 0.9, `e_ctx` ≥ 0.5 | GRID_EVENT → A4 overload |
| AT-08 | `e_z` ≥ 2 and voltage dips correlate with the meter's own current; `e_spatial` < 0.1 | EQUIPMENT_FAULT → B2 degrading connection |
| AT-09 | `e_pv` < 0.3, GHI > 400 W/m², net meter consistent with lost production | EQUIPMENT_FAULT → B1 inverter failure |
| AT-10 | `e_bal` ≥ θ_bal, `e_loss_fit` ≥ 0.7, `e_bal_link` < 0.3 for every meter | EQUIPMENT_FAULT → B3 rising technical losses |
| AT-11 | `e_bal` ≥ θ_bal, `e_bal_link` ≥ 0.6 for one meter, plus `e_vi_incons` or an unexplained level drop in R1 | DATA_QUALITY → C9 suspected under-reporting |
| AT-12 | `e_flat` ≥ 0.5 | DATA_QUALITY → C4 stuck |
| AT-13 | `e_lag` ≥ 1 | DATA_QUALITY → C8 time shift |
| AT-14 | `e_phys` ≥ 0.05, or a ×1000 scale jump | DATA_QUALITY → C3 gain/unit error |
| AT-15 | `e_trend` ≥ 0.8, `e_onset` < 0.3, `e_spatial` < 0.1 | DATA_QUALITY → C1 drift |
| AT-16 | `e_onset` ≥ 0.7, persistent `e_vres` ≥ 3, `e_spatial` < 0.1 (strengthened by `e_meta` = 1) | DATA_QUALITY → C2 bias |
| AT-17 | `e_noise` ≥ 2 | DATA_QUALITY → C5 noise degradation |
| AT-18 | Single-cycle isolated deviation, `e_spatial` < 0.1 | DATA_QUALITY → C6 spike/corruption |
| AT-99 | No rule matched | UNCLASSIFIED (goes to the novelty path in Goal 2) |

**Safety guards.** These are applied *after* the table and cannot be configured away:

- **SG-1:** if the class is `DATA_QUALITY` but `e_spatial` ≥ 0.3 **or** `e_head` ≥ 0.5, the verdict becomes `AMBIGUOUS {GRID_EVENT, DATA_QUALITY}`. A data-quality verdict is never allowed when other sources corroborate the deviation.
- **SG-2:** if the class is `DATA_QUALITY` and R-01 fired (V outside the EN 50160 band) on **two or more** sensors, the same `AMBIGUOUS` rule applies.
- **SG-3:** C9 and C10 are always tagged `requires_human = true` (they have legal and security consequences).

```mermaid
flowchart TD
    S["Incident evidence vector"] --> Q1{"Feeder-wide?<br/>e_spatial >= 0.3<br/>or TM confirms"}
    Q1 -- yes --> Q1b{"Context or physics<br/>explains it?"}
    Q1b -- yes --> A["GRID_EVENT<br/>A1 to A4"]
    Q1b -- "no, single-source pattern" --> AMB["AMBIGUOUS<br/>grid vs data"]
    Q1 -- no --> Q2{"Local but physically<br/>consistent?<br/>V-I slope, PV vs net meter"}
    Q2 -- yes --> B["EQUIPMENT_FAULT<br/>B1 to B3"]
    Q2 -- no --> Q3{"Breaks physics or<br/>departs from virtual sensor?"}
    Q3 -- yes --> C["DATA_QUALITY<br/>C1 to C10"]
    Q3 -- no --> U["UNCLASSIFIED<br/>novelty path"]
```

### 9.2 P2 — Learned interpretable attribution

- **Model:** an **Explainable Boosting Machine** (InterpretML), multiclass over {A, B, C} plus a second EBM for the subtype. Input: the evidence vector, plus `e_sig` once Goal 4 is active.
- **Challengers:** LightGBM + TreeSHAP, and a shallow decision tree.
- **Selection:** follows the gates and parsimony rule of the evaluation protocol: critical misattribution ≤ 2 %, then the simplest model within 2 macro-F1 points of the best.
- **The safety guards still apply** on top of the learned model.
- **Generalization tests:**
  - held-out anomaly subtypes;
  - train on the analytical baseline, test on the pandapower baseline;
  - held-out node (P2, together with Goal 4).

## 10. Coverage matrix

● = primary detector, ○ = supporting evidence.

| Anomaly | D-PQ | D-RULE | D-VRES | D-DRIFT | D-BAL | D-PV | D-IF | Decided by |
|---|---|---|---|---|---|---|---|---|
| A1 Sag | ● | ○ | | | | | ○ | AT-05 |
| A2 PV overvoltage | ● | ● | | | | | ○ | AT-06 |
| A3 Outage | ● | ● | | | | | | AT-01/02 |
| A4 Heat-wave overload | ○ | ○ | | | | | ● | AT-07 |
| B1 Inverter failure | | | | | | ● | ○ | AT-09 |
| B2 Degrading connection | | | ○ | ● (impedance trend) | | | ○ | AT-08 |
| B3 Rising losses | | | | | ● | | | AT-10 |
| C1 Drift | | | ○ | ● | | | | AT-15 |
| C2 Bias | | | ● | ○ | | | ○ | AT-16 |
| C3 Gain / unit | | ● | ○ | | ○ | | ○ | AT-14 |
| C4 Stuck | | ● | | | | | ○ | AT-12 |
| C5 Noise | | | ● | | | | ○ | AT-17 |
| C6 Spikes | | ● | ● | | | | ● | AT-18 |
| C7 Communication loss | | ● | | | | | | AT-03 |
| C8 Time shift | | ● | ○ | | | | | AT-13 |
| C9 Under-reporting | | | ○ | | ● | | ○ | AT-11 |
| C10 False-data injection / replay | | ● | ● | | | | ○ | AT-04 / SG-1 |

## 11. Worked example: the same symptom, two different truths

On 15 July at 14:00, meter **SM-017 reads 0.93 pu (214 V)**.

| Evidence | Case 1: heat-wave voltage drop | Case 2: miscalibrated meter |
|---|---|---|
| TM-01 voltage | 0.94 pu (dropped) | 1.00 pu (normal) |
| Neighbors on the phase | 41/44 also dropped | Normal (median 0.99 pu) |
| Virtual sensor V̂₀₁₇ | 0.932 pu → residual −0.3 σ | 0.985 pu → residual **−6.1 σ** |
| `e_spatial` / `e_head` | 0.93 / 1.0 | 0.02 / 0.0 |
| `e_ctx` (temperature 44 °C) | 0.8 | 0.0 |
| `e_onset` / `e_meta` | 0.2 (gradual) / 0 | 0.95 (step) / **1** (meter replaced 2 days ago) |
| Attribution | AT-07 → **GRID_EVENT / A4 overload** | AT-16 → **DATA_QUALITY / C2 bias** |
| Goal 3 consequence | T2: alert the operator, recommend load relief, **never suppress** | T1: quarantine SM-017 voltage, draft a recalibration ticket |

A threshold on SM-017 alone would treat both cases the same way. The reference models and the evidence vector are what separate them.

## 12. Interfaces with Goal 4 (Noosphere)

| Direction | Interface | Content | Safety rule |
|---|---|---|---|
| **G1 → G4** | Evidence vectors of **human-validated** incidents | Dimensionless E + class/subtype; no raw values, no IDs | Only incidents closed with an operator-confirmed label are eligible (G3 gate) |
| **G1 → G4** | Reference-model statistics per **meter model** | Distribution of confirmed drift slopes, bias offsets at installation, residual noise σ | Aggregated over ≥ k meters; differential-privacy noise (see G4) |
| **G4 → G1** | **D-SIG** signature matcher | Adopted `AnomalySignature`s. D-SIG computes a Mahalanobis similarity between an incident's E and each signature's prototype (mean, covariance) and fires above the signature's local threshold. Its output becomes `e_sig`. | Signatures are **declarative parameter sets for existing detector templates**, never executable code |
| **G4 → G1** | Drift priors | The expected drift magnitude for a meter model sets the CUSUM `k` (about half the expected shift) for meters of that model | Applied only after shadow validation |
| **G4 → G1** | Cold-start thresholds | For a new node without history: initial θ and α_d from similar nodes' `CalibrationInsight`s, replaced by local estimates once enough local data exists | Expire automatically after 30 days of local data |

## 13. Configuration excerpt (`configs/detection.yaml`)

```yaml
cycle:
  period_min: 15
  grace_min: 5
windows: { w1: 4, w24: 96, w7d: 672 }
reference:
  virtual_sensor: { method: huber, min_neighbors: 3, exclude_open_dq: true }
  load_profile: { cdd_base_c: 24 }
  losses: { form: quadratic }
detectors:
  D-PQ:    { sag_pu: 0.90, swell_pu: 1.10, interruption_pu: 0.10 }
  D-VRES:  { theta_z: 4.0, theta_z_persist: 2.0, persist_cycles: 4, alpha: 0.001 }
  D-DRIFT: { k: 0.5, h: 5.0, aggregation: daily_mean }
  D-IF:    { n_estimators: 200, max_samples: 256, alpha: 0.002, pooled: true }
incident_builder:
  feeder_fraction: 0.30
  merge_gap_cycles: 2
  close_after_quiet_cycles: 8
attribution:
  mode: decision_table   # P2: ebm
  safety_guards: [SG-1, SG-2, SG-3]   # cannot be disabled
```
