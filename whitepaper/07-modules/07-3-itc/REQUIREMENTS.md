# ITC requirements

## Architecture

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-ARCH-01** | ITCs shall represent claims to access goods and services, derived from verified operational labor. | Overview intro: *"ITCs apply only to operational labor"* · *"ITCs operate as non-transferable, decaying signals"* | Functional |
| **ITC-ARCH-02** | Non-operational activities (democratic participation, creative ideation, governance) shall not generate ITCs. | Overview intro: *"democratic participation and creative ideation do not generate ITCs"* | Constraint |
| **ITC-ARCH-03** | ITC valuation must reflect measurable physical reality (labor, ecology, material, energy), not price speculation or bureaucratic decree. | Overview: *"based on measurable physical reality rather than price speculation or bureaucratic decree"* | Constraint |
| **ITC-ARCH-04** | ITC access-values for goods/services shall be computed from signals produced by OAD, COS, FRS, and CDS (cybernetic valuation pipeline). | Overview: *"ITC access-values... are derived from total labor hours... ecological coefficients... material scarcity... lifecycle repairability... production bottlenecks... real-time scarcity signals (FRS)"* · *"OAD → COS → FRS → CDS signals"* | Functional / Interface |
| **ITC-ARCH-05** | Design/coordination improvements that reduce labor or material intensity shall structurally lower ITC access-values, not by discretionary policy. | Overview intro (post-scarcity trajectory): *"ITC access-values drop proportionally"* · *"structural outcome"* (echoes SYS-17) | Functional |
| **ITC-ARCH-06** | ITCs shall be non-transferable between persons or entities. | Overview intro: *"ITCs operate as non-transferable, decaying signals"* · *"ITCs cannot be transferred to another person or entity"* | Constraint |
| **ITC-ARCH-07** | ITCs shall not confer status, advantage, priority, or bargaining power to holders. | Overview intro: *"ITCs have no independent economic power"* · *"cannot be... accumulated to gain status"* · M2: *"Weighting does not create advantage, priority, or bargaining power"* | Constraint |
| **ITC-ARCH-08** | ITCs shall decay over time when not exercised, preventing accumulation. | Overview intro: *"prevent accumulation through gentle time decay"* · M3: *"ITCs gently decay when not exercised"* | Functional |
| **ITC-ARCH-09** | Decay parameters shall be set by CDS policy, not determined algorithmically. | M3: *"bounded by CDS"* · Overview: *"democratically set, not black-boxed"* | Interface / Constraint |
| **ITC-ARCH-10** | FRS shall continuously monitor ITC dynamics (including decay behavior) for systemic distortion, imbalance, or proto-market behavior. | M3: *"continuously monitored by FRS for systemic distortion or imbalance"* · M7: *"FRS monitors patterns and flags irregularities"* | Interface |
| **ITC-ARCH-11** | Weighting parameters shall be bounded by CDS-approved policy, not determined algorithmically. | M2: *"CDS-approved bands"* · Overview: *"democratically set, not black-boxed"* | Interface / Constraint |
| **ITC-ARCH-12** | Weighting shall ensure proportional recognition of labor contribution without creating advantage, priority, or bargaining power. | M2: *"Weighting does not create advantage, priority, or bargaining power"* | Constraint |
| **ITC-ARCH-13** | Upon permanent acquisition of a good, ITCs used for redemption shall be extinguished (destroyed). | M5: *"When a member acquires a good... ITCs are extinguished. They are never transferred"* | Functional |
| **ITC-ARCH-14** | Short-term borrowing of shared-use items shall typically not require ITC redemption. | M5: *"Short-term borrowing is typically free (ITCs not extinguished)"* | Functional |
| **ITC-ARCH-15** | Shared-use access shall allow temporary access restrictions during scarcity to prevent hoarding or unfair monopolization. | M5: *"Reservations during scarcity may require a small, temporary ITC lock"* | Functional |
| **ITC-ARCH-16** | Essential goods must remain universally accessible, regardless of ITC balance. | M5: *"Some goods... must remain universally accessible"* (echoes SYS-21) | Constraint |
| **ITC-ARCH-17** | Access-value computation must account for equivalence adjustments when the requester's home node differs from the local node. | Code: `get_equivalence_band(home_node_id, local_node_id)` passed into `compute_itc_access_value` | Functional / Interface |
| **ITC-ARCH-18** | Ethics monitoring must operate on current-cycle data (completed access decisions and labor events), not only historical patterns. | Code: `get_recent_access_decisions(node_id)`, `get_recent_labor_events(node_id)` called after Modules 1–5 have executed | Functional |
| **ITC-ARCH-19** | All ITC-relevant events shall be recorded in an append-only, tamper-evident, publicly inspectable ledger. | M8: *"tamper-evident, transparent, auditable records"* · *"append-only and publicly inspectable form"* | Non-Functional |
| **ITC-ARCH-20** | The ledger shall not enable speculation, tokenization, or exchange. | M8: *"without speculation, tokenization, or exchange"* | Constraint |
| **ITC-ARCH-21** | The ledger shall not govern behavior or enforce rules — it only records for transparency. | M8: *"The ledger does not govern behavior or enforce rules"* | Constraint |
| **ITC-ARCH-22** | From the ledger alone, any participant must be able to reconstruct how a given access-value was computed, including which data inputs were used, which policy bounds were active, and what result was produced. | Math traceability section: *"Thus anyone can reconstruct: 1. which data fed the valuation function, 2. which policy bounds were active, 3. what access-value was produced and why."* | Non-Functional |
| **ITC-ARCH-23** | Weighted labor records shall include a traceable breakdown of individual weighting factors for independent verification. | `WeightedLaborRecord.breakdown` | Non-Functional |
| **ITC-ARCH-24** | Access valuations shall be time-bounded (valid for a defined window), not perpetually valid. | `AccessValuation.valid_until` field | Functional |
| **ITC-ARCH-25** | Access valuations shall reference the policy snapshot that bounded their computation, enabling reproducibility. | `AccessValuation.policy_snapshot_id` | Non-Functional |
| **ITC-ARCH-26** | Access valuations shall include a traceable rationale explaining how the final value was derived. | `AccessValuation.rationale` field · docstring: *"bounded and explainable"* | Non-Functional |
| **ITC-ARCH-27** | Decay rules shall include an inactivity grace period during which no decay is applied. | `DecayRule.inactivity_grace_days` | Functional |
| **ITC-ARCH-28** | Decay rules shall include a maximum annual decay fraction as a safety bound. | `DecayRule.max_annual_decay_fraction` · docstring: *"safety bound (e.g. 0.30 for max 30%/yr)"* | Constraint |
| **ITC-ARCH-29** | Decay rules may protect a minimum balance floor below which decay does not apply. | `DecayRule.min_balance_protected` · docstring: *"small protected floor (optional)"* | Functional |
| **ITC-ARCH-30** | ITC accounts shall track aggregate lifecycle metrics: total earned, total redeemed, total decayed. | `ITCAccount`: `total_earned`, `total_redeemed`, `total_decayed` | Functional |
| **ITC-ARCH-31** | ITC credits must be applied to the member's account before decay is applied in the same processing cycle, ensuring newly earned ITCs are available for access allocation. | Code: crediting occurs before decay loop | Constraint |
| **ITC-ARCH-32** | Decay must be applied to all ITC accounts in the node during each processing cycle, not only to accounts that were credited in the current cycle. | Code: `for account in get_all_itc_accounts(node_id): apply_decay_to_account(...)` | Functional |
| **ITC-ARCH-33** | Individual labor event capture or verification failures must not prevent processing of other events in the same batch. | Code: `try/except ValueError: continue` in Module 1 loop | Non-Functional |

---

## Modules

### Module 1: Labor Event Capture & Verification

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M1-01** | The system shall record operational labor events with at minimum: participant identity, task identifier, duration, skill tier, and verification evidence. | M1 example: logs *"participants, task ID, hours, skill tier, verification signatures"* | Functional |
| **ITC-M1-02** | Captured labor events shall be neutral at capture time — no value, weight, or access implication is assigned until Module 2 processes them. | M1: *"Labor events are logged as authenticated records, but neutrally"* · *"They acquire no value... until processed by Module 2"* | Constraint |
| **ITC-M1-03** | The system shall verify that logged labor is real, voluntary, and socially necessary. | M1 Purpose: *"reflects real, voluntary, and socially necessary work"* · Walkthrough A: *"confirms that the work was real, completed correctly, and necessary"* | Functional |
| **ITC-M1-04** | Labor events shall only enter the ITC system after authenticated verification. | M1: *"enters the ITC system only after authenticated verification"* · *"No event enters the ITC ledger until humans verify it"* | Functional |
| **ITC-M1-05** | Human verification shall be the default; sensor-assisted verification is permitted for precision-critical tasks. | M1: *"human verification remains the norm"* · *"Sensor-assisted verification may be used for precision-critical tasks"* | Constraint |
| **ITC-M1-06** | At least one verifier is required for every labor event. | Code: `if not verifiers: return False` | Constraint |
| **ITC-M1-07** | At least one verifier must be different from the worker; self-verification alone is insufficient. | Code: `any(v != member_id)` | Constraint |
| **ITC-M1-08** | Multiple verifiers may sign a single labor event. | `LaborEvent.verified_by: List[str]` | Functional |
| **ITC-M1-09** | The system shall accept peer confirmation as a verification mechanism. | M1: *"peer confirmation supply the necessary structure"* · *"verified by a peer"* | Functional |
| **ITC-M1-10** | Labor events shall only be accepted if the associated task is registered as active in COS. | Code: `cos_task_exists` | Interface |
| **ITC-M1-11** | Non-operational tasks (governance, ideation) shall be explicitly rejected and shall not generate ITCs. | Code: `is_operational_task` | Constraint |
| **ITC-M1-12** | The system shall accept labor events from COS task flows. | M1: *"COS task flows... supply the necessary structure"* | Interface |
| **ITC-M1-13** | The system shall accept labor events from cooperative logs. | M1: *"cooperative logs... supply the necessary structure"* | Interface |
| **ITC-M1-14** | Labor events shall link to the originating cooperative and COS task flow. | `LaborEvent.coop_id`, `task_id`, `metadata` (COS linkage) | Functional |
| **ITC-M1-15** | Labor events shall include contextual metadata (urgency, ecological sensitivity, etc.) at capture time, separate from weighting. | `LaborEvent.context` | Functional |
| **ITC-M1-16** | Labor events may capture optional operational metadata (e.g., station, batch, tool identifiers). | Inputs: *"Optional metadata"* | Functional |
| **ITC-M1-17** | Labor events shall have a maximum allowable duration per event, configured by policy. | Code: `max_hours_per_event` · Math: $H_{\max}$ | Constraint |
| **ITC-M1-18** | Each accepted labor event shall produce a ledger entry at capture time (not at weighting time) recording sufficient detail to independently verify the capture and verification of the event. | Code: step 5 · M1-20 merged | Functional / Non-Functional |

### Module 2: Skill & Context Weighting Engine

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M2-01** | The system shall weight labor contribution using dimensions including skill intensity, difficulty, ecological sensitivity, urgency, and scarcity. | M2: *"skill, difficulty, ecological sensitivity, urgency, and scarcity"* · Overview: *"weight labor by skill, difficulty, ecological sensitivity, and urgency"* | Functional |
| **ITC-M2-02** | Weighting shall use CDS-approved policy bands, not algorithmic or market-derived values. | M2: *"CDS-approved bands"* · Walkthrough A: *"democratically decided through CDS deliberation"* | Interface / Constraint |
| **ITC-M2-03** | Weighting policies shall define base weights per skill tier and task type. | M2-10 + M2-20 merged | Interface |
| **ITC-M2-04** | Weighting policies shall define weights for urgency, ecological sensitivity, and scarcity context signals. | M2-12 | Functional |
| **ITC-M2-05** | Weighting policies may define task-type modifiers, separate from skill tier weights. | M2-11 | Functional |
| **ITC-M2-06** | Weighting policies may be scoped at different organizational levels (node, cooperative, federation). | M2-15 | Functional |
| **ITC-M2-07** | Weighting policies must have an effective-from timestamp, enabling versioned policy resolution. | M2-19 | Non-Functional |
| **ITC-M2-08** | The system shall accept context modifiers from COS (scarcity signals, throughput constraints). | M2 example: *"during technician scarcity"* · Walkthrough B: COS modifier applied to welding | Interface |
| **ITC-M2-09** | The system shall accept context modifiers from FRS (ecological stress, fatigue, safety adjustments). | Walkthrough B: FRS modifier for welder fatigue | Interface |
| **ITC-M2-10** | Weighting adjustments derived from context modifiers shall be temporary and reversible, reverting when the contextual condition resolves. | M4: *"weighting parameters... are temporarily adjusted"* · Walkthrough B: temporary modifiers | Functional |
| **ITC-M2-11** | Context scores shall be normalized and bounded before use in weighting. | Code: scores expected in a bounded range | Constraint |
| **ITC-M2-12** | The final weight multiplier shall be bounded within CDS-approved minimum and maximum limits. | Code: `min_weight_multiplier`, `max_weight_multiplier` · M2-14 | Constraint |
| **ITC-M2-13** | Raw labor hours are not the unit of value; contextualized contribution signals are. | M2: *"The hour is not the unit of value; the contextualized contribution signal is"* | Constraint |
| **ITC-M2-14** | Weighting shall not create advantage, priority, or bargaining power — it only ensures proportional recognition. | M2: *"Weighting does not create advantage, priority, or bargaining power"* | Constraint |
| **ITC-M2-15** | Weighting shall produce both base hours and weighted hours as separate values to preserve the raw signal. | M2-09 | Functional |
| **ITC-M2-16** | Weighting shall not directly modify ITC account balances; crediting is a separate step. | Code docstring: *"This function does NOT mutate ITCAccount balances"* | Constraint |
| **ITC-M2-17** | Each weighted labor record shall reference the originating labor event by identifier for audit traceability. | M2-08 | Non-Functional |
| **ITC-M2-18** | Each weighting operation shall produce a ledger entry recording: the originating event, the policy snapshot used, base hours, weight multiplier, weighted hours, and the full factor breakdown including individual context scores. | M2-17 + M2-18 merged | Non-Functional |

### Module 3: Time-Decay Mechanism

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M3-01** | The system shall apply time decay to unused ITC balances to prevent accumulation. | M3: *"ITCs gently decay when not exercised through access or renewed participation"* | Functional |
| **ITC-M3-02** | Decay shall be slow, predictable, and bounded by CDS policy. | M3: *"Decay rates are slow, predictable, bounded by CDS"* | Constraint / Interface |
| **ITC-M3-03** | Decay parameters shall be set by CDS, not algorithmically imposed. | Walkthrough A: *"decay parameters are democratically set, not black-boxed or algorithmically imposed"* | Constraint |
| **ITC-M3-04** | Decay shall not apply to ITCs already extinguished through access redemption. | Walkthrough A: *"Decay affects unused balances only; ITCs extinguished through access are not subject to decay"* | Constraint |
| **ITC-M3-05** | Decay shall only begin after an inactivity grace period defined by CDS. | ARCH-25 + M3-06 merged | Functional |
| **ITC-M3-06** | Decay shall not reduce balances below a CDS-configurable protected floor (which may be zero). | ARCH-27 + M3-07 merged | Functional |
| **ITC-M3-07** | Decay shall be bounded by a maximum annual loss fraction to prevent harsh balance drops. | ARCH-28 + M3-08 merged | Constraint |
| **ITC-M3-08** | Accounts at or below the protected floor shall have decay skipped (timestamp advanced, no ledger entry for zero decay). | M3-11 | Functional |
| **ITC-M3-09** | The system shall support CDS/FRS modifiers (e.g., temporary relief flags, crisis windows) that can alter or suspend decay for specific accounts or periods. | M3-12 | Interface |
| **ITC-M3-10** | FRS shall monitor decay behavior for systemic distortion or imbalance, including penalization of caregivers, disability contexts, or temporary crisis situations. | M3-05 + M3-12 merged | Interface |
| **ITC-M3-11** | The ITC account shall track the cumulative total of all decayed ITCs separately from the current balance. | M3-13 | Functional |
| **ITC-M3-12** | Each decay application shall produce a ledger entry recording old balance, new balance, decayed amount, elapsed time, decay factor applied, and the protected floor in force. | M3-09 | Non-Functional |
| **ITC-M3-13** | Decay ledger entries shall reference the active decay rule and the CDS policy snapshot in force at the time of application. | M3-10 | Non-Functional |

### Module 4: Labor-Budget Forecasting & Need Anticipation

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M4-01** | The system shall forecast future labor demand for a specific node over a configurable time horizon. | M4-21 + M4-10 merged | Functional |
| **ITC-M4-02** | Forecasts shall break down demand by skill tier and by sector. | M4-11 | Functional |
| **ITC-M4-03** | The system shall incorporate COS production cycles and operational data (production queues, maintenance schedules) into forecasts. | M4-01 + M4-12 merged | Interface |
| **ITC-M4-04** | The system shall incorporate OAD design updates (design deployments, redesign transitions) into forecasts. | M4-02 + M4-12 merged | Interface |
| **ITC-M4-05** | The system shall incorporate FRS signals (ecological shocks, seasonal stressors) into forecasts. | M4-12 merged | Interface |
| **ITC-M4-06** | The system shall incorporate ecological and seasonal constraints into forecasts. | M4-03 | Functional |
| **ITC-M4-07** | The system shall incorporate skill availability estimates into forecasts. | M4-04 + M4-14 merged | Functional |
| **ITC-M4-08** | The system shall incorporate maintenance rhythms and return rates into forecasts. | M4-05 | Functional |
| **ITC-M4-09** | Each demand signal shall include a confidence or priority weight indicating its reliability. | M4-13 | Functional |
| **ITC-M4-10** | Forecasts shall compute a shortage/surplus indicator per skill tier, comparing estimated demand against estimated supply. | M4-15 | Functional |
| **ITC-M4-11** | Forecasts shall explicitly identify skills most likely to become bottlenecks. | M4-08 + M4-09 merged | Functional |
| **ITC-M4-12** | Forecasts shall produce recommended weight multipliers per skill tier, bounded by CDS-defined limits. | M4-16 | Functional |
| **ITC-M4-13** | Forecast-generated weight recommendations must be capped by configurable maximum upward boost and maximum downward cut. | M4-19 | Constraint |
| **ITC-M4-14** | Forecasts shall produce suggested training priorities for skills or sectors likely to bottleneck. | M4-17 | Functional |
| **ITC-M4-15** | Forecast-generated weight recommendations shall be policy hints, not direct enforcement — applied automatically only within CDS pre-approved tolerance bands, or routed to CDS for deliberation when larger changes are implied. | M4-18 | Constraint / Interface |
| **ITC-M4-16** | Forecasting shall guide training, scheduling, and weighting adjustments — it shall not compel participation. | M4-06 | Constraint |
| **ITC-M4-17** | Forecasting adjustments shall not retroactively change existing access-values; they only affect future computation. | M4-07 | Constraint |
| **ITC-M4-18** | Forecast outputs shall be timestamped and include the assumptions and signal sources used, enabling reproducibility. | M4-20 | Non-Functional |

### Module 5: Access Allocation & Redemption

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M5-01** | The system shall compute ITC access-values for goods using: labor hours by skill tier, ecological coefficients, material scarcity/intensity, lifecycle repairability, maintenance burden, renewal cycles, production bottlenecks, and real-time scarcity signals. | M5-01 | Functional |
| **ITC-M5-02** | The system shall accept OAD design intelligence (labor decomposition, ecological coefficients, lifecycle data) as input for access-value computation. | M5-02 | Interface |
| **ITC-M5-03** | The system shall accept COS operational data (throughput, bottlenecks, resource availability) as input for access-value computation. | M5-03 | Interface |
| **ITC-M5-04** | The system shall accept FRS real-time ecological stress and scarcity signals as input for access-value computation. | M5-04 | Interface |
| **ITC-M5-05** | The base access obligation must include a production labor component derived from the OAD valuation profile. | M5-14 | Functional |
| **ITC-M5-06** | The base access obligation must include a lifecycle maintenance component, amortized over expected lifespan and scaled to a reference service window. | M5-15 | Functional |
| **ITC-M5-07** | When explicit lifecycle maintenance data is unavailable, the system must approximate maintenance burden from available proxies using CDS-approved reference values. | M5-16 | Functional |
| **ITC-M5-08** | The base access obligation must include an ecological burden component derived from embodied energy and ecological score, using CDS-approved conversion constants. | M5-17 + M5-19 merged | Functional / Interface |
| **ITC-M5-09** | The base access obligation must include a material intensity component using a CDS-approved conversion constant. | M5-18 | Functional |
| **ITC-M5-10** | Ecological and material components of the base obligation must be weighted by CDS-approved coefficients, not determined algorithmically. | M5-19 | Constraint |
| **ITC-M5-11** | The base access obligation must never be negative; zero is the lower bound. | M5-26 | Constraint |
| **ITC-M5-12** | The system must support a CDS-approved mechanism to convert hours-equivalent obligations to ITC units, allowing for non-1:1 mapping. | M5-24 | Interface |
| **ITC-M5-13** | Context multipliers must vary smoothly and monotonically with input signals, preventing abrupt access-value changes. | M5-20 | Constraint |
| **ITC-M5-14** | Context multipliers must support both upward boosts and downward relief, bounded by CDS-defined maximum parameters. | M5-21 | Constraint |
| **ITC-M5-15** | Each context multiplier (scarcity, ecological stress, backlog) must have independently configurable bounds defined by CDS policy. | M5-22 | Interface |
| **ITC-M5-16** | Access values must be clamped to CDS-defined fairness class bounds (minimum and maximum per class, e.g., "essential", "standard", "luxury"). | M5-23 | Interface / Constraint |
| **ITC-M5-17** | Access-values may be temporarily raised or lowered within CDS-defined bounds due to ecological load, material bottlenecks, seasonal variation, or FRS-detected over/under-use. | M5-09 | Functional |
| **ITC-M5-18** | Improvements in production efficiency, repair cycles, labor abundance, or ecological conditions shall automatically reduce access-values. | M5-10 | Functional |
| **ITC-M5-19** | Access valuations must distinguish between permanent acquisition, shared-use lock, and service use modes. | M5-12 | Functional |
| **ITC-M5-20** | Upon permanent acquisition, ITCs used for redemption shall be extinguished (destroyed), not transferred. | M5-05 (also ARCH-13) | Functional |
| **ITC-M5-21** | Shared-use borrowing shall typically not require ITC redemption. | M5-06 (also ARCH-14) | Functional |
| **ITC-M5-22** | During scarcity of shared-use items, the system may impose a temporary access restriction to prevent hoarding. | M5-07 (also ARCH-15) | Functional |
| **ITC-M5-23** | Essential goods shall remain universally accessible with access-values that cannot exceed CDS-defined floors. | M5-08 (also ARCH-16) | Constraint |
| **ITC-M5-24** | Redemption must be rejected if the member's ITC balance is insufficient to cover the access cost. | M5-25 | Functional |
| **ITC-M5-25** | Redemption records shall preserve a snapshot of the access valuation at the time of redemption for audit reproducibility. | M5-13 | Non-Functional |
| **ITC-M5-26** | The system shall track shared-use item usage for maintenance scheduling via COS. | M5-11 | Interface |

### Module 6: Cross-Cooperative & Internodal Reciprocity

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M6-01** | The system shall harmonize ITC interpretation across federated nodes with differing ecological conditions and skill distributions. | M6-01 | Functional |
| **ITC-M6-02** | Equivalence adjustments shall modify local access computation only; the underlying ITC ledger remains unchanged. | M6-02 | Functional / Constraint |
| **ITC-M6-03** | Members' ITC balances shall travel with them across nodes; movement shall neither penalize nor advantage members. | M6-04 | Functional |
| **ITC-M6-04** | Equivalence adjustments shall only be applied when a member migrates accounts or performs labor in a host node — not continuously or speculatively. | M6-11 | Constraint |
| **ITC-M6-05** | Upon permanent migration to another node, the member's ITC balance shall be adjusted by an equivalence factor derived from the home and destination nodes. | M6-12 | Functional |
| **ITC-M6-06** | When a member performs labor in a host node different from their home node, the weighted labor credits shall be converted using an equivalence factor before being added to the home account. | M6-13 | Functional |
| **ITC-M6-07** | Each node shall have a diagnostic equivalence profile capturing ecological constraints, material scarcity, labor pressure, and infrastructure strength. | M6-06 | Functional |
| **ITC-M6-08** | Node diagnostic profiles shall be combined into a composite index using CDS-approved weights per dimension. | M6-07 | Interface |
| **ITC-M6-09** | The infrastructure strength dimension must contribute negatively to the composite index, so that stronger infrastructure reduces the overall constraint score. | M6-08 | Constraint |
| **ITC-M6-10** | The composite index must have a CDS-configurable minimum floor to prevent degenerate equivalence factors. | M6-09 | Constraint |
| **ITC-M6-11** | Equivalence factors between nodes shall be derived from the ratio of destination-to-source composite indices, then bounded to a CDS-defined range around parity. | M6-10 | Functional |
| **ITC-M6-12** | Equivalence factors must change slowly and be publicly visible, preventing their use as a currency or speculative instrument. | M6-15 | Constraint |
| **ITC-M6-13** | Equivalence adjustments shall not enable arbitrage between nodes. | M6-03 | Constraint |
| **ITC-M6-14** | Equivalence rules must record their rationale (source index, destination index, raw factor, applied bounds) for audit transparency. | M6-14 | Non-Functional |

### Module 7: Fairness, Anti-Coercion & Ethical Safeguards

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M7-01** | The system shall detect explicit ITC trading between persons (e.g., "I'll give you X ITCs to do Y"). | M7-01 | Functional |
| **ITC-M7-02** | The system shall detect pressure to volunteer for high-weight tasks. | M7-02 | Functional |
| **ITC-M7-03** | The system shall detect preferential treatment for high ITC-balance holders. | M7-03 | Functional |
| **ITC-M7-04** | The system shall detect attempts to corner specialized roles. | M7-04 | Functional |
| **ITC-M7-05** | The system shall detect attempts to circumvent decay. | M7-05 | Functional |
| **ITC-M7-06** | The system shall detect collusion patterns, including reciprocal verification sign-offs and coordinated behavior between small groups. | M7-09 | Functional |
| **ITC-M7-07** | The system shall support flagging ethical anomalies that don't fit predefined violation categories, enabling escalation of unexpected patterns. | M7-10 | Functional |
| **ITC-M7-08** | Ethics detection shall operate on aggregated system behavior patterns over a window of accumulated events, not on individual intent or isolated transactions. | M7-11 + M7-12 merged | Constraint |
| **ITC-M7-09** | All detection thresholds (time windows, minimum repetition counts, correlation thresholds, share limits, etc.) must be configurable via CDS policy, not hardcoded. | M7-13 | Interface / Constraint |
| **ITC-M7-10** | Detected violations shall be escalated through FRS to CDS for democratic resolution. | M7-06 | Interface |
| **ITC-M7-11** | This module shall not enforce sanctions or modify ITC balances — it only detects and escalates. | M7-07 | Constraint |
| **ITC-M7-12** | Ethics events shall record involved members and cooperatives by identifier. | M7-08 | Functional |
| **ITC-M7-13** | Each ethics flag must record supporting evidence as structured references (related task IDs, transaction IDs, etc.). | M7-14 | Non-Functional |
| **ITC-M7-14** | Each ethics flag must include a human-readable description explaining the detected pattern and which accounts are involved. | M7-15 | Non-Functional |
| **ITC-M7-15** | Ethics events shall be categorized by severity and tracked through a resolution lifecycle. | ARCH-27 (old) — reformulated | Functional |
| **ITC-M7-16** | Ethics events shall record which rules were violated, not only the description. | ARCH-28 (old) — reformulated | Functional |

### Module 8: Ledger, Transparency & Auditability

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M8-01** | The ledger shall record all labor events, weightings applied, decay events, redemptions, inter-node equivalence adjustments, ethical interventions, and FRS-corrected valuation updates. | M8-01 through M8-07 merged | Functional |
| **ITC-M8-02** | The ledger shall be append-only (immutable after write). | M8-08 | Non-Functional |
| **ITC-M8-03** | The ledger shall be tamper-evident, enabling detection of unauthorized modifications. | M8-08 + M8-11 merged | Non-Functional |
| **ITC-M8-04** | The ledger shall be publicly inspectable by participants. | M8-09 | Non-Functional |
| **ITC-M8-05** | Ledger records shall be traceable to their source signals (OAD, COS, FRS, CDS origin). | M8-10 | Non-Functional |
| **ITC-M8-06** | The ledger must support integrity verification, allowing participants to confirm that entries have not been altered or reordered. | M8-12 | Non-Functional |
| **ITC-M8-07** | The ledger must record distinct entry types covering all ITC-relevant operations (labor recording, weighting, crediting, decay, valuation, redemption, equivalence, ethics, policy). | M8-13 | Functional |
| **ITC-M8-08** | Each ledger entry must include: a unique identifier, timestamp, entry type, node identifier, optional member reference, structured cross-references to related records, and an event-specific payload. | M8-14 | Functional |
| **ITC-M8-09** | The ledger must support querying the complete history of entries for a given member account. | M8-15 | Functional |
| **ITC-M8-10** | The ledger must support querying the complete valuation history (all quotes) for a given item. | M8-16 | Functional |
| **ITC-M8-11** | The ledger must provide publicly accessible, filtered views that allow members and cooperatives to inspect entries relevant to them without exposing unrelated data. | M8-17 | Non-Functional |
| **ITC-M8-12** | Access value quotes must be logged as ledger entries even when no specific member is associated with the quote, supporting system-wide valuation traceability. | M8-18 | Functional |
| **ITC-M8-13** | Policy changes affecting ITC valuation (weighting, decay, fairness, equivalence parameters) must be recorded as ledger entries, enabling reconstruction of active rules at any point in time. | M8-19 | Functional |
| **ITC-M8-14** | From the ledger alone, any participant must be able to fully reconstruct how a given access-value was computed, including which data inputs fed the computation, which policy bounds were active, and what result was produced. | M8-20 (also ARCH-22) | Non-Functional |

### Module 9: Integration & Coordination

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **ITC-M9-01** | The system shall synchronize ITC with CDS rules (weighting, decay, fairness). | M9-01 | Interface |
| **ITC-M9-02** | The system shall accept continuously improving design intelligence from OAD. | M9-02 | Interface |
| **ITC-M9-03** | The system shall accept real-time labor availability and bottleneck data from COS. | M9-03 | Interface |
| **ITC-M9-04** | The system shall accept ecological constraint and behavioral anomaly data from FRS. | M9-04 | Interface |
| **ITC-M9-05** | This module shall not originate policy, valuation logic, or enforcement — it only routes and synchronizes signals. | M9-05 | Constraint |
| **ITC-M9-06** | The system shall route ITC adjustment signals back to OAD and COS for production and design adaptation. | M9-06 | Functional |
| **ITC-M9-07** | The system shall accept OAD valuation profiles containing: material intensity, repairability, bill of materials, embodied energy, expected lifespan, estimated labor hours, and ecological score. | M9-07 | Interface |
| **ITC-M9-08** | The system shall accept COS workload signals containing: total hours by skill, backlog hours by skill, throughput constraints, and material scarcity index. | M9-08 | Interface |
| **ITC-M9-09** | The system shall accept FRS constraint signals containing: ecological pressure index, per-material pressure index, and fairness anomaly score. | M9-09 | Interface |
| **ITC-M9-10** | The system shall accept CDS policy snapshots containing: weight multiplier bounds, decay rule identifiers, and fairness rules. | M9-10 | Interface |
| **ITC-M9-11** | The system shall generate bounded policy adjustment proposals based on aggregated signals from OAD, COS, FRS, and current CDS policy — it shall not directly modify active policy. | M9-11 | Functional |
| **ITC-M9-12** | All policy adjustment proposals must be routed to CDS for review, where they may be approved, amended, or rejected — no self-updates are permitted. | M9-12 | Interface / Constraint |
| **ITC-M9-13** | Policy proposals must include a rationale explaining which signals drove the proposed adjustments. | M9-20 | Non-Functional |
| **ITC-M9-14** | Weight band adjustment proposals must be computed from COS demand-to-supply ratios per skill tier, within CDS-approved bounds. | M9-13 | Functional |
| **ITC-M9-15** | Scarcity coefficient adjustment proposals must be computed from FRS material stress scores, within CDS-approved bounds. | M9-14 | Functional |
| **ITC-M9-16** | Decay rule selection proposals must choose from the CDS-approved set of decay rules, based on FRS risk and participation signals — new decay rates may not be invented implicitly. | M9-15 | Functional / Interface |
| **ITC-M9-17** | If proposed adjustments differ insignificantly from the current policy, no new policy snapshot shall be created and no broadcast shall occur. | M9-19 | Functional |
| **ITC-M9-18** | Approved proposals must be activated as a versioned policy snapshot with: a unique identifier, effective timestamp, reference to the originating CDS policy snapshot, and reference to the originating proposal. | M9-16 | Functional |
| **ITC-M9-19** | Upon activation of a new policy snapshot, all downstream ITC modules must be notified of the new active policy. | M9-17 | Functional |
| **ITC-M9-20** | Policy activation must produce a ledger entry recording old and new snapshot identifiers, originating proposal identifier, originating CDS policy identifier, change summary, and rationale. | M9-18 | Non-Functional |
| **ITC-M9-21** | The coordination loop shall run periodically at a configured interval, not continuously. | M9-21 | Non-Functional |

---
