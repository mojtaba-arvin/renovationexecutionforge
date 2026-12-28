# RenovationExecutionForge Capability Scope

**Candidate scope only. Nothing in this document describes an implemented capability. Product implementation remains DEFERRED.**

## Candidate capability areas

| Area | Potential user outcome | Evidence required before implementation |
|---|---|---|
| Project brief and constraints | Capture the property goal, budget, priorities, and constraints | Validated owner/professional workflow and required property-context fields |
| Work-scope definition | Organize work into reviewable packages, inclusions, exclusions, and assumptions | Qualified review, local terminology, measurable scope acceptance, and safety boundaries |
| Cost and material choices | Compare options, quotes, quantities, labor, and local cost assumptions | Permissioned local data, source provenance, freshness, geography, units, taxes, uncertainty, and human approval |
| Trade sequencing | Understand the order and dependencies of work packages | Validated trade dependencies, local practice, lead times, resource constraints, and qualified review |
| Decisions and approvals | Record selections, quote acceptance, and scope changes | Clear decision rights, contract terms, and auditability |
| Contractor coordination | Keep participants aligned on responsibilities, dates, and changes | Validated participant roles, contracts, communications, and dispute boundaries |
| Progress evidence | Record milestones, photos, issues, and status updates | Consent, privacy, access controls, retention, and a defined meaning for each status |
| Inspection and handover | Organize inspection outcomes, punch lists, manuals, warranties, and acceptance records | Local permit/inspection rules, qualified professionals, and acceptance responsibility |

## Candidate user journey

1. A property owner or professional describes the renovation goal, constraints, property context, budget range, and desired outcome.
2. The project is decomposed into candidate work packages with explicit inclusions, exclusions, assumptions, and unresolved questions.
3. Local quotes, materials, labor, and cost references are reviewed with their sources, dates, units, and limitations.
4. Work packages are arranged into a proposed trade sequence with dependencies, lead times, and decision points.
5. The responsible parties review the scope, estimate, schedule, and contract responsibilities.
6. Decisions, selections, approvals, and change requests are recorded before they are treated as accepted.
7. Participants record progress, issues, evidence, and material deviations.
8. Qualified professionals handle permits, inspections, safety, and technical approvals where required.
9. Completion, punch-list items, warranties, manuals, and handover evidence are reviewed by the responsible parties.

This is a conceptual journey, not a workflow implemented by this repository.

## Important distinctions

- **Estimate:** a forecast based on stated quantities, rates, assumptions, and exclusions; it is not a guaranteed final cost.
- **Quote/proposal:** an offer from a supplier or contractor under stated terms; it is not automatically accepted or complete.
- **Budget:** an owner-approved planning limit or allocation; it is not proof that the work can be completed for that amount.
- **Contract:** a legally meaningful agreement between parties; the product must not invent or replace legal review.
- **Schedule:** a proposed sequence and timing; it is not a guarantee of resource availability or completion date.
- **Progress evidence:** a record of reported work or observations; it is not independent certification of quality or safety.
- **Inspection/approval:** a decision by the qualified person or authority responsible for it; the product must not imply approval from a stored document alone.
- **Handover:** a defined acceptance and transfer of project records; it does not erase unresolved defects, warranties, or contractual obligations.

## Explicit non-goals

Unless a future, separately authorized product definition establishes otherwise, the concept does not include:

- Certified quantity surveying, professional cost consultancy, architectural/engineering design, or structural assessment.
- Legal advice, contract certification, permit issuance, or regulatory approval.
- Contractor endorsement, licensing verification, background checks, or a guarantee of contractor quality.
- Autonomous work supervision, construction-site safety certification, or building-code compliance decisions.
- Guaranteed project costs, savings, material availability, start dates, or completion dates.
- Property valuation, mortgage/credit decisions, insurance underwriting, or investment-return advice.
- Holding client funds, lending, escrow, payment processing, or acting as a general contractor.
- Scraping or reusing supplier/contractor quotes, price lists, plans, photos, or property documents without documented rights.

## Product-boundary questions

- Is the first user the property owner, renovation contractor, designer, or project manager?
- Is the primary problem defining scope, comparing quotes, planning trades, coordinating changes, or collecting handover evidence?
- Does the product complement existing contractor software or compete with it?
- Which activities require a licensed or qualified professional in the first jurisdiction?
- Which decisions remain with the owner, contractor, designer, inspector, or authority?
- What local data is required, and what rights permit its use?

## Guardrails for future concept validation

- Show the source, date, geography, unit, tax treatment, and permitted purpose of cost references.
- Distinguish an indicative estimate from a supplier/contractor quote and an accepted contract price.
- Expose quantities, assumptions, exclusions, contingencies, and uncertainty.
- Record who approved a scope, quote, material selection, or change and when.
- Preserve the original and revised scope when changes occur.
- Do not infer completion, inspection approval, safety, or code compliance from a progress photo or status update.
- Require qualified human review for technical, structural, code, safety, and legal matters.
- Keep property/site documents and participant information within documented privacy, access, retention, and sharing rules.

The existing [Product Readiness](PRODUCT-READINESS.md) record remains authoritative for all DEFER gates.
