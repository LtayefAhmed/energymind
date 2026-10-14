# Goal 4 — Shared Learning Across the Noosphere: Design

← [Goal 3 — Escalation & Governance](goal3-escalation-governance.md) · [Design overview](README.md)

## 1. What this goal must do

| Challenge requirement | Where it is designed |
|---|---|
| Design and document how multiple nodes could share **anomaly patterns** | §4.1 `AnomalySignature` |
| … **calibration insights** | §4.2 `CalibrationInsight`, §6.3 fleet analytics |
| … **relevant knowledge** | §4.3 `PlaybookInsight`, §4.4 `AlertBroadcast`, §4.5 `FleetAdvisory` |
| Nodes may be factories, neighborhoods, microgrids | §2 node model, §11 heterogeneous nodes |
| Privacy: **what is shared, what remains local, and why** | §3, §10 |
| Single-node prototype required; multi-node may remain a documented design | This document = the design [P1]; §13 = optional multi-node prototype [P2] |
| Hints: lightweight multi-agent concepts, federated concepts, documented sharing protocol | §2 agents, §12 federated extension, §5–7 + §14 NKEP protocol |

**Goal 4 is not a separate system.** It sits on top of the node's own pipeline:

- it **builds** shareable knowledge from the outputs of Goals 1, 2 and 3;
- it **returns** adopted knowledge into Goals 1, 2 and 3 (§8).

Both directions go through Goal 3's human gates.

---

## 2. Network model: lightweight multi-agent design

```mermaid
flowchart LR
    subgraph N1["Node agent: neighborhood A"]
        P1["Publisher"]
        S1["Subscriber"]
        L1["Local pipeline<br/>Goals 1-3"]
    end
    subgraph N2["Node agent: neighborhood B"]
        P2["Publisher"]
        S2["Subscriber"]
        L2["Local pipeline<br/>Goals 1-3"]
    end
    subgraph N3["Node agent: factory C"]
        P3["Publisher"]
        S3["Subscriber"]
        L3["Local pipeline<br/>Goals 1-3"]
    end
    BR["Knowledge Broker agent<br/>registry, relevance, quorum,<br/>reputation, fleet analytics"]
    L1 --> P1 --> BR
    L2 --> P2 --> BR
    L3 --> P3 --> BR
    BR --> S1 --> L1
    BR --> S2 --> L2
    BR --> S3 --> L3
```

| Agent | Autonomy | Perceives | Acts | Never does |
|---|---|---|---|---|
| **Node agent** (one per node) | Full local autonomy. It keeps working if the broker is down. | Its own data and incidents; broker messages | Publishes approved knowledge; shadow-tests incoming knowledge; activates adopted knowledge | Send raw data; adopt anything without local validation and human approval |
| **Knowledge Broker** (operated by the utility, e.g. at regional level) | Coordination only | NKEP messages, feedback, audit anchors | Stores and routes knowledge, computes quorum and reputation, runs fleet analytics, issues advisories | Command nodes; change any node's policy; see raw data |

These are **rule-based software agents**: deterministic, auditable and cheap. They are not LLM agents. This matches the brief's "lightweight multi-agent concepts".

**`NodeProfile`.** Each node publishes a coarse profile. The broker uses it to judge which knowledge is relevant to which node. The profile is deliberately coarse so that it does not identify the site.

```json
{
  "node_type": "residential_lv",
  "climate_zone": "coastal_north",
  "pv_penetration_band": "10-30%",
  "size_band": "50-200 meters",
  "meter_models": ["MM-A", "MM-C"],
  "reason_catalogue": "rc-1.2",
  "evidence_schema": "ev-1.0"
}
```

| Field | Values |
|---|---|
| `node_type` | `residential_lv`, `factory`, `microgrid` |
| `climate_zone` | `coastal_north`, `inland_center`, `south_arid` |

## 3. What is shared, what stays local, and why

| Shared | Built from | Why it is worth sharing |
|---|---|---|
| **Anomaly signatures**: dimensionless evidence prototypes + temporal shape + detector recipe | G1 evidence vectors of **human-validated** incidents (G3) | Other nodes can recognize a pattern (a new tampering technique, a firmware fault, an attack) **before** it hurts them |
| **Calibration insights**: drift, bias and noise statistics per meter model; thresholds and their measured precision/recall/FPR; reliability bins | G1 reference models, G2 calibration | New nodes start with sensible thresholds and calibrated confidence; the broker can spot **fleet-wide** sensor problems |
| **Playbook insights**: which action resolved which subtype, and how fast | G3 resolved incidents | Better recommendations on incident cards |
| **Alert broadcasts**: indicators of active campaigns (replay, false-data injection, tamper wave) | G3 T3 security incidents | Coordinated, fast defense |
| **Audit anchors**: one hash per day | G2 audit log | Tamper evidence for every node's log |

| Stays local | Why |
|---|---|
| Raw time series (load, voltage, PV) | 15-min load curves reveal presence, routines and appliances. They are **personal data** (Tunisian Organic Law 2004-63, supervised by the INPDP). |
| Customer identity, address, contract, billing | Personal and commercial data |
| Sensor ids, exact timestamps, exact topology, asset locations | Personal data linkage and **critical-infrastructure security** |
| Individual non-technical-loss suspicions | Presumption of innocence, legal risk |
| Operator identities and comments | Employee privacy; free text may contain personal data |
| The local audit log (except its daily anchor) | Contains sensor-level and operator-level data |
| The local policy and autonomy levels | They are local governance decisions (DP-5) |

**Principle:** *share knowledge, not data*. Every shared field is either dimensionless (per-unit, z-score, ratio), aggregated over ≥ k cases, or noised, and usually more than one of these.

## 4. Knowledge objects

All knowledge objects carry the common NKEP envelope (§14). Only the payloads are described here.

### 4.1 `AnomalySignature`

| Field | Content | Source |
|---|---|---|
| `sig_id`, `version` | e.g. `NS-0042`, `v2` | Broker assigns |
| `class`, `subtype` | e.g. `DATA_QUALITY` / `C2_BIAS`, or `NOVEL-<n>` for a pattern without a catalogue subtype | G1 attribution + G3 final label |
| `evidence_prototype` | Mean and covariance (diagonal + shrinkage) of the evidence vector over the contributing cases. The vector is dimensionless (Goal 1 §6). | G1 |
| `temporal_shape` | 16-point Piecewise Aggregate Approximation (PAA) of the **z-normalized residual** around the onset, taking the **median across cases**. It contains no levels and no consumption amounts. | G1 residuals |
| `detector_recipe` | A **declarative** parameter set for an existing template, e.g. `{template: "D-SIG/mahalanobis", chi2_quantile: 0.99}` or `{template: "D-RULE/flatline", min_len: 6}`. Never code. | G1 |
| `reason_codes` | Catalogue codes typical of the pattern | G2 |
| `severity_dist` | Shares of S1, S2, S3 | G2 |
| `n_cases`, `n_distinct_sensors` | ≥ k (privacy rule PR-2) | G3 |
| `source_precision` | Precision of this pattern at the source, with the number of cases | G2/G3 |
| `first_seen_week` | ISO week (no exact time) | — |

### 4.2 `CalibrationInsight`

| Field | Content |
|---|---|
| `meter_model` | Manufacturer and model code |
| `drift_rate_pct_per_day` | {p25, median, p75, n_meters} over confirmed drift incidents |
| `bias_at_install_pct` | Same statistics, for biases found right after installation |
| `noise_ratio` | Residual noise σ relative to the accuracy-class specification |
| `detector_performance[]` | For each detector or subtype: threshold used, precision, recall, false alarms per 1,000 sensor-days, number of validated cases |
| `reliability_bins` | Per class: (bin, predicted mean, observed frequency, count), with noised counts |
| `period` | Quarter |

### 4.3 `PlaybookInsight`

`{subtype, meter_model?, action, n, resolved_rate, median_time_to_resolve_h}`, for example "C1 drift on MM-A → recalibration: n = 37, resolved 0.86, 52 h". All counts are noised, and cells with fewer than 5 cases are suppressed.

### 4.4 `AlertBroadcast`

`{alert_type, indicators, affected_scope, severity, valid_until, tier_raise}`

- `alert_type`: `REPLAY_CAMPAIGN`, `FDI_SUSPECTED`, `TAMPER_WAVE`, `FIRMWARE_FAULT`.
- `indicators`: e.g. replay lag of 7 days; meter model and firmware band.
- `affected_scope`: node types or meter models.
- `tier_raise`: e.g. C10 → T3.

Alert broadcasts are the only knowledge that may take effect **before** shadow testing, because they can only make a node **more cautious** (Goal 3 §13).

### 4.5 `FleetAdvisory` (generated by the broker)

Produced from aggregated calibration insights, e.g. "Meter model MM-C: median drift 0.09 %/day at 4 of 6 nodes, above what its accuracy class allows; prioritize recalibration." It is sent to every node with that meter model and to the utility's asset management.

## 5. Outbound: the publishing pipeline

```mermaid
flowchart LR
    A["Incident RESOLVED<br/>with human label<br/>(Goal 3)"] --> B{"Eligible?<br/>PR-1 to PR-5"}
    B -- no --> X["Stays local"]
    B -- yes --> C["Accumulate<br/>until k cases"]
    C --> D["Generalize<br/>evidence prototype,<br/>PAA shape, recipe"]
    D --> E["Privacy check<br/>k-aggregation,<br/>DP noise, field whitelist"]
    E --> F["Knowledge steward<br/>approval<br/>(Goal 3 network inbox)"]
    F --> G["Sign + log<br/>KNOWLEDGE_PUBLISHED<br/>(Goal 2 audit)"]
    G --> H["Send to broker"]
```

| Step | Design |
|---|---|
| Eligibility | The incident is `RESOLVED` with a human-confirmed final label (Goal 3 §6). AMBIGUOUS incidents that were never resolved are not eligible. |
| Accumulation | Cases are grouped by subtype. `NOVEL` cases are grouped by evidence-space clustering (agglomerative, distance threshold). A signature is built once it reaches k cases (PR-2). |
| Generalization | Prototype = robust mean and shrunk covariance of the evidence vectors; median PAA shape; detector recipe chosen from the detector template that best separated these cases locally |
| Privacy check | Automatic field whitelist; k-aggregation; Laplace noise on counts; suppression of small cells; time coarsened to ISO weeks |
| Human approval | The knowledge steward approves each item, or a batch, in the Network inbox, seeing the exact payload that will leave the node |
| Signing | Ed25519 node key issued by the utility's PKI; message logged before sending |
| Cadence | Signatures: as soon as eligible. Calibration and playbook insights: quarterly. Alerts: immediately (T3). Audit anchors: daily. |

## 6. Broker

### 6.1 Registry and relevance

- The broker stores every knowledge item with its status and lineage.
- **Relevance.** An item is routed to the nodes whose `NodeProfile` matches its applicability. Data-quality signatures go to any node with the same meter model or node type; grid-event signatures go only to nodes of the same `node_type` and `climate_zone`.
- **Compatibility.** Items are routed only to nodes running the same `evidence_schema` and a compatible `reason_catalogue`.

### 6.2 Knowledge status lifecycle, quorum and reputation

```mermaid
stateDiagram-v2
    [*] --> PUBLISHED : source node approved
    PUBLISHED --> CORROBORATED : adopted and useful at 2 or more other nodes
    CORROBORATED --> NETWORK_CONFIRMED : quorum reached
    PUBLISHED --> DEPRECATED : TTL expired or mostly rejected
    CORROBORATED --> DEPRECATED : negative feedback majority
    NETWORK_CONFIRMED --> DEPRECATED : superseded or negative feedback
    DEPRECATED --> [*]
```

- **Reputation** of each source node: Beta(α, β), starting at Beta(2, 2).
  - α increases by 1 when one of its items is adopted and proven useful.
  - β increases by 1 when one of its items is rejected after shadow testing or proven harmful.
  - Reputation = α / (α + β).
- **Quorum.** An item becomes `NETWORK_CONFIRMED` when the reputation-weighted count of independent nodes that confirmed it reaches ≥ 3. Confirmation from a single node, however reputable, is never enough.
- **Usefulness feedback** comes from Goal 3: for incidents in which `D-SIG` fired on this signature, the final label tells whether the match was right.

### 6.3 Fleet analytics (insight no single node can see)

- The broker fits a **hierarchical (random-effects) estimate** of the drift rate and bias per meter model across nodes, using the noised `CalibrationInsight`s.
- If a model's estimated rate exceeds what its accuracy class allows at ≥ 3 nodes, the broker issues a `FleetAdvisory`.
- The broker also tracks network-level precision per signature. This is the figure shown in RC-NET-01 explanations (Goal 2).

### 6.4 Audit anchors

The broker stores each node's daily audit anchor hash (Goal 2 §8.3). If a node's log were rewritten, it would no longer match the anchors held outside the node.

## 7. Inbound: the adoption pipeline

```mermaid
flowchart LR
    A["Item from broker"] --> B{"Signature valid,<br/>schema compatible,<br/>profile relevant?"}
    B -- no --> R["Discard + log"]
    B -- yes --> C{"Alert broadcast?"}
    C -- yes --> T["Apply tier raise now<br/>(caution only)"]
    C -- no --> D["Back-test on local history<br/>labelled incidents + 30 days normal"]
    D --> E["Live shadow, 14 days<br/>runs and logs, no effect"]
    E --> F{"Passes local criteria?"}
    F -- no --> RJ["KNOWLEDGE_REJECTED<br/>feedback to broker"]
    F -- yes --> G["Network inbox<br/>operator approval (Goal 3)"]
    G -- approved --> H["KNOWLEDGE_ADOPTED<br/>activate in Goals 1-3"]
    G -- rejected --> RJ
    H --> I["Monitor usefulness<br/>auto-expire on TTL"]
```

**Local adoption criteria** (all must hold):

| Knowledge | Criteria |
|---|---|
| Signature | Back-test: ≤ 1 false match per week per node on normal data. If local labelled cases of the subtype exist, local precision ≥ 0.8; if none exist, adopt as *watch* (logged, shown as context, small weight via `e_sig`). No conflict with the invariants. |
| Calibration prior / threshold | On back-test, the false-alarm rate is not worse than with the current local settings, and recall is not lower on local labelled cases |
| Playbook insight | No test needed (context only); still needs operator approval before it appears on incident cards |
| Alert broadcast | Applied immediately (it can only raise tiers); reviewed by the operator afterwards |

**Shadow mode is the defense against poisoning.** A wrong or malicious signature has to prove itself on the receiving node's **own** data before it can influence anything.

## 8. How adopted knowledge plugs into Goals 1, 2 and 3

This is where Goal 4 connects to the rest of the system.

| Knowledge | Lands in | Exact mechanism | Effect | Limit |
|---|---|---|---|---|
| `AnomalySignature` | **G1 detection** | Detector `D-SIG` computes the Mahalanobis distance between each incident's evidence vector and the prototype. It fires below the χ² threshold given in the recipe. Rule-type recipes instantiate existing `D-RULE` templates with the shared parameters. | Detects patterns never seen locally; earlier detection | Declarative recipes only; shadow-tested |
| `AnomalySignature` | **G1 attribution** | The match score becomes feature `e_sig` of the evidence vector, used by the EBM | Better subtype accuracy for known network patterns | Its weight is **learned and calibrated locally**, not fixed |
| `AnomalySignature` | **G2 explanation** | RC-NET-01 reason code; the signature appears among `similar_cases` | Operators see "seen at 4 other sites", which helps against under-trust | Clearly labelled as network evidence |
| `CalibrationInsight` (drift priors) | **G1 D-DRIFT** | CUSUM `k` for meters of that model set to about half the expected drift per day | Faster drift detection for known-weak meter models | Applied only after the back-test shows no FPR increase |
| `CalibrationInsight` (thresholds) | **G1 cold start** | Initial θ and α_d for a new node, taken from similar nodes | A new node is useful from day 1 | Expire after 30 days of local data |
| `CalibrationInsight` (reliability, rule hit rates) | **G2 calibration** | Beta priors on rule hit rates, capped at 20 pseudo-observations | Sensible confidence at cold start | Cannot by itself make a verdict HIGH: HIGH requires ≥ 30 local cases |
| `PlaybookInsight` | **G3 incident card** | "At 6 sites, 83 % fixed by recalibration" in the recommendation | Better and faster decisions | Context only; no tier change |
| `AlertBroadcast` | **G3 policy** | `network_alert_overrides` raise the tier of matching subtypes | Coordinated caution during campaigns | Only raises tiers; never triggers actions on the grid or towards customers |
| `FleetAdvisory` | **G3 + G1** | Shown on the trust dashboard; affected meters get a higher `D-DRIFT` sensitivity after approval | Proactive maintenance | Operator approval required |
| *(any)* | **G3 autonomy** | — | **None** | Invariant I-7: network evidence never grants autonomy |

### 8.1 End-to-end example: a new tampering pattern spreads

```mermaid
sequenceDiagram
    autonumber
    participant A as Node A pipeline
    participant OA as Operator A
    participant PA as Publisher A
    participant BR as Broker
    participant SB as Subscriber B
    participant OB as Operator B
    participant B as Node B pipeline

    A->>OA: 3 incidents, UNCLASSIFIED, NOVEL<br/>night-time zero readings with energy-balance gap
    OA->>A: labels them C9 under-reporting, night zeroing
    A->>PA: 5 resolved cases reach k
    PA->>OA: payload preview in network inbox
    OA->>PA: approve publication
    PA->>BR: SIGNATURE_PUBLISH NS-0057, signed
    BR->>SB: route to nodes with same node type
    SB->>B: back-test on local history, then 14-day shadow
    B-->>SB: 0.3 false matches per week, 2 local hits
    SB->>OB: adoption request with test results
    OB->>SB: approve
    SB->>B: activate D-SIG NS-0057, add e_sig, RC-NET-01
    B->>OB: new incident matches NS-0057, routed T2 as required for C9
    OB->>B: confirms label
    B->>BR: usefulness feedback positive
    BR->>BR: reputation of A up, NS-0057 CORROBORATED
```

Node B recognized the pattern after its own first occurrence, instead of after weeks of unexplained energy-balance gaps. The C9 incident still went to a human, as invariant I-4 requires. **Knowledge travelled; authority did not.**

## 9. Security and robustness

| Threat | Mitigation |
|---|---|
| **Poisoning**: a compromised or faulty node publishes a misleading signature or calibration | Shadow mode and back-test on local data; reputation; quorum for `NETWORK_CONFIRMED`; recipes are declarative (no code execution) |
| **Sybil**: fake nodes create a fake quorum | Nodes are registered through the utility's PKI; quorum counts distinct, registered nodes |
| **Message tampering or replay** | Ed25519 signatures; message ids and timestamps; TTL; the broker rejects duplicates |
| **Inference attacks**: reconstructing local data from shared statistics | k-aggregation, differential-privacy noise, suppression of small cells, no raw series, coarse timestamps (§10) |
| **Compromised broker** | The broker cannot command nodes, and nodes re-validate everything locally; node-to-node verification of the anchors held by the broker (FUT) |
| **Broker outage** | Nodes are fully autonomous; messages are queued |
| **Evasion**: an attacker who knows the signatures avoids them | Signatures add to the local detectors but never replace them; the residual and physics checks (Goal 1) do not depend on knowing the attack |

## 10. Privacy analysis

| Rule | Content |
|---|---|
| **PR-1** | Field whitelist: only the fields defined in §4 may leave a node. Free text, sensor ids, exact timestamps and topology are blocked by schema validation. |
| **PR-2** | k-aggregation: a signature needs ≥ k = 3 validated cases on ≥ 3 distinct sensors. For customer-related subtypes (C9, B2), k = 5. Security alerts (C10) are exempt, because their indicators describe devices and attack patterns, not people. |
| **PR-3** | Differential privacy on statistics: Laplace noise on every count in calibration and playbook insights. The privacy budget is ε = 1 per quarterly release per node. Cells with fewer than 5 cases are suppressed. |
| **PR-4** | Shape descriptors are z-normalized residual shapes, median-aggregated: no level, amount or exact time of consumption. |
| **PR-5** | C9 signatures describe a **technique** in evidence space, never a customer; the source node is pseudonymous to the other nodes. |

| Object | Residual re-identification risk | Why it is acceptable |
|---|---|---|
| `AnomalySignature` | Low: dimensionless and aggregated | PR-1, PR-2, PR-4 |
| `CalibrationInsight` | Low: per meter model, noised | PR-3 |
| `PlaybookInsight` | Low: noised counts, no operator data | PR-3 |
| `AlertBroadcast` | Low: device or attack indicators | Security need; it describes devices, not people |
| `NodeProfile` | Low–medium: coarse bands | Coarse values; the broker is operated by the same utility |

## 11. Heterogeneous nodes (factories, microgrids)

The **common evidence language** (per-unit values, dimensionless evidence vector, shared reason-code catalogue) is what allows different kinds of nodes to learn from each other:

| Knowledge | Neighborhood ↔ neighborhood | Neighborhood ↔ factory | Neighborhood ↔ microgrid |
|---|---|---|---|
| Data-quality signatures (drift, stuck, gain, replay) | ✔ | ✔ (same meter physics) | ✔ |
| Calibration insights per meter model | ✔ | ✔ if the same models are installed | ✔ |
| Grid-event signatures | ✔ same climate zone | ✗ (different load physics) | Partial (PV events) |
| Equipment signatures (inverter B1) | ✔ | Partial | ✔ |
| Under-reporting signatures (C9) | ✔ | ✗ | ✗ |

The broker's relevance rules (§6.1) apply this table automatically.

## 12. Federated extension [FUT / P2 stretch]

| Option | What is shared | Why it is not the Phase 1 core |
|---|---|---|
| **Federated EBM**: each node trains its attribution EBM locally on evidence vectors; the broker merges the models (InterpretML provides EBM merging; suitability to be validated) | Model shape functions, never data | Keeps glass-box explainability (rare for federated learning), but needs enough labels at each node, and merged models must be re-calibrated locally |
| **FedAvg** of an autoencoder detector (e.g. with the Flower framework), with secure aggregation and differential privacy | Weight updates | Opaque weights, more exposed to poisoning, harder to explain. Only justified if the AE wins the Goal 1 comparison. |
| **Federated analytics** (what §4.2 already does) | Noised aggregates | Already in the design |

**Why knowledge exchange comes first:** it is interpretable, cheap and auditable, and a human can read every item. Model-level federation is kept for when there are enough nodes and labels.

## 13. Phase 2 prototype and the collective-defense experiment

**Prototype.**

- 5 simulated nodes, generated with Goal 1's simulator with different profiles: coastal vs south-arid climate, PV penetration 10 % vs 40 %, different meter-model mixes.
- One in-process broker.
- NKEP messages exchanged as signed JSON files on a message bus (P2: local queue).

**Experiment.**

| Arm | Setting |
|---|---|
| Isolated | Each node learns alone |
| Noosphere | Nodes share knowledge with this protocol |
| Poisoned Noosphere | Node 5 publishes a bogus signature and inflated calibration statistics |

**Scenario:** a new pattern (night-time under-reporting, or a firmware-induced time shift on meter model MM-C) starts at node 1 on day D and at nodes 2–5 between D+14 and D+28.

**Metrics:**

- **Collective-defense gain:** reduction in detection delay and gain in recall at nodes 2–5, Noosphere vs Isolated.
- **False matches** added by shared knowledge.
- **Poisoning resistance:** share of bogus items rejected by shadow testing; FPR change at the honest nodes.
- **Privacy:** bytes shared per node per month, and verification that no field outside the whitelist was ever transmitted.

## 14. NKEP message format

```json
{
  "envelope": {
    "msg_id": "0f3b9c7e-2a41-4e8e-9d55-6a0d2f1c8b77",
    "type": "SIGNATURE_PUBLISH",
    "schema_version": "nkep-1.0",
    "evidence_schema": "ev-1.0",
    "reason_catalogue": "rc-1.2",
    "source_node": "pseud-7c41",
    "sent_week": "2026-W29",
    "privacy": { "k": 5, "dp_epsilon": null, "whitelist_version": "wl-1.0" },
    "provenance": { "pipeline": "0.3.1", "attribution_model": "ebm-2026-07", "approved_by_role": "knowledge_steward" },
    "human_validated": true,
    "ttl_days": 180,
    "signature": "ed25519:…"
  },
  "payload": {
    "class": "DATA_QUALITY",
    "subtype": "C9_UNDER_REPORTING",
    "pattern_name": "night-time zeroing with balance gap",
    "evidence_prototype": {
      "mean": { "e_spatial": 0.02, "e_bal": 3.1, "e_bal_link": 0.74, "e_vi_incons": 0.61, "e_flat": 0.35, "e_onset": 0.9, "e_ctx": 0.05 },
      "cov_diag": { "e_spatial": 0.0004, "e_bal": 0.8, "e_bal_link": 0.01, "e_vi_incons": 0.02, "e_flat": 0.01, "e_onset": 0.004, "e_ctx": 0.002 },
      "shrinkage": 0.2
    },
    "temporal_shape": { "method": "PAA16_znorm_median", "values": [0.1, 0.0, -0.1, -1.9, -2.1, -2.0, -1.8, 0.2, 0.1, 0.0, 0.1, -1.9, -2.0, -2.1, -1.7, 0.1] },
    "detector_recipe": { "template": "D-SIG/mahalanobis", "chi2_quantile": 0.99 },
    "reason_codes": ["RC-DQ-05", "RC-DQ-12", "RC-DQ-03"],
    "severity_dist": { "S1": 0.0, "S2": 0.4, "S3": 0.6 },
    "n_cases": 5,
    "n_distinct_sensors": 5,
    "source_precision": { "value": 0.8, "n": 5 }
  }
}
```

Other message types reuse the same envelope: `CALIBRATION_REPORT`, `PLAYBOOK_REPORT`, `ALERT_BROADCAST`, `FLEET_ADVISORY`, `AUDIT_ANCHOR`, `FEEDBACK` (usefulness of an adopted item), `DEPRECATION`.
