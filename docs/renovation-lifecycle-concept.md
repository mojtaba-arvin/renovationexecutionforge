# RenovationExecutionForge — Renovation Lifecycle Concept

**Conceptual product document only. This is not a technical architecture, data schema, algorithm, or implementation plan. Product implementation remains DEFERRED.**

## Purpose

The concept is to help the relevant participants understand how an initial property goal becomes a reviewed scope, cost proposal, sequence of work, approved changes, progress record, and handover package.

The product must distinguish a plan, estimate, quote, contract, progress report, inspection, and acceptance decision. They have different owners, legal meanings, and levels of authority.

## Conceptual lifecycle

The following is a product-level relationship model. It does not prescribe software components or technical execution order.

```mermaid
flowchart TD
    G["Owner goal and constraints"] --> S["Draft work scope"]
    S --> E["Estimate assumptions and contractor proposals"]
    E --> A["Owner / responsible-party decisions and approvals"]
    A --> P["Trade sequence and project plan"]
    P --> W["Work progress and evidence"]
    W --> C{"Scope or cost change?"}
    C -->|No| I["Qualified inspection / completion review"]
    C -->|Yes| R["Change request, revised scope and price"]
    R --> A
    I --> H["Handover, defects, manuals and warranty records"]
```

The diagram is a proposed conceptual journey, not an implemented workflow or a guarantee that every renovation follows the same sequence.

## Main product concepts

### Owner goal and constraints

The outcome the owner wants, the budget range, time constraints, occupancy requirements, priorities, and property context. The first product must not assume a universal property questionnaire or one renovation category.

### Work scope

A reviewable description of work packages, quantities, inclusions, exclusions, assumptions, quality expectations, dependencies, and acceptance criteria. Scope definition may require qualified design, engineering, or quantity-surveying input.

### Estimate and contractor proposal

An estimate is a forecast based on stated assumptions and source evidence. A contractor quote/proposal is an offer under stated terms. The two are not interchangeable. Any comparison should make quantities, quality, allowances, exclusions, taxes, and contingencies visible.

### Decisions and approvals

A decision records which person with the appropriate authority accepted a scope, quote, material selection, schedule, or change. A stored record is not proof of legal authority unless identity and authority have been established separately.

### Trade sequence and project plan

A proposed order of work packages, dependencies, lead times, milestones, and decision gates. The schedule is a planning view, not a guarantee that a contractor, worker, material, or inspection will be available at a particular time.

### Progress and evidence

Reports, photographs, milestone records, issues, and updates supplied by project participants. They may help explain progress but do not independently certify workmanship, safety, code compliance, or completion.

### Change request

A request to alter scope, material, quantity, timing, or price. It should remain distinct from an approved change; the responsible parties need to review the impact before it is treated as accepted.

### Inspection and handover

A review by the qualified professional or authority responsible for the relevant inspection, followed by an agreed completion and handover record. The product must not imply that a permit, inspection, safety check, or regulatory approval has been granted merely because a document or status is present.

## Evidence distinctions

| Record | What it may establish | What it does not establish by itself |
|---|---|---|
| Owner brief | Desired outcome and constraints | Technical feasibility or a complete work scope |
| Scope document | Proposed work, quantities, inclusions, and exclusions | Contractor acceptance or legal compliance |
| Cost reference | A dated indicative rate or material price | A binding quote or final project cost |
| Contractor proposal | An offer under stated terms | Acceptance, work completion, or guaranteed quality |
| Approved contract/change order | Agreed obligations between the relevant parties | That work was performed or inspected |
| Schedule | Planned timing and dependencies | Resource availability or guaranteed completion |
| Progress report/photo | A participant-reported observation | Independent quality, safety, or code certification |
| Inspection report | Findings by the identified inspector/professional | Approval outside the inspector's authority or scope |
| Handover record | Transfer of agreed project documents and outstanding items | Absence of hidden defects or waiver of warranties/rights |

## Status language

A future product should avoid one ambiguous “complete” status. Depending on the validated workflow, separate statuses may be needed for:

- Scope drafted, reviewed, or approved.
- Estimate prepared, revised, or accepted.
- Quote received, compared, or accepted.
- Contract signed or amended.
- Material selected, ordered, delivered, or installed.
- Work scheduled, started, reported, or completed by a participant.
- Change requested, priced, approved, rejected, or implemented.
- Inspection requested, performed, passed, failed, or requiring correction.
- Defect recorded, assigned, corrected, or accepted.
- Handover prepared, reviewed, or accepted.

The meaning and authority of each status must be established for the chosen market and user workflow.

## Exceptions and unresolved conditions

A reviewable concept should be able to represent:

- Missing or conflicting property information.
- Unclear or incomplete scope.
- Stale or non-local cost data.
- Different quote inclusions, exclusions, and quality levels.
- Material substitution or supplier delay.
- Unknown site conditions or concealed defects.
- Schedule delay or trade dependency conflict.
- Unapproved scope or price change.
- Safety concern or inspection failure.
- Defect, incomplete handover, or warranty question.

The relevant qualified person or contracting party—not the software alone—must resolve technical, safety, legal, and contractual matters.

## Product boundary

The concept may eventually help participants coordinate planning information and evidence. It does not currently:

- Design, engineer, certify, or supervise construction work.
- Guarantee project cost, schedule, quality, safety, or completion.
- Approve permits, inspections, or building-code compliance.
- Endorse contractors or guarantee their qualifications.
- Process payments, provide lending, or act as a general contractor.
- Replace the owner's, contractor's, designer's, engineer's, inspector's, or authority's responsibilities.

The authoritative [Product Readiness](PRODUCT-READINESS.md) record remains DEFER. No production workflow or construction coordination is authorized.
