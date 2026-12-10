# Estándares OpenSpec de AMF: catálogo normativo de reglas

**Línea base:** catálogo consolidado MF-10 v0.2. **Estado:** piloto técnico validado en APP-000 con OpenSpec CLI 2.3.0; revisión humana y aceptación formal completadas el 2026-12-09.

## Classification
- **O – Obligatoria:** applies to every change within the rule's scope.
- **C – Condicional:** mandatory when its stated condition applies; otherwise no artificial content is required.
- **R – Recomendación:** preferred practice; may be omitted with a valid reason if no mandatory rule is compromised.

Rule IDs are catalog identifiers for maintenance and traceability. They are not required inside OpenSpec artifacts and must not alter OpenSpec requirement syntax.

## Transversal rules

| ID | Class | Rule | Verification |
|---|---|---|---|
| AMF-OS-GEN-001 | O | OpenSpec is the source of truth; do not create parallel documents reproducing proposal, specs, design or tasks. | Each decision/requirement has one maintained source. |
| AMF-OS-GEN-002 | O | Maintain traceability between problem, scope, requirements, design decisions and tasks. | Need-to-validation path is understandable without artificial IDs. |
| AMF-OS-GEN-003 | O | Distinguish existing/proposed behavior, confirmed facts and assumptions. | Material unknowns are declared; assumptions are not facts. |
| AMF-OS-GEN-004 | O | Preserve existing behavior and contracts unless changes are explicit and submitted for approval. | Every intentional difference is visible against baseline. |
| AMF-OS-GEN-005 | O | Respect structure, dependencies and lifecycle of selected OpenSpec schema. | Run available validation; review paths and dependencies. |
| AMF-OS-GEN-006 | O | Submit decisions altering scope, behavior, contracts, architecture or risk to human review at defined control points. | Approval evidence exists in normal workflow; generation is not approval. |
| AMF-OS-GEN-007 | C | When sensitive data, security, privacy, compliance or availability are affected, document applicable constraints and controls. | Controls appear or non-applicability is justified. |
| AMF-OS-GEN-008 | R | Use precise language and prefer vendor-/technology-neutral descriptions. | Review ambiguity and unjustified coupling. |

## proposal.md

| ID | Class | Rule | Verification |
|---|---|---|---|
| AMF-OS-PRO-001 | O | Explain problem/opportunity and reason for change. | Motivation is concrete, not merely a solution description. |
| AMF-OS-PRO-002 | O | Define scope and non-goals. | Included and excluded work is identified. |
| AMF-OS-PRO-003 | O | Describe relevant application baseline and available sources. | Affected components/capabilities/contracts identified; gaps declared. |
| AMF-OS-PRO-004 | O | Identify expected capabilities and impacts for users, integrations and operations. | Impacts relate to scope. |
| AMF-OS-PRO-005 | C | Declare functional, API, event, data or compatibility changes when applicable. | Behavior/contract changes are explicit. |
| AMF-OS-PRO-006 | C | Identify constraints, dependencies, risks and assumptions affecting feasibility. | Relevant items recorded with treatment/owner where possible. |
| AMF-OS-PRO-007 | O | Identify decisions and required human approvals. | Review points explicit and linked to team process. |
| AMF-OS-PRO-008 | R | Focus on why and what; reserve technical detail for design.md. | No extensive duplication of design/specs. |

## specs/**/*.md

| ID | Class | Rule | Verification |
|---|---|---|---|
| AMF-OS-SPE-001 | O | Specify observable behavior and system constraints, not implementation tasks. | Requirements describe verifiable outcomes. |
| AMF-OS-SPE-002 | O | Formulate atomic, unambiguous, verifiable requirements using schema convention. | Each requirement is testable and avoids vague terms. |
| AMF-OS-SPE-003 | O | Include scenarios with conditions and expected outcomes. | Main flow and relevant exceptions are covered. |
| AMF-OS-SPE-004 | O | Use supported delta operations correctly (ADDED, MODIFIED, REMOVED, RENAMED). | Deltas express intended change and complete resulting requirements where required. |
| AMF-OS-SPE-005 | O | Do not implicitly remove or weaken existing requirements. | Every modification/removal is intentional, visible and justified. |
| AMF-OS-SPE-006 | C | Specify API, event, message, data or integration contracts when affected. | Relevant structure, semantics, errors and compatibility described. |
| AMF-OS-SPE-007 | C | Specify relevant non-functional attributes. | Applicable security, performance, resilience, observability, availability, scalability, privacy or maintainability criteria are verifiable. |
| AMF-OS-SPE-008 | C | Define error, limit, retry, duplicate or degradation behavior when relevant. | Scenarios cover risks of modified behavior. |
| AMF-OS-SPE-009 | R | Organize specs by capability/domain; avoid mixing unrelated requirements. | Each file has coherent, findable purpose. |

## design.md

| ID | Class | Rule | Verification |
|---|---|---|---|
| AMF-OS-DES-001 | O | Every modernization change MUST include design.md, regardless of complexity or architectural impact. The depth of the technical assessment must be proportional to the change; explicitly state when no relevant architectural impact is identified and do not invent decisions or artificial content. | design.md exists for every change; simple changes contain a concise assessment and explicit impact statement. |
| AMF-OS-DES-002 | O | Record relevant architectural decisions and rationale; include alternatives/trade-offs when useful. | Significant decisions explain reasons and consequences. |
| AMF-OS-DES-003 | O | Identify affected components, interfaces, data flows and integrations; when none are affected, explicitly state that no relevant impact has been identified. | Design explains affected elements and interactions or records an explicit no-impact assessment. |
| AMF-OS-DES-004 | C | Define transition, migration, compatibility and reversal when deployments, data, contracts or consumers are affected. | Viable strategy exists for applicable concerns. |
| AMF-OS-DES-005 | C | Document security, privacy, secrets, identity and trust-boundary controls when applicable. | Controls reflected and consistent with requirements. |
| AMF-OS-DES-006 | C | Describe observability and operations when relevant flows are introduced or changed. | Necessary signals identified; unnecessary sensitive data avoided. |
| AMF-OS-DES-007 | O | Make technical risks, dependencies and open questions affecting implementation visible. | Unresolved matters are not presented as settled. |
| AMF-OS-DES-008 | R | Avoid repeating proposal/specs; focus on how and technical consequences. | No extensive duplication of motivation or requirements. |

## tasks.md

| ID | Class | Rule | Verification |
|---|---|---|---|
| AMF-OS-TSK-001 | O | Decompose work into actionable tasks with verifiable outcomes. | Each task describes an identifiable result. |
| AMF-OS-TSK-002 | O | Maintain traceability between tasks and related requirements, decisions or deliverables. | Need addressed by each task group is identifiable. |
| AMF-OS-TSK-003 | O | Order tasks by dependencies and execution sequence. | Known prerequisites are respected. |
| AMF-OS-TSK-004 | O | Include tests/validations needed to demonstrate requirements. | Changed requirements have appropriate verification. |
| AMF-OS-TSK-005 | O | Mark complete only when implemented and proportional, locatable evidence exists. | Evidence matches result and is findable in commit, PR, CI or another system. |
| AMF-OS-TSK-006 | O | Keep a task pending if incomplete or unverifiable. | Intent, estimate or code generation alone does not complete it. |
| AMF-OS-TSK-007 | C | Include static analysis, security, performance, migration, deployment or operational validation when scope/risk requires. | Controls are proportionate and justified. |
| AMF-OS-TSK-008 | R | Keep tasks small enough to execute and review effectively. | Independent or overly broad outcomes are decomposed. |

## Evidence policy
Evidence is proportional to task type and risk, not a fixed checklist. Examples: implementation commit/PR; test pipeline/report; quality/security analysis; contract/consumer validation; migration rehearsal; deployment record or smoke test. Evidence remains in its system of record. Do not copy complete logs, reports or PR contents into tasks.md. A separate evidence field per checkbox is not required when the normal workflow makes evidence locatable. Without sufficient evidence, the task remains pending.

## Responsibilities
- **Schema instructions:** normative rules, conditions, constraints and criteria for agents creating/updating artifacts.
- **Templates:** structure and authoring prompts; they do not duplicate the full catalog.
- **OpenSpec validation:** structural/consistency checks supported by the tool; it does not prove functional correctness, technical quality or human approval.
- **Human review:** evaluates content, decisions and team control points.
