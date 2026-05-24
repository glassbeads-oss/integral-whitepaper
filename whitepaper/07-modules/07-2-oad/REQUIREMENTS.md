# OAD requirements

## Architecture

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-ARCH-01** | OAD shall produce structured design metadata consumable by COS for production coordination. | §7.2 Overview: *"Without OAD's structured design metadata... COS cannot compute ITC access values or plan production intelligently"* | Interface |
| **OAD-ARCH-02** | OAD shall produce structured design metadata consumable by ITC for access-value calculation. | §7.2 Overview: *"Without OAD's structured design metadata... COS cannot compute ITC access values or plan production intelligently"* | Interface |
| **OAD-ARCH-03** | OAD shall produce a valuation profile for each certified design containing material, ecological, labor, and lifecycle metrics required by COS and ITC. | §oad-02: `OADValuationProfile` dataclass — *"Condensed ITC-relevant snapshot of a certified design version"*; Code: `OADValuationProfile(...)` construction in M9 section | Interface |
| **OAD-ARCH-04** | OAD shall accept operational feedback from FRS to recalibrate ecological coefficients, lifecycle assumptions, labor estimates, optimization targets, and certification status. | §7.2 Overview: *"Operational feedback from FRS can recalibrate them over time... FRS operational data feeds back into..."*; Diagram caption: *"FRS feeds back into ecological coefficients, lifecycle assumptions, labor estimates, optimization targets, and certification status"* | Interface |
| **OAD-ARCH-05** | OAD shall accept revised feasibility limits from CDS or FRS when ecological thresholds or operational constraints evolve. | §7.2 M5: *"Feasibility limits are not static; they can be tightened or revised as ecological thresholds or operational constraints evolve via CDS or FRS"* | Interface |
| **OAD-ARCH-06** | OAD shall accept labor-step revision triggers from COS throughput data and FRS maintenance logs when reality deviates from estimates. | §7.2 M6: *"COS throughput data and FRS maintenance logs can trigger updates to time estimates, skill requirements, or task sequencing"* | Interface |
| **OAD-ARCH-07** | OAD shall process designs through a finite, auditable, and computable evaluation pipeline. | Text: *"every design that enters Integral passes through a finite, auditable, computable pipeline"*; Code: `run_oad_pipeline` | Functional |
| **OAD-ARCH-08** | OAD shall reject designs early in the pipeline when ecological assessment fails. | Code: M3 gate — `if not eco_assessment.passed: return {"status": "rejected_ecology", ...}` | Functional |
| **OAD-ARCH-09** | OAD shall reject designs early in the pipeline when feasibility simulation falls below the configured minimum threshold. | Code: M5 gate — `if sim_result.feasibility_score < MIN_FEASIBILITY: return {"status": "rejected_feasibility", ...}` | Functional |
| **OAD-ARCH-10** | OAD shall reject designs early in the pipeline when systems integration falls below the configured minimum threshold. | Code: M7 gate — `if integration_check.integration_score < MIN_INTEGRATION_SCORE: return {"status": "rejected_integration", ...}` | Functional |
| **OAD-ARCH-11** | After optimization, OAD shall re-evaluate all upstream assessments on the optimized variant before proceeding to certification. | Code: post-optimization re-evaluation block — `compute_eco_assessment`, `compute_lifecycle_model`, `run_feasibility_simulation`, `build_labor_profile`, `evaluate_system_integration` on `optimized_version` | Functional |
| **OAD-ARCH-12** | If the optimized variant fails re-validation, OAD shall fall back to the pre-optimized version for certification rather than rejecting the design outright. | Code: `can_proceed` check → `decision_version = working_version` fallback path | Functional |
| **OAD-ARCH-13** | Certified designs from the Knowledge Commons shall be continuously re-introduced into the Collaborative Design Workspace for local adaptation and evolutionary branching. | §7.2 Overview: *"Design reuse is not a separate pathway—it is a recursion"*; §7.2 M10: *"Designs stored here... are continuously pulled back into Module 2"* | Functional |
| **OAD-ARCH-14** | OAD shall ensure designs align with federated Integral standards, enabling cross-node adoption without friction. | §7.2 Overview: *"ensures interoperability with existing node infrastructure and federated Integral standards"*; §7.2 M7: *"ensures that designs align with federated Integral standards"* | Constraint |
| **OAD-ARCH-15** | All OAD designs shall remain open and remixable; improvements shall benefit all nodes in the federation. | §7.2 Overview: *"all designs are open, all improvements benefit everyone"*; §7.2 M10: *"all designs remain open and remixable"* | Non-Functional |
| **OAD-ARCH-16** | OAD shall retain records of failed designs and lessons learned alongside successful designs. | §7.2 M10: *"failed designs and lessons learned are retained"* | Functional |
| **OAD-ARCH-17** | Design versions shall track parent lineage and supersession chains to support traceability across adaptation and re-certification. | §oad-02: `DesignVersion.parent_version_id`, `superseded_by_version_id` | Functional |


## Modules

### Module 1: Design Submission & Structured Specification

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M1-01** | OAD shall accept design submissions that include functional purpose and design intent. | §7.2 M1: *"functional purpose and design intent"* | Functional |
| **OAD-M1-02** | OAD shall accept design submissions that include a detailed component breakdown. | §7.2 M1: *"detailed component breakdown"* | Functional |
| **OAD-M1-03** | OAD shall accept design submissions that include preliminary CAD geometry or equivalent structural specification. | §7.2 M1: *"preliminary CAD geometry"* | Functional |
| **OAD-M1-04** | OAD shall accept design submissions that include expected materials and their ecological coefficients. | §7.2 M1: *"expected materials and their ecological coefficients"* | Functional |
| **OAD-M1-05** | OAD shall accept design submissions that include performance criteria and environmental assumptions. | §7.2 M1: *"performance criteria and environmental assumptions"* | Functional |
| **OAD-M1-06** | OAD shall accept design submissions that include safety considerations. | §7.2 M1: *"safety considerations"* | Functional |
| **OAD-M1-07** | OAD shall accept design submissions that include early maintainability expectations. | §7.2 M1: *"early maintainability expectations"* | Functional |
| **OAD-M1-08** | OAD shall accept design submissions that include a preliminary labor-step outline. | §7.2 M1: *"preliminary labor-step outline (even if rough)"* | Functional |
| **OAD-M1-09** | OAD shall accept design submissions that include contextual conditions relevant to the intended deployment environment. | §7.2 M1: *"contextual conditions (humidity, solar exposure, brine disposal constraints)"* | Functional |
| **OAD-M1-10** | Design submissions shall include creator identity and deployment context metadata. | §M1 Inputs: *"Creator identity (for authentication)"*, *"Initial metadata (sector, node, climate, etc.)"* | Functional |
| **OAD-M1-11** | OAD shall authenticate the identity of the submitter before accepting a design submission. | §M1 code: `authenticate_designer` — *"Identity/authentication check for design submissions"* | Non-Functional |
| **OAD-M1-12** | OAD shall verify submissions for completeness and technical coherence before advancing them to downstream modules. | §7.2 M1: *"The module verifies the submission for completeness and moves it forward"*; Narrative: *"classifies the submission, and confirms it is technically coherent enough to move into collaborative development"* | Functional |
| **OAD-M1-13** | OAD shall compute a completeness assessment for each submission and reject those that fall below a configurable threshold. | §M1 code: `compute_completeness_score`; `min_completeness: float = 0.7`; Math: $C_{\text{complete}} \ge \tau_{\min}$ | Functional |
| **OAD-M1-14** | OAD shall produce a structured design specification and an initial design version linked to that specification as outputs of the intake process. | §7.2 M1 Outputs; §M1 code: `return spec, version` | Functional |

---

### Module 2: Collaborative Design Workspace

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M2-01** | OAD shall support multi-user, real-time co-editing of design models (geometric and schematic). | §7.2 M2: *"real-time co-editing of geometric and schematic models"* | Functional |
| **OAD-M2-02** | OAD shall support annotation and inline commenting on designs. | §7.2 M2: *"annotation and inline commenting"* | Functional |
| **OAD-M2-03** | OAD shall support parametric experimentation within designs. | §7.2 M2: *"parametric experimentation"* | Functional |
| **OAD-M2-04** | OAD shall support branch-and-merge workflows for parallel design variants. | §7.2 M2: *"branch-and-merge design variants"* | Functional |
| **OAD-M2-05** | OAD shall maintain transparent, full version histories for all design changes. | §7.2 M2: *"transparent version histories"* | Functional |
| **OAD-M2-06** | OAD shall track parent–child relationships between design versions. | §M2 code: `VERSION_CHILDREN` registry; Outputs: *"Traceable version history (parent–child relationships)"* | Functional |
| **OAD-M2-07** | OAD shall support creating new design branches from an existing version, inheriting parameters, materials, and CAD references unless explicitly overridden. | §M2 code: `create_design_branch` | Functional |
| **OAD-M2-08** | OAD shall support incremental updates to an existing design version with attributed change logs. | §M2 code: `update_design_version` | Functional |
| **OAD-M2-09** | All version changes shall be attributed to the contributing author with timestamps. | §M2 code: `v.authors.append(author_id)`, `v.change_log += f"[{timestamp}] {author_id}: {change_note}"` | Functional |
| **OAD-M2-10** | Design versions shall progress through a defined lifecycle with distinct states representing their maturity and certification readiness. | §oad-02: `DesignVersionStatus` enum | Constraint |
| **OAD-M2-11** | New branches and incremental updates shall begin in an initial unreviewed state. | §M2 code: `create_design_branch` → `status="draft"` | Functional |
| **OAD-M2-12** | OAD shall allow certified designs from the Knowledge Commons (M10) to re-enter this module for local adaptation, preserving full traceability to prior versions. | §7.2 M2: *"Certified designs retrieved from the Knowledge Commons (Module 10) re-enter OAD here... while preserving full traceability to prior versions"*; §M2 code: `import_from_commons_for_local_adaptation` | Functional / Interface |
| **OAD-M2-13** | Adapted branches shall be identifiable as such, recording the context of adaptation. | §M2 code: `label_suffix=f"adapted-{local_context_tag}"` | Functional |
| **OAD-M2-14** | OAD shall support local adaptation of designs to account for local materials, climates, labor conditions, and cultural preferences. | §7.2 M2: *"nodes can adapt them to local materials, climates, labor conditions, and cultural preferences"* | Functional |
| **OAD-M2-15** | OAD shall accept downstream evaluation metrics as inputs to inform branch selection. | §M2 Inputs: *"Optional metrics from downstream modules (e.g., eco scores from Module 3, feasibility scores from Module 5)"* | Interface |
| **OAD-M2-16** | OAD shall provide branch preference recommendations based on downstream evaluation metrics, which human designers may accept, refine, or override. | §M2 code: `choose_preferred_branch`; Math: $P_v = \alpha G^{eco}_v + \beta F_v$; *"This is a soft recommendation, not a command"* | Functional |
| **OAD-M2-17** | Branch preference criteria shall be configurable. | §M2 code: `weight_eco`, `weight_feasibility` parameters; Math: $\alpha, \beta$ | Functional |
| **OAD-M2-18** | Module 2 shall not decide which design is best — it only creates the design landscape for downstream evaluation. | §M2 Role: *"Module 2 does not decide which design is 'best'"* | Constraint |

---

### Module 3: Material & Ecological Coefficient Engine

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M3-01** | OAD shall compute embodied energy for design materials. | §7.2 M3: *"embodied energy"* | Functional |
| **OAD-M3-02** | OAD shall compute carbon intensity for design materials. | §7.2 M3: *"carbon intensity"* | Functional |
| **OAD-M3-03** | OAD shall compute recyclability and biodegradability for design materials. | §7.2 M3: *"recyclability / biodegradability"* | Functional |
| **OAD-M3-04** | OAD shall compute toxicity profiles for design materials. | §7.2 M3: *"toxicity profile"* | Functional |
| **OAD-M3-05** | OAD shall evaluate regional material availability. | §7.2 M3: *"regional material availability"* | Functional |
| **OAD-M3-06** | OAD shall evaluate extraction and water-use implications for design materials. | §7.2 M3: *"extraction and water-use implications"* | Functional |
| **OAD-M3-07** | OAD shall evaluate suitability of design materials to local ecosystems. | §7.2 M3: *"suitability to local ecosystems"* | Functional |
| **OAD-M3-08** | OAD shall suggest lower-impact material substitution alternatives when high-impact materials are detected. | §7.2 M3: *"material substitution pathways"*; Example: *"OAD recommends shifting to bamboo composite"* | Functional |
| **OAD-M3-09** | OAD shall maintain a material database with per-material ecological coefficient data. | §M3 code: `MATERIAL_DB` structure | Functional |
| **OAD-M3-10** | OAD shall extract a bill of materials (material → quantity) from the design. | §M3 code: `extract_bill_of_materials` — *"parse CAD/geometry data to compute a proper bill of materials"* | Functional |
| **OAD-M3-11** | OAD shall flag materials present in the BOM that are missing from the material database and require review before passing assessment. | §M3 code: `missing_materials` list; `passed = ... and (len(missing) == 0)` | Functional |
| **OAD-M3-12** | OAD shall compute ecological indices as mass-weighted aggregations across the BOM, not simple per-material values. | §M3 code: `total_toxicity_mass / total_mass` pattern | Functional |
| **OAD-M3-13** | OAD shall normalize raw ecological values using sector-specific reference ranges. | §M3 code: `normalize()`; Math: $\text{norm}(X) = \frac{X - X_{\min}}{X_{\max} - X_{\min}}$ clamped to [0,1] | Functional |
| **OAD-M3-14** | OAD shall compute an aggregate ecological score as a weighted combination of normalized ecological dimensions. | §M3 code: `eco_score` formula; Math: $\text{eco score} = w_E E_n + w_C C_n + ...$ | Functional |
| **OAD-M3-15** | The ecological score weights shall be policy-configurable. | §M3 code: `w_energy`, `w_carbon`, etc.; Math: $w_E + w_C + ... = 1$ | Constraint |
| **OAD-M3-16** | OAD shall apply a pass/fail gate: designs exceeding the ecological threshold shall not pass assessment. | §M3 code: `passed = eco_score <= eco_threshold`; Math: $\tau_{\text{eco}}$ | Constraint |
| **OAD-M3-17** | The ecological pass/fail threshold shall be configurable per sector. | §M3: *"per sector"*; code: `eco_threshold: float = 0.5` | Constraint |
| **OAD-M3-18** | Ecological coefficients must be dynamically recalibratable based on FRS operational feedback when real-world conditions diverge from initial assumptions. | §7.2 M3: *"these coefficients are not static. Operational feedback from FRS can recalibrate them over time"* | Functional / Interface |
| **OAD-M3-19** | OAD shall accept FRS operational feedback to adjust ecological coefficients before scoring. | §M3 code: `apply_frs_eco_adjustments` — `water_stress_multiplier`, `land_sensitivity_multiplier`, `scarcity_pressure_multiplier` | Functional / Interface |
| **OAD-M3-20** | OAD shall produce material and ecological assessment outputs for each design version. | §M3 Outputs section | Functional |
| **OAD-M3-21** | The repairability metric used in ecological scoring shall be provisional and later refined by the Lifecycle & Maintainability module. | §M3: *"Later, when Module 4 is applied, repairability_norm is recalculated"* | Interface |

---

### Module 4: Lifecycle & Maintainability Modeling

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M4-01** | OAD shall predict expected wear patterns for designs. | §7.2 M4: *"expected wear patterns"* | Functional |
| **OAD-M4-02** | OAD shall compute mean time between failures (MTBF) for designs. | §7.2 M4: *"mean time between failures (MTBF)"* | Functional |
| **OAD-M4-03** | OAD shall determine required inspection intervals for designs. | §7.2 M4: *"required inspection intervals"* | Functional |
| **OAD-M4-04** | OAD shall evaluate module replaceability for designs. | §7.2 M4: *"module replaceability"* | Functional |
| **OAD-M4-05** | OAD shall evaluate disassembly and repair difficulty for designs. | §7.2 M4: *"disassembly and repair difficulty"* | Functional |
| **OAD-M4-06** | OAD shall model routine maintenance steps for designs. | §7.2 M4: *"lubrication, cleaning, or recalibration steps"* | Functional |
| **OAD-M4-07** | OAD shall model cradle-to-cradle reuse pathways for designs. | §7.2 M4: *"cradle-to-cradle reuse pathways"* | Functional |
| **OAD-M4-08** | OAD shall make future maintenance labor explicit and computable. | §7.2 M4: *"The goal is to make future maintenance labor explicit and computable"* | Functional |
| **OAD-M4-09** | OAD shall estimate mean time to failure (MTTF) for designs, accounting for environmental stress factors and material robustness. | §M4 code: `estimate_mttf_hours` | Functional |
| **OAD-M4-10** | OAD shall model expected lifespan as bounded by both design target and reliability (MTTF). | §M4 code: `expected_lifespan_hours = min(raw_lifespan_hours, mttf_hours * 1.5)` | Functional |
| **OAD-M4-11** | OAD shall compute total maintenance labor over the design's expected lifespan. | §M4 code: `estimate_maintenance_labor`; Math: $N_{\text{events}} \times h_{\text{event}}$ | Functional |
| **OAD-M4-12** | OAD shall compute a repairability index for designs, where higher indicates easier/less labor-intensive maintenance. | §M4 code: `repairability_index = 1.0 / (1.0 + avg_labor_per_event / 4.0)`; Math: $R_{\text{rep}}$ | Functional |
| **OAD-M4-13** | OAD shall estimate downtime fraction over the design's expected lifespan. | §M4 code: `downtime_fraction = min(0.3, maintenance_events_expected * 0.002)` | Functional |
| **OAD-M4-14** | OAD shall compute a lifecycle burden index as a weighted combination of normalized maintenance labor and downtime. | §M4 code: `lifecycle_burden_index = 0.6 * labor_norm + 0.4 * downtime_norm`; Math: $B_{\text{life}}$ | Functional |
| **OAD-M4-15** | OAD shall accept usage assumptions as inputs to lifecycle modeling. | §M4 code: `get_usage_assumptions`; Inputs section | Functional |
| **OAD-M4-16** | OAD shall use ecological assessment data (recyclability, toxicity) as inputs to estimate material robustness for reliability modeling. | §M4 code: `material_factor = 0.5 * recyclability_norm + 0.5 * (1.0 - toxicity_norm)` | Functional |
| **OAD-M4-17** | OAD shall accept empirical data from similar designs or prior deployments as optional input to improve lifecycle estimates. | §M4 Inputs: *"Optional empirical data from similar designs or prior deployments"* | Functional |
| **OAD-M4-18** | Module 4 shall be the authoritative source of repairability and maintenance metrics, superseding provisional estimates from Module 3. | §M4 Role: *"Module 4 is the authoritative source of repairability and maintenance metrics"* | Constraint |
| **OAD-M4-19** | OAD shall produce a lifecycle model output including expected lifespan, maintenance expectations, failure modes, and lifecycle burden index. | §M4 `LifecycleModel` dataclass; Outputs section | Functional |
| **OAD-M4-20** | OAD shall contribute lifecycle-derived values to the valuation profile consumed by COS and ITC. | §M4 code: `build_valuation_profile_from_oad`; *"These outputs later populate the OADValuationProfile"* | Interface |
| **OAD-M4-21** | Lifecycle models must be continuously recalibrated using FRS operational performance data when real-world conditions diverge from modeled expectations. | §7.2 M4: *"These models are continuously updated. Operational performance data from FRS recalibrates durability assumptions, maintenance intervals, and failure probabilities"* | Functional / Interface |
| **OAD-M4-22** | FRS shall be able to benchmark real-world performance against Module 4 design expectations. | §M4 Role: *"FRS — benchmarking real-world performance against design expectations"* | Interface |

---

### Module 5: Feasibility & Constraint Simulation

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M5-01** | OAD shall perform structural stress, load, and fatigue simulation for designs. | §7.2 M5: *"structural stress, load, and fatigue"* | Functional |
| **OAD-M5-02** | OAD shall perform fluid or airflow dynamics simulation for designs. | §7.2 M5: *"fluid or airflow dynamics"* | Functional |
| **OAD-M5-03** | OAD shall perform environmental exposure simulation (temperature, humidity, chemical) for designs. | §7.2 M5: *"temperature, humidity, or chemical exposure"* | Functional |
| **OAD-M5-04** | OAD shall evaluate manufacturability limits for designs. | §7.2 M5: *"manufacturability limits"* | Functional |
| **OAD-M5-05** | OAD shall model catastrophic failure modes for designs. | §7.2 M5: *"catastrophic failure modes"* | Functional |
| **OAD-M5-06** | OAD shall evaluate maintenance feasibility for designs. | §7.2 M5: *"maintenance feasibility"* | Functional |
| **OAD-M5-07** | OAD shall evaluate environmental boundary conditions for designs. | §7.2 M5: *"environmental boundary conditions"* | Functional |
| **OAD-M5-08** | OAD shall define and run multiple simulation scenarios per design covering normal, peak, and extreme conditions. | §M5 code: `build_simulation_scenarios` — three scenarios with escalating `load_factor` and `env_factor` | Functional |
| **OAD-M5-09** | OAD shall compute safety margins from simulation results. | §M5 code: `compute_safety_and_feasibility` — `yield_factor = 1.0 / stress_ratio`; Math: $\text{yield factor}_s = \sigma_y / \sigma_{\max}(s)$ | Functional |
| **OAD-M5-10** | OAD shall compute a per-scenario feasibility score based on safety thresholds for stress, deflection, and flow/pressure performance. | §M5 code: `compute_safety_and_feasibility` — tiered scoring by stress ratio, deflection, flow/pressure | Functional |
| **OAD-M5-11** | OAD shall compute an aggregate feasibility score as the mean of per-scenario feasibility scores. | §M5 code: `feasibility_score = sum / len`; Math: $F = \frac{1}{n} \sum f_s$ | Functional |
| **OAD-M5-12** | OAD shall detect and record failure modes when simulation results exceed safety thresholds. | §M5 code: `if stress_ratio > 1.0: failure_modes.append(...)` | Functional |
| **OAD-M5-13** | OAD shall flag manufacturability constraints based on design parameters. | §M5 code: `manufacturability_flags` — checks for 5-axis machining, tolerance thresholds | Functional |
| **OAD-M5-14** | OAD shall accept environmental conditions as inputs to simulation scenarios. | §M5 Inputs: *"Environmental conditions (temperature, humidity, wind, fluids, corrosion, etc.)"* | Functional |
| **OAD-M5-15** | OAD shall accept manufacturing constraints as inputs to simulation. | §M5 Inputs: *"Manufacturing constraints (tooling envelopes, tolerances, processes)"* | Functional |
| **OAD-M5-16** | OAD shall produce a simulation result containing per-scenario indicators, aggregate feasibility score, safety margins, manufacturability flags, and detected failure modes. | §M5 Outputs; `SimulationResult` dataclass | Functional |
| **OAD-M5-17** | Designs must pass feasibility thresholds before proceeding to labor decomposition and certification. Designs that violate safety thresholds in any scenario shall be flagged with explicit failure modes and routed back for redesign. | §7.2 M5: *"Designs must pass feasibility thresholds before proceeding"*; §M5 Math: *"If any scenario violates safety thresholds... the design is flagged... and routed back for redesign"* | Constraint |
| **OAD-M5-18** | Feasibility thresholds must be revisable when ecological thresholds or operational constraints evolve (via CDS or FRS). | §7.2 M5: *"Feasibility limits are not static; they can be tightened or revised as ecological thresholds or operational constraints evolve via CDS or FRS"* | Functional / Interface |
| **OAD-M5-19** | OAD shall provide feasibility outputs to COS for deployment risk assessment. | §M5 Role: *"inform COS about deployment constraints and risk"* | Interface |
| **OAD-M5-20** | OAD shall provide feasibility outputs to ITC and FRS as confidence context for access valuation and performance monitoring. | §M5 Role: *"provide ITC and FRS with confidence context"* | Interface |

---

### Module 6: Skill & Labor-Step Decomposition Module

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M6-01** | OAD shall produce a full task decomposition for designs (enumerated steps). | §7.2 M6: *"a full task decomposition"* | Functional |
| **OAD-M6-02** | OAD shall estimate hours per task for each decomposed step. | §7.2 M6: *"estimated hours per task"* | Functional |
| **OAD-M6-03** | OAD shall assign skill tier requirements to each decomposed step. | §7.2 M6: *"skill tier requirements"* | Functional |
| **OAD-M6-04** | OAD shall produce sequencing logic and dependency graphs for decomposed tasks. | §7.2 M6: *"sequencing logic and dependency graph"* | Functional |
| **OAD-M6-05** | OAD shall specify required tools and equipment for each decomposed step. | §7.2 M6: *"required tools and equipment"* | Functional |
| **OAD-M6-06** | OAD shall include ergonomic and safety notes for decomposed tasks. | §7.2 M6: *"ergonomic and safety notes"* | Functional |
| **OAD-M6-07** | OAD shall produce a maintainability labor profile linked to Module 4 lifecycle models. | §7.2 M6: *"maintainability labor profile (linked to Module 4)"* | Functional |
| **OAD-M6-08** | OAD shall output labor coefficients consumable by ITC for access-value calculation. | §7.2 M6: *"allows ITC to compute fair access values based on real labor effort"*; Narrative: *"Labor coefficients → fed directly into ITC valuation"* | Interface |
| **OAD-M6-09** | OAD shall output skill-matching requirements consumable by COS for cooperative formation and work scheduling. | §7.2 M6: *"allows COS to schedule work, form cooperatives, and resolve bottlenecks"*; Narrative: *"Skill-matching requirements → fed to COS"* | Interface |
| **OAD-M6-10** | Labor-step models must be revisable when COS throughput data or FRS maintenance logs indicate deviation from estimates. | §7.2 M6: *"Labor-step models are revised when reality deviates from estimates"* | Functional / Interface |
| **OAD-M6-11** | OAD shall maintain a process/step template library with standard time estimates, skill tiers, tool requirements, ergonomics flags, and safety notes for common task types. | §M6 code: `PROCESS_LIBRARY` | Functional |
| **OAD-M6-12** | OAD shall allow design-specific process plans to override template defaults (time multipliers, skill overrides, custom tools). | §M6 code: `time_multiplier`, `skill_override` in process plan; template fallback logic | Functional |
| **OAD-M6-13** | OAD shall flag production steps that have no matching template in the process library and require manual review. | §M6 code: `if tmpl is None: ... safety_notes: "Unspecified process; review required."` | Functional |
| **OAD-M6-14** | OAD shall compute total maintenance hours over life from the lifecycle model (maintenance interval × expected lifespan ÷ interval duration × labor per event). | §M6 code: `build_maintenance_steps_and_totals` — `num_events * per_event_hours`; Math: $H_{\text{maint}}$ | Functional |
| **OAD-M6-15** | OAD shall aggregate labor hours by skill tier (`low`, `medium`, `high`, `expert`) across all production and maintenance steps. | §M6 code: `aggregate_hours_by_skill`; Math: $H_k$ | Functional |
| **OAD-M6-16** | OAD shall produce ergonomics flags as a deduplicated union across all labor steps. | §M6 code: `ergonomics_union = sorted(list({flag for step... for flag in step.ergonomics_flags}))` | Functional |
| **OAD-M6-17** | OAD shall produce a `LaborProfile` containing: production steps, maintenance steps, total production hours, total maintenance hours over life, hours by skill tier, ergonomics flags, and risk notes. | §M6 code: `build_labor_profile`; `LaborProfile` dataclass | Functional |
| **OAD-M6-18** | OAD shall accept an optional `LifecycleModel` from Module 4 as input; if absent, maintenance steps and totals shall default to zero. | §M6 code: `lifecycle: Optional[LifecycleModel]`; `if lifecycle is None: return [], 0.0` | Functional / Interface |
| **OAD-M6-19** | OAD shall compute total lifetime labor as the sum of production hours and maintenance hours over life ($H_{\text{total}} = H_{\text{prod}} + H_{\text{maint}}$). | §M6 Math: $H_{\text{total}}$ | Functional |
| **OAD-M6-20** | OAD shall accept usage assumptions (hours/day, days/year) to convert maintenance interval days into maintenance interval hours for accurate event counting. | §M6 code: `interval_hours = lifecycle.maintenance_interval_days * usage["hours_per_day"]` | Functional |

---

### Module 7: Systems Integration & Architectural Coordination

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M7-01** | OAD shall check interface compatibility of designs with existing node infrastructure. | §7.2 M7: *"interface compatibility"* | Functional |
| **OAD-M7-02** | OAD shall evaluate resource flow compatibility (water, power, waste, heat) for designs. | §7.2 M7: *"resource flows (water, power, waste, heat)"* | Functional |
| **OAD-M7-03** | OAD shall evaluate spatial and architectural constraints for designs. | §7.2 M7: *"spatial and architectural constraints"* | Functional |
| **OAD-M7-04** | OAD shall check safety clearances and access pathways for designs. | §7.2 M7: *"safety clearances and access pathways"* | Functional |
| **OAD-M7-05** | OAD shall check interoperability of designs with other OAD-certified modules. | §7.2 M7: *"interoperability with other OAD-certified modules"* | Functional |
| **OAD-M7-06** | OAD shall identify emergent circularity opportunities across systems. | §7.2 M7: *"emergent circularity opportunities across systems"* | Functional |
| **OAD-M7-07** | OAD shall evaluate power compatibility with node infrastructure. | Code: `check_interface_compatibility` — voltage matching logic | Functional |
| **OAD-M7-08** | OAD shall evaluate waste and output compatibility with node processing capabilities. | Code: `NODE_SYSTEM_REGISTRY["waste"]` — composting, biogas, hazardous handling fields | Functional |
| **OAD-M7-09** | OAD shall prevent locally optimal designs from becoming systemically incompatible, brittle, or siloed. | §7.2 M7: *"This module prevents locally optimal designs from becoming systemically incompatible, brittle, or siloed"* | Functional |
| **OAD-M7-10** | OAD shall compute an integration score that penalizes detected conflicts and rewards circular loop opportunities. | Code: `compute_integration_score`; Math: $I = \text{clamp}(1 - \alpha C + \beta L)$ | Functional |
| **OAD-M7-11** | The integration score penalty weight per conflict and reward weight per circular loop shall be configurable. | Math: $\alpha$, $\beta$ parameters | Constraint |
| **OAD-M7-12** | OAD shall accept node-specific infrastructure descriptors as input, including power, water, waste, spatial, tooling, and interface data. | Inputs section: *"Node-specific infrastructure descriptors"* list | Functional |
| **OAD-M7-13** | OAD shall produce an integration check output containing compatible systems, conflicts, circular loops, and integration score. | Outputs section; `IntegrationCheck` dataclass | Functional |
| **OAD-M7-14** | Integration check outputs shall be provided to COS to inform deployment planning. | Purpose: *"For COS, it prevents scheduling work that will fail at install time"*; Outputs: *"COS deployment planning"* | Interface |
| **OAD-M7-15** | Integration check outputs shall be provided to downstream optimization to inform optimization priorities. | Outputs: *"downstream optimization priorities (Module 8)"* | Interface |
| **OAD-M7-16** | Integration check results shall be consumed by certification as a prerequisite check. | Outputs: *"final certification (Module 9)"* | Interface |
| **OAD-M7-17** | Integration check outputs shall be mapped to FRS telemetry for long-term operational tracking. | Outputs: *"long-term FRS telemetry mapping"* | Interface |
| **OAD-M7-18** | OAD shall surface integration conflicts to prevent ITC from mis-valuing designs that impose hidden integration penalties or retrofit labor. | Purpose: *"For ITC, it prevents incorrect valuation of designs that quietly impose integration penalties or hidden retrofit labor"* | Interface |

---

### Module 8: Optimization & Efficiency Engine

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M8-01** | OAD shall support optimization of material reduction for designs. | §7.2 M8: *"material reduction"* | Functional |
| **OAD-M8-02** | OAD shall support optimization of structural strength and resilience for designs. | §7.2 M8: *"structural strength and resilience"* | Functional |
| **OAD-M8-03** | OAD shall support optimization of energy efficiency for designs. | §7.2 M8: *"energy efficiency"* | Functional |
| **OAD-M8-04** | OAD shall support optimization of reduced ecological footprint for designs. | §7.2 M8: *"reduced ecological footprint"* | Functional |
| **OAD-M8-05** | OAD shall support optimization of easier manufacturability for designs. | §7.2 M8: *"easier manufacturability"* | Functional |
| **OAD-M8-06** | OAD shall support optimization of simplified maintenance for designs. | §7.2 M8: *"simplified maintenance"* | Functional |
| **OAD-M8-07** | OAD shall support optimization of modularity, repairability, and recyclability for designs. | §7.2 M8: *"modularity, repairability, and recyclability"* | Functional |
| **OAD-M8-08** | Human contributors must be able to guide optimization goals when trade-offs involve values or context-sensitive priorities. | §7.2 M8: *"Human contributors can guide optimization goals when trade-offs involve values or context-sensitive priorities"* | Functional |
| **OAD-M8-09** | Optimization targets must be revisable based on FRS feedback. | Narrative: *"FRS operational data... feeds back into... optimization priorities (Module 8)"* | Functional / Interface |
| **OAD-M8-10** | OAD shall accept ecological, lifecycle, labor, feasibility, integration, and material intensity assessments as inputs to the optimization engine. | Inputs section (full list) | Interface |
| **OAD-M8-11** | OAD shall extract and normalize disparate evaluation metrics into a unified optimization vector. | Code: `extract_optimization_metrics` | Functional |
| **OAD-M8-12** | OAD shall compute a scalar optimization objective from a weighted combination of ecological, material, labor, lifecycle, feasibility, and integration dimensions. | Code: `compute_objective`; Math: $J(\mathbf{x}) = w_E E + w_M M + w_{Lp} L_p + w_{Lm} L_m + w_B B - w_F F - w_I I$ | Functional |
| **OAD-M8-13** | Optimization weights shall be configurable, balancing ecological and labor costs against feasibility and integration benefits. | Code: `DEFAULT_OPTIMIZATION_WEIGHTS`; Math sketch | Constraint |
| **OAD-M8-14** | The optimization mutation rate shall be configurable. | Code: `mutation_rate: float = 0.1` | Constraint |
| **OAD-M8-15** | The number of optimization iterations shall be configurable. | Code: `iterations: int = 50` | Constraint |
| **OAD-M8-16** | Optimization shall operate only within the feasible design space defined by earlier safety, ecological, and integration constraint checks. It shall not override those limits. | Role: *"Module 8 operates only within the feasible design space defined by earlier constraint checks (Modules 5 and 7). It does not override safety, ecological, or integration limits"* | Constraint |
| **OAD-M8-17** | OAD shall re-run upstream evaluators on trial design variants during the optimization loop to assess the impact of parameter changes. | Code: `simulate_eco`, `simulate_lifecycle`, `simulate_labor`, `simulate_feasibility`, `simulate_integration` calls within the loop | Functional |
| **OAD-M8-18** | OAD shall produce a new design version linked to the base version as the output of the optimization pass. | Code: `optimized_version` creation — `parent_version_id=base_version.id`, `status="optimized"` | Functional |
| **OAD-M8-19** | OAD shall produce an optimization result containing metrics before and after optimization to show the improvement delta. | Outputs; `OptimizationResult` dataclass; Code: `metrics_before`, `metrics_after` | Functional |
| **OAD-M8-20** | Optimized designs shall be provided to COS with updated labor and material requirements. | Role: *"feeds improved versions directly back into COS (reduced labor & material requirements)"* | Interface |
| **OAD-M8-21** | Optimized designs shall be provided to ITC with updated access cost and long-term burden metrics. | Role: *"feeds improved versions directly back into ITC (lower access cost & long-term burden)"* | Interface |
| **OAD-M8-22** | Optimization results shall be forwarded to certification as preferred candidates for final certification. | Role: *"Module 9 Certification (final gate)"*; Outputs: *"Preferred candidates for Module 9 Certification"* | Interface |
| **OAD-M8-23** | Optimization results shall be forwarded to the repository for global propagation across the federation. | Role: *"Module 10 Repository (global propagation)"* | Interface |

---

### Module 9: Validation, Certification & Release Manager

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M9-01** | OAD shall verify ecological compliance of designs before certification. | §7.2 M9: *"ecological compliance (based on Material & Ecological Coefficients)"* | Functional |
| **OAD-M9-02** | OAD shall verify safety performance and failure tolerance before certification. | §7.2 M9: *"safety performance and failure tolerance"* | Functional |
| **OAD-M9-03** | OAD shall verify manufacturability under COS conditions before certification. | §7.2 M9: *"manufacturability under COS conditions"* | Functional |
| **OAD-M9-04** | OAD shall verify systems-integration compliance before certification. | §7.2 M9: *"interoperability approval (Module 7)"* | Functional |
| **OAD-M9-05** | OAD shall verify lifecycle and maintainability sign-off before certification. | §7.2 M9: *"lifecycle and maintainability sign-off (Module 4)"* | Functional |
| **OAD-M9-06** | OAD shall verify completeness and consistency of labor-step decomposition before certification. | §7.2 M9: *"completeness and consistency of labor-step decomposition (Module 6)"* | Functional |
| **OAD-M9-07** | OAD shall perform an ecology check: pass if ecological score is within the configured threshold. | Code: `check_ecology` — `eco.eco_score <= max_eco_score` | Functional |
| **OAD-M9-08** | OAD shall perform a safety and feasibility check: pass if feasibility score and safety margins meet minima, and no failure modes are present. | Code: `check_safety_and_feasibility` — `feas_ok and safety_ok and not sim.failure_modes` | Functional |
| **OAD-M9-09** | OAD shall perform a lifecycle check: pass if expected lifetime meets minimum and lifecycle burden is within maximum. | Code: `check_lifecycle` — `life_ok and burden_ok` | Functional |
| **OAD-M9-10** | OAD shall perform a labor and ergonomics check: pass if production hours are within maximum and ergonomics flags are within the allowed set. | Code: `check_labor_ergonomics` — `hours_ok and ergonomics_ok` | Functional |
| **OAD-M9-11** | OAD shall perform an integration check: pass if integration score meets minimum and no integration conflicts are present. | Code: `check_integration` — `integration_score >= min and not conflicts` | Functional |
| **OAD-M9-12** | OAD shall aggregate evaluation outputs from all upstream modules to make the certification decision. | Role: *"aggregates evaluation outputs from Modules 3–8"* | Functional |
| **OAD-M9-13** | OAD shall accept node/federation certification policy (thresholds, sector norms, safety minima) as input to gate certification decisions. | Inputs: *"Node/federation certification policy"* | Functional |
| **OAD-M9-14** | Certification thresholds shall be configurable per sector and per node/federation. | Text: *"certification thresholds are sector-specific and policy-defined at the node or federation level"* | Constraint |
| **OAD-M9-15** | Each certification dimension check shall produce a risk score in addition to pass/fail. | Code: each `check_*` returns `Tuple[bool, str, float]` where float is `risk_score` | Functional |
| **OAD-M9-16** | OAD shall compute an overall risk score from the per-dimension risk scores. | Math: $R_{\text{overall}} = \frac{1}{5}(r_E + r_S + r_L + r_{Lab} + r_I)$ | Functional |
| **OAD-M9-17** | Certification requires all dimension checks to pass AND overall risk to be below a configured threshold. | Math: `certify = True iff all_passed and R_overall <= τ_R`; Text: *"Even if a design squeaks by on all individual checks... Module 9 can still refuse certification"* | Constraint |
| **OAD-M9-18** | Only designs that pass all certification checks shall be released as canonical OAD versions. | §7.2 M9: *"Only designs that pass certification are released as canonical OAD versions"* | Constraint |
| **OAD-M9-19** | Certification status shall represent a finite set of states including active certification and revocation. | `CertificationRecord.status` Literal; Code: status assignment logic | Constraint |
| **OAD-M9-20** | Designs that fail certification shall be routed back for revision. | Code: `version.status = "under_review"`; Role: *"routes it back for revision"* | Functional |
| **OAD-M9-21** | Certification status must be revocable or updatable when FRS data indicates divergence between modeled and real-world performance. | §7.2 M9: *"Certification status can be revoked or updated if later FRS data indicates divergence"* | Functional / Interface |
| **OAD-M9-22** | Each certified release shall include full traceability: design history, simulation results, lifecycle assumptions, and governance metadata. | §7.2 M9: *"Each certified release includes full traceability: design history, simulation results, lifecycle assumptions, and governance metadata"* | Functional |
| **OAD-M9-23** | Certification records shall log both passed and failed criteria. | §oad-02: `CertificationRecord.criteria_passed`, `criteria_failed` | Functional |
| **OAD-M9-24** | Certification records shall identify the certifying parties. | §oad-02: `CertificationRecord.certified_by` | Functional |
| **OAD-M9-25** | Each certification shall produce a retrievable documentation bundle containing the full traceability package. | Code: `generate_documentation_bundle(version.id)` | Functional |
| **OAD-M9-26** | OAD shall notify COS when a design is certified and production can begin. | §7.2 M9 Example: *"COS is notified that production can begin"* | Interface |
| **OAD-M9-27** | OAD shall pass certified artifacts and evaluation outputs to Module 10 for repository indexing. | "How Module 9 Feeds... Module 10" section (full list) | Interface |

---

### Module 10: Knowledge Commons & Reuse Repository

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **OAD-M10-01** | OAD shall store all certified designs as open and remixable artifacts. | §7.2 M10: *"all designs remain open and remixable"* | Functional |
| **OAD-M10-02** | OAD shall preserve metadata, simulations, and lifecycle records alongside designs. | §7.2 M10: *"metadata, simulations, and lifecycle records are preserved"* | Functional |
| **OAD-M10-03** | OAD shall document adaptations across climates and resource conditions. | §7.2 M10: *"adaptations across climates and resource conditions are documented"* | Functional |
| **OAD-M10-04** | OAD shall retain failed designs and lessons learned, not just successful designs. | §7.2 M10: *"failed designs and lessons learned are retained"* | Functional |
| **OAD-M10-05** | Only certified design versions may be published to the repository. | Code: `assert certification.status == "certified", "only certified versions may enter the commons"` | Constraint |
| **OAD-M10-06** | OAD shall create an index record for each published design, containing version reference, tags, climate, sector, reuse count, and variant relationships. | `RepoEntry` dataclass; `publish_to_repository` | Functional |
| **OAD-M10-07** | Repository index records shall reference canonical records stored elsewhere; they shall not duplicate full certification, ecological, lifecycle, or labor data. | Text: *"RepoEntry is an index, not a data warehouse. It points to canonical records stored elsewhere"* | Constraint |
| **OAD-M10-08** | Repository entries shall be searchable by climate, sector, and tags. | Role: *"globally searchable"*; `RepoEntry.climates`, `sectors`, `tags` | Functional |
| **OAD-M10-09** | OAD shall track cross-node adoption of designs. | §7.2 M10: *"cross-node adoption"* (overview table) | Functional |
| **OAD-M10-10** | OAD shall track reuse metrics per design version: reuse count, climate diversity, sector diversity, and last deployed timestamp. | `ReuseMetrics` dataclass | Functional |
| **OAD-M10-11** | OAD shall register design deployments from COS, updating reuse count and expanding climate/sector coverage when new contexts are encountered. | Code: `register_design_deployment` | Interface |
| **OAD-M10-12** | OAD shall track variant lineage relationships to represent evolutionary adaptation and optimization chains. | Code: `register_variant_relationship` | Functional |
| **OAD-M10-13** | OAD shall register operational feedback from FRS per design version, including uptime, maintenance hours, failure modes, and user satisfaction. | Code: `register_operational_feedback`; `OperationalFeedback` dataclass | Interface |
| **OAD-M10-14** | Operational feedback from FRS shall be routed back to Module 3 (material/scarcity adjustment), Module 4 (lifecycle comparison), Module 6 (maintenance recalibration), and Module 8 (next-generation optimization). | Text after `register_operational_feedback`: *"This evidence is routed back to..."* list | Interface |
| **OAD-M10-15** | OAD shall compute a commons utility index per design version as a weighted combination of reuse count, climate diversity, and sector diversity. | Math: $U_v = \alpha R_v + \beta C_v + \gamma S_v$ | Functional |
| **OAD-M10-16** | Commons utility weights shall be configurable. | Math: $\alpha, \beta, \gamma > 0$ | Constraint |
| **OAD-M10-17** | OAD shall maintain consistency between cached reuse fields in index records and the authoritative reuse metrics. | Text: *"Any cached fields in RepoEntry must be consistent with them"* | Functional |
| **OAD-M10-18** | OAD shall accept certified design artifacts and operational data as inputs. | Inputs section (full list) | Interface |
| **OAD-M10-19** | OAD shall produce search-weighting and prioritization signals derived from reuse metrics and operational feedback. | Outputs: *"Search-weighting and prioritization signals for..."* list | Interface |
| **OAD-M10-20** | Successful design patterns shall propagate rapidly across the federation via the commons. | §7.2 M10: *"successful patterns propagate rapidly"* | Non-Functional |
| **OAD-M10-21** | COS shall be able to query the repository to select climate-appropriate, sector-certified designs for production planning. | "Relationship to COS" section | Interface |
| **OAD-M10-22** | ITC shall be able to use repository entries as stable references for access-value computation and labor coefficient convergence. | "Relationship to ITC" section | Interface |
