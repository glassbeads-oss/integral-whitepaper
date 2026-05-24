# CDS requirements

## Architecture

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-ARCH-01** | When a review request is active for a prior decision, the review module (M10) shall execute before the standard pipeline (M1–M9), gating downstream processing. | [Inferred] — review-before-deliberation logic | Functional |
| **CDS-ARCH-02** | When no candidate scenarios can be generated, the system shall signal failure and require issue reframing or additional input (not proceed to deliberation). | [Inferred] — no-scenarios early return | Functional |
| **CDS-ARCH-03** | When all candidate scenarios fail constraint checking, the system shall signal failure and require redesign or scope revision (not proceed to deliberation). | [Inferred] — all-constraints-failed early return | Functional |
| **CDS-ARCH-04** | When all scenarios require revision, the system shall return a revision signal without recording a decision or dispatching. | [Inferred] — revise-and-retry early return | Functional |
| **CDS-ARCH-05** | Among approved scenarios, the system shall select the one with the strongest consensus and weakest objections. | [Inferred] — scenario selection logic | Functional |
| **CDS-ARCH-06** | When no scenario is approved but escalation candidates exist, the system shall select the highest-consensus escalation for human deliberation (M9). | [Inferred] — escalation selection logic | Functional |
| **CDS-ARCH-07** | Every pipeline stage transition shall be logged to the transparency module (M7). | SYS-30 (transparency), SYS-31 (auditable records) | Functional |


## Modules

### Module 1: Issue Capture & Signal Intake

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M1-01** | The system shall accept governance submissions (proposals, objections, concerns, evidence) from authenticated human participants. | §7.1 M1: *"human-generated proposals, concerns, objections, and supporting evidence"* | Functional |
| **CDS-M1-02** | The system shall accept preference gradients and conditional approvals from participants. | §7.1 M1: *"preference gradients and conditional approvals"* | Functional |
| **CDS-M1-03** | The system shall accept micro-surveys for rapid situational sensing. | §7.1 M1: *"micro-surveys for rapid situational sensing"* | Functional |
| **CDS-M1-04** | The system shall accept structured signals from FRS (ecological risk, system stress alerts). | §7.1 M1: *"alerts and signals from FRS (ecological risk, system stress)"* | Functional / Interface |
| **CDS-M1-05** | The system shall accept adjustment requests from ITC (weighting, fairness, access strain). | §7.1 M1: *"adjustment requests from ITC (weighting, fairness, access strain)"* | Functional / Interface |
| **CDS-M1-06** | The system shall accept operational triggers from COS (capacity constraints, workflow failures). | §7.1 M1: *"operational triggers from COS (capacity constraints, workflow failures)"* | Functional / Interface |
| **CDS-M1-07** | Submissions shall be categorized by type: proposal, objection, evidence, comment, or signal. | Module file: `SubmissionType` enum | Functional |
| **CDS-M1-08** | All submissions shall be identity-verified (human or system origin). | §7.1 M1: *"Every submission is identity-verified (human or system)"* | Non-Functional |
| **CDS-M1-09** | System actors (FRS, ITC, COS) shall be authenticated via service identity and allowlist, distinct from human participant authentication. | Module file: `authenticate_actor` — system type uses *"service identity, signing keys, and allowlist"* | Non-Functional |
| **CDS-M1-10** | The system shall timestamp all incoming submissions. | §7.1 M1: *"validates, and timestamps all incoming governance signals"* | Functional |
| **CDS-M1-11** | The system shall normalize all inputs into a uniform issue bundle. | §7.1 M1: *"normalized into a clean issue bundle"* | Functional |
| **CDS-M1-12** | The system shall deduplicate incoming submissions. | §7.1 M1: *"deduplicated"* | Functional |
| **CDS-M1-13** | The system shall detect near-duplicate submissions based on substantive semantic similarity, not merely exact string matching. | Module file: cosine similarity over text embeddings | Functional |
| **CDS-M1-14** | Deduplicated submissions shall be recorded transparently (with reference to the original) rather than silently discarded, preserving auditability. | Module file: *"Record deduplication transparently in metadata... without bloating downstream clustering"* | Functional |
| **CDS-M1-15** | Module 1 shall perform no evaluation or prioritization of incoming signals. | §7.1 M1: *"Module 1 performs no evaluation or prioritization"* | Constraint |

---

### Module 2: Issue Structuring & Framing

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M2-01** | The system shall cluster related proposals and objections into thematic groups. | §7.1 M2: *"groups related proposals and objections"* | Functional |
| **CDS-M2-02** | Clustering shall operate on proposals, objections, comments, and system signals. | `is_clusterable_submission` | Functional |
| **CDS-M2-03** | Evidence submissions shall be excluded from semantic clustering and instead routed to Module 3 (Knowledge Integration). | Design Notes: *"Evidence submissions are intentionally excluded from semantic clustering"* | Functional |
| **CDS-M2-04** | Deduplicated placeholder submissions from Module 1 shall be excluded from clustering. | Design Notes: *"Deduplicated placeholder submissions... are ignored"* | Functional |
| **CDS-M2-05** | The system shall identify sub-issues and dependencies. | §7.1 M2: *"identifies sub-issues and dependencies"* | Functional |
| **CDS-M2-06** | The system shall reveal shared assumptions and hidden conflicts among submissions. | §7.1 M2: *"reveals shared assumptions and hidden conflicts"* | Functional |
| **CDS-M2-07** | The system shall extract implicit values and priorities from submissions. | §7.1 M2: *"extracts implicit values and priorities"* | Functional |
| **CDS-M2-08** | The system shall define scope boundaries (in scope / out of scope) for each issue. | §7.1 M2: *"defines what is and is not within scope"* | Functional |
| **CDS-M2-09** | Module 2 shall not judge or rank proposals — it only structures them. | §7.1 M2: *"This module does not judge proposals"* | Constraint |

---

### Module 3: Knowledge Integration & Context Engine

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M3-01** | The system shall aggregate ecological thresholds and environmental indicators from FRS. | §7.1 M3: *"ecological thresholds and environmental indicators (from FRS)"* | Functional / Interface |
| **CDS-M3-02** | The system shall aggregate material availability, tool capacity, and labor windows from COS. | §7.1 M3: *"material availability, tool capacity, and labor windows (from COS)"* | Functional / Interface |
| **CDS-M3-03** | The system shall aggregate fairness and access constraints from ITC. | §7.1 M3: *"fairness and access constraints (from ITC)"* | Functional / Interface |
| **CDS-M3-04** | The context model shall include a social/fairness layer capturing accessibility impacts and distributional effects. | Module file: `"Social/fairness layer: accessibility impacts, protected-category considerations, distributional effects"` | Functional |
| **CDS-M3-05** | The system shall retrieve safety standards, architectural constraints, and design references from OAD. | §7.1 M3: *"safety standards, architectural constraints, and design references (from OAD)"* | Functional / Interface |
| **CDS-M3-06** | The system shall retrieve historical precedents and past decision outcomes. | §7.1 M3: *"historical precedents and past decision outcomes"* | Functional |
| **CDS-M3-07** | The system shall index submitted evidence, extracting pointers, tags, and summaries. | Module file: `index_evidence` function | Functional |
| **CDS-M3-08** | The system shall map dependencies and couplings with other infrastructure/systems. | Module file: `map_system_dependencies`; ContextModel.dependencies | Functional |
| **CDS-M3-09** | The system shall produce a unified context model for all participants. | §7.1 M3: *"The result is a unified context model"* | Functional |
| **CDS-M3-10** | Module 3 shall not advocate outcomes — it only provides situational context. | §7.1 M3: *"Module 3 does not advocate outcomes"* | Constraint |

---

### Module 4: Norms & Constraint Checking

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M4-01** | The system shall test proposed scenarios against ecological ceilings and regeneration limits. | §7.1 M4: *"ecological ceilings and regeneration limits"* | Functional |
| **CDS-M4-02** | The system shall test proposed scenarios against material and energy availability. | §7.1 M4: *"material and energy availability"* | Functional |
| **CDS-M4-03** | The system shall test proposed scenarios against labor capacity and skill constraints. | §7.1 M4: *"labor capacity and skill constraints"* | Functional |
| **CDS-M4-04** | The system shall test proposed scenarios against accessibility, fairness, and non-coercion rules. | §7.1 M4: *"accessibility, fairness, and non-coercion rules"* | Functional |
| **CDS-M4-05** | The system shall test proposed scenarios against node-level constitutional principles and federated standards. | §7.1 M4: *"node-level constitutional principles and federated standards"* | Functional |
| **CDS-M4-06** | When a constraint is violated, the system shall return explicit modification requirements rather than silently rejecting the scenario. | §7.1 M4: *"If a constraint is violated, the module returns explicit modification requirements"* | Functional |
| **CDS-M4-07** | Module 4 shall enable revision of scenarios, not deadlock or veto. | §7.1 M4: *"enabling revision rather than deadlock or power-based veto"* | Constraint |

---

### Module 5: Participatory Deliberation Workspace

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M5-01** | The system shall provide objection mapping tools for participants. | §7.1 M5: *"objection mapping"* | Functional |
| **CDS-M5-02** | When duplicate objections are merged, the system shall preserve the maximum influence of the merged group. | Module file: objection aggregation math — *"merged objection's influence is max of individual influences"* | Functional |
| **CDS-M5-03** | The system shall support semantic discussion threads. | §7.1 M5: *"semantic discussion threads"* | Functional |
| **CDS-M5-04** | The system shall support scenario comparison. | §7.1 M5: *"scenario comparison"* | Functional |
| **CDS-M5-05** | The system shall support preference gradient expression. | §7.1 M5: *"preference gradients"* | Functional |
| **CDS-M5-06** | The system shall provide pros/cons visualization. | §7.1 M5: *"pros/cons visualization"* | Functional |
| **CDS-M5-07** | The system shall allow participants to co-develop scenario modifications during deliberation. | Module file: *"co-develop scenario modifications"*; `apply_modifications` in code | Functional |
| **CDS-M5-08** | All deliberation shall be fully visible to participants (non-coercive, transparent). | §7.1 M5: *"Deliberation is non-coercive and fully transparent. Arguments evolve in public view"* | Non-Functional |
| **CDS-M5-09** | Objections shall be treated as information, not obstacles to resolution. | §7.1 M5: *"objections are treated as information — not obstacles"* | Constraint |
| **CDS-M5-10** | Module 5 shall not produce decisions — it only prepares deliberation state for Module 6. | Module file: *"Module 5 does not decide"* | Constraint |

---

### Module 6: Weighted Consensus Engine

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M6-01** | The system shall evaluate strength of support across participants. | §7.1 M6: *"strength of support across participants"* | Functional |
| **CDS-M6-02** | The system shall evaluate severity and scope of objections. | §7.1 M6: *"severity and scope of objections"* | Functional |
| **CDS-M6-03** | The system shall consider epistemic uncertainty as a factor in consensus synthesis. | Module file: *"epistemic uncertainty"* listed as input to synthesis | Functional |
| **CDS-M6-04** | The system shall consider scenario interdependencies as a factor in consensus synthesis. | Module file: *"scenario interdependencies"* listed as input to synthesis | Functional |
| **CDS-M6-05** | The system shall identify acceptability ranges and conditional approvals. | §7.1 M6: *"acceptability ranges and conditional approvals"* | Functional |
| **CDS-M6-06** | The system shall detect unresolved value conflicts. | §7.1 M6: *"unresolved value conflicts"* | Functional |
| **CDS-M6-07** | The system shall support equalizer weights (constitutional decision-weight adjustments) as an optional override to default participant weights. | Module file: *"Optional equalizer weights (if constitutionally defined)"* | Functional |
| **CDS-M6-08** | The system shall produce structured outcomes: approval, conditional approval, revision request, or escalation. | §7.1 M6: *"It produces outcomes such as approval, conditional approval, revision requests, or escalation"* | Functional |
| **CDS-M6-09** | Consensus thresholds and blocking objection thresholds shall be configurable (not hard-coded). | Module file: `consensus_threshold`, `block_threshold` as function parameters | Non-Functional |
| **CDS-M6-10** | Minority concerns shall not be overrideable by numerical dominance alone. | §7.1 M6: *"ensuring minority concerns cannot be overridden by numerical dominance alone"* | Constraint |
| **CDS-M6-11** | The system shall not use binary majority voting for decision outcomes. | §7.1 M6: *"Rather than binary voting"* | Constraint |

---

### Module 7: Transparency, Versioning & Accountability

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M7-01** | The system shall archive all CDS artifacts: submissions, revisions, structured issue maps, contextual evidence, constraint reports, deliberation outcomes, consensus calculations, and final decisions with rationales. | §7.1 M7: *"all submissions and revisions, structured issue maps, contextual evidence, constraint reports, deliberation outcomes, consensus calculations, final decisions and rationales"* | Functional |
| **CDS-M7-02** | Module 7 shall record artifacts from all CDS modules (1–10), including Module 9 outcomes and Module 10 review results. | Module file: *"Module 7 may receive any artifact produced by CDS Modules 1–10"* | Functional |
| **CDS-M7-03** | The system shall provide versioned snapshots of issue state (not just diff/log). | Module file: *"Versioned snapshots of issue state"* | Functional |
| **CDS-M7-04** | The system shall maintain full process trace for every decision (from intake through dispatch). | §7.1 M7: *"full process trace"*; Overview: *"Any resident can trace a tool-library decision from initial proposals through... final approval"* | Functional |
| **CDS-M7-05** | Log entries shall be filterable/queryable by issue ID for audit trail reconstruction. | Module file: `summarize_issue_history` filters by `issue_id` | Functional |
| **CDS-M7-06** | Records shall be append-only. | §7.1 M7: *"Records are append-only"* | Non-Functional |
| **CDS-M7-07** | Records shall be cryptographically linked. | §7.1 M7: *"cryptographically linked"* | Non-Functional |
| **CDS-M7-08** | The system shall support hash chain integrity validation to detect tampering, deletion, or reordering of log entries. | Module file: `validate_hash_chain` | Non-Functional |
| **CDS-M7-09** | Records shall be accessible through public dashboards. | §7.1 M7: *"accessible through public dashboards"* | Non-Functional |

---

### Module 8: Implementation Dispatch Interface

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M8-01** | The system shall translate approved decisions into machine- and human-readable dispatch packets. | §7.1 M8: *"machine- and human-readable dispatch packets"* | Functional |
| **CDS-M8-02** | The system shall dispatch only decisions with `status = "approved"` and `directive = "approve"` — other outcomes must not trigger dispatch. | Module file: preconditions `decision.status == "approved"`, `consensus.directive == "approve"` | Constraint |
| **CDS-M8-03** | Dispatch packets shall specify tasks and workflows for COS. | §7.1 M8: *"tasks and workflows (for COS)"* | Functional / Interface |
| **CDS-M8-04** | Dispatch packets shall specify design updates for OAD. | §7.1 M8: *"design updates (for OAD)"* | Functional / Interface |
| **CDS-M8-05** | Dispatch packets shall specify labor weighting or access rules for ITC. | §7.1 M8: *"labor weighting or access rules (for ITC)"* | Functional / Interface |
| **CDS-M8-06** | Dispatch packets shall specify monitoring parameters and success metrics for FRS. | §7.1 M8: *"monitoring parameters and success metrics (for FRS)"* | Functional / Interface |
| **CDS-M8-07** | Dispatch packets shall include cooperative responsibility assignments (which cooperative executes which task). | Module file: `assign_cooperatives` | Functional |
| **CDS-M8-08** | Dispatch packets shall include material and resource requirements. | Module file: `estimate_materials`; DispatchPacket.materials | Functional |
| **CDS-M8-09** | Dispatch packets shall include scheduling windows. | Module file: `compute_schedule`; DispatchPacket.schedule | Functional |
| **CDS-M8-10** | The system shall detect circular task dependencies and return a conflict report instead of dispatching. | Module file: *"If a cycle exists... CDS returns a conflict report"* | Functional |

---

### Module 9: Human Deliberation & High-Bandwidth Resolution

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M9-01** | The system shall detect when disagreement is rooted in value/ethical/cultural conflict rather than data or feasibility gaps. | §7.1 M9: *"CDS detects that disagreement is not rooted in data insufficiency, feasibility constraints, or scenario optimization, but in human meaning"* | Functional |
| **CDS-M9-02** | Module 9 shall only be triggered by Module 6's `escalate_to_module9` directive — participants cannot manually invoke it. | Module file: *"Module 9 is invoked only when Module 6 produces... directive = 'escalate_to_module9'"* | Constraint |
| **CDS-M9-03** | Escalation to high-bandwidth deliberation requires: (1) computational non-convergence (low consensus or high objection pressure), (2) disagreement persistence across deliberation cycles, and (3) failure of standard facilitated deliberation to converge. | Addendum: *"Syntegrity should be triggered only when..."* three conditions | Constraint |
| **CDS-M9-04** | Escalation thresholds (consensus, objection, persistence) shall be configurable, not hard-coded. | Addendum: thresholds presented as parameters | Non-Functional |
| **CDS-M9-05** | The system shall initiate structured high-bandwidth human deliberation processes (facilitated circles, ethical panels, or equivalent). | §7.1 M9: *"This module initiates structured, high-bandwidth human deliberation processes"* | Functional |
| **CDS-M9-06** | Escalated deliberation shall use a representative subset of participants, not the full participant body. | Addendum: balanced representation | Functional |
| **CDS-M9-07** | Module 9 outcomes shall include a record of remaining unresolved tensions, if any. | Module file: `Module9Outcome.unresolved_notes` | Functional |
| **CDS-M9-08** | Resolutions from Module 9 shall be formally captured by Module 7 (Transparency & Versioning). | §7.1 M9: *"every resolution produced here is formally captured by Module 7"* | Functional / Interface |
| **CDS-M9-09** | Resolutions from Module 9 shall be routed into execution through Module 8 (Implementation Dispatch). | §7.1 M9: *"routed into execution through Module 8"* | Functional / Interface |
| **CDS-M9-10** | If Module 9 fails to fully resolve the conflict, the outcome may be routed back to Modules 5–6 for further refinement. | Module file: *"Module 6 / 5 if further refinement is required"* | Functional / Interface |
| **CDS-M9-11** | Module 9 shall not override earlier CDS logic — it extends it. | §7.1 M9: *"Module 9 does not override earlier CDS logic; it extends it"* | Constraint |

---

### Module 10: Review, Revision & Override

| # | Requirement | Source | Type |
|---|-------------|--------|------|
| **CDS-M10-01** | The system shall accept review triggers from FRS (ecological stress, risk, drift). | §7.1 M10: *"FRS signals indicating ecological stress, risk, or drift"* | Functional / Interface |
| **CDS-M10-02** | The system shall accept review triggers from COS (persistent implementation bottlenecks). | §7.1 M10: *"COS reports of persistent implementation bottlenecks"* | Functional / Interface |
| **CDS-M10-03** | The system shall accept review triggers from ITC (emerging inequity or coercive dynamics). | §7.1 M10: *"ITC indicators of emerging inequity or coercive dynamics"* | Functional / Interface |
| **CDS-M10-04** | The system shall accept review triggers when modeled assumptions prove incomplete or incorrect. | §7.1 M10: *"evidence that modeled assumptions were incomplete or incorrect"* | Functional |
| **CDS-M10-05** | The system shall accept review triggers when environmental, social, or material conditions change. | §7.1 M10: *"changes in environmental, social, or material conditions"* | Functional |
| **CDS-M10-06** | The system shall support four review outcomes: reaffirm, amend, partially revoke, or reopen for full re-deliberation. | §7.1 M10: *"can reaffirm a decision, amend it with updated constraints, partially revoke it, or reopen it for full re-deliberation"* | Functional |
| **CDS-M10-07** | Revisions shall be treated as normal governance function, not failure or blame. | §7.1 M10: *"Revision is treated as a normal and expected function of governance, not as failure or blame"* | Constraint |
| **CDS-M10-08** | All revisions shall be recorded through Module 7. | §7.1 M10: *"All revisions are transparently recorded through Module 7"* | Functional / Interface |
| **CDS-M10-09** | When necessary, revisions shall be routed back through Modules 2–6 for renewed deliberation and consensus. | §7.1 M10: *"routed back through Modules 2–6 for renewed deliberation and consensus"* | Functional / Interface |
| **CDS-M10-10** | Human participants may submit review requests (not just system subsystems). | Module file: *"human submissions (harm, failure, misalignment)"* listed as trigger source | Functional |
| **CDS-M10-11** | Review requests shall carry an explicit reason code from a defined set (frs_risk, cos_failure, itc_equity_drift, constraint_violation, new_evidence, changed_conditions). | Module file: `ReviewRequest.reason` enum | Functional |
| **CDS-M10-12** | Decisions that violate hard ecological or safety constraints shall be automatically reopened for deliberation, not merely amended. | Module file: *"Hard constraint violation (automatic reopen)"* | Functional |
| **CDS-M10-13** | The system shall detect divergence between modeled projections and observed outcomes and trigger review when divergence exceeds a threshold. | Module file: divergence math sketch | Functional |
| **CDS-M10-14** | Amended decisions shall be redispatched via Module 8. | Module file: *"Redispatch via Module 8 if amended"* | Functional / Interface |
