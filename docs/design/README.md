# EnergyMind — System Design (Smart-Metered Neighborhood)

**Status:** Design v1.0 (Phase 1). Each component is tagged by when it is built: **[P1]** by 15 Oct 2026 · **[P2]** by 12 Dec 2026 · **[FUT]** future production.

| Document | Content |
|---|---|
| **This file** | Node definition, design principles, processing cycles, shared domain objects, **how the four goals connect** |
| [goal1-anomaly-bias-detection.md](goal1-anomaly-bias-detection.md) | Validation, reference models (virtual sensors, energy balance), detectors, incident builder, **real-vs-data attribution** |
| [goal2-confidence-explainability.md](goal2-confidence-explainability.md) | Anomaly score vs probability vs confidence, calibration, conformal sets, reason codes, explanations, hash-chained audit log |
| [goal3-escalation-governance.md](goal3-escalation-governance.md) | Action catalogue, autonomy tiers, safety invariants, policy-as-code, operator interface, over/under-trust, earned autonomy |
| [goal4-noosphere-shared-learning.md](goal4-noosphere-shared-learning.md) | Knowledge objects, publish/adopt pipelines, privacy, shadow validation, fleet analytics, and **how shared knowledge feeds back into Goals 1–3** |

---

## 1. The monitored node

One **node** is one smart-metered residential neighborhood: an MV/LV secondary substation and the 230/400 V, 50 Hz LV feeder it supplies. The topology is based on the IEEE PES European LV Test Feeder: 55 customers spread over three phases and several branches.

| Sensor | ID pattern | Quantities | Resolution | Typical arrival |
|---|---|---|---|---|
| Transformer meter (LV side; PQ-capable "observer" meter) | `TM-01` | Per-phase V, I, P, Q, PF; frequency; THD_V; PQ event records (sag/swell/interruption: depth, duration) | 1 min + events | Near real time |
| Customer smart meters | `SM-001 … SM-055` | V, I, P, Q (import/export), cumulative energy register, status flags (last gasp, tamper, power-up) | 15 min | Batched (minutes to hours) |
| PV production meters (homes with rooftop PV) | `PG-xxx` | AC production P, cumulative production energy | 15 min | Batched |
| Context | `CTX` | Air temperature, global horizontal irradiance (GHI), calendar (holiday, Ramadan) | 1 h | Hourly |
| Static metadata | — | Customer → phase / branch / upstream bus, line impedances, meter model and accuracy class, install and calibration dates, PV capacity | — | On change |

**Why this node gives us enough redundancy to separate real events from bad data:**

- The transformer meter sees the sum of all customers.
- Each smart meter sees its own customer and the local voltage.
- Neighboring meters on the same phase and branch share the same upstream voltage.
- The context feeds explain load (temperature) and PV output (irradiance).

## 2. Design principles

| # | Principle | Where it is enforced |
|---|---|---|
| DP-1 | **Physics-informed cross-validation.** Every reading is judged against what physics and its neighbors say it *should* read, not only against its own history. | G1 reference models |
| DP-2 | **Evidence → verdict → action**, never skipping a step. Every verdict cites evidence; every action cites a verdict and a policy rule. | G1 → G2 → G3 |
| DP-3 | **Bounded autonomy.** The AI acts alone only on reversible, data-level actions, within hard safety invariants. | G3 invariants |
| DP-4 | **No log, no action.** If the audit log cannot be written, no automatic action is executed. | G2 audit / G3 engine |
| DP-5 | **Knowledge travels, authority does not.** Shared knowledge can inform a node, but it can never grant a node autonomy or change its policy without local validation and local human approval. | G4 ↔ G3 |
| DP-6 | **One evidence language.** Per-unit values, dimensionless evidence features and a common reason-code catalogue. This shared vocabulary connects the goals inside a node and connects nodes to each other. | G1, G2, G4 |

## 3. System context

```mermaid
flowchart LR
    subgraph SRC["Data sources"]
        TM["Transformer meter TM-01<br/>1 min + PQ events"]
        SM["Smart meters SM-001..055<br/>15 min"]
        PG["PV production meters"]
        CTX["Weather + calendar"]
        META["Topology + asset metadata"]
    end

    subgraph NODE["EnergyMind node: trust layer"]
        G1["Goal 1<br/>Detection + attribution"]
        G2["Goal 2<br/>Confidence + explanation + audit"]
        G3["Goal 3<br/>Escalation + governance"]
        G4N["Goal 4<br/>Noosphere connector"]
        G1 --> G2 --> G3
        G4N -. "signatures, priors, alerts" .-> G1
        G4N -. "calibration priors, network context" .-> G2
        G4N -. "alert broadcasts, playbooks" .-> G3
        G3 -. "validated knowledge" .-> G4N
    end

    OP["Grid operator<br/>review, approve, override"]
    DS["Downstream automation<br/>billing, forecasting, DMS"]
    BROKER["Noosphere Knowledge Broker"]
    OTHER["Other nodes<br/>neighborhoods, factories, microgrids"]

    SRC --> G1
    G3 <--> OP
    G3 -- "trusted data stream<br/>with trust state per reading" --> DS
    G4N <-- "NKEP messages<br/>no raw data" --> BROKER
    BROKER <--> OTHER
```

**The trust layer sits between raw data and automated action** in two ways:

1. Downstream systems never consume raw readings. They consume the **trusted data stream**, in which every reading carries a `trust_state`:
   - `TRUSTED`
   - `SUSPECT`
   - `QUARANTINED`
   - `SUBSTITUTED` (replaced by a flagged estimate)
2. Any action on the physical grid is only ever a **recommendation** that goes to a human.

## 4. Processing cycles

| Cycle | Trigger | Scope | Main work |
|---|---|---|---|
| **Fast path** | Every 1 min, and on every PQ event or last-gasp message | Transformer meter + status flags | Detect sags, swells and interruptions; open feeder-level incidents immediately; request on-demand meter reads |
| **Standard cycle** | Every 15 min. The cycle closes at the *watermark* (t + 15 min + 5 min grace for late data). | All sensors | Validate the data, update features, run detectors, update incidents, attribute, explain, decide |
| **Slow cycle** | Daily | All sensors | Drift statistics, energy-balance audit, apparent-impedance trends, calibration and performance reports; Noosphere publish/adopt jobs |
| **Re-evaluation** | Late data arrives for a closed cycle | Affected incidents | Recompute evidence; if the verdict changes, log `VERDICT_REVISED` |

```mermaid
sequenceDiagram
    autonumber
    participant ING as Ingestion
    participant VAL as Validation
    participant REF as Reference models
    participant DET as Detectors
    participant INC as Incident builder
    participant ATT as Attribution
    participant XAI as Confidence + explanation
    participant POL as Policy engine
    participant LOG as Audit log
    participant OP as Operator UI

    ING->>VAL: cycle frame t, all sensors aligned
    VAL->>REF: readings + validation flags
    REF->>DET: residuals vs expected values
    DET->>INC: detections with score, reason code, evidence
    INC->>ATT: new or updated incidents + evidence vector
    ATT->>XAI: class probabilities + subtype
    XAI->>LOG: VERDICT_ISSUED
    XAI->>POL: verdict + confidence + explanation
    POL->>LOG: decision, tier, rule id
    alt T0 or T1 automatic data action
        POL->>LOG: ACTION_EXECUTED, reversible
    else T2 or T3
        POL->>OP: incident card in queue
        OP->>LOG: OPERATOR_DECISION
    end
```

## 5. Shared domain objects: the contracts between goals

| Object | Produced by | Consumed by | Key fields |
|---|---|---|---|
| `Reading` | Ingestion | G1 | `ts, sensor_id, quantity, value, unit, received_at` |
| `ValidationFlag` | G1 validation | G1 detectors, G2 | `reading_ref, check_id (V-xx), severity` |
| `Detection` | G1 detectors | G1 incident builder | `sensor_id, ts, detector_id, score_pct, fired, reason_code, evidence{}` |
| `EvidenceVector` | G1 | G1 attribution, G2, **G4 signatures** | ~20 dimensionless features (defined in [Goal 1 §6](goal1-anomaly-bias-detection.md#6-evidence-vector)) |
| `Incident` | G1 | G2, G3 | `incident_id, sensors[], t_start, t_end, state, detections[], evidence` |
| `Verdict` | G1 attribution + G2 | G3, audit, **G4** | `class, subtype, class_probs, prediction_set, confidence, confidence_band, ESI, novelty, severity, reason_codes[]` |
| `Explanation` | G2 | Operator UI, audit | `headline, reason_codes[], contributions{}, ruled_out[], counterfactual, similar_cases[], narrative` |
| `Decision` | G3 | Action executor, audit | `tier, policy_rule_id, actions[], requires_human, sla` |
| `OperatorDecision` | G3 UI | Audit, feedback loop, **G4** | `decision, final_class, reason_category, comment, latency_s` |
| `AuditEntry` | G2 audit log | Everyone (read-only) | `seq, type, payload, prev_hash, entry_hash` |
| `KnowledgeItem` | G4 | G1, G2, G3 of other nodes | `AnomalySignature`, `CalibrationInsight`, `PlaybookInsight`, `AlertBroadcast`, `FleetAdvisory` |
| `NodeProfile` | G4 | Broker (relevance matching) | Coarse, non-identifying node characteristics |

## 6. How the four goals connect

```mermaid
flowchart TB
    subgraph G1["Goal 1: Detection + attribution"]
        G1a["Reference models<br/>virtual sensors, energy balance"]
        G1b["Detectors<br/>rules, residual z, CUSUM, IF"]
        G1c["Signature matcher D-SIG"]
        G1d["Attribution<br/>A grid / B equipment / C data"]
    end
    subgraph G2["Goal 2: Confidence + XAI + audit"]
        G2a["Calibration + conformal sets"]
        G2b["Reason codes + explanations"]
        G2c["Hash-chained audit log"]
    end
    subgraph G3["Goal 3: Escalation + governance"]
        G3a["Policy engine + invariants"]
        G3b["Operator UI"]
        G3c["Earned autonomy + feedback"]
    end
    subgraph G4["Goal 4: Noosphere"]
        G4a["Publisher<br/>generalize, privacy check, approve"]
        G4b["Subscriber<br/>relevance, shadow test, adopt"]
        G4c["Knowledge Broker<br/>quorum, reputation, fleet analytics"]
    end

    G1d -- "evidence vector + class" --> G2a
    G2a -- "verdict + confidence" --> G3a
    G2b --> G3b
    G3b -- "operator labels" --> G3c
    G3c -- "recalibration, retraining gates" --> G2a
    G3c -- "labels" --> G1d

    G3b -- "human-validated incidents" --> G4a
    G2a -- "reliability curves" --> G4a
    G1a -- "drift, bias, noise stats per meter model" --> G4a
    G4a --> G4c --> G4b

    G4b -- "adopted signatures" --> G1c
    G4b -- "drift-rate priors, cold-start thresholds" --> G1b
    G4b -- "calibration priors, network-match context" --> G2a
    G4b -- "alert broadcasts, playbooks" --> G3a
    G3b -- "approve or reject adoption" --> G4b
    G3a -- "usefulness feedback" --> G4c
    G2c -. "every publish and adopt is logged" .- G4a
```

| Connection | What flows | Why it matters |
|---|---|---|
| G1 → G4 | Evidence vectors of validated incidents; per-meter-model drift/bias/noise statistics | Signatures and calibration insights are built from G1's **dimensionless** evidence, so they can be shared without raw data |
| G2 → G4 | Reliability curves; per-type precision/recall/FPR | New nodes cold-start with calibrated thresholds and a calibration prior |
| G3 → G4 | Human-validated labels (the *only* source of publishable knowledge); operator outcomes (which action resolved the incident) | Only human-confirmed knowledge leaves a node, which limits error propagation |
| G4 → G1 | Adopted signatures, run by detector **D-SIG**; drift-rate priors per meter model, which tune CUSUM; cold-start thresholds | A node can recognize a pattern it has never experienced locally |
| G4 → G2 | Calibration priors; a "matches network signature NS-xxxx confirmed by k nodes" item in explanations | Better confidence at cold start; more convincing explanations (helps against under-trust) |
| G4 → G3 | Alert broadcasts (which can raise tiers); playbook insights (recommended actions) | Coordinated defense, for example against a replay campaign |
| G3 → G4 | Adoption approval or rejection; usefulness feedback | Local humans gate everything that enters the node; the feedback drives source reputation |

## 7. Trusted data stream (output contract)

Each reading published downstream carries:

| Field | Values |
|---|---|
| `trust_state` | `TRUSTED` / `SUSPECT` (flagged, not yet acted on) / `QUARANTINED` (excluded from automation) / `SUBSTITUTED` (replaced by a virtual-sensor estimate, with the original preserved) |
| `incident_ref` | Link to the incident and audit entry, when one applies |
| `estimate`, `estimate_ci` | Present when `SUBSTITUTED`: the virtual-sensor estimate and its 95 % interval |

Downstream consumers declare their **tolerance**:

- Billing accepts `TRUSTED` only.
- Forecasting accepts `TRUSTED` and `SUBSTITUTED`.
- A grid-control consumer requires `TRUSTED` plus "no open T3 incident on the feeder".

The trust layer therefore controls what automation can use, without touching the grid itself.

## 8. Module map

| Repository path | Design section |
|---|---|
| `src/energymind/data/` | Ingestion, schemas, validation (G1 §2–3) |
| `src/energymind/reference/` | Profile model, virtual sensors, energy balance, PV expectation (G1 §4) |
| `src/energymind/features/` | Window features, evidence vector (G1 §5–6) |
| `src/energymind/detection/` | Detectors D-RULE, D-VRES, D-DRIFT, D-BAL, D-IF, D-SIG (G1 §7) |
| `src/energymind/incidents/` | Incident builder and lifecycle (G1 §8) |
| `src/energymind/attribution/` | Decision table (P1), EBM (P2) (G1 §9) |
| `src/energymind/trust/` | Calibration, conformal sets, novelty, confidence (G2 §2–4) |
| `src/energymind/explain/` | Reason codes, templates, contributions, counterfactuals (G2 §5–7) |
| `src/energymind/audit/` | Hash-chained log, verifier (G2 §8) |
| `src/energymind/governance/` | Policy engine, invariants, actions, earned autonomy (G3) |
| `app/` | Operator UI (G3 §7) |
| `src/energymind/noosphere/` | Publisher, subscriber, broker, NKEP schemas (G4) |
| `configs/` | `detection.yaml`, `reason_codes.yaml`, `policy.yaml`, `noosphere.yaml` |

## 9. Phase summary

| Goal | P1 (Phase 1 submission) | P2 (final) | FUT |
|---|---|---|---|
| G1 | Validation; rules; residual z-scores; Isolation Forest; decision-table attribution on the analytical baseline | Full virtual sensors, CUSUM, energy-balance detector, OCSVM/AE comparison, EBM attribution, pandapower baseline | GNN on topology, streaming |
| G2 | Reason-code catalogue, verdict schema, audit-log schema (design) | Leaf/isotonic calibration, conformal sets, templates, TreeSHAP/EBM contributions, hash-chained log | Local LLM rewording with fact-check |
| G3 | Action catalogue, invariants, escalation matrix, policy file (design) | Policy engine, Streamlit operator UI, feedback loop, earned-autonomy tracker | Workflow integration, multi-operator roles |
| G4 | Documented design (required) | 3–5 simulated nodes + broker exchanging NKEP messages; collective-defense experiment | Federated EBM merging, DP accounting, cross-utility federation |
