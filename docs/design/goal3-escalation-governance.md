# Goal 3 — Human-AI Escalation & Governance: Design

← [Goal 2 — Confidence & Explainability](goal2-confidence-explainability.md) · [Design overview](README.md) · Next: [Goal 4 — Noosphere](goal4-noosphere-shared-learning.md)

## 1. What this goal must do

| Challenge requirement | Where it is designed |
|---|---|
| Clearly define what the AI can do independently and when a human must decide | §2 action catalogue, §3 tiers, §4 invariants |
| Thresholds for automatic corrective actions | §5 policy engine and threshold optimization |
| Situations requiring human approval | §5.3 escalation matrix |
| Operator interface for rapid review, override or approval | §7 |
| Address both over-trust and under-trust of AI | §8, §9 |
| *Who is accountable when it is wrong?* (from the problem statement) | §12 |

**Input:** a `Verdict` and an `Explanation` from Goal 2.
**Output:** a `Decision` (tier, actions, human role), executed actions, operator decisions, and labels for learning.

---

## 2. Action catalogue

We interpret the brief's **automatic corrective actions** as actions on **data**, which are reversible. Actions on the **grid** or towards **customers** are always recommendations for a human to approve.

| ID | Action | Level | Reversible | Max autonomy |
|---|---|---|---|---|
| A-FLAG | Mark the readings `SUSPECT` | Data | Yes | Automatic |
| A-QUARANTINE | Set `QUARANTINED`: excluded from billing, forecasting and control | Data | Yes (undo restores the state and notifies consumers) | Automatic |
| A-SUBSTITUTE | Publish a virtual-sensor estimate as `SUBSTITUTED`; the original is preserved | Data | Yes | Automatic |
| A-DOWNWEIGHT | Lower the sensor's weight as a neighbor in other meters' reference models | Data | Yes | Automatic |
| A-REREAD | Request an on-demand meter read through the AMI head-end | Data | n/a (read-only) | Automatic |
| A-TICKET-DRAFT | Draft a maintenance ticket (not sent) | Data | Yes | Automatic |
| O-DISPATCH | Send a field crew (inspection, recalibration, replacement) | Operational | — | Human approval |
| O-CUSTOMER | Notify the customer | Operational | No | Human approval |
| O-NTL-CASE | Open a non-technical-loss investigation | Operational / legal | No | Human approval, always |
| O-SECURITY | Open a cybersecurity incident | Operational | — | Human (security team) |
| O-GRID-REC | Recommend a grid action: load transfer, PV curtailment request, tap review | Grid | — | Human; the AI only recommends |
| E-ALERT | Immediate alert (outage, severe voltage, overload, active attack) | Emergency | n/a | Automatic *alert*; the response is human |

## 3. Autonomy tiers

| Tier | Name | What the AI does | What the human does | Response SLA |
|---|---|---|---|---|
| **T0** | Auto-handle | Executes data actions and logs them | Nothing per case. Daily digest, plus a **5 % random audit sample** that keeps measuring precision. | Digest daily |
| **T1** | Auto + review | Executes **reversible** data actions and drafts follow-ups | Reviews within the SLA; confirms or undoes in one click | 24 h |
| **T2** | Human approval | Recommends; executes **nothing** beyond A-FLAG | Approves, rejects, overrides or escalates | 4 h (S1–S2), 1 h (S3) |
| **T3** | Emergency / security | E-ALERT immediately; may quarantine a suspect data stream (reversible) | Acknowledges and leads the response | Acknowledge ≤ 5 min |
| **DEG** | Degraded mode | Rules-only detection; **no automatic actions** except A-FLAG | Every non-trivial incident goes to a human | — |

## 4. Safety invariants

The invariants are **hard-coded**, not configurable, and each one is enforced by a unit test in CI. A policy file that would violate one is rejected at load time.

| ID | Invariant | Reason |
|---|---|---|
| **I-1** | A `GRID_EVENT` or `AMBIGUOUS` incident is **never** suppressed, quarantined or auto-closed. | Hiding a real event is the most expensive error. |
| **I-2** | A deviation corroborated by ≥ 2 independent sources (other meters or the transformer meter) is never auto-quarantined. | Corroboration means the world may really have changed (Goal 1 safety guard SG-1). |
| **I-3** | No grid or customer action is ever executed automatically. | Physical and social consequences belong to humans. |
| **I-4** | C9 (under-reporting) and C10 (false-data injection / replay) are always T2 or T3, whatever the confidence. | Legal, customer and security consequences. |
| **I-5** | Every automatic action is reversible and logged together with its undo procedure. | Mistakes stay cheap. |
| **I-6** | **No log, no action:** if the audit log cannot be written, automatic actions are suspended. | Accountability before efficiency. |
| **I-7** | Autonomy for an anomaly type can only be raised with **local** evidence and **two-person** approval. Network knowledge (Goal 4) can never raise it. | "Knowledge travels, authority does not." |
| **I-8** | NOVEL or LOW-confidence incidents are never handled at T0. | The AI must not act on what it does not understand. |

## 5. Policy engine

### 5.1 Inputs to each decision

- **From the verdict:** class, subtype, `confidence_band`, `prediction_set` size, ESI, `novelty`, `severity`.
- **From the incident:** corroboration count, affected customers, downstream exposure of the sensor (is it used by billing, forecasting or control?).
- **Local state:** the current autonomy level of the subtype (§9).
- **From Goal 4:** active network alerts.
- **System mode.**

### 5.2 Evaluation order

Rules are evaluated in this order, and the first matching rule decides:

1. System mode (DEG overrides everything).
2. Invariants.
3. Security rules.
4. Network alerts (can only *raise* the tier).
5. Per-class rules.
6. Default: **T2**.

```yaml
# configs/policy.yaml  (versioned; any change = POLICY_CHANGED + two approvers)
version: policy-1.0
defaults: { tier: T2 }
rules:
  - id: P-01  # emergencies
    when: { class: GRID_EVENT, severity: S3 }
    then: { tier: T3, actions: [E-ALERT], recommend: [O-GRID-REC] }
  - id: P-02  # any grid event, any confidence
    when: { class: GRID_EVENT }
    then: { tier: T2, actions: [A-FLAG], recommend: [O-GRID-REC] }
  - id: P-03  # ambiguous or novel
    when: { any: [ { class: AMBIGUOUS }, { novel: true }, { prediction_set_size_gte: 2 } ] }
    then: { tier: T2, actions: [A-FLAG], show: [ranked_hypotheses, disambiguating_evidence] }
  - id: P-04  # security
    when: { subtype: [C10_FDI, C10_REPLAY] }
    then: { tier: T3, actions: [E-ALERT, A-QUARANTINE], recommend: [O-SECURITY] }
  - id: P-05  # non-technical loss
    when: { subtype: C9_UNDER_REPORTING }
    then: { tier: T2, actions: [A-FLAG], recommend: [O-NTL-CASE], wording: cautious }
  - id: P-06  # equipment
    when: { class: EQUIPMENT_FAULT }
    then: { tier: T2, actions: [A-FLAG, A-TICKET-DRAFT], recommend: [O-DISPATCH],
            priority: { if_severity_S3: high } }
  - id: P-07  # insufficient evidence
    when: { esi_lt: 0.6 }
    then: { tier: T1, actions: [A-FLAG, A-REREAD] }
  - id: P-08  # transient data issues
    when: { class: DATA_QUALITY, subtype: [C6_SPIKE, C7_COMMS], band: HIGH,
            corroboration_lt: 2, autonomy_level_gte: L2 }
    then: { tier: T0, actions: [A-QUARANTINE, A-SUBSTITUTE, A-REREAD] }
  - id: P-09  # persistent data issues
    when: { class: DATA_QUALITY, subtype: [C1_DRIFT, C2_BIAS, C3_GAIN, C4_STUCK, C5_NOISE, C8_SHIFT],
            band_in: [HIGH, MEDIUM], corroboration_lt: 2, autonomy_level_gte: L1 }
    then: { tier: T1, actions: [A-QUARANTINE, A-SUBSTITUTE, A-DOWNWEIGHT, A-TICKET-DRAFT],
            recommend: [O-DISPATCH] }
  - id: P-10  # billing-relevant data issues need a human before billing is affected
    when: { class: DATA_QUALITY, downstream_exposure: billing, severity: S3 }
    then: { tier: T2 }
network_alert_overrides:  # Goal 4: may only raise the tier
  - when: { active_alert: REPLAY_CAMPAIGN, subtype_family: C10 }
    then: { tier: T3 }
```

### 5.3 Escalation matrix (summary)

| Condition | Tier | AI action | Human involvement | Explanation shown |
|---|---|---|---|---|
| Data issue, transient, HIGH, single source, autonomy L2 | T0 | Quarantine + substitute + re-read | Digest + 5 % audit | Reason codes, estimate used |
| Data issue, persistent, HIGH/MEDIUM, single source, autonomy ≥ L1 | T1 | Reversible quarantine + ticket draft | Review ≤ 24 h, one-click undo | Trend plot, neighbors, maintenance link |
| Data issue but corroborated (≥ 2 sources) | T2 | Flag only (I-2) | Approval | Conflicting evidence side by side |
| Grid event S1–S2 | T2 | Flag, recommend | Operator decides | Spatial extent, transformer meter, context |
| Grid event S3 | T3 | Immediate alert | Acknowledge ≤ 5 min | Same, condensed |
| Equipment fault | T2 | Ticket draft | Approves dispatch | Impedance / PV evidence |
| Suspected under-reporting | T2 always | Flag; evidence package | Decides whether to open a case | Energy balance, V–I inconsistency; cautious wording |
| False-data injection / replay | T3 | Alert + stream quarantine | Security team | Replay correlation, transformer vs meters |
| Ambiguous / novel | T2 | Flag | Decides and labels | Ranked hypotheses + what would settle them |
| Insufficient evidence | T1 | Flag + re-read | Review | Missing sources |
| Degraded mode | DEG | Flag only | Everything non-trivial | System status banner |

### 5.4 How the thresholds are chosen

Thresholds are not guessed. For each subtype, we choose the **automation boundary** (which band and autonomy level allow T0 or T1) by minimizing the expected cost on the validation set, subject to the operators' capacity:

`Cost = Σ_incidents [ auto · (1 − correct) · C_wrong_auto(true class) + (1 − auto) · C_review ]` subject to `reviews per day ≤ capacity`

| Cost term | Relative value (to be confirmed with operators) |
|---|---|
| `C_wrong_auto` when the true class is GRID_EVENT (a real event quarantined) | 200 |
| `C_wrong_auto` when the true class is EQUIPMENT_FAULT | 50 |
| `C_wrong_auto` with the right class but wrong subtype | 5 |
| `C_review` (operator time per case) | 1 |

The resulting thresholds are written to `policy.yaml` and pass the invariant tests before deployment.

## 6. Incident lifecycle

```mermaid
stateDiagram-v2
    [*] --> OPEN : Goal 1 opens incident
    OPEN --> ATTRIBUTED : verdict issued
    ATTRIBUTED --> ATTRIBUTED : verdict revised
    ATTRIBUTED --> AUTO_HANDLED : T0
    ATTRIBUTED --> AUTO_PENDING_REVIEW : T1
    ATTRIBUTED --> AWAITING_APPROVAL : T2
    ATTRIBUTED --> EMERGENCY : T3
    AUTO_HANDLED --> RESOLVED : digest or audit sample confirms
    AUTO_HANDLED --> OVERRIDDEN : audit sample disagrees
    AUTO_PENDING_REVIEW --> RESOLVED : reviewer confirms
    AUTO_PENDING_REVIEW --> OVERRIDDEN : reviewer undoes or reclassifies
    AWAITING_APPROVAL --> RESOLVED : approved or rejected
    AWAITING_APPROVAL --> OVERRIDDEN : operator reclassifies
    AWAITING_APPROVAL --> EMERGENCY : operator escalates
    EMERGENCY --> RESOLVED : handled and documented
    OVERRIDDEN --> RESOLVED : corrective actions applied
    RESOLVED --> CLOSED : evidence window ended
    CLOSED --> OPEN : reopened within 24 h
    CLOSED --> [*]
```

Every transition writes an audit entry. `RESOLVED` incidents carry a **final label** (class and subtype as confirmed by a human or by the audit sample). These labels feed §10 and are the only incidents Goal 4 may publish.

## 7. Operator interface

P1: wireframes in this document. P2: functional Streamlit app.

### 7.1 Screens

| Screen | Purpose |
|---|---|
| **Queue** | Open incidents sorted by tier, then severity, then SLA remaining. Feeder map with affected meters highlighted. |
| **Incident card** | Everything needed to decide in under a minute (§7.2) |
| **Review inbox (T1)** | Batch confirm or undo of automatic actions; each item expands into its card |
| **Network inbox** | Goal 4 knowledge waiting for approval to publish or to adopt (§13) |
| **Trust dashboard** | Precision per subtype, override rate, automatic-action error rate, autonomy levels, rubber-stamp indicators (§8) |
| **Audit viewer** | Search and verify the hash-chained log; replay any decision |

### 7.2 Incident card (wireframe)

```
┌─ INC-2026-07-15-0031 ─────────────── T1 · AUTO + REVIEW · SLA 23h41 ─┐
│ VERY LIKELY A MEASUREMENT PROBLEM — voltage bias on SM-017           │
│ Confidence 0.94  [HIGH]   Evidence 5/5   Severity S2   Novelty low   │
├──────────────────────────────────────────────────────────────────────┤
│ WHY                                                                   │
│  • SM-017 reads 214 V; physics + neighbors predict 227 V (−6.1σ)     │
│  • Started 2 days after recorded meter replacement (13 Jul)           │
│  • Abrupt step, constant since                                        │
│ RULED OUT — real voltage problem                                      │
│  • Transformer meter normal (230 V) · 1/44 neighbors affected         │
│ WOULD CHANGE IF  ≥30% of phase-B neighbors showed the same drop       │
├──────────────────────────────────────────────────────────────────────┤
│ [plot: SM-017 observed vs expected · neighbor band · onset marker]    │
├──────────────────────────────────────────────────────────────────────┤
│ TRACK RECORD  rule AT-16 → correct in 94% of 212 validated cases      │
│ SIMILAR CASES  INC-0412 (bias, recalibrated) · INC-0388 (bias, …)     │
│ NETWORK  matches NS-0042 "post-replacement offset", 4 sites [P2]      │
├──────────────────────────────────────────────────────────────────────┤
│ ACTIONS TAKEN (reversible): quarantined V · substituted estimate      │
│ RECOMMENDED: recalibration visit (ticket drafted)                     │
│                                                                       │
│ [✓ Confirm]  [↶ Undo actions]  [✎ Reclassify…]  [⇧ Escalate]          │
└──────────────────────────────────────────────────────────────────────┘
```

### 7.3 Interaction rules

- **Reclassify / override** requires a final class, a reason category (`wrong class`, `real event`, `known maintenance`, `sensor already replaced`, `other`) and an optional comment. The override becomes a label.
- **Approving a LOW-confidence recommendation** requires a one-line justification. This guards against over-trust.
- **Undo** reverses every automatic action of the incident and notifies the downstream consumers of the restored trust states.
- **Keyboard-first** layout (approve, undo, reclassify, next) so operators can review quickly. The full evidence is always one click away and never hidden behind the verdict.

## 8. Over-trust and under-trust

| Risk | Mechanism | Monitored by |
|---|---|---|
| **Over-trust** (rubber-stamping) | The verdict is always shown **with** its evidence, ruled-out alternatives and confidence band | — |
| | **Rubber-stamp detector:** over an operator's last 50 T2 decisions, approval rate > 98 % **and** median decision time < 5 s triggers a supervisor notice (not a sanction) | Trust dashboard |
| | Justification required for approving LOW-confidence recommendations | Audit log |
| | Random audit of 5 % of T0 cases, so automation stays measured | Automatic-action error rate |
| | Training-mode exercises: historical cases with known truth, including wrong AI verdicts, run openly as training sessions, not covertly | Wrong-verdict rejection rate |
| **Under-trust** (ignoring or reflexively overriding the AI) | **Track record** of the rule or model on that subtype shown on every card | Override rate where the AI was later proven right |
| | Physical evidence plots and similar past cases with their outcomes | — |
| | Visible feedback: "Your 12 corrections this month changed the drift threshold for meter model X" | — |
| | **Earned autonomy** (§9): the AI gains freedom only by measured performance | Autonomy levels |
| **Alert fatigue** (a major cause of under-trust) | Incident grouping (Goal 1 IB-1), T0 digests, per-feeder rate limits, merging of duplicates | Alerts per node per day (target ≤ 1 false escalation per week) |

## 9. Earned autonomy

Each data-quality subtype has an **autonomy level**:

| Level | Meaning |
|---|---|
| L0 | Human approval required (T2) |
| L1 | Automatic + review (T1) |
| L2 | Automatic + digest (T0) |

**Ceilings:** grid events, equipment faults, C9 and C10 are fixed at L0 (invariants I-1, I-3, I-4). The other data-quality subtypes start at L1 (C6 and C7 may start at L2 once validated) and can reach at most L2.

**Promotion** (proposed by the system, decided by humans):
- The Wilson 95 % lower bound of precision over the last N ≥ 100 human-confirmed cases of that subtype is ≥ 0.97, **and** there were zero critical errors in the last 90 days.
- If both hold, a `PROMOTION_PROPOSED` entry is created.
- **Two approvers** must accept it, which produces `POLICY_CHANGED`.

**Demotion** (automatic and immediate):
- Triggered by any **critical error** (an automatically handled case later confirmed to be a real event), **or** by the Wilson lower bound falling below 0.90.
- The subtype drops one level, the event is logged, and the governance owner is notified.

This asymmetry is deliberate: **autonomy is slow to earn and fast to lose.** Earned autonomy uses only local evidence (I-7). Network statistics are shown as context but never count towards promotion.

## 10. Feedback and learning loop

| Signal | Use | Cadence |
|---|---|---|
| Final labels of resolved incidents | Recompute rule hit rates (P1) or refit the isotonic calibration (P2); update conformal quantiles | Weekly |
| Overrides with reason "real event" on DQ verdicts | **Critical-error review** + autonomy demotion + new test case added to the regression suite | Immediate |
| Accumulated labels | Retrain the attribution model (P2) as a **challenger** that runs in shadow mode for 2 weeks; promoted only if it passes the evaluation gates and is approved (`MODEL_DEPLOYED`) | Monthly |
| Clean (non-incident) data | Refit reference models, excluding incident windows | Monthly |
| Human-validated incidents | Eligible for publication to the Noosphere (Goal 4) | Daily job |

## 11. Degraded modes (fail-safe = escalate, never fail silently)

| Condition | Mode | Behavior |
|---|---|---|
| Attribution or calibration model unavailable or failing its health check | DEG | Rules-only detection; every incident goes to T2; banner shown in the UI |
| Input data drift detected (e.g. PSI > 0.25 on key features, adjusted for season) | Caution | Confidence band capped at MEDIUM, so no T0 |
| Audit log not writable | DEG | No automatic actions (I-6) |
| Transformer meter offline | Caution | ESI drops automatically; grid-vs-data attribution limited, more T2 |
| Broker unreachable (Goal 4) | Normal | The node is fully autonomous; Noosphere messages are queued |

## 12. Accountability

| Activity | Responsible (does) | Accountable (answers for) | Consulted | Informed |
|---|---|---|---|---|
| T0 / T1 automatic actions | AI system | **Node owner (utility)**, who approved the policy that authorizes them | ML team | Operators (digest) |
| T2 / T3 decisions | Operator | **Operator / shift supervisor** | AI (recommendation) | Node owner |
| Policy content and autonomy levels | Governance owner | **Node owner** | Operators, ML team | Audit |
| Model quality, calibration, monitoring | ML / MLOps team | **ML lead** | Operators | Governance owner |
| Publishing / adopting network knowledge | Knowledge steward | **Node owner** | Operators | Broker |

**Traceability = accountability.** Every outcome can be traced through the audit log to the exact *model version + policy version + rule + human* behind it. When the AI is wrong inside its mandate, the question becomes "was the mandate (the policy) right?". That question has a named human owner.

## 13. Interfaces with Goal 4 (Noosphere)

Governing principle: **network knowledge may automatically make a node more cautious; anything that would make a node less cautious requires local validation and local human approval.**

| Direction | Interface | Rule |
|---|---|---|
| **G3 → G4** | **Publishing gate** | Only `RESOLVED` incidents with a human-confirmed label are eligible. Each publication (or batch) is approved in the *Network inbox* by the knowledge steward, logged as `KNOWLEDGE_PUBLISHED`. |
| **G3 → G4** | Playbook outcomes | For each resolved incident: subtype, action taken, outcome (resolved / not resolved), time to resolve. Aggregated before sharing. |
| **G3 → G4** | Usefulness feedback | When an incident matched an adopted network signature, the operator's final label tells the broker whether the signature helped. This drives source reputation. |
| **G4 → G3** | **Adoption gate** | Network knowledge that passed shadow testing waits in the *Network inbox*. A local operator approves or rejects it (`KNOWLEDGE_ADOPTED` / `KNOWLEDGE_REJECTED`). |
| **G4 → G3** | Alert broadcasts | An active `AlertBroadcast` (e.g. replay campaign, compromised meter firmware) can **raise** tiers through `network_alert_overrides`. It never lowers a tier and never triggers grid or customer actions. |
| **G4 → G3** | Playbook insights | Shown on the incident card as context, for example "at 6 sites, 83 % of C1 drift on meter model X was fixed by recalibration". This informs the recommendation but does not change the tier. |
| **G4 ✗ G3** | **Autonomy** | Network performance never counts towards earned autonomy (I-7). |
