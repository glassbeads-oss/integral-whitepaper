# FRS requirements

## Architecture

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-ARCH-01** | FRS shall not define norms, set policy, or exercise authority. | Overview: *"FRS is not System 5. It does not define norms, set policy, or exercise authority."* | Constraint |
| **FRS-ARCH-02** | FRS shall not execute changes or override governance; it produces only non-executive recommendations. | §7.5 M4: *"Generate typed, bounded recommendations… without executing changes"* | Constraint |
| **FRS-ARCH-03** | FRS shall operate continuously across local, node, and inter-node scales. | Overview: *"operating continuously at local, node, and inter-node scales"* | Non-Functional |
| **FRS-ARCH-04** | FRS shall operate as a continuous closed loop spanning perception, diagnosis, modeling, recommendation, governance interface, learning, and federation. | Overview: *"perception → diagnosis → modeling → recommendation → governance interface → learning → federation loop"*; `run_frs_cycle` docstring: *"End-to-end FRS orchestration loop for a single node and cycle"* + Overview: *"single recursive adaptive loop"* | Functional |
| **FRS-ARCH-05** | The FRS cycle shall execute all pipeline stages as a cohesive unit per node per cycle, with early termination when no issues are detected. | `run_frs_cycle`: `if not diagnostic_findings: return {"status": "stable", ...}` | Functional |
| **FRS-ARCH-06** | Modeled expectations shall feed back into perception as reference baselines, enabling detection of deviation from anticipated trajectories. | Diagram caption: *"modeled expectations feed back into perception as reference baselines… detecting deviation from anticipated trajectories"* | Functional |
| **FRS-ARCH-07** | FRS shall ingest only already-structured signals from other subsystems and external monitoring, not raw sensor data. | §7.5 M1: *"FRS Module 1 ingests already-structured signals… It does not collect raw sensor noise"* | Constraint |
| **FRS-ARCH-08** | All ingested signals shall use a canonical envelope format as the unit of perception across FRS. | Code: `SignalEnvelope` — *"Canonical container for any incoming signal FRS can ingest"* | Functional |
| **FRS-ARCH-09** | Signal packets shall include a quality assessment reflecting aggregate data quality. | Code: `SignalPacket.quality_score` | Functional |
| **FRS-ARCH-10** | Signals shall carry temporal metadata distinguishing when a phenomenon occurred from when it was ingested, supporting alignment of delayed signals. | Code: `SignalEnvelope.observed_at` vs `created_at` | Functional |
| **FRS-ARCH-11** | Signals shall carry upstream references linking back to originating subsystem artifacts. | Code: `SignalEnvelope.upstream_ref_ids` — `{"cos_plan_id": "...", ...}` | Functional / Interface |
| **FRS-ARCH-12** | Signals shall be scoped to a specific node and optionally a federation, supporting multi-node operation. | Code: `node_id`, `federation_id` on SignalEnvelope, SignalPacket, etc. | Non-Functional |
| **FRS-ARCH-13** | Signals shall support cryptographic hash chaining for integrity verification. | Code: `prev_hash`, `entry_hash`, `packet_hash` fields | Non-Functional |
| **FRS-ARCH-14** | All FRS data structures shall support versioned, backward-compatible schema evolution. | Code: `schema_version`, `packet_version` fields | Non-Functional |
| **FRS-ARCH-15** | Signals shall be classifiable by domain using a defined taxonomy. | Code: `SignalDomain` enum | Constraint |
| **FRS-ARCH-16** | Signals shall be classifiable by source using a defined taxonomy. | Code: `SignalSource` enum | Constraint |
| **FRS-ARCH-17** | Diagnostic findings shall be classifiable by type using a defined taxonomy. | Code: `FindingType` enum | Constraint |
| **FRS-ARCH-18** | Recommendations shall be classifiable by type using a defined taxonomy. | Code: `RecommendationType` enum | Constraint |
| **FRS-ARCH-19** | Sensemaking artifacts shall be classifiable by type using a defined taxonomy. | Code: `ArtifactType` enum | Constraint |
| **FRS-ARCH-20** | Memory records shall be classifiable by type using a defined taxonomy. | Code: `MemoryRecordType` enum | Constraint |
| **FRS-ARCH-21** | Federated messages shall be classifiable by type using a defined taxonomy. | Code: `FederatedMessageType` enum | Constraint |
| **FRS-ARCH-22** | Signals shall carry semantic tags for cross-system normalization and routing. | Code: `SemanticTag` — *"used for cross-system normalization and routing"* | Functional |
| **FRS-ARCH-23** | Signals shall carry quantitative metrics with unit information and quality indicators. | Code: `Metric` dataclass | Functional |
| **FRS-ARCH-24** | Constraints shall be modeled with threshold, direction, current value, margin, and confidence. | Code: `Constraint` dataclass | Functional |
| **FRS-ARCH-25** | All FRS recommendations shall be explicitly routed to the subsystem best positioned to act. | §7.5 M4: *"Each recommendation is explicitly routed to the subsystem best positioned to respond"* | Functional |
| **FRS-ARCH-26** | All FRS recommendations shall be auditable with traceable provenance. | Overview: *"typed, auditable recommendations"* | Non-Functional |
| **FRS-ARCH-27** | The FRS cycle shall always archive perception data, even when no issues are detected. | `run_frs_cycle`: `# Always archive perception, even if no issues are found` + `archive_signal_packet(current_packet)` | Functional |
| **FRS-ARCH-28** | The FRS cycle shall compare current perception against baseline data from a recent stable reference period for deviation detection. | `run_frs_cycle` step 1: `fetch_baseline_packet(..., reference="recent_stable_period")` | Functional |
| **FRS-ARCH-29** | The FRS cycle shall produce a summary with traceable identifiers for all artifacts produced during the cycle. | `run_frs_cycle` return dict: `*_id` fields for each artifact type | Functional |
| **FRS-ARCH-30** | FRS shall retrieve and archive governance decision outcomes (accepted/rejected recommendations) to close the learning loop. | `run_frs_cycle` step 6: `fetch_cds_outcomes(...)` + `record_learning_episode` using `approved_recommendation_ids` | Functional / Interface |
| **FRS-ARCH-31** | FRS shall collect post-intervention metrics before recording learning episodes, ensuring outcomes are measured rather than assumed. | `run_frs_cycle` step 6: `collect_post_intervention_metrics(...)` fed into `record_learning_episode` | Functional |
| **FRS-ARCH-32** | FRS shall only publish to the federation when governance outcomes indicate the episode is shareable. | `run_frs_cycle` step 7: `if cds_outcomes.get("shareable"): publish_to_federation(...)` | Constraint / Interface |


## Modules

### Module 1: Signal Intake & Semantic Integration

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-M1-01** | FRS shall ingest structured signals from COS (e.g., material consumption, throughput deviations, maintenance cycles, bottlenecks). | §7.5 M1: *"COS: material consumption, throughput deviations, maintenance cycles, bottlenecks"* | Functional / Interface |
| **FRS-M1-02** | FRS shall ingest structured signals from OAD (e.g., design revisions, prototype performance, substitution experiments). | §7.5 M1: *"OAD: design revisions, prototype performance, substitution experiments"* | Functional / Interface |
| **FRS-M1-03** | FRS shall ingest structured signals from ITC (e.g., labor scarcity trends, decay distribution, access-value drift, dependency signals). | §7.5 M1: *"ITC: labor scarcity trends, decay distribution, access-value drift, dependency signals"* | Functional / Interface |
| **FRS-M1-04** | FRS shall ingest structured signals from CDS (e.g., participation levels, deliberation load, governance strain indicators). | §7.5 M1: *"CDS: participation levels, deliberation load, governance strain indicators"* | Functional / Interface |
| **FRS-M1-05** | FRS shall ingest ecological monitoring signals (e.g., water quality, forest regeneration rates, energy availability, climate stressors). | §7.5 M1: *"Ecological monitoring: water quality, forest regeneration rates, energy availability, climate stressors"* | Functional / Interface |
| **FRS-M1-06** | FRS shall ingest inter-node exchange signals (e.g., shared capacity, temporary dependencies, import/export signals). | §7.5 M1: *"Inter-node exchanges: shared capacity, temporary dependencies, import/export signals"* | Functional / Interface |
| **FRS-M1-07** | FRS shall ingest long-horizon observables (e.g., seasonal cycles, corrosion indicators, weather and tide trends). | §7.5 M1: *"Long-horizon observables: seasonal cycles, corrosion indicators, weather and tide trends"* | Functional |
| **FRS-M1-08** | Module 1 shall not perform analytics, interpretation, or judgment on ingested signals; it only normalizes and packages them. | §7.5 M1: *"It does not collect raw sensor noise, perform analytics, or apply interpretation"*; *"Module 1 does not evaluate these signals"* | Constraint |
| **FRS-M1-09** | All ingested signals shall be normalized into time-stamped, versioned semantic packets. | §7.5 M1: *"All inputs are transformed into time-stamped, versioned semantic packets"* | Functional |
| **FRS-M1-10** | Signals shall be aligned temporally, spatially, and contextually during normalization. | §7.5 M1: *"aligns them temporally, spatially, and contextually"* | Functional |
| **FRS-M1-11** | Signal packets shall aggregate signals over configurable time windows rather than representing individual events. | Code: `SignalPacket.time_window_start`, `time_window_end` | Functional |
| **FRS-M1-12** | Signal packets shall track which domains and sources are present in the window, enabling detection of missing data streams. | Code: `SignalPacket.domains_present`, `sources_present` | Functional |
| **FRS-M1-13** | Signals shall be validated for authorized source, presence of node identifier, presence of creation timestamp, and well-formed metrics before acceptance. | Pseudocode `validate_envelope`: `assert envelope.source in ALLOWED_SOURCES`; `assert envelope.node_id`; `assert envelope.created_at is not None`; `assert isinstance(m.value, (int, float))` | Functional / Constraint |
| **FRS-M1-14** | Metric quality scores shall be bounded to a valid range (e.g., [0, 1]) and enforced at ingestion. | Pseudocode `validate_envelope`: `assert 0.0 <= m.quality <= 1.0` | Functional / Constraint |
| **FRS-M1-15** | Signals shall support configurable unit normalization controlled by schema conventions. | Pseudocode `normalize_metric_units` + docstring: *"controlled by CDS/OAD/FRS schema conventions"* | Functional |
| **FRS-M1-16** | Signal quality scoring shall reflect data completeness and redundancy, penalizing signals with missing semantic tags, missing metrics, or low source diversity. | Pseudocode `compute_envelope_quality`: `if not envelope.tags: q *= 0.9`; `if not envelope.metrics: return 0.5`; `build_signal_packet`: `if len(sources_present) <= 1: quality_score *= 0.9` | Functional |
| **FRS-M1-17** | Signal packets shall be scoped to a single node, excluding signals from other nodes. | Pseudocode `build_signal_packet`: `if e.node_id != node_id: continue` | Functional |
| **FRS-M1-18** | Signal windowing shall use available temporal metadata, falling back to ingestion time when observation time is not recorded. | Pseudocode `build_signal_packet`: `t = e.observed_at or e.created_at` | Functional |


### Module 2: Diagnostic Classification & Pathology Detection

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-M2-01** | FRS shall detect ecological overshoot patterns. | §7.5 M2: *"ecological overshoot"* | Functional |
| **FRS-M2-02** | FRS shall detect labor imbalance or burnout risk patterns. | §7.5 M2: *"labor imbalance or burnout risk"* | Functional |
| **FRS-M2-03** | FRS shall detect material dependency formation patterns. | §7.5 M2: *"material dependency formation"* | Functional |
| **FRS-M2-04** | FRS shall detect access inequity or proto-market behavior patterns. | §7.5 M2: *"access inequity or proto-market behavior"* | Functional |
| **FRS-M2-05** | FRS shall detect governance overload or participation decline patterns. | §7.5 M2: *"governance overload or participation decline"* | Functional |
| **FRS-M2-06** | FRS shall detect coordination failures between cooperatives. | §7.5 M2: *"coordination failures between cooperatives"* | Functional |
| **FRS-M2-07** | Module 2 shall not optimize, forecast, or prescribe solutions; it only classifies detected issues. | §7.5 M2: *"It does not optimize, forecast, or prescribe solutions"* | Constraint |
| **FRS-M2-08** | Each detected issue shall be classified along multiple dimensions: type, severity, scope, and persistence. | §7.5 M2: *"type (ecological, labor, governance, etc.)"*; *"severity (minor, moderate, critical)"*; *"scope (local, node-wide, federated)"*; *"persistence (temporary fluctuation vs structural trend)"* | Functional |
| **FRS-M2-09** | Issue type classification shall distinguish between ecological, labor, governance, material, access, and coordination categories. | §7.5 M2: *"type (ecological, labor, governance, etc.)"* | Functional |
| **FRS-M2-10** | Issue severity classification shall distinguish between minor, moderate, and critical levels. | §7.5 M2: *"severity (minor, moderate, critical)"* | Functional |
| **FRS-M2-11** | Issue scope classification shall distinguish between local, node-wide, and federated extent. | §7.5 M2: *"scope (local, node-wide, federated)"* | Functional |
| **FRS-M2-12** | Issue persistence classification shall distinguish between temporary fluctuations and structural trends. | §7.5 M2: *"persistence (temporary fluctuation vs structural trend)"* | Functional |
| **FRS-M2-13** | Module 2 shall distinguish root causes from surface symptoms in its classification. | §7.5 M2: *"distinguishing causes from symptoms"*; *"This classification ensures that downstream responses target root causes, not surface symptoms"* | Functional |
| **FRS-M2-14** | Each diagnostic finding shall record contributing indicators, evidence references, and a human-readable summary with rationale. | Code: `DiagnosticFinding.indicators`; `DiagnosticFinding.evidence_refs`; `DiagnosticFinding.summary`, `rationale` | Functional |
| **FRS-M2-15** | Each diagnostic finding shall include a confidence level reflecting the reliability of the detection. | Outputs: `confidence` + pseudocode (e.g., `confidence="medium"`, `confidence="high"`) | Functional |
| **FRS-M2-16** | Each diagnostic finding shall be tagged to enable downstream correlation by domain, material, or context. | Pseudocode: `related_tags=tags + [...]` | Functional |
| **FRS-M2-17** | Classification shall be based on computed quantitative indicators (margins, deltas, ratios) rather than raw metric values alone. | `compute_sailboat_indicators` + Outputs: `indicators (computed margins, deltas, ratios)` | Functional |
| **FRS-M2-18** | Persistence detection shall track how many consecutive observation windows a finding type triggers, with configurable thresholds for classification. | `persistence_hits` counter + `classify_persistence` + Math §2 | Functional |
| **FRS-M2-19** | Severity classification shall use configurable thresholds rather than fixed values. | `classify_severity_from_delta` + `DiagnosticThresholds` | Functional |
| **FRS-M2-20** | FRS shall reference governance-approved diagnostic thresholds for classification, without authoring or modifying them. | Inputs: *"CDS-approved diagnostic configuration references… that FRS references but does not author"* + `DiagnosticThresholds` docstring | Constraint / Interface |
| **FRS-M2-21** | FRS may reference longitudinal memory baselines to contextualize deviation, but shall not require them for diagnosis. | Inputs: *"Optional baseline references from MemoryRecord (FRS-6), used only to contextualize deviation"* | Functional |
| **FRS-M2-22** | FRS shall detect contextual amplifier conditions — multi-factor combinations that exacerbate primary findings — and emit them as supporting findings. | Pseudocode finding #4: humidity + salinity → corrosion pressure | Functional |


### Module 3: Constraint Modeling & System Dynamics Simulation

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-M3-01** | FRS shall model material regeneration vs consumption rates. | §7.5 M3: *"material regeneration vs consumption rates"* | Functional |
| **FRS-M3-02** | FRS shall model labor capacity and training lag. | §7.5 M3: *"labor capacity and training lag"* | Functional |
| **FRS-M3-03** | FRS shall model ecological thresholds and recovery times. | §7.5 M3: *"ecological thresholds and recovery times"* | Functional |
| **FRS-M3-04** | FRS shall model dependency propagation across nodes. | §7.5 M3: *"dependency propagation across nodes"* | Functional |
| **FRS-M3-05** | FRS shall model access-demand growth under cultural or seasonal shifts. | §7.5 M3: *"access-demand growth under cultural or seasonal shifts"* | Functional |
| **FRS-M3-06** | FRS shall produce scenario envelopes illustrating consequences of persisting trends or specific changes, not point predictions or directives. | §7.5 M3: *"Outputs are scenario envelopes, not directives—illustrations of consequences if trends persist or if specific changes occur"* | Functional |
| **FRS-M3-07** | FRS shall run counterfactual scenarios to identify viability boundaries and constraint binding points, not optimal outcomes. | §7.5 M3: *"identifying viability boundaries rather than optimal outcomes"*; *"runs counterfactual scenarios"* | Functional |
| **FRS-M3-08** | FRS shall accept diagnosed patterns from Module 2 as input for model construction. | §7.5 M3: *"FRS Module 3 converts diagnosed patterns into explicit system models"* | Functional / Interface |
| **FRS-M3-09** | FRS shall estimate trends from recent signal history to inform model construction. | Inputs: *"Recent SignalPacket history (from FRS-1), used to estimate trends and current state"* | Functional |
| **FRS-M3-10** | Each modeled constraint shall record direction, threshold, current value, and computed margin, and shall be classifiable as breached or non-breached. | `build_constraint` + Math §1; `is_breached` + Math §1 | Functional |
| **FRS-M3-11** | Scenario results shall include projected metrics, identified constraint breaches, a risk score, and a summary. | Code: `ScenarioResult` fields; `ScenarioResult.constraint_breaches` | Functional |
| **FRS-M3-12** | Risk scoring shall be computed from the extent and depth of constraint breaches. | `risk_from_breaches` + Math §3 | Functional |
| **FRS-M3-13** | FRS shall explore counterfactual interventions (e.g., redesign, substitution) as scenarios alongside status-quo projections. | `run_sailboat_scenarios` scenario list: S0 status_quo vs S2/S3/S4 interventions | Functional |
| **FRS-M3-14** | Simulations shall support configurable time horizons (near, mid, long). | Code: `Horizon` — *"near=weeks, mid=months, long=years (configurable)"* | Functional |
| **FRS-M3-15** | Simulation parameters shall be sector-specific and node-specific, not globally fixed. | `SailboatModelParams` docstring: *"In practice these would be sector-specific, node-specific, and partly learned / bounded by CDS."* | Non-Functional |
| **FRS-M3-16** | Constraint models shall record explicit assumptions used in the simulation. | Code: `ConstraintModel.assumptions` | Functional |
| **FRS-M3-17** | Constraint models shall link back to the diagnostic findings that triggered their construction. | Code: `ConstraintModel.related_findings` | Functional / Interface |
| **FRS-M3-18** | FRS shall reference governance-approved constraint templates and thresholds, without authoring or modifying them. | Inputs: *"CDS-approved constraint templates and threshold references (FRS reads them; it does not author them)"* | Constraint / Interface |
| **FRS-M3-19** | FRS may use longitudinal memory data as priors for baseline parameter ranges, not as overrides. | Inputs: *"Optional MemoryRecord priors (FRS-6) for baseline parameter ranges (used as priors, not overrides)"* | Constraint |
| **FRS-M3-20** | FRS may produce scenario narratives as derived artifacts for human-readable consumption. | Outputs: *"Optional 'scenario narratives' for FRS-5 (derived artifacts; not required)"* | Functional |


### Module 4: Recommendation & Signal Routing Engine

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-M4-01** | FRS shall route redesign or material substitution recommendations to OAD. | §7.5 M4: *"OAD → redesign or material substitution opportunities"* | Functional / Interface |
| **FRS-M4-02** | FRS shall route workflow stress alerts and capacity warnings to COS. | §7.5 M4: *"COS → workflow stress alerts or capacity warnings"* | Functional / Interface |
| **FRS-M4-03** | FRS shall route valuation pressure and labor-scarcity signals to ITC. | §7.5 M4: *"ITC → valuation pressure or labor-scarcity flags"* | Functional / Interface |
| **FRS-M4-04** | FRS shall route policy review prompts and threshold crossings to CDS. | §7.5 M4: *"CDS → policy review prompts or threshold crossings"* | Functional / Interface |
| **FRS-M4-05** | Recommendations may target OAD, COS, ITC, CDS, or federated peers. | Code: `TargetSystem` enum | Functional / Interface |
| **FRS-M4-06** | Each recommendation shall include rationale, uncertainty, scope, and confidence. | §7.5 M4: *"Each signal includes rationale, uncertainty, scope, and confidence"* | Functional |
| **FRS-M4-07** | Recommendations shall link back to the diagnostic findings and constraint models that produced them. | Code: `Recommendation.related_findings`, `related_model_ids` | Functional |
| **FRS-M4-08** | FRS shall track delivery status and dispatch time for each routed recommendation. | Code: `RoutedSignal.delivery_status`; `RoutedSignal.dispatched_at` | Functional |
| **FRS-M4-09** | FRS shall reference governance-approved gating policies to determine routing targets and visibility requirements, without authoring them. | Inputs: *"CDS-approved gating policy… referenced by FRS; not authored here"* + `RecommendationPolicy` docstring | Constraint / Interface |
| **FRS-M4-10** | FRS may reference longitudinal memory to suggest historically effective intervention patterns, used as advisory input only. | Inputs: *"Optional MemoryRecord references (FRS-6) to suggest historically effective intervention patterns (advisory only)"* | Constraint |
| **FRS-M4-11** | Recommendations shall be gated into classes distinguishing technical alerts from governance review prompts requiring deliberation. | Inputs: *"technical alert vs. CDS policy review prompt"* + `RecommendationPolicy` fields | Functional |
| **FRS-M4-12** | Recommendations meeting severity or type-based gating criteria shall require governance visibility. | `requires_cds_visibility` + `RecommendationPolicy.require_cds_for_severity` / `require_cds_for_types` | Functional |
| **FRS-M4-13** | High or critical severity findings shall always trigger governance visibility, regardless of finding type. | Guardrail in `generate_recommendations`: *"ensure at least one CDS prompt exists for any high/critical finding"* | Functional |
| **FRS-M4-14** | Governance-facing recommendations shall include supporting scenario evidence to inform deliberation. | `make_cds_prompt` payload: `scenario_best` / `scenario_worst` from `pick_reference_scenarios` | Functional |
| **FRS-M4-15** | Recommendations shall be mirrored to governance for visibility even when the primary target is another subsystem, per policy. | `RecommendationPolicy.mirror_to_cds_when_routed` + usage in `recommend_for_quality_reliability_drift` | Functional |
| **FRS-M4-16** | FRS shall produce multiple targeted recommendations per finding when multiple subsystems are affected. | `recommend_for_*` functions each produce `List[Recommendation]` targeting OAD, COS, ITC, CDS independently | Functional |
| **FRS-M4-17** | Recommendations to ITC shall note that valuation adjustments remain bounded by governance policy. | Pseudocode: ITC payloads contain `"notes": "…bounded by CDS policy snapshots"` / `"requires": "CDS_policy_bounds"` | Constraint |
| **FRS-M4-18** | Recommendations to OAD shall be advisory only and shall not change certification status or mandate design changes. | Pseudocode: OAD payloads contain `"notes": "Advisory; does not mandate sourcing changes"` / `"does not change certification status by itself"` | Constraint |


### Module 5: Democratic Sensemaking & CDS Interface

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-M5-01** | FRS shall produce dashboards translating system intelligence for human comprehension. | §7.5 M5: *"It prepares dashboards, narratives, and scenario comparisons"* | Functional |
| **FRS-M5-02** | FRS shall produce human-readable narratives explaining system conditions. | §7.5 M5: *"Convert system intelligence into human-comprehensible narratives"* | Functional |
| **FRS-M5-03** | FRS shall produce scenario comparisons illustrating tradeoffs. | §7.5 M5: *"scenario comparisons"*; *"which tradeoffs exist"* | Functional |
| **FRS-M5-04** | FRS shall surface remaining uncertainties for deliberation. | §7.5 M5: *"what uncertainties remain"* | Functional |
| **FRS-M5-05** | FRS shall produce deliberation prompts to structure democratic discussion. | §7.5 M5 example: *"discussion prompts such as: Should we prioritize redesign, limit demand, or invest in new materials?"* | Functional |
| **FRS-M5-06** | Module 5 shall not simplify reality; it translates complexity faithfully. | §7.5 M5: *"FRS Module 5 does not simplify reality; it translates complexity"* | Constraint |
| **FRS-M5-07** | Sensemaking artifacts shall be scoped to defined audiences (e.g., public, governance participants, technical). | Code: `SensemakingArtifact.audience`; Inputs: *"Optional CDS context: … audience configuration (what level of detail is appropriate)"* | Functional |
| **FRS-M5-08** | Artifacts shall link back to the findings, recommendations, and models they are derived from. | Code: `SensemakingArtifact.related_findings`, `related_recommendations`, `related_models` | Functional |
| **FRS-M5-09** | Findings in artifacts shall be ranked by severity and persistence, not presented as a flat list. | `summarize_findings`: sorted by `severity_rank` then `persistence_order` + Math §1 | Functional |
| **FRS-M5-10** | Executive summaries shall limit the number of surfaced findings to a configurable maximum to prevent information overload. | `summarize_findings(findings, max_items=5)` + Math §1: *"present the top-k findings by salience"* | Functional |
| **FRS-M5-11** | FRS may reference longitudinal memory as historical context, never as overrides of current evidence. | Inputs: *"Optional MemoryRecord references … (context only; never overrides evidence)"* | Constraint |
| **FRS-M5-12** | Deliberation prompts shall always include an explicit uncertainty acknowledgment question. | `build_deliberation_prompts`: *"Always: uncertainty acknowledgement"* + final prompt | Functional |
| **FRS-M5-13** | Deliberation prompts shall present structured tradeoff questions, not binary choices. | Prompt examples: multi-option questions (e.g., *"revise priorities or accelerate redesign/substitution?"*) | Functional |
| **FRS-M5-14** | Artifacts shall include explicit disclaimers stating that FRS provides evidence and governance retains normative authority. | `build_risk_brief` notes + `build_deliberation_prompt_artifact` ground_rules | Constraint |
| **FRS-M5-15** | FRS shall always produce risk briefs and deliberation prompts; scenario comparisons are produced only when constraint models exist. | `build_sensemaking_artifacts`: *"Always produce: risk brief + deliberation prompts"* + conditional scenario comparison | Functional |
| **FRS-M5-16** | Artifacts must remain fully traceable to source evidence to prevent technocratic opacity. | Math §3: *"Explainability Constraint"* + all artifact builders include `related_*` traceability links | Constraint |


### Module 6: Longitudinal Memory, Pattern Learning & Institutional Recall

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-M6-01** | FRS shall preserve records of past crises and near-failures. | §7.5 M6: *"past crises and near-failures"* | Functional |
| **FRS-M6-02** | FRS shall preserve records of design interventions and their outcomes. | §7.5 M6: *"design interventions and outcomes"* | Functional |
| **FRS-M6-03** | FRS shall preserve ecological baselines and recovery times. | §7.5 M6: *"ecological baselines and recovery times"* | Functional |
| **FRS-M6-04** | FRS shall preserve governance decisions and their downstream effects. | §7.5 M6: *"governance decisions and downstream effects"* | Functional |
| **FRS-M6-05** | FRS shall retrieve historical parallels to inform present decisions without dictating outcomes. | §7.5 M6 example: *"This context informs present decisions without dictating outcomes"* | Functional |
| **FRS-M6-06** | Memory records shall include quantified outcomes and evidence references linking to source data. | Code: `MemoryRecord.quantified_outcomes`, `narrative`; `MemoryRecord.evidence_refs` | Functional |
| **FRS-M6-07** | Memory records shall link to related decisions and design versions for traceability. | Code: `MemoryRecord.related_decisions`, `related_design_versions`; Inputs: *"COS execution summaries, QA outcomes"* | Functional / Interface |
| **FRS-M6-08** | FRS shall record baselines (pre-intervention state) as a distinct memory record type. | Outputs: `baselines (pre-intervention state)` + `record_learning_episode` step 1 | Functional |
| **FRS-M6-09** | FRS shall record incidents, interventions, outcomes, and lessons as distinct memory record types, forming a traceable episode chain. | Outputs: `incidents, interventions, outcomes, lessons` + `record_learning_episode` steps 2–5 | Functional |
| **FRS-M6-10** | Memory records shall capture both pre-intervention state and post-intervention measured outcomes. | `build_memory_record`: `quantified_state` + `quantified_outcomes` + docstring | Functional |
| **FRS-M6-11** | Memory records shall be tagged with ecological, material, social, and temporal context to enable retrieval under similar conditions. | Design Principle 2: *"Every record is tagged with ecological, material, social, and temporal context."* | Functional |
| **FRS-M6-12** | FRS shall record governance decision outcomes (accepted/rejected/modified) for each recommendation, linking them to the intervention record. | `record_learning_episode`: `cds_outcomes` parameter + step 3 filtering | Functional / Interface |
| **FRS-M6-13** | Memory shall be additive and versioned — new outcomes do not erase prior records. | Design Principle 3: *"Memory is additive and revisable—new outcomes do not erase old ones."* | Constraint |
| **FRS-M6-14** | FRS shall support similarity-based recall, retrieving past cases whose indicator profiles match current conditions above a configurable threshold. | `recall_similar_cases` + Math §1 | Functional |
| **FRS-M6-15** | Pattern confidence shall increase with sample size and consistency of improvement, and decrease with variance. | `pattern_confidence` + Math §2 | Functional |
| **FRS-M6-16** | Generalized lessons shall carry explicit confidence scores and remain non-prescriptive. | Design Principle 4: *"Generalizations are explicit, bounded, and confidence-scored."* + `pattern_confidence` | Constraint |
| **FRS-M6-17** | Memory evidence shall never function as policy authority; it remains advisory input to modeling and deliberation. | Design Principle 1 + Math §3: *"Memory evidence ≠ Policy authority"* | Constraint |


### Module 7: Federated Intelligence & Inter-Node Learning

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **FRS-M7-01** | FRS shall propagate stress signatures across federated nodes. | §7.5 M7: *"propagates stress signatures"* | Functional / Interface |
| **FRS-M7-02** | FRS shall propagate successful interventions across federated nodes. | §7.5 M7: *"successful interventions"* | Functional / Interface |
| **FRS-M7-03** | FRS shall propagate early-warning patterns across federated nodes. | §7.5 M7: *"early-warning patterns"* | Functional / Interface |
| **FRS-M7-04** | Cross-node learning shall preserve local autonomy — nodes adapt shared insights without mandates, hierarchy, or uniform solutions. | §7.5 M7: *"Nodes learn from each other without mandates, hierarchy, or uniform solutions"*; *"Enable cross-node learning and coordination without centralization"* | Constraint |
| **FRS-M7-05** | Sharing shall be voluntary and subscription-based — nodes publish and others subscribe without compulsory uptake. | Design Principle 1: *"Nodes publish insights; others subscribe. No compulsory uptake."* | Constraint |
| **FRS-M7-06** | Federated messages shall support scoped delivery (regional, federation-wide, or targeted nodes). | Code: `FederatedExchangeMessage.to_scope`, `to_node_ids` | Functional |
| **FRS-M7-07** | Federated messages shall link to the findings, memory records, and recommendations they are derived from. | Code: `FederatedExchangeMessage.related_findings`, `related_memory_records`, `related_recommendations` | Functional |
| **FRS-M7-08** | FRS shall aggregate published intelligence into summaries rather than sharing raw local telemetry, unless explicitly approved. | Design Principle 3: *"Share patterns and envelopes, not raw local telemetry unless explicitly approved"* + `build_federated_bundle`: findings_summary strips raw evidence | Constraint |
| **FRS-M7-09** | Federated bundles shall include a summary of diagnostic findings (type, severity, persistence, scope, confidence) without raw evidence. | `build_federated_bundle`: `findings_summary` fields | Functional |
| **FRS-M7-10** | Federated bundles shall include scenario envelopes (risk assessment, constraint breaches, time horizon) when constraint models exist. | `build_federated_bundle`: `scenario_envelopes` from `model.scenario_results` | Functional |
| **FRS-M7-11** | Only memory records explicitly marked as shareable shall be included in outbound bundles. | `build_federated_bundle`: `if m.record_type != "lesson": continue` + Inputs: *"Local MemoryRecords marked shareable"* | Functional / Constraint |
| **FRS-M7-12** | FRS shall reference governance-approved sharing policies to govern what is shared and how. | Inputs: *"CDS-approved sharing policies (what is public, aggregated, delayed, anonymized)"* + `share_policy_id` on bundle | Constraint / Interface |
| **FRS-M7-13** | Federated bundles shall support cryptographic hash chaining for integrity verification. | Code: `prev_hash`, `bundle_hash` on `FederatedSignalBundle` | Non-Functional |
| **FRS-M7-14** | Received federated bundles shall be normalized into local advisory input without automatic action. | `ingest_federated_bundle`: *"No automatic action; it becomes advisory input to local FRS"* | Constraint |
| **FRS-M7-15** | Federated intelligence shall modify local priors, not conclusions — local diagnosis and modeling must always re-validate received insights. | Math §2: *"Federated intelligence modifies priors, not conclusions; local FRS-2/3 always re-validate."* + `reintegrate_federated_insights` docstring | Constraint |
| **FRS-M7-16** | FRS shall detect emergent cross-node patterns by grouping similar insights from multiple participating nodes above a configurable minimum. | `synthesize_cross_node_patterns` + `min_nodes` parameter | Functional |
| **FRS-M7-17** | Detected cross-node patterns shall aggregate quantified outcomes and carry a confidence score that increases with replication count. | `synthesize_cross_node_patterns`: aggregated_outcomes + Math §1 (`C_p`) | Functional |
| **FRS-M7-18** | Federated intelligence shall be reintegrated into all local FRS modules as advisory context only. | `reintegrate_federated_insights` return dict: keys map to FRS-2 through FRS-6 | Functional / Interface |
| **FRS-M7-19** | FRS shall not share intellectual property, enforce competitive advantage, or mandate strategic secrecy. | Design Principle 2: *"No IP rent, no advantage hoarding, no strategic secrecy."* | Constraint |
