# COS requirements

## Architecture

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-ARCH-01** | The system shall accept certified design packages from OAD as upstream input to production planning. | §7.4 Overview: *"COS converts certified OAD designs into real production cycles"* | Functional / Interface |
| **COS-ARCH-02** | The system shall produce production facts and constraint data for ITC to compute access-values. | §7.4 Overview: *"production facts and constraints sent to ITC, where access-values are computed without prices"* | Functional / Interface |
| **COS-ARCH-03** | The system shall accept democratic priorities, policy bounds, and direction from CDS as upstream input. | §7.4 Overview (diagram description): *"CDS, which defines democratic needs, policy bounds, and priorities"* | Functional / Interface |
| **COS-ARCH-04** | The system shall accept real-world ecological, safety, and performance signals from FRS as upstream input. | §7.4 Overview (diagram description): *"FRS, which contributes real-world ecological, safety, and performance signals"* | Functional / Interface |
| **COS-ARCH-05** | The system shall accept historical throughput and bottleneck data from prior production cycles as upstream input. | §7.4 Overview (diagram description): *"Prior COS cycles, which provide historical throughput and bottleneck data"* | Functional / Interface |
| **COS-ARCH-06** | The system shall make the physical state of production transparent and computable, replacing price signals with direct information about capacity, scarcity, and effort. | §7.4 Overview: *"it makes the physical state of production transparent and computable, replacing opaque price signals with direct cybernetic information about capacity, scarcity, and effort"* | Non-Functional |
| **COS-ARCH-07** | The system shall integrate real-time ecological and social feedback into operational workflows (via FRS). | §7.4 Overview: *"real-time integration with ecological and social feedback (via FRS)"* | Functional / Interface |
| **COS-ARCH-08** | The system shall return transparent operational evidence to CDS and FRS for democratic oversight and ecological monitoring. | §7.4 Overview (diagram description): *"transparent operational evidence returned to CDS and FRS for democratic oversight and ecological monitoring"* | Functional / Interface |
| **COS-ARCH-09** | The system shall route finished goods to access points, shared-use pools, and distribution nodes. | §7.4 Overview (diagram description): *"physical routing of finished goods into Access Centers, shared-use pools, and distribution nodes"* | Functional / Interface |
| **COS-ARCH-10** | The system shall coordinate production without managerial hierarchy or market-based allocation. | §7.4 Overview: *"COS replaces the firm, the manager, the wage relation, linear supply chains, and market allocation"*; *"operates not as an isolated firm or silo, but as a node in a living metabolic network"* | Constraint |
| **COS-ARCH-11** | Labor participation must be voluntary and self-selected, not coerced or assigned by command. | §7.4 Overview: *"self-selected labor participation"*; *"democratic work breakdown"* | Constraint |
| **COS-ARCH-12** | Material flows must be fully transparent and traceable. | §7.4 Overview: *"transparent material flows"* | Non-Functional |
| **COS-ARCH-13** | The system shall maintain continuous cybernetic feedback loops between all COS modules to adapt workflows in response to real conditions. | §7.4 Overview (diagram description): *"Dotted arrows represent feedback loops—cybernetic signals that continuously adjust planning, labor allocation, design assumptions, valuation inputs, and ecological constraints in response to real conditions"* | Non-Functional |
| **COS-ARCH-14** | The system shall coordinate cooperatively across federated nodes, not only within a single node. | §7.4 Overview: *"COS is the federation's production nervous system, ensuring that every cooperative... operates... as a node in a living metabolic network"* | Functional / Interface |
| **COS-ARCH-15** | The COS pipeline shall accept node-local context (tooling, workspaces, local modifiers) as a first-class input, enabling local adaptation of all modules. | Code: `node_context` parameter flows into M1 and M6; plain text: *"COS determines how it is actually built under real constraints"* | Functional / Interface |
| **COS-ARCH-16** | The COS pipeline shall produce a unified trace containing production, distribution, and valuation data, suitable for consumption by ITC and FRS as a complete record. | Orchestration docstring: *"Output: A complete production, distribution, and valuation trace suitable for ITC access computation and FRS system learning."* | Functional / Interface |
| **COS-ARCH-17** | All inter-subsystem signals (to ITC, FRS, OAD) shall be emitted inline during pipeline execution, not as deferred post-processing. | Code structure: `update_itc_*`, `update_frs_*`, `send_*_signals_to_*` calls are interleaved with execution, not batched at the end. | Non-Functional |
| **COS-ARCH-18** | The system shall produce tamper-evident operational records for full cybernetic traceability. | §7.4 M9: *"Maintain a tamper-evident operational history of labor, materials, throughput, failures, and distribution"* | Non-Functional |
| **COS-ARCH-19** | When internal procurement is not feasible, the system may initiate temporary external sourcing, which must be transparently logged and treated as a transitional condition. | Narrative M3: *"COS may initiate temporary external cooperative sourcing, logged transparently and treated as a transitional condition—not a hidden supply chain"* | Functional / Constraint |
| **COS-ARCH-20** | COS must not redefine OAD or ITC types to avoid schema drift; it must consume their canonical types directly. | §7.4 Architecture Code: *"Do NOT redefine those types here (to avoid schema drift)"* | Constraint |
| **COS-ARCH-21** | All COS modules must use shared canonical enums for skill tiers, task status, material flow sources, and access modes. | §7.4 Architecture Code: `SkillTier`, `TaskStatus`, `MaterialFlowSource`, `AccessMode` defined as shared types | Non-Functional |

---

## Modules

### Module 1: Production Planning & Work Breakdown

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M1-01** | The system shall decompose certified OAD designs into a structured production plan of discrete labor steps. | §7.4 M1: *"decomposed into discrete labor steps"*; *"translating OAD's certified design package into a full Work Breakdown Structure (WBS)"* | Functional |
| **COS-M1-02** | The production plan must link to the OAD design version it was derived from, enabling version traceability. | Architecture Code: `COSProductionPlan.version_id` ("OAD DesignVersion.id") | Functional / Interface |
| **COS-M1-03** | The system shall accept the OAD valuation profile (embodied energy, ecological score, expected lifespan) as input alongside the design version. | Module file: *"Transform a certified DesignVersion + its OADValuationProfile into a concrete COSProductionPlan"* | Functional / Interface |
| **COS-M1-04** | The system shall accept node-local context (tooling availability, workspaces, local cycle-time modifiers) to adapt the production plan to local conditions. | Module file: *"Optional node_context (tooling, workspaces, local cycle-time modifiers)"* | Functional |
| **COS-M1-05** | The system shall normalize OAD field names to canonical COS names to handle naming differences between subsystems. | Module file: *"If upstream OAD uses a different key name than process_eii, normalize it here in COS"* | Functional / Interface |
| **COS-M1-06** | The system shall assign skill classifications to each labor step. | §7.4 M1: *"explicit skill classifications"*; *"skill tier (low, medium, high, expert)"* | Functional |
| **COS-M1-07** | The system shall identify tool and workspace requirements per labor step. | §7.4 M1: *"tool and workspace requirements"* | Functional |
| **COS-M1-08** | The system shall identify material streams and their requirements per design component. | §7.4 M1 overview table: *"materials, tooling needs"*; Example: *"4 material streams"* | Functional |
| **COS-M1-09** | The system shall attach ecological impact indices (EII) to materials and processes in the production plan. | §7.4 M1: *"ecological impact indices (EII) tied to materials and processes"* | Functional |
| **COS-M1-10** | The system shall estimate cycle times for production steps, supporting dependency-aware analysis over task relationships. | §7.4 M1: *"This module also estimates cycle times"*; Module file: *"A better version uses critical-path analysis over (predecessors) DAG"* | Functional |
| **COS-M1-11** | The system shall include risk notes (safety, environmental sensitivity, curing times, etc.) in the production plan. | Narrative M1: *"risk notes (glue cure times, humidity sensitivity, safety issues)"* | Functional |
| **COS-M1-12** | The system shall define predecessor relationships between tasks to encode production dependencies. | Architecture Code: `COSTaskDefinition.predecessors` | Functional |
| **COS-M1-13** | The production plan must support batch execution, specifying a batch identifier and size. | Architecture Code: `COSProductionPlan.batch_size`, `batch_id` | Functional |
| **COS-M1-14** | The system shall create per-unit task instances to enable unit-level tracking. | Module file: code comment *"one instance per unit for simplicity (can be batch-level later)"* | Functional |
| **COS-M1-15** | The system shall assign task instances to a cooperative, with support for a default assignment when none is specified. | Module file: code: `assigned_coop_id=version.parameters.get("default_coop_id", "main_production_coop")` | Functional |
| **COS-M1-16** | The system shall include aggregate expected labor hours by skill tier in the production plan for valuation planning. | Architecture Code: `COSProductionPlan.expected_labor_hours_by_skill` ("shadow plan for ITC prior to execution reality") | Functional / Interface |
| **COS-M1-17** | The system shall include aggregate expected material totals in the production plan. | Architecture Code: `COSProductionPlan.expected_materials_kg` | Functional |
| **COS-M1-18** | The system shall compute expected labor and material budgets scaled by batch size. | Module file: math sketch — `H_τ^expected = Σ h_s · B`; `M_j^expected = Σ m_{s,j} · B` | Functional |
| **COS-M1-19** | The system shall incorporate real-time contextual signals (labor availability, materials on hand, maintenance windows, throughput limits, ecological constraints) when generating the production plan. | §7.4 M1: *"COS determines the operational realization using real-time contextual signals"* | Functional |
| **COS-M1-20** | The system shall flag potential bottlenecks that may require valuation weighting adjustments, training expansion, or design revision. | §7.4 M1: *"flags potential bottlenecks that may require ITC weighting adjustments, training expansion, or design revision"* | Functional |
| **COS-M1-21** | The system shall emit initial valuation signals to ITC before production begins, including projected labor hours by skill tier, projected material footprint, expected throughput constraints, and OAD valuation profile data (embodied energy, ecological score, expected lifespan). | Narrative M1: *"COS emits initial valuation signals to ITC"*; Module file: `summarize_plan_for_itc` | Functional / Interface |
| **COS-M1-22** | The system shall output a structured, immediately executable production plan (not abstract design). | §7.4 M1: *"COS outputs a structured, immediately executable production plan"* | Functional |

---

### Module 2: Labor Organization & Skill-Matching

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M2-01** | The system shall present all available production tasks to participants with visible skill requirements, expected duration, ecological sensitivity, and weighting bands. | §7.4 M2: *"participants see all available bicycle tasks — tasks display required skills, expected duration, ecological sensitivity, and weighting bands"* | Functional |
| **COS-M2-02** | Task recommendations must include a human-readable reason explaining the match (skill fit, training alignment, scarcity, safety). | Module file: `TaskAssignmentSuggestion.reason` field | Functional |
| **COS-M2-03** | The system shall allow participants to voluntarily select tasks. | §7.4 M2: *"individuals select tasks voluntarily"* | Functional |
| **COS-M2-04** | Module 2 must not assign labor — it only produces suggestions. Labor assignment remains entirely voluntary. | Module file: *"This module does not assign labor"*; *"These are suggestions, not commands"* | Constraint |
| **COS-M2-05** | The system shall produce a set of recommendation candidates per task (not a single best match), preserving voluntary choice. | Module file: *"Top-K suggestions rather than 'best single person'"* | Functional |
| **COS-M2-06** | The system shall match and recommend tasks using current skill levels, training goals, availability windows, and weighting signals from ITC. | Narrative M2: *"COS matches and recommends tasks using: current skill levels, training goals, availability windows, ITC weighting signals"* | Functional |
| **COS-M2-07** | The matching consideration shall include training trajectory alignment (opt-in learning goals). | Module file: `score_assignment` — *"Training trajectory (opt-in learning)"* | Functional |
| **COS-M2-08** | The matching consideration shall account for participant load to avoid overextension. | Module file: `score_assignment` — penalizing suggestions when committed hours exceed a threshold of max | Functional |
| **COS-M2-09** | The matching consideration shall allow participants to be suggested for adjacent skill tiers, not only their exact tier. | Module file: `score_assignment` — `adjacent_skill_tiers` check | Functional |
| **COS-M2-10** | The system shall require safety clearances for hazardous tasks; participants without required clearances must not be suggested for those tasks. | Module file: *"safety clearances and task hazards"*; `safety_eligible` function | Functional / Constraint |
| **COS-M2-11** | The system shall track which participants (by member ID) are assigned to each task instance. | Architecture Code: `COSTaskInstance.participants` (member_ids) | Functional |
| **COS-M2-12** | The system shall compute labor demand (required hours by skill tier) from the production plan. | Module file: `compute_labor_demand_from_plan` | Functional |
| **COS-M2-13** | The system shall compute labor availability (available hours by skill tier) from participant profiles, accounting for already-committed hours. | Module file: `compute_labor_availability` | Functional |
| **COS-M2-14** | The system shall compute a scarcity indicator per skill tier that reflects the ratio of demand to available capacity. | Module file: `compute_scarcity_index`; math sketch — `SI_θ = D_θ / max(A_θ, ε)` | Functional |
| **COS-M2-15** | The system shall maintain awareness of skill scarcity and overextension. | §7.4 M2 overview table: *"maintain awareness of scarcity and overextension"* | Functional |
| **COS-M2-16** | The system shall surface emerging labor/skill shortages as signals, not orders. | §7.4 M2: *"COS surfaces emerging shortages via signals, not orders"* | Constraint |
| **COS-M2-17** | Weighting adjustments must be used for coordination, not coercion. | §7.4 M2: *"drawing participation without coercion"*; Narrative M2: *"scarcity is highlighted for coordination, not coercion"* | Constraint |
| **COS-M2-18** | The system shall integrate with ITC to adjust weighting in response to skill scarcity or abundance. | §7.4 M2: *"COS integrates directly with ITC: when a skill becomes scarce, weighting increases slightly"* | Functional / Interface |
| **COS-M2-19** | The system shall consider ITC scarcity/weighting signals as input to the matching process. | Module file: Purpose — *"ITC scarcity/weighting signals"* listed as matching criterion | Functional / Interface |
| **COS-M2-20** | The system shall emit scarcity indicators to ITC for weighting and forecasting decisions. | Module file: *"scarcity_index_by_skill is one of the clean signals ITC uses in Module 2 (weighting) and Module 4 (forecasting)"* | Functional / Interface |
| **COS-M2-21** | The system shall provide real labor availability data to ITC, including skill scarcity/abundance, capacity sufficiency, and training readiness. | Narrative M2: *"COS continuously feeds ITC with real labor availability data"* | Functional / Interface |
| **COS-M2-22** | The system shall emit overextension and burnout risk signals to CDS and FRS. | Module file: `LaborMatchingResult.notes`; *"Feeds: FRS with overextension/burnout risk hints"* | Functional / Interface |
| **COS-M2-23** | The system shall emit chronic scarcity signals to FRS. | Module file: *"chronic scarcity signals"* | Functional / Interface |
| **COS-M2-24** | The system shall emit training needs to CDS. | Module file: `LaborMatchingResult.notes` — *"to CDS/FRS (training & burnout signals)"* | Functional / Interface |

---

### Module 3: Resource Procurement & Materials Management

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M3-01** | The system shall maintain a material ledger covering inventory levels, flow rates, and availability. | §7.4 M3: *"COS maintains a real-time material ledger"* | Functional |
| **COS-M3-02** | The system shall track materials in distinct states: on-hand, reserved, and incoming. | Architecture Code: `COSMaterialStock.on_hand_kg`, `reserved_kg`, `incoming_kg` | Functional |
| **COS-M3-03** | Material flow entries must be categorized by source type (e.g. internal recycle, external procurement, production use, loss/scrap). | Architecture Code: `MaterialFlowSource` literal | Functional |
| **COS-M3-04** | Each material ledger entry must link to the related production plan and/or task instance it pertains to. | Architecture Code: `COSMaterialLedgerEntry.related_plan_id`, `related_task_instance_id` | Functional |
| **COS-M3-05** | The system shall track ecological impact indices (EII) per material unit, sourced from upstream data. | §7.4 M3 Purpose; Architecture Code: `COSMaterialStock.eii_per_kg` | Functional / Interface |
| **COS-M3-06** | The system shall define minimum safe stock levels per material and detect when on-hand falls below them. | Architecture Code: `COSMaterialStock.min_safe_level_kg` | Functional |
| **COS-M3-07** | The system shall manage internal material cycles as the primary procurement strategy. | §7.4 M3: *"Manage internal materials cycles"* | Functional |
| **COS-M3-08** | External procurement must only be coordinated when internal cycles are insufficient. | §7.4 M3: *"coordinate external procurement only when necessary"* | Constraint |
| **COS-M3-09** | Temporary external sourcing must be transparently logged and treated as a transitional condition, not a hidden supply chain. | Narrative M3; also COS-ARCH-19 | Functional / Constraint |
| **COS-M3-10** | The system shall compute usable internal stock by respecting reserved quantities and minimum safe stock floors. | Module file: `usable_internal = max(0, on_hand_kg - reserved_kg)` | Functional |
| **COS-M3-11** | The system shall support configurable treatment of incoming stock in availability calculations (e.g. confidence weighting, inclusion/exclusion via policy). | Module file: `allow_incoming`, `incoming_confidence` | Functional |
| **COS-M3-12** | The system shall compute a material scarcity indicator per material that reflects the ratio of required quantity to usable internal stock. | Module file: `scarcity_index`; math sketch | Functional |
| **COS-M3-13** | The system shall compute aggregate ecological impact (EII) totals separately for internal and external sources. | Module file: `aggregate_eii_internal`, `aggregate_eii_external` | Functional |
| **COS-M3-14** | The system shall flag materials requiring external procurement as transitional external procurement. | Module file: `transitional_external_flag` | Functional |
| **COS-M3-15** | The system shall reserve materials for active production batches and track inventory draw rates. | Narrative M3 | Functional |
| **COS-M3-16** | The system shall flag constrained material inputs (e.g. scarcity, ecological impact thresholds). | Narrative M3 | Functional |
| **COS-M3-17** | The system shall flag data quality issues when BOM materials are not found in the node stock catalog. | Module file: `data_quality_flags` | Functional |
| **COS-M3-18** | The system shall flag data quality issues when external EII baseline data is missing, and apply a conservative fallback. | Module file: `data_quality_flags` | Functional |
| **COS-M3-19** | Each procurement decision must include a human-readable reason explaining the allocation, external need, and scarcity. | Module file: `MaterialProcurementDecision.decision_reason` | Functional |
| **COS-M3-20** | The system shall report remaining usable stock after allocation as part of the procurement result. | Module file: `ResourceProcurementResult.stock_after_allocation_kg` | Functional |
| **COS-M3-21** | The system shall update procurement and usage patterns automatically when OAD design changes are received. | §7.4 M3: *"Design changes from OAD automatically update procurement and usage patterns"* | Functional / Interface |
| **COS-M3-22** | The system shall emit material scarcity indicators and EII totals to ITC for access-value computation. | Module file: *"ITC inputs: scarcity indices + internal/external EII totals"* | Functional / Interface |
| **COS-M3-23** | The system shall emit high-scarcity and high-external-EII materials to OAD as redesign/substitution targets. | Module file: *"OAD inputs: repeated high-scarcity materials and high external EII materials as redesign targets"* | Functional / Interface |
| **COS-M3-24** | The system shall emit external dependence trends, extraction floor proximity, and overall ecological load signals to FRS. | Module file: *"FRS inputs: trends in external dependence, nearing extraction floors, and overall ecological load"* | Functional / Interface |
| **COS-M3-25** | External procurement needs must be explicitly flagged to CDS, OAD, and FRS, not silently absorbed. | Module file: *"This becomes an explicit prompt for CDS/OAD/FRS"* | Functional / Interface |

---

### Module 4: Cooperative Workflow Execution

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M4-01** | The system shall dynamically activate tasks based on production state and dependencies. | §7.4 M4: *"tasks activate dynamically"* | Functional |
| **COS-M4-02** | The system shall support task sequencing and handoff management across teams. | §7.4 M4 Purpose: *"task sequencing, handoffs, workspace coordination"* | Functional |
| **COS-M4-03** | Task instances must support distinct states that cover the execution lifecycle (e.g. pending, in-progress, blocked, completed, cancelled). | Architecture Code: `TaskStatus` literal | Functional |
| **COS-M4-04** | The system shall record block reasons for blocked task instances. | Architecture Code: `COSTaskInstance.block_reasons` | Functional |
| **COS-M4-05** | The system shall record scheduled vs. actual start/end timestamps for each task instance. | Architecture Code: `COSTaskInstance.scheduled_start`, `actual_start`, etc. | Functional |
| **COS-M4-06** | The system shall track task execution time, supporting start/pause/resume semantics to accumulate active time. | Module file: `start_task_instance`, `pause_task_instance`, `complete_task_instance` | Functional |
| **COS-M4-07** | The system shall provide real-time visibility of task progress to all participants. | §7.4 M4: *"progress is visible to all"* | Non-Functional |
| **COS-M4-08** | The system shall surface delays and constraints immediately. | §7.4 M4: *"delays surface immediately"* | Functional |
| **COS-M4-09** | The system shall track external-factor delays (e.g. cure-time, humidity, environmental conditions). | Narrative M4: *"cure-time and humidity-induced delays"* | Functional |
| **COS-M4-10** | The system shall support task reallocation when participants finish early or assist elsewhere. | Narrative M4: *"spontaneous task reallocation as participants finish early or assist elsewhere"* | Functional |
| **COS-M4-11** | The system shall enable teams to self-reconfigure in response to flow disruptions. | §7.4 M4: *"teams self-reconfigure to maintain flow"* | Functional |
| **COS-M4-12** | Rebalancing must emerge from shared situational awareness, not managerial instruction. | §7.4 M4: *"rebalancing emerges from shared situational awareness, not instruction"* | Constraint |
| **COS-M4-13** | The system shall record actual participant membership per task instance at execution time, independently of matching suggestions. | Module file: `add_participant` | Functional |
| **COS-M4-14** | Upon task completion, the system shall distribute recorded hours among participating members, with support for more granular per-person tracking. | Module file: `hours_per_member` | Functional |
| **COS-M4-15** | The system shall track actual vs. estimated labor hours per task. | Narrative M4: *"COS tracks: actual vs. estimated labor hours"* | Functional |
| **COS-M4-16** | The system shall compute execution metrics including completed task count, work-in-progress count, blocked task count, and average cycle time. | Module file: `COSExecutionMetrics` | Functional |
| **COS-M4-17** | The system shall compute estimate-vs-actual labor deviation grouped by task definition. | Module file: `estimate_vs_actual_hours` | Functional |
| **COS-M4-18** | Upon task completion, the system shall emit pre-verification labor claims to ITC containing member identity, hours worked, skill tier, and task context. | Module file: `complete_task_instance` — claim dict | Functional / Interface |
| **COS-M4-19** | Labor claims must be emitted as pre-verification data; ITC (not COS) is responsible for verification and official labor event creation. | Module file: *"This is intentionally 'pre-verification.'"* | Constraint / Interface |
| **COS-M4-20** | The system shall report empirical labor data to ITC, including actual hours by skill tier and deviations from estimates. | Narrative M4 | Functional / Interface |
| **COS-M4-21** | The system shall emit execution deviation data to ITC for valuation realism. | Module file: *"Deviations from estimate inform valuation realism"* | Functional / Interface |
| **COS-M4-22** | The system shall emit chronic overrun and blockage patterns to OAD as design friction indicators. | Module file: *"Chronic overruns or blockages highlight design friction"* | Functional / Interface |
| **COS-M4-23** | The system shall emit system health signals to FRS, including chronic blocking, over-reliance on individuals, and abnormal overtime patterns. | Module file: *"Chronic blocking, over-reliance on individuals, and abnormal overtime patterns become system-health signals"* | Functional / Interface |

---

### Module 5: Capacity, Throughput & Constraint Balancing

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M5-01** | The system shall detect bottlenecks across labor, tools, materials, and time dimensions. | §7.4 M5 Purpose | Functional |
| **COS-M5-02** | The system shall classify detected constraints by type (e.g. skill, tool, material, space, time). | Module 5 Purpose; `ConstraintType` | Functional |
| **COS-M5-03** | The system shall compute a severity measure for each detected constraint to support prioritization. | Module 5 code: `severity: float`; Math sketch | Functional |
| **COS-M5-04** | The system shall detect constraints by comparing actual vs. estimated task hours against a configurable deviation threshold. | Module 5 code: `detect_task_bottlenecks()` §1(A) | Functional |
| **COS-M5-05** | The system shall detect constraints by measuring the ratio of blocked task instances against a configurable threshold. | Module 5 code: `detect_task_bottlenecks()` §1(B) | Functional |
| **COS-M5-06** | The system shall use structured block reasons from task execution data for constraint classification, with a fallback mechanism when structured data is unavailable. | Module 5 code; Section 2 notes parsing fallback | Functional |
| **COS-M5-07** | The system shall generate suggested remediation actions for each detected constraint. | Module 5 code: `COSConstraint.suggested_actions` | Functional |
| **COS-M5-08** | The system shall rebalance workflows in response to detected constraints. | §7.4 M5: *"rebalance workflows"* | Functional |
| **COS-M5-09** | The system shall adjust task sequencing in response to constraints. | §7.4 M5: *"adjusts sequencing"* | Functional |
| **COS-M5-10** | The system shall surface volunteer opportunities when constraints create demand. | §7.4 M5: *"surfaces volunteer opportunities"* | Functional |
| **COS-M5-11** | The system shall stabilize throughput without halting production when constraints appear. | §7.4 M5 Example | Non-Functional |
| **COS-M5-12** | The system shall compute throughput metrics including completed units count and average cycle time over configurable time windows. | Architecture Code: `COSThroughputMetrics` | Functional |
| **COS-M5-13** | The system shall track utilization rates for tools, workspaces, and labor by skill tier as part of capacity monitoring. | Architecture Code: `COSCapacitySnapshot`, `COSThroughputMetrics` | Functional |
| **COS-M5-14** | The system shall propose capacity expansions (e.g. additional tooling, infrastructure) when persistent bottlenecks are identified. | Narrative M5 | Functional |
| **COS-M5-15** | The system shall flag inefficiencies to OAD for design revision. | §7.4 M5: *"flags inefficiencies to OAD"* | Functional / Interface |
| **COS-M5-16** | OAD constraint signals shall only be emitted when constraint severity exceeds a configurable minimum threshold. | Module 5 code: `build_oad_constraint_signals(min_severity)` | Constraint |
| **COS-M5-17** | The system shall generate constraint signals to OAD that include deviation information and description to trigger redesign evaluation. | Module 5 code: `OADConstraintSignal` | Functional / Interface |
| **COS-M5-18** | The system shall treat time, tool, and material constraints as candidates for OAD redesign, not only operational fixes. | Module 5 §3.2 | Functional / Interface |
| **COS-M5-19** | The system shall signal ITC for weighting review when constraints are detected. | §7.4 M5: *"signals ITC for weighting review"* | Functional / Interface |
| **COS-M5-20** | The system shall generate constraint signals to ITC that include suggested weight adjustments for affected tasks. | Module 5 code: `ITCConstraintSignal.suggested_weight_adjustments` | Functional / Interface |
| **COS-M5-21** | ITC constraint signals from COS shall default to only skill-type constraints, not tool, material, or space constraints. | Module 5 §3.1 | Constraint |
| **COS-M5-22** | The system shall notify FRS of ecological impacts resulting from constraint responses. | §7.4 M5: *"notifies FRS of ecological impacts"* | Functional / Interface |
| **COS-M5-23** | The system shall generate constraint signals to FRS that include a metrics snapshot (active hours, WIP tasks, blocked tasks) for system health monitoring. | Module 5 code: `FRSConstraintSignal.metrics_snapshot` | Functional / Interface |

---

### Module 6: Distribution & Access Flow Coordination

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M6-01** | The system shall route finished goods into access channels that include shared-use, personal acquisition, repair, and essential service destinations. | §7.4 M6; Module 6 code: `AccessChannelType` | Functional |
| **COS-M6-02** | The system shall support distinct access modes for distribution, including permanent acquisition, shared use, and service use. | Architecture Code: `AccessMode` | Functional |
| **COS-M6-03** | The system shall determine allocation splits between different access channels (shared fleets, personal acquisition, repair, essential service). | §7.4 M6 | Functional |
| **COS-M6-04** | The system shall enforce configurable distribution policies that define default allocation splits across access channels. | Module 6 code: `DistributionPolicy.default_split` | Functional |
| **COS-M6-05** | The system shall support reserving a minimum number of units for essential service channels, with priority over other allocations. | Module 6 code: `min_essential_units`; §1(A) | Functional |
| **COS-M6-06** | The system shall enforce a minimum shared fraction to ensure a proportion of stock remains in shared channels. | Module 6 code: `DistributionPolicy.min_shared_fraction`; §1(C) | Constraint |
| **COS-M6-07** | When enforcing minimum shared fraction, the system shall re-route stock from personal acquisition before other channels. | Module 6 §1(C) | Functional |
| **COS-M6-08** | The system shall prioritize shared-use over personal acquisition when availability is constrained. | Narrative M6 | Functional |
| **COS-M6-09** | Each distributed unit must be tracked by a unique identifier. | Architecture Code: `COSDistributionRecord.unit_serial` | Functional |
| **COS-M6-10** | Each distribution record must link to the ITC access valuation used at the time of distribution. | Architecture Code: `COSDistributionRecord.access_valuation_id` | Functional / Interface |
| **COS-M6-11** | Distribution records must be assigned to a specific destination (access center, fleet, or cooperative). | Architecture Code: `COSDistributionRecord.assigned_center_id` | Functional |
| **COS-M6-12** | The system shall track pending requests per access channel. | Module 6 code: `AccessInventoryRecord.pending_requests_*` | Functional |
| **COS-M6-13** | The system shall compute availability indicators (stock vs requests) per access channel. | Module 6 §2 | Functional |
| **COS-M6-14** | The system shall compute backlog indicators (unfilled demand) per access channel. | Module 6 §2 | Functional |
| **COS-M6-15** | The system shall detect misallocation patterns where one channel is depleted while another has idle stock. | Module 6 Purpose | Functional |
| **COS-M6-16** | The system shall generate advisory availability signals to ITC that include a bounded access multiplier reflecting scarcity or abundance. | Module 6 §3 | Functional / Interface |
| **COS-M6-17** | ITC access availability signals from COS must be advisory only and subject to CDS-defined bounds. | Module 6 Purpose; signal notes | Constraint |
| **COS-M6-18** | The system shall generate access stress signals to FRS that include scarcity and underutilization indicators for long-horizon monitoring. | Module 6 §4 | Functional / Interface |
| **COS-M6-19** | The system shall provide a complete production record per item to ITC, including actual labor by skill tier, actual material use, ecological indices, throughput constraints, and special conditions. | Narrative M6 | Functional / Interface |

---

### Module 7: Quality Assurance & Safety Verification

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M7-01** | The system shall validate the safety of produced goods. | §7.4 M7 | Functional |
| **COS-M7-02** | The system shall validate the durability and maintainability of produced goods. | §7.4 M7 | Functional |
| **COS-M7-03** | The system shall validate the ecological performance of produced goods. | §7.4 M7 | Functional |
| **COS-M7-04** | The system shall support configurable QA test specifications per product version, including test categories, sampling parameters, and expected metrics (lifespan, maintenance, failure rate). | Module 7 code: `QATestSpec` | Functional |
| **COS-M7-05** | The system shall support configurable sampling strategies for QA testing (sample fraction, minimum sample size) per test type. | Module 7 §1 | Functional |
| **COS-M7-06** | The system shall support batch-level QA, associating test results with a specific batch for traceability. | Module 7 code: `batch_id` on `QABatchSummary` | Functional |
| **COS-M7-07** | The system shall detect failures and defects during production. | §7.4 M7 | Functional |
| **COS-M7-08** | The system shall compare observed unit failure rates against expected (design-time) failure rates to compute a deviation measure. | Module 7 §5 | Functional |
| **COS-M7-09** | The system shall distinguish between unit-level failure rates and test-level failure rates in QA summaries. | Module 7 §4 | Functional |
| **COS-M7-10** | The system shall track severe safety failures as a separate category from general unit failures. | Module 7 code: `severe_safety_failed_unit_ids` | Functional |
| **COS-M7-11** | The system shall track average repair time from maintainability test results. | Module 7 code: `avg_repair_time_hours` | Functional |
| **COS-M7-12** | The system shall log QA outcomes in the operational ledger. | Narrative M7 | Functional |
| **COS-M7-13** | The system shall adjust workflows in response to detected inefficiencies from QA findings. | §7.4 M7 | Functional |
| **COS-M7-14** | The system shall feed QA results back to OAD for redesign when defects are detected. | §7.4 M7 | Functional / Interface |
| **COS-M7-15** | The system shall feed QA results to ITC for valuation recalibration. | §7.4 M7 | Functional / Interface |
| **COS-M7-16** | The system shall propose bounded lifespan adjustment multipliers to ITC based on QA deviation. | Module 7 §5 | Functional / Interface |
| **COS-M7-17** | The system shall propose bounded maintenance hours adjustment multipliers to ITC based on QA deviation. | Module 7 §5 | Functional / Interface |
| **COS-M7-18** | The system shall propose bounded access obligation multipliers to ITC based on QA deviation, allowing both upward and downward adjustment. | Module 7 §5 | Functional / Interface |
| **COS-M7-19** | ITC reliability signals from COS must be bounded within configurable limits to prevent extreme valuation swings. | Module 7 §5 | Constraint |
| **COS-M7-20** | The system shall feed QA results to FRS for ecological deviation tracking. | §7.4 M7 | Functional / Interface |
| **COS-M7-21** | The system shall generate failure signals to FRS that include unit failure rate, count of severe safety failures, and count of ecological non-compliance tests. | Module 7 §6 | Functional / Interface |

---

### Module 8: Cooperative Coordination & Inter-Coop Integration

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M8-01** | The system shall synchronize production across multiple cooperatives within a node. | §7.4 M8 Purpose | Functional |
| **COS-M8-02** | The system shall synchronize production across cooperatives in different nodes (federated coordination). | §7.4 M8 Purpose | Functional / Interface |
| **COS-M8-03** | Coordination between cooperatives must operate without hierarchy or markets. | §7.4 M8 Purpose | Constraint |
| **COS-M8-04** | The system shall enable distributed specialization across cooperatives (e.g. one coop builds frames, another builds wheels). | §7.4 M8 | Functional |
| **COS-M8-05** | The system shall share capacity dynamically across nodes. | §7.4 M8 | Functional |
| **COS-M8-06** | The system shall redistribute tasks between cooperatives/nodes in response to capacity imbalances. | §7.4 M8 Example | Functional |
| **COS-M8-07** | The system shall coordinate with shared infrastructure including tooling centers, materials processing, finishing workspaces, and training groups. | Narrative M8 | Functional |
| **COS-M8-08** | The system shall track cooperative units by scope: internal (within node), federated (another Integral node), or external transitional (outside Integral). | Module 8 code: `CoopScope` | Functional |
| **COS-M8-09** | The system shall track per-unit capabilities including throughput capacity, current utilization, and quality score. | Module 8 code: `CoopCapability` | Functional |
| **COS-M8-10** | The system shall track the ecological impact index of each cooperative unit. | Module 8 code: `CooperativeUnit.ecological_impact_index` | Functional |
| **COS-M8-11** | The system shall model dependencies as fractional routing of capability demand across units, not binary assignments. | Module 8 code: `CoopDependency.share_of_process` | Functional |
| **COS-M8-12** | The system shall mark dependencies as critical (failure would halt production) or non-critical. | Module 8 code: `CoopDependency.critical` | Functional |
| **COS-M8-13** | The system shall use QA history/quality scores from Module 7 as inputs to cooperative unit reliability assessment. | Module 8 Inputs | Functional / Interface |
| **COS-M8-14** | The system shall compute scope shares (internal, federated, external) for each good's coordination profile. | Module 8 §1 | Functional |
| **COS-M8-15** | The system shall compute an autonomy indicator that rewards internal/federated execution and penalizes external transitional dependence. | Module 8 §2 | Functional |
| **COS-M8-16** | The system shall compute a fragility indicator based on concentration of work across units and critical external links. | Module 8 §2 | Functional |
| **COS-M8-17** | The system shall re-evaluate coordination profiles when routing patterns change, new product lines start, or after systemic shocks. | Module 8 Orchestration | Functional |
| **COS-M8-18** | The system shall log capacity gaps for CDS and FRS when they cannot be resolved internally. | Narrative M8 | Functional / Interface |
| **COS-M8-19** | The system shall generate advisory dependency signals to ITC that include autonomy indicator, fragility indicator, external share, and a bounded access multiplier. | Module 8 §3 | Functional / Interface |
| **COS-M8-20** | ITC dependency signals from COS must be advisory and subject to CDS fairness rules and bounds. | Module 8 | Constraint |
| **COS-M8-21** | The system shall generate autonomy and fragility signals to FRS that include autonomy indicator, fragility indicator, external share, and count of critical external links. | Module 8 §4 | Functional / Interface |

---

### Module 9: Transparency, Ledger & Audit

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **COS-M9-01** | The system shall record all labor events in the operational ledger. | §7.4 M9 | Functional |
| **COS-M9-02** | The system shall record all material flows in the operational ledger. | §7.4 M9 | Functional |
| **COS-M9-03** | The system shall record energy use in the operational ledger. | §7.4 M9 | Functional |
| **COS-M9-04** | The system shall record detected bottlenecks in the operational ledger. | §7.4 M9 | Functional |
| **COS-M9-05** | The system shall record QA outcomes in the operational ledger. | §7.4 M9 | Functional |
| **COS-M9-06** | The system shall record distribution decisions in the operational ledger. | §7.4 M9 | Functional |
| **COS-M9-07** | The system shall record coordination outcomes (autonomy, fragility, external dependence) in the operational ledger. | Module 9 §2: coordination payload | Functional |
| **COS-M9-08** | The system shall record material provenance and ecological constraints in the ledger. | Narrative M9 | Functional |
| **COS-M9-09** | The system shall record labor hours by skill tier in the ledger. | Narrative M9 | Functional |
| **COS-M9-10** | The system shall record defect rates and redesign triggers in the ledger. | Narrative M9 | Functional |
| **COS-M9-11** | Task instances must record realized execution metrics (actual hours, participants, block reasons) as operational evidence. | Architecture Code: `COSTaskInstance` comment | Functional |
| **COS-M9-12** | The operational ledger must be tamper-evident using hash-chaining or equivalent mechanism. | §7.4 M9; Module 9 §1; Math §4 | Non-Functional |
| **COS-M9-13** | Ledger integrity must be verifiable by recomputing the chain end-to-end. | Module 9 §3 | Non-Functional |
| **COS-M9-14** | Material ledger entries must be append-only (no deletion or modification of past entries). | Architecture Code | Non-Functional |
| **COS-M9-15** | Each ledger event must record identifying metadata: event type, node ID, cooperative unit ID, good ID, version ID, and timestamp. | Module 9 code: `COSEvent` fields | Functional |
| **COS-M9-16** | Labor ledger events must include skill tier, hours worked, ITC weight band, and verification by another member. | Module 9 §2 | Functional |
| **COS-M9-17** | Material ledger events must include material ID, quantity, direction, and ecological impact index. | Module 9 §2 | Functional |
| **COS-M9-18** | Workflow ledger events must include task state, block reason, and WIP count. | Module 9 §2 | Functional |
| **COS-M9-19** | QA ledger events must include sample size, failure count, failure modes, and severity index. | Module 9 §2 | Functional |
| **COS-M9-20** | Distribution ledger events must include channel, quantity, and associated ITC access value. | Module 9 §2 | Functional |
| **COS-M9-21** | The ledger must support cross-node replication inspection, allowing other nodes to inspect production history to replicate processes. | Narrative M9 | Functional / Interface |
| **COS-M9-22** | The system shall support democratic oversight through ledger transparency. | §7.4 M9 Purpose | Non-Functional |
| **COS-M9-23** | The system shall aggregate ledger data into time-windowed production summaries for ITC, including weighted/raw hours by skill tier, material consumption with EII, units completed, units failed QA, and average failure severity. | Module 9 §4 | Functional / Interface |
| **COS-M9-24** | The system shall produce production traces for FRS from the same ledger data, including units completed, units failed, average failure severity, total EII, and material breakdown. | Module 9 §5 | Functional / Interface |
| **COS-M9-25** | Aggregated weighted labor hours from the ledger must match (within tolerance) the labor cost used by ITC valuation, with discrepancies flagged as data errors. | Module 9 Math §1 | Constraint |
| **COS-M9-26** | Aggregate ecological impact (EII) must be consistent between ITC and FRS aggregations from the same ledger data. | Module 9 Math §2 | Constraint |
| **COS-M9-27** | Deviation of observed failure rate from projected failure rate beyond a configurable threshold must trigger redesign or process review. | Module 9 Math §3 | Functional |
| **COS-M9-28** | The COS ledger and the ITC ledger must remain separate but linked (e.g. via cross-references), not conflated. | Module 9 Purpose | Constraint |
