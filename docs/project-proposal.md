# EnergyMind Tunisia — Phase 1 Project Proposal

**A Physics-Informed Trust Layer for Smart-Metered Low-Voltage Neighborhoods**

*TSYP14 Technical Challenge — Architects of the Energy Noosphere*
*Team: [TEAM NAME] — [Student Branch] — Members: [names, IEEE memberships: PES / IES / YP]*
*Repository: [GitHub URL] · Kaggle: [Dataset / Notebook URL]*
*Submission date: 15 October 2026*

> **DRAFT.** Everything in [brackets] must be filled in. Before submission, remove any number that has not been measured. Section 6 states targets, not results.

---

## Executive Summary

Tunisia's distribution grid is absorbing summer air-conditioning peaks, rooftop photovoltaics and a growing smart-meter fleet at the same time. Each of these adds measurement points where a faulty, miscalibrated or manipulated reading can silently mislead automated decisions.

We propose **EnergyMind**, a trust layer that sits between raw measurements and automated action for one low-voltage (LV) feeder serving a smart-metered neighborhood with rooftop PV. EnergyMind detects anomalies and then answers the harder question: ***is the grid misbehaving, or is the measurement lying?***

Our core idea is **physics-informed cross-validation of sensors**. Each sensor is judged against what physics and its neighbors say it *should* read: the voltage-drop model, the energy balance and P = V·I·PF.

- In a **genuine grid event**, many sensors change together and physics stays consistent.
- In a **data-quality problem**, a single sensor departs from its physical expectation.

This principle drives a three-way attribution: grid event, equipment fault or data-quality problem. Each verdict comes with **calibrated confidence**, **rule-backed reason codes** and a **hash-chained audit log**.

The governance policy is simple. The AI acts on its own only on **reversible, data-level** actions such as quarantining a reading. Anything that touches the physical grid or a customer stays under human control. Autonomy is **earned per anomaly type** from measured precision.

Across sites, nodes share **knowledge, not data**: anomaly signatures and calibration insights. Shared knowledge is validated locally in *shadow mode* before anyone adopts it.

---

## 1. Context and Problem

The challenge asks for an AI trust layer that detects failing, faulty or falsified data and equipment, and that decides transparently when it may act alone. Three Tunisian pressures cited in the brief come together at the LV level:

- seasonal peaks driven by summer cooling;
- fast-growing distributed PV;
- an increasing number of smart meters and IoT devices.

**The key difficulty is attribution, not detection.** A smart meter reading 262 V may be correct (PV-induced overvoltage) or wrong (sensor bias). A single-sensor detector cannot tell the difference. The two cases need opposite responses:

- **Genuine event**: protect the grid and never suppress the alarm.
- **Data problem**: quarantine the reading and repair the sensor.

The costs are asymmetric. Hiding a genuine event as "bad data" is the most dangerous error, and our design is built to avoid it first.

## 2. Scope

**Monitored system:** one MV/LV secondary substation and its 230/400 V, 50 Hz feeder. The feeder serves about 55 households (topology from the IEEE PES European LV Test Feeder), with rooftop PV on 25–40 % of homes. We model it as a simulated grid segment so that faults can be injected under control.

| Sensor | Quantities | Resolution |
|---|---|---|
| Feeder-head power-quality meter (transformer LV side) | Per-phase V, I, P, Q, PF, frequency, THD; PQ event records (sag/swell depth and duration) | 1 min + events |
| Smart meters (~55) | V, I, P, Q, cumulative energy register, last-gasp flag | 15 min |
| PV inverters | AC output power | 15 min |
| Context | Temperature, irradiance, calendar (holidays, Ramadan) | 1 h |
| Metadata | Topology, phase, meter model and accuracy class, installation and calibration dates | static |

**Why this scope:**

1. It combines all three stressors named in the brief.
2. The head meter plus many downstream meters provide the **redundancy** needed to tell real events from bad data.
3. Meter tampering gives a realistic *falsified readings* case.
4. One feeder is a natural **node** of the Noosphere.

**Out of scope:** sub-second phenomena (transients, detailed harmonics), which are represented only through PQ event records. Active control assets such as batteries and on-load tap changers are also out of scope.

## 3. Objectives

The challenge sets no numeric targets. We propose these targets, to be validated on our simulated test sets in Phase 2.

| # | Objective | Target |
|---|---|---|
| O1 | Detect anomalies across all required categories | Event-level recall ≥ 0.90 (medium/high severity), ≥ 0.60 (low); precision ≥ 0.85 |
| O2 | Separate genuine events from data-quality problems | Critical misattribution (real event → "bad data") ≤ 2 %; macro-F1 over 3 classes reported |
| O3 | Keep operator load manageable | ≤ 1 false escalation per node per week |
| O4 | Make confidence trustworthy | Expected Calibration Error ≤ 0.05 |
| O5 | Explain correctly | Injected sensor or feature group in top-3 attributions (hit@3) ≥ 0.80 |
| O6 | Be fast | Abrupt events flagged within 1 interval; drift flagged before reaching 2 % of nominal; processing ≤ 1 s per node per interval |
| O7 | Be auditable | 100 % of incidents logged with evidence, model version and policy version |
| O8 | Share safely | No raw individual time series leaves a node |

## 4. Data and Anomaly-Simulation Plan

### 4.1 Baseline data

| Source | Use |
|---|---|
| IEEE PES European LV Test Feeder | Feeder topology, line impedances, customer phases |
| UCI Individual Household Electric Power Consumption (1-min V, I, P, Q) | Realistic household statistics, noise, natural missing data |
| Smart Meters in London (UKPN) | Diversity of household load shapes |
| PVGIS (EC JRC) | PV production for Tunisian sites |
| Open-Meteo / ERA5 | Tunisian temperature (cooling load, heat waves) |
| STEG / data.gov.tn aggregates | Calibration of seasonal shape *[availability to be confirmed]* |

**Load model.** Each household's load is its base load profile, adjusted for season and for Ramadan, plus a cooling term:

`P = P_base · s_season · s_ramadan + k · max(0, T − T_comfort)`

The cooling term applies only to homes equipped with air conditioning.

**Baseline generation:**

- **Phase 1:** a fast analytical feeder model (linearized voltage drop plus energy balance with I²R losses). It already makes all sensors physically consistent with each other.
- **Phase 2:** full time-series three-phase load flow with pandapower.

**Horizon:** one year, so that the summer peak, Ramadan, spring PV overvoltage and winter are all covered.

**Schema (long format, Parquet):**

- `measurements`: timestamp, node, sensor, type, phase, V, I, P, Q, PF, f, THD, energy register, device flags.
- `events`: ground truth, with id, class, type, sensors, start/end, severity, parameters, seed.
- Point-level `labels`, `sensor_metadata`, `context`, `topology`.

**Preprocessing:**

- Voltages are converted to per-unit, which makes them comparable across nodes.
- Power is robust-scaled using training data only.
- Residuals are computed against time-of-day, day-type and season profiles.
- Missing values are not imputed before detection. Missingness is evidence: silence during an outage is information.

### 4.2 Anomaly taxonomy

Here x is the true value and y the measured value.

| Class | Type | Generation model | Severity (low / med / high) |
|---|---|---|---|
| **A. Grid event** | A1 Voltage sag (upstream) | V_head·(1−δ), propagated through the feeder model | δ = 0.10–0.15 / 0.2–0.4 / 0.5–0.7 |
| | A2 PV overvoltage (reverse flow) | Emerges from high PV and low load | 1.06–1.08 / 1.08–1.10 / >1.10 pu |
| | A3 Outage | V, I → 0 downstream; last-gasp then silence | branch vs feeder × 5 min–4 h |
| | A4 Heat-wave overload | +6 to +10 °C for 3–5 days drives cooling load | transformer loading 90–100 / 100–120 / >120 % |
| **B. Equipment fault** | B1 PV inverter trip/failure | PV = 0 under high irradiance; net meter consistent | minutes / hours / days |
| | B2 Degrading service connection | R_s(t) = R₀(1+γt); V drop follows the customer's own current | 2 / 5 / 10 % drop at peak |
| | B3 Transformer ageing / rising losses | Losses grow ∝ I² in the energy balance | slow ramps |
| **C. Data quality** | C1 Sensor drift | y = x·(1 + ρ(t−t₀)), capped at ±5 % | ρ = 0.02 / 0.1 / 0.5 %/day |
| | C2 Constant bias | y = x + b, starting at a maintenance date | ±0.5 / 1.5 / 4 % Vn |
| | C3 Gain / unit error | y = g·x (wrong CT ratio, W↔kW) | g = 0.95 / 0.8 / 0.5 (and ×1000) |
| | C4 Stuck value | y(t) = x(t₀) | 1 h / 6 h / 3 days |
| | C5 Noise degradation | σ(t) grows to 3× / 5× / 10× baseline | — |
| | C6 Spikes / corruption | impulses, bit flips, sign flips | 3σ (plausible) to impossible |
| | C7 Communication loss | random and burst gaps (Gilbert-Elliott), concentrator outage | 0.5–2 % to hours |
| | C8 Timestamp desynchronisation | y(t) = x(t−τ), clock drift | 15 min / 1 h |
| | C9 Falsified readings: under-reporting | Six standard theft models (Jokar et al., 2016), e.g. y = α·x, zeroing, flattening | α = 0.8 / 0.5 / 0.2 |
| | C10 Falsified readings: false-data injection / replay | offset on head meter; replay of a past day | stealthy to obvious |

**Mapping to the brief:**

| Category in the brief | Our types |
|---|---|
| Genuine grid events | A1–A4 |
| Equipment faults | B1 |
| Natural equipment failures | B2, B3 |
| Degraded sensors | C4, C5 |
| Biased readings | C1, C2, C3 |
| Corrupted readings | C6, C7, C8 |
| Falsified readings | C9, C10 |

**Making anomalies realistic, not trivial:**

- Low-severity anomalies stay inside normal operating bands (±10 % of nominal, per EN 50160).
- Onsets fall during natural variability such as the summer peak or PV ramps.
- Onsets are ramps as well as steps.
- Noise is realistic for the meter accuracy class.
- The training data contains some contamination.
- Several anomalies can occur at the same time.
- The test set is configured blind by one team member with a hidden seed.

**Ambiguous scenarios.** For these, the expected output is *escalate with ranked hypotheses*:

- outage vs communication loss;
- technical losses vs under-reporting;
- heat wave with simultaneous meter drift;
- bias hidden inside the noise band;
- head-meter overvoltage not confirmed by the downstream meters.

**Documentation by construction.** Every anomaly is a versioned entry in `configs/anomalies.yaml` (model, parameters, rate, seed). The generator writes the ground-truth `events.csv` and an auto-generated anomaly catalogue. The documented generation is therefore exactly the code that ran.

**Splits:**

- Blocked temporal split with embargo, so every season appears in train, validation and test.
- Different injection seeds for train and test.
- Held-out anomaly subtypes, to test novelty.
- In Phase 2, a held-out node, to test transfer.
- Two test sets: a balanced one for per-type recall, and one at realistic prevalence for precision and operator load.

## 5. Preliminary Design for Each Challenge Goal

> This section summarizes the design. The full specification (components, formulas, schemas, policy file, protocol, and how Goal 4 connects to Goals 1–3) is in [`docs/design/`](design/README.md).

### 5.1 Goal 1 — Anomaly and Bias Detection

The pipeline runs ingestion, then validation, preprocessing and multi-scale features (1 h, 24 h, 7–14 days). Detection then works in three layers:

1. **Rules and physics checks** (deterministic): physical ranges, rate of change, stuck runs, missing patterns, register monotonicity, EN 50160 limits, P = V·I·PF consistency, feeder energy balance, voltage–current slope.
2. **Detectors:**
   - **Virtual-sensor residuals.** Each meter's voltage is predicted from the head voltage, the median voltage of its neighbors and its own current (V_i ≈ V_head − Z_i·I_i). Robust z-scores and **CUSUM / Page-Hinkley** run on the residuals, which catches slow drift that Isolation Forest and autoencoders tend to miss.
   - **Multivariate unsupervised models.** Isolation Forest is the primary model; One-Class SVM and an autoencoder are challengers.
3. **Attribution** into Grid event, Equipment fault or Data quality (plus subtype). It uses an evidence vector: spatial extent, physics residuals, onset shape, explanation by context, alignment with metadata. Phase 1 uses a transparent rule tree; Phase 2 compares an Explainable Boosting Machine with LightGBM + TreeSHAP.

The separation emerges from the design. **During a genuine sag, the virtual sensor's prediction drops too**, so its residual stays small. During a sensor bias, the prediction does not move and the residual grows.

**Model selection:**

- We climb an experimental ladder: rules → statistical → Isolation Forest → One-Class SVM → autoencoder → deep time-series models only if justified.
- Candidates must first pass gates on real-event recall, critical misattribution and latency.
- We then pick the **simplest model within 2 F1 points of the best**.

### 5.2 Goal 2 — Confidence Scores and Explainability

**Three separate outputs:**

- **Anomaly score:** how unusual, as an empirical percentile against normal validation data.
- **Class probabilities:** what kind of event, calibrated with isotonic regression.
- **Confidence:** how far to trust the verdict. It combines the calibrated probability, an evidence-sufficiency index (data completeness, number of independent corroborating sources) and an ambiguity flag.

In Phase 2, **conformal prediction** adds prediction sets with guaranteed coverage. A set containing more than one class means the case is ambiguous and goes to a human. High anomaly scores with uncertain attribution are tagged **NOVEL**.

**Layered explanation:**

1. a one-line verdict;
2. 2–4 **reason codes** (for example *RC-DQ-02: residual trend +0.9 % over 12 days, R² = 0.95*);
3. evidence: EBM / TreeSHAP contributions grouped by meaning (spatial, physical, temporal, context), plus observed-vs-expected and neighbor plots;
4. a counterfactual ("would be a grid event if ≥ 30 % of neighbors showed the same deviation");
5. raw data and versions.

Plain-language text comes from **deterministic templates**, with no free generation, so every statement can be checked. LIME is used only as a comparison experiment, because its run-to-run instability undermines auditability.

**Decision log.** It is append-only JSON and **hash-chained** (tamper-evident). It records:

- what was detected: sensors, window, scores, input-data hash;
- what was concluded: class, confidence, reason codes, explanation;
- why: model and policy versions, policy rule;
- what happened: the action taken, plus the operator's decision, reason and latency.

**Measuring explanation quality:**

- hit@k attribution accuracy against the injected ground truth;
- stability under perturbation;
- fidelity, using a deletion test;
- in Phase 2, a small operator study that includes deliberately wrong AI verdicts to **measure over-trust**.

### 5.3 Goal 3 — Human-AI Escalation and Governance

**Principle.** AI autonomy is bounded by five factors: reversibility, impact, calibrated confidence, novelty and legal/customer consequences. The AI acts on its own **only on reversible data-level actions**:

- flagging or quarantining a reading from downstream billing, forecasting and control;
- substituting a flagged virtual-sensor estimate;
- drafting a low-priority maintenance ticket.

Grid and customer actions always require a human.

| Condition | Tier | AI action | Human role |
|---|---|---|---|
| Data issue, confidence ≥ 0.90, single sensor, transient | T0 Auto | Quarantine + impute + log | Daily digest; 5 % random audit |
| Data issue, confidence ≥ 0.80, persistent (drift/bias/stuck) | T1 Auto + review | Reversible quarantine + draft ticket | Review within 24 h; one-click undo |
| Suspected data issue **corroborated by ≥ 2 independent sources** | T2 | **No suppression** | Approval required |
| Genuine grid event (any confidence) | T2 / T3 | Alert + recommended procedure; never suppressed | Operator decides; immediate alert if severe |
| Equipment fault | T2 | Draft work order with evidence | Approves dispatch |
| Suspected under-reporting (theft) | T2 always | Evidence package, cautious wording | Human decision (legal impact) |
| Suspected false-data injection / replay | T3 | Quarantine stream; freeze dependent automation | Security team + operator |
| Ambiguous (more than one class in the set) or NOVEL | T2 | Ranked hypotheses + evidence that would disambiguate | Decides and labels |
| Insufficient data (< 70 % complete) | T1 | Flag only | Review |
| Pipeline or model failure, data drift | Degraded mode | Rules-only mode; escalate everything non-trivial | MLOps alerted |

- **Thresholds** minimize the expected error cost (missing or hiding a real event costs the most) under a cap on operator workload.
- **Policy-as-code**: the policy is a versioned YAML file. Changing it requires human sign-off.
- **Operator interface** (Phase 2, Streamlit): an incident queue; incident cards with verdict, confidence, reason codes, plots and similar past cases; **Approve / Reject / Override / Escalate** buttons, with a mandatory reason for overrides. Overrides become labels.

**Against over-trust:**

- calibrated confidence shown with evidence, never a bare verdict;
- random audits of automatic actions;
- a *rubber-stamping detector* (approval rate > 98 % with decision time < 3 s alerts a supervisor);
- a justification required to approve low-confidence recommendations;
- no automatic irreversible action.

**Against under-trust:**

- each incident card shows the AI's validated track record for that anomaly type;
- physical evidence and similar past cases;
- **earned autonomy**: a type moves from T2 to T1 only after sustained measured precision (e.g. ≥ 0.98 over 200 validated cases) and governance approval;
- incident grouping (one sag on 55 meters is one incident, not 55 alerts) to prevent alert fatigue.

**Accountability.** Every decision traces back to its model version, policy version and operator. Humans approve the T0/T1 mandate, so automatic actions run under human authority. Reference frameworks: NIST AI RMF; the EU AI Act's high-risk treatment of AI in critical infrastructure (used as a benchmark); Tunisian personal-data law no. 2004-63.

### 5.4 Goal 4 — Shared Learning Across the Noosphere

**Nodes** are LV feeders/neighborhoods, factories or microgrids. Each runs the full trust layer locally.

| Shared | Why |
|---|---|
| **Anomaly signatures**: type, normalized evidence prototype (per-unit, z-scores), temporal shape, reason codes, detection rule, human-validated flag | Lets other nodes recognize a new fraud or attack pattern **before** it hits them |
| **Calibration insights**: drift and bias statistics per sensor model, thresholds with resulting precision / recall / false-positive rate, calibration curves | Cold-start for new nodes; **fleet-level insight** (e.g. "meter model X drifts everywhere") that no single node can see |
| **Relevant knowledge**: anonymized incident summaries, playbooks, threat indicators | Shared operational learning |

| Kept local | Why |
|---|---|
| Raw time series | Fine-grained load curves reveal occupancy and habits (personal data) |
| Customer identity, address, billing | Personal and commercial data |
| Exact topology and asset locations | Critical-infrastructure security |
| Individual theft suspicions | Presumption of innocence, legal risk |

**Noosphere Knowledge Exchange Protocol (NKEP)** — documented design:

- **Signed, versioned messages**: `SIGNATURE_PUBLISH`, `CALIBRATION_REPORT`, `PERFORMANCE_REPORT`, `ALERT_BROADCAST`. Each carries pseudonymous source, provenance, privacy level, human-validation flag and TTL.
- **Lifecycle:**
  1. local detection and human validation;
  2. generalization and anonymization, plus a privacy check (aggregation thresholds, differential-privacy noise on statistics);
  3. publication to a registry;
  4. receiving nodes run the knowledge **in shadow mode** on their own data;
  5. adoption only after local validation **and** local operator approval;
  6. feedback updates the source node's reputation.
- **Defenses:** signatures; reputation; a **quorum** (a pattern becomes "network-confirmed" once k nodes validate it); and shadow mode, which protects against a compromised node poisoning the network.

The nodes act as **lightweight rule-based agents** (Node Agents plus a Knowledge Broker) with a human in the loop at every node. Federated learning (FedAvg with secure aggregation) is the documented future extension for model sharing.

**Phase 2 experiment.** We will simulate 3–5 heterogeneous nodes (coastal vs hot inland climate, different PV shares and meter models). A new anomaly type is introduced at one node, and we measure the **collective-defense gain**: detection delay and recall at the other nodes with and without sharing, with zero raw data exchanged.

**Why not LLMs or RAG at the core?** We assessed them and decided:

- Decisions stay with calibrated, auditable models.
- Similar-case retrieval uses nearest neighbors on evidence vectors, with no LLM needed.
- A locally hosted LLM may later rephrase *verified* structured explanations, with an automatic check that every number it writes exists in the source.

## 6. Evaluation Plan

**Metrics:**

- event-level precision, recall and F1 (no point-adjustment, which inflates scores);
- false-positive rate and alerts per node per day;
- detection latency, and drift magnitude at the moment of detection;
- 3-class macro-F1 and the critical misattribution rate;
- ECE, Brier score and reliability diagrams;
- explanation hit@k, stability and fidelity;
- processing latency;
- governance metrics: auto-handled share, error rate of automatic actions, override rate.

**Test scenarios:**

1. normal operation (including summer peak and Ramadan);
2. genuine grid events;
3. sensor degradation;
4. drift;
5. biased readings;
6. corrupted readings;
7. falsified readings;
8. multiple simultaneous anomalies;
9. ambiguous events;
10. low-confidence events;
11. equipment faults.

**Baselines:** an EN 50160 threshold alone, rules only, and Isolation Forest only. These show what each layer adds.

**Rigor:** at least 5 seeds, with bootstrap confidence intervals.

**Phase 1 preliminary results:** *[insert measured baseline results from notebook 04, or state "baseline implemented; evaluation in progress". Do not report unmeasured numbers.]*

## 7. Phase 1 Deliverables and Roadmap

| | Phase 1 (15 Oct) | Phase 2 (12 Dec) |
|---|---|---|
| Data | Analytical feeder baseline, 1 year; injected anomalies with ground truth; YAML catalogue | pandapower load-flow baseline; full catalogue and ambiguous scenarios |
| Detection | Rules + statistical + Isolation Forest baseline | + virtual sensor, CUSUM, OCSVM / AE comparison, EBM attribution |
| Trust | Design | Calibration, conformal sets, reason codes, templates, hash-chained log |
| Governance | Escalation matrix (this document) | Policy engine + Streamlit operator UI |
| Noosphere | Documented design (this document) | 3–5 node simulation with NKEP |

**Repository:**

- `configs/`: feeder, anomalies, detection, policy;
- `data/`: data card plus samples (full dataset on Kaggle);
- `src/energymind/`: simulation, injection, features, detection, evaluation;
- `notebooks/` 01–04;
- `docs/`;
- `tests/`.

## 8. Business Scope (Bonus)

**Assumptions:**

- Pilot district of 50 secondary substations and about 5,000 existing smart meters.
- Smart-meter data volume is about 23 MB/day (about 9 GB/year), so storage and compute are minor: CPU servers are enough and the stack is open-source, with no license fees.

**Main costs:**

- development and integration (person-months);
- on-premises servers (production + standby, for data sovereignty);
- feeder-head PQ meters where absent (likely the largest CAPEX item);
- 0.5–1 FTE for MLOps;
- additional operator time = escalations/day × handling time (bounded by objective O3).

Continuous training costs a few CPU-hours per month. Labels come from the operator workflow itself, with no dedicated labeling.

**Value drivers:**

- recovered non-technical losses;
- avoided field trips when "it's just the sensor";
- avoided wrong automated actions;
- earlier detection of dangerous loose connections.

**Rollout:** a 6-month pilot in shadow mode, then regional, then national.

*[Insert local cost figures with sources, or keep them as formulas.]*

## 9. Assumptions and Risks

**Assumptions (interpretations of the brief):**

- "Automatic corrective actions" means data-level, reversible actions.
- *Equipment fault* means an abrupt failure; *natural equipment failure* means gradual degradation.
- The working single-node prototype is due in Phase 2; Phase 1 delivers the dataset plus baseline code.

**Risks and mitigations:**

| Risk | Mitigation |
|---|---|
| We design both the anomalies and the detectors (circular simulation) | Blind test injection, held-out subtypes, sim-to-sim test (analytical vs load flow) |
| Baseline not specific to Tunisia | Climate/Ramadan reshaping, STEG calibration where available |
| Stealthy multi-sensor false-data injection | Stated as a limitation, with defense in depth |
| Drift learned as normal at retraining | Suspect sensors excluded; retraining behind gates |

## 10. Requirements Traceability

| Challenge requirement | Section |
|---|---|
| Scope definition | §2 |
| Objectives | §3 |
| Data / anomaly-simulation plan; documented anomaly generation | §4 |
| Monitor V, I, PQ, smart-meter readings | §2, §4.1 |
| Detect equipment faults, degraded sensors, biased / corrupted / falsified readings, natural failures | §4.2, §5.1 |
| Distinguish genuine grid event vs data-quality problem | §1, §5.1 |
| Confidence score, plain-language explanation, auditable log (what / concluded / why) | §5.2 |
| Interpretable approaches (SHAP, LIME, rule-backed, interpretable ensembles); no black-box | §5.2 |
| Thresholds for automatic actions; human-approval situations; operator interface; over/under-trust | §5.3 |
| Multi-node sharing of patterns, calibration, knowledge; what is shared / local / why | §5.4 |
| Evaluation: precision/recall, false-positive rate, explanation quality, response latency | §6 |
| GitHub / Kaggle with dataset and code | §7 |
| Business scope (bonus) | §8 |

## References

- Liu, F. T., Ting, K. M., Zhou, Z.-H. (2008). Isolation Forest. *IEEE ICDM*.
- Schölkopf, B., et al. (2001). Estimating the support of a high-dimensional distribution. *Neural Computation*.
- Page, E. S. (1954). Continuous inspection schemes. *Biometrika*.
- Lundberg, S., Lee, S.-I. (2017). A unified approach to interpreting model predictions. *NeurIPS*.
- Ribeiro, M. T., Singh, S., Guestrin, C. (2016). "Why should I trust you?". *KDD*.
- Nori, H., et al. (2019). InterpretML: A unified framework for machine learning interpretability. *arXiv:1909.09223*.
- Guo, C., et al. (2017). On calibration of modern neural networks. *ICML*.
- Angelopoulos, A. N., Bates, S. (2023). Conformal prediction: A gentle introduction. *Foundations and Trends in ML*.
- Kim, S., et al. (2022). Towards a rigorous evaluation of time-series anomaly detection. *AAAI*.
- Jokar, P., Arianpoo, N., Leung, V. C. M. (2016). Electricity theft detection in AMI using customers' consumption patterns. *IEEE Trans. Smart Grid*.
- Liu, Y., Ning, P., Reiter, M. K. (2009). False data injection attacks against state estimation in electric power grids. *ACM CCS*.
- McMahan, B., et al. (2017). Communication-efficient learning of deep networks from decentralized data. *AISTATS*.
- Thurner, L., et al. (2018). pandapower. *IEEE Trans. Power Systems*.
- EN 50160; IEEE Std 1159-2019; IEEE PES European LV Test Feeder; NIST AI RMF 1.0; Regulation (EU) 2024/1689; Tunisian Organic Law 2004-63.
