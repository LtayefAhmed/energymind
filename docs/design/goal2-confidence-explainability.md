# Goal 2 — Confidence Scores & Explainability: Design

← [Goal 1 — Detection](goal1-anomaly-bias-detection.md) · [Design overview](README.md) · Next: [Goal 3 — Escalation & Governance](goal3-escalation-governance.md)

## 1. What this goal must do

| Challenge requirement | Where it is designed |
|---|---|
| Every flagged event gets a verdict a human can understand **and verify** | §6 explanation bundle, §7 narratives |
| Output a confidence score | §2–4 |
| Plain-language explanation | §7 |
| Auditable decision log that records what was detected, what was concluded and why | §8 |
| Interpretable approaches (SHAP, LIME, rule-backed models, interpretable ensembles); no black-box scoring | §3 rule-backed calibration, §6 EBM / TreeSHAP, §6.4 LIME position |

**Input:** an incident and its evidence vector from Goal 1.
**Output:** a `Verdict` and an `Explanation`, each written to the audit log before Goal 3 may act on them.

---

## 2. Three different numbers (never mixed up)

| Number | Question it answers | Range | Computed from | Shown to the operator as |
|---|---|---|---|---|
| **Anomaly score** | How unusual is this? | [0, 1] percentile | Max `score_pct` over the incident's detections (Goal 1 §7) | "More extreme than 99.7 % of normal readings" |
| **Class probabilities** | What kind of event is it? | p(A) + p(B) + p(C) = 1 | Calibrated attribution (§3) | Bar of the 3 classes |
| **Confidence** | How much can we trust the verdict? | Value + band HIGH / MEDIUM / LOW | Calibrated top probability, prediction-set size, evidence sufficiency, novelty (§4) | Band + number + *why* it is not higher |

**Why they are kept separate.** A very large anomaly can still be badly understood: a huge spike with an unclear cause has a high anomaly score but low confidence. Conversely, a tiny anomaly can be understood very well: a 0.5 % bias recorded right after a meter replacement has a low score but high confidence. Merging the two numbers would hide exactly the information the operator needs.

## 3. Calibrated class probabilities

### 3.1 P1 — Rule-backed calibration (for the decision table)

Each attribution rule AT-xx of [Goal 1 §9](goal1-anomaly-bias-detection.md#9-attribution-grid-event-vs-equipment-fault-vs-data-quality) is evaluated on the **validation** incidents. We count the true classes among the incidents where that rule fired (n_r,A, n_r,B, n_r,C) and smooth the counts:

`p(class | rule r) = (n_r,class + 1) / (n_r + 3)`

This gives:

- **Rule-backed scoring:** each probability comes from one readable rule plus its measured track record.
- **A sentence any operator understands:** "When rule AT-16 fires, the cause was a sensor bias in 94 % of 212 validation cases."
- **An immediate weakness signal:** a rule with low precision on validation is visible at once and gets reworked.

### 3.2 P2 — EBM + isotonic calibration + conformal sets

1. **Calibration.** The EBM attribution model (Goal 1 §9.2) outputs raw class scores. These are calibrated with **isotonic regression** (one-vs-rest) on a dedicated calibration split, separate from both training and test.
2. **Conformal prediction sets.** We use **class-conditional (Mondrian) split conformal prediction**, with nonconformity score s = 1 − p̂_y(x).
   - For each class y, q̂_y is the ⌈(n_y+1)(1−α)⌉ / n_y quantile of s over the calibration incidents of class y.
   - The prediction set is C(x) = { y : 1 − p̂_y(x) ≤ q̂_y }, with α = 0.05.
   - Class-conditional coverage matters because grid events are rare: a single global quantile could under-cover exactly the class whose miss is most dangerous.
3. **How to read the set:**
   - |C(x)| = 1 → the verdict is statistically supported.
   - |C(x)| ≥ 2 → **ambiguous** by construction: the alternatives are shown and Goal 3 escalates.
   - |C(x)| = 0 → nothing fits → treated as **novel**.

**Calibration is measured, not assumed.** We report ECE (15 bins), the Brier score, reliability diagrams per class, and empirical conformal coverage per class on the test set.

## 4. Confidence, evidence sufficiency, novelty, severity

### 4.1 Evidence Sufficiency Index (ESI)

The ESI counts how many independent evidence channels were actually available for this incident. Each item below is worth 0.2:

| Item | Condition |
|---|---|
| Completeness | ≥ 90 % of the expected readings present in the incident window |
| Neighbors | ≥ 3 valid neighbor meters on the same phase |
| Transformer reference | TM-01 data available |
| Context | Weather data available |
| History | Enough local history for the reference models (≥ 14 days) |

ESI ∈ {0, 0.2, …, 1}. It is shown to the operator literally, for example "4 of 5 evidence sources available: transformer meter missing".

### 4.2 Novelty

`novelty` is the percentile of the mean distance from the incident's standardized evidence vector to its k = 5 nearest validated incidents, compared with the same distance among validation incidents. An incident is flagged **NOVEL** in any of these cases:

- `novelty` ≥ 0.99;
- attribution returned `UNCLASSIFIED`;
- the conformal prediction set is empty.

### 4.3 Confidence band

| Band | Conditions (all required) | Wording used |
|---|---|---|
| **HIGH** | p_top ≥ 0.90, prediction set has one class (P2), ESI ≥ 0.8, not NOVEL | "very likely" |
| **MEDIUM** | p_top ≥ 0.70, ESI ≥ 0.6, not NOVEL | "likely" |
| **LOW** | Everything else | "possible; needs confirmation" |

`confidence` is the number p_top. The band is what Goal 3 uses for routing. The band can be **lowered** by missing evidence or novelty but never raised by them. This rule is what keeps a high-scoring model from overriding weak evidence.

### 4.4 Severity (used by Goal 3 to estimate impact)

| Class | S1 (low) | S2 (medium) | S3 (high) |
|---|---|---|---|
| GRID_EVENT | Within EN 50160 band, < 5 customers | Outside band or ≥ 5 customers, < 1 h | Outage, V > 1.10 or < 0.85 pu on ≥ 10 customers, or transformer loading > 1.2 |
| EQUIPMENT_FAULT | PV underperformance | Inverter down > 1 day; rising losses | **Safety risk:** impedance ratio `e_z` ≥ 3 (possible overheating connection) |
| DATA_QUALITY | Sensor not used by billing or control; deviation < 1 % | Used by billing or forecasting, or deviation 1–5 % | Used by control; deviation > 5 %; falsification (C9, C10) |

## 5. Reason-code catalogue

Reason codes are the **primary explanation unit**: short, stable, physically meaningful, and each comes with a template. They are stored in `configs/reason_codes.yaml` and versioned. The same catalogue is shared across nodes (Goal 4).

| Code | Meaning | Template (EN) |
|---|---|---|
| RC-GE-01 | Wide spatial extent | "{n_aff} of {n_phase} meters on phase {ph} deviate at the same time." |
| RC-GE-02 | Transformer meter confirms | "The transformer meter shows the same deviation ({tm_val} pu)." |
| RC-GE-03 | Coordinated loss of supply | "{n_gasp} meters sent a power-loss (last-gasp) message before going silent." |
| RC-GE-04 | Explained by heat | "Load is {pct}% above profile, consistent with {temp} °C air temperature." |
| RC-GE-05 | Explained by solar export | "Reverse power flow of {kw} kW at the transformer with irradiance {ghi} W/m²." |
| RC-GE-10 | EN 50160 limit exceeded | "Voltage {v} V is outside the ±10 % supply limit." |
| RC-EQ-01 | Connection impedance rising | "Supply impedance of {sensor} is ×{ratio} its baseline; its voltage dips follow its own load (r = {r})." |
| RC-EQ-02 | PV production missing | "PV output is {pct}% of expected under {ghi} W/m², and the household meter shows the matching import increase." |
| RC-EQ-03 | Technical losses growing | "Unaccounted energy grows with the square of feeder load (R² = {r2}), typical of rising technical losses." |
| RC-DQ-01 | Departure from virtual sensor | "{sensor} reads {obs} while physics and neighbors predict {exp} ({z} σ)." |
| RC-DQ-02 | Drift | "{sensor} has drifted {delta:+.1f}% from its expected value over {days} days (linear, R² = {r2})." |
| RC-DQ-03 | Frozen value | "{sensor} repeated {value} for {n} consecutive intervals while neighbors varied by ±{spread}." |
| RC-DQ-04 | Physics identity broken | "Reported P, Q, V and I are inconsistent by {pct}% (√(P²+Q²) ≠ V·I)." |
| RC-DQ-05 | Missing energy linked to a meter | "Feeder energy balance is short by {pct}%; the gap follows the expected profile of {sensor} (r = {r})." |
| RC-DQ-06 | Time shift | "{sensor}'s data is shifted by {lag} min relative to the feeder." |
| RC-DQ-07 | Replay | "Data for {window} repeats {lag_d} day(s) earlier with correlation {corr}." |
| RC-DQ-08 | Communication loss | "{n} meters silent without power-loss messages while the transformer meter shows normal supply and load." |
| RC-DQ-09 | Isolated jump | "{sensor} jumped {dv} pu in one interval; no neighbor moved." |
| RC-DQ-10 | Register inconsistency | "Energy register change disagrees with reported power by {pct}%." |
| RC-DQ-11 | Impossible export/production | "{sensor} reports {what} which is physically impossible here ({why})." |
| RC-DQ-12 | Voltage–current inconsistency | "Local voltage drops as if {sensor} drew ≈{i_est} A, but it reports {i_rep} A." |
| RC-MD-01 | Coincides with maintenance | "The change started {dt} after a recorded {intervention} on {date}." |
| RC-SEC-01 | Possible false-data injection | "Transformer reading disagrees with all downstream meters in a way no physical event explains." |
| RC-SEC-02 | Tamper flag | "{sensor} raised a tamper flag at {time}." |
| RC-NET-01 [P2] | Matches network signature | "Matches network pattern {sig_id}, confirmed at {k} other sites (network precision {prec})." |
| RC-INS-01 | Insufficient evidence | "Only {esi_n} of 5 evidence sources available: {missing}." |
| RC-NOV-01 | Novel pattern | "This pattern does not resemble any previously validated case." |

## 6. Explanation bundle

### 6.1 Structure

```
Explanation
├── headline            one line: class, subtype, sensor(s), band
├── reason_codes[]      2–4 codes, filled with measured values, most decisive first
├── contributions{}     per evidence group (SPATIAL, PHYSICS, TEMPORAL, CONTEXT, DATA, NETWORK)
├── ruled_out[]         for each alternative class: the evidence against it
├── counterfactual      closest alternative verdict and what would have to change
├── similar_cases[]     3 nearest validated incidents with their final outcome
├── plots[]             observed vs expected; neighbors band; onset marker; TM overlay
├── narrative           plain-language text (§7)
└── provenance          model, rule, policy and catalogue versions; input data hash
```

### 6.2 Contributions, grouped by meaning

Raw feature attributions on correlated features are misleading: SHAP splits credit between correlated features in ways that can look arbitrary. We therefore report attributions **summed per semantic group**:

| Group | Evidence components |
|---|---|
| SPATIAL | `e_spatial`, `e_head` |
| PHYSICS | `e_vres`, `e_phys`, `e_bal`, `e_bal_link`, `e_loss_fit`, `e_vi_incons`, `e_z`, `e_pv` |
| TEMPORAL | `e_onset`, `e_trend`, `e_flat`, `e_noise`, `e_lag`, `e_replay`, `e_dur` |
| CONTEXT | `e_ctx`, `e_meta` |
| DATA | `e_miss`, `e_gasp`, `e_head_alive` |
| NETWORK | `e_sig` (P2) |

How the contributions are obtained depends on the model:

| Model | Source of contributions |
|---|---|
| P1 decision table | The matched rule's conditions with their **margin to threshold** ("`e_spatial` = 0.02, needs ≥ 0.3 for a grid event") |
| P2 EBM | Exact additive term contributions, summed per group |
| D-IF (detection level) | TreeSHAP on the 18 detection features, summed per group |
| D-AE (challenger) | Reconstruction error per feature |

### 6.3 "Ruled out" and counterfactual

These two parts answer the challenge's central question directly: *is this a grid event or a data problem?*

- **Ruled out:** for the strongest alternative class, list the failed conditions of its best-matching rule. Example: "Not a grid event: the transformer meter is normal (0.0 vs ≥ 0.5 needed); 1 of 44 neighbors affected (vs ≥ 30 % needed)."
- **Counterfactual:** among the rules of other classes, find the one with the fewest failed conditions and the smallest total margin. Report it as "Would be classified as GRID_EVENT if ≥ 30 % of neighbors showed the same deviation (currently 2 %)."

### 6.4 Position on SHAP and LIME

| Method | Use |
|---|---|
| **TreeSHAP** | Production explanation for the tree-based detectors and attribution models (exact and fast) |
| **EBM term contributions** | Production explanation for P2 attribution (glass-box) |
| **KernelSHAP** | Only to explain OCSVM / AE in the model-comparison study |
| **LIME** | **Comparison experiment only.** Its run-to-run instability conflicts with the reproducibility of the audit log: the same incident must always get the same explanation. |

## 7. Plain-language narratives

### 7.1 Template structure (5 slots)

1. **VERDICT:** class, subtype and sensor, using the band's wording.
2. **WHY:** the top 2–3 filled reason codes.
3. **RULED OUT:** the main alternative and why it was rejected.
4. **CONFIDENCE:** band, number, ESI, and any caveat.
5. **NEXT STEP:** the recommended action from Goal 3.

**Controlled vocabulary:**

- Bands map to fixed words: HIGH → "very likely", MEDIUM → "likely", LOW → "possible".
- C9 is always phrased "consistent with under-reporting; requires investigation". The words "theft" and "fraud" are never generated.
- Templates exist in **English and French** [P2]; Arabic is planned [FUT].
- **No free text generation** in the decision path. Every sentence is a filled template, so every number can be traced back to the evidence.

### 7.2 Example: data-quality verdict

> **Very likely a measurement problem: voltage bias on meter SM-017** (confidence 0.94, HIGH).
> **Why:** SM-017 reads 214 V while physics and its neighbors predict 227 V (−6.1 σ). The change started 2 days after the recorded meter replacement on 13 July. The jump was abrupt and has stayed constant since.
> **Ruled out, real voltage problem:** the transformer meter is normal (230 V) and only 1 of 44 neighbors on phase B deviates.
> **Evidence:** 5 of 5 sources available.
> **Next step:** SM-017 voltage quarantined from downstream automation (reversible) and replaced by an estimate; recalibration ticket drafted for review.

### 7.3 Example: grid-event verdict

> **Likely a real grid event: heat-driven overload with low voltage on phase B** (confidence 0.86, MEDIUM).
> **Why:** 41 of 44 meters on phase B are 6–8 % below nominal at the same time. The transformer meter shows the same drop (0.94 pu). Load is 38 % above profile, consistent with 44 °C air temperature.
> **Ruled out, measurement problem:** the deviation is consistent across independent meters and with the transformer.
> **Caveat:** confidence is MEDIUM because transformer loading is estimated (no temperature sensor).
> **Next step:** operator decision required. Recommended: review load-transfer options. Readings are kept TRUSTED and are not suppressed.

## 8. Auditable decision log

### 8.1 Entry types (event-sourced)

| Type | Written when | Answers |
|---|---|---|
| `INCIDENT_OPENED` | Goal 1 opens an incident | **What was detected:** sensors, window, detections, evidence vector, input data hash |
| `VERDICT_ISSUED` / `VERDICT_REVISED` | Goal 2 issues or revises a verdict | **What was concluded:** class, probabilities, prediction set, confidence, band, ESI, novelty, severity |
| `EXPLANATION_ISSUED` | Together with the verdict | **Why:** reason codes, contributions, ruled-out evidence, counterfactual, narrative |
| `DECISION_MADE` | Goal 3 routes the incident | Tier, policy rule id, recommended and automatic actions |
| `ACTION_EXECUTED` / `ACTION_REVERTED` | An automatic action is executed or undone | Action, target, before/after trust states |
| `OPERATOR_DECISION` | A human acts | Decision, final class, reason category, comment, decision latency |
| `POLICY_CHANGED`, `MODEL_DEPLOYED`, `CATALOGUE_CHANGED` | Governance changes | Version, approvers, diff hash |
| `KNOWLEDGE_PUBLISHED`, `KNOWLEDGE_ADOPTED`, `KNOWLEDGE_REJECTED` | Goal 4 events | Knowledge id, approver, shadow-test results |
| `SYSTEM_MODE_CHANGED` | Degraded mode entered or left | Cause |

### 8.2 Entry schema

```json
{
  "seq": 18442,
  "ts": "2026-07-15T14:20:03Z",
  "node_id": "N-TUN-017",
  "type": "VERDICT_ISSUED",
  "incident_id": "INC-2026-07-15-0031",
  "payload": {
    "class": "DATA_QUALITY", "subtype": "C2_BIAS", "sensors": ["SM-017"],
    "class_probs": {"GRID_EVENT": 0.03, "EQUIPMENT_FAULT": 0.03, "DATA_QUALITY": 0.94},
    "prediction_set": ["DATA_QUALITY"],
    "confidence": 0.94, "band": "HIGH", "esi": 1.0, "novelty": 0.41, "severity": "S2",
    "anomaly_score": 0.998,
    "reason_codes": ["RC-DQ-01", "RC-MD-01"],
    "attribution_rule": "AT-16"
  },
  "provenance": {
    "pipeline": "0.3.1", "attribution_model": "dtable-2026-10-14",
    "reason_catalogue": "rc-1.2", "policy": null,
    "input_data_hash": "sha256:9f2c…"
  },
  "prev_hash": "sha256:41ab…",
  "entry_hash": "sha256:c07e…"
}
```

### 8.3 Tamper evidence

- **Hash chain.** `entry_hash = SHA-256(canonical_json(entry without entry_hash) ‖ prev_hash)`. Canonical JSON uses sorted keys and a fixed number format (RFC 8785 style). The first entry chains to a genesis hash derived from the node id.
- **Daily anchor.** The latest `entry_hash` of each day is exported outside the node: in P2 it is sent to the Noosphere broker. Even rewriting the whole chain is then detectable.
- **Verifier.** `energymind audit verify` recomputes the chain and reports the first broken link.
- **Re-execution audit.** Every verdict stores its input data hash and versions, so it can be **recomputed deterministically** and compared with the logged one.
- **"No log, no action" (DP-4).** If writing the log fails, Goal 3 suspends every automatic action and switches to escalate-only mode.

### 8.4 Storage and access

| Phase | Storage |
|---|---|
| P1 | JSONL file |
| P2 | SQLite append-only table (insert-only triggers) + JSONL export |
| FUT | PostgreSQL + WORM archive, with a retention policy |

The log contains sensor ids that can be linked to customers, so it **stays local** to the node. Only the daily anchor hash leaves the node.

## 9. Measuring explanation quality

"Explanation quality" is an official evaluation criterion. We measure it in five ways:

| Metric | Definition | Target |
|---|---|---|
| Attribution hit@1 / hit@3 | The injected sensor **and** the evidence group matching the injected anomaly type are ranked first / in the top 3 | hit@3 ≥ 0.80 |
| Reason-code consistency | Share of verdicts whose reason codes support the issued class (checked automatically against the catalogue's class tags) | 100 % |
| Determinism / stability | The same input always gives the same explanation; under ±1 % input perturbation, the Spearman rank correlation of the group contributions stays ≥ 0.9 | ≥ 0.9 |
| Fidelity | Neutralizing the top group (setting it to its baseline value) changes the class or lowers p_top by ≥ 0.3 | ≥ 80 % of incidents |
| Human study [P2] | 5–10 participants (PES/IES members, engineers) decide on 20 incident cards, **4 of which carry deliberately wrong AI verdicts**. We measure decision accuracy, time, a 1–5 clarity rating, and the **wrong-verdict rejection rate**, which is a direct measure of over-trust. | Rejection ≥ 75 % |

## 10. Interfaces with Goal 4 (Noosphere)

| Direction | Interface | Content | Safety rule |
|---|---|---|---|
| **G2 → G4** | Calibration report | Per-class reliability bins (counts only), per-rule hit rates (n, hits), per-type precision/recall/FPR, conformal coverage | Counts aggregated over a period; differential-privacy noise on small counts (see G4) |
| **G2 → G4** | Reason-code catalogue | The vocabulary itself, versioned. Nodes must share the same catalogue version for their signatures to be comparable. | Catalogue changes go through governance (G3) |
| **G4 → G2** | **Cold-start priors** | For a new node, the rule hit rates start from a network Beta prior: p ~ Beta(a₀ + local hits, b₀ + local misses), where (a₀, b₀) come from similar nodes, **capped at 20 pseudo-observations**, so local evidence dominates quickly. | The prior can lower confidence, but cannot by itself place a verdict in HIGH: HIGH requires ≥ 30 local validated cases for that rule. |
| **G4 → G2** | Network context in explanations | RC-NET-01: "Matches network pattern NS-0042, confirmed at 4 other sites." | Its effect on probabilities happens **only through `e_sig` inside the calibrated model**, never as an ad-hoc confidence bonus |
| **G4 → G2** | Similar cases | Network signatures are added as candidates in `similar_cases[]` (with no raw data) | Clearly labelled "network pattern", not "local case" |
