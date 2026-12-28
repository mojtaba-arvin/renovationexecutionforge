# RenovationExecutionForge Product Positioning

**Status: candidate. Product readiness and renovation execution implementation remain DEFERRED. The name is provisional and is not legally or commercially cleared.**

## One-sentence concept

RenovationExecutionForge is a proposed renovation planning and execution workspace that could translate property goals and budgets into scopes of work, sequencing, cost/material choices, trade coordination, progress tracking, and handover records. This is a candidate concept, not implemented or validated functionality.

## Problem hypothesis

The current hypothesis is that property owners and renovation professionals may need a structured way to translate a property goal and budget into an executable renovation plan, coordinate trades, and maintain progress/handover evidence. The repository contains no validated buyer/user workflows, permissioned local pricing data, supplier/contractor network, local code corpus, or production workflow establishing that need or a differentiated solution. This hypothesis must not be presented as demonstrated demand or delivery performance.

## Proposed scope — not implemented

The concept under consideration includes:

- Translating property goals and budgets into candidate scopes of work.
- Sequencing work and identifying dependencies between trades.
- Organizing local cost, material, and labor choices with explicit assumptions and uncertainty.
- Coordinating trade activities and tracking progress evidence through handover.

These are proposed workflow areas only. The repository does not generate verified construction scopes, provide reliable cost estimates, book or endorse contractors, supervise works, certify safety, or guarantee project outcomes.

## Product boundary

The product boundary against property valuation, contractor marketplaces, and existing project-management capabilities remains OPEN. Do not describe the project as a property valuation system, contractor marketplace, or general-purpose project-management platform without evidence-backed scope decisions.

Any future scope must identify the property owner, contractor, designer, project manager, and other relevant roles; the buyer and decision-maker; and the actual workflow to be improved. No validated customer segment, buyer, or workflow is established in this repository.

## Cost, contract, and construction-safety boundaries

Any future cost/material/labor information requires permissioned local sources with documented provenance, freshness, geography, units, taxes, and permitted use. Estimates must expose assumptions, confidence/uncertainty, contingency, exclusions, and human approval. Do not present an estimate as guaranteed or imply precision unsupported by source evidence.

Contracts, change orders, payment milestones, supporting evidence, and disputes require explicit legal responsibilities and human review. The repository does not process payments, issue contractor endorsements, book trades, or manage contractual obligations.

Building-code, permits, inspections, and construction safety are jurisdiction- and project-specific. Qualified professionals must review relevant work; the system must not autonomously certify safety or code compliance, supervise construction, or imply that a permit/inspection has been approved.

## Current evidence state

| Decision or evidence area | Current status | What is still required |
|---|---|---|
| Accountable product owner | OPEN | Named owner and explicit maintenance commitment |
| Buyer, users, and workflows | OPEN | Direct evidence of distinct property-owner, contractor, designer, or project-manager workflows |
| Product boundary | OPEN | Evidence-backed boundary against property valuation, contractor marketplaces, and existing project-management capabilities |
| Local cost/material/labor data | OPEN | Permissioned sources with provenance, freshness, geography, units, taxes, and data rights |
| Estimate model and uncertainty | OPEN | Transparent assumptions, confidence intervals, contingency, exclusions, and human approval |
| Contracts and commercial workflow | OPEN | Contract/change-order/payment milestone/evidence/dispute flows and mapped legal responsibilities |
| Building code, permits, and safety | OPEN | Jurisdiction-specific requirements, permit/inspection handling, and qualified-professional oversight |
| Privacy and security | OPEN | Secure property/site document handling, access controls, tenant isolation, retention/deletion, and audit |
| Validation evidence | OPEN | Representative source-grounded fixtures, independent estimate comparisons, schedule/resource edge cases, reproducible tests, and security review |
| Portfolio non-overlap | OPEN | Evidence-backed boundary against shared workflow/optimization capabilities |
| Distribution and support | OPEN | Approved distribution and support model |
| Product naming | PROVISIONAL | Legal and commercial clearance before package or product publication |

The authoritative readiness gates and deferred decision are maintained in [Product Readiness](PRODUCT-READINESS.md). OPEN means evidence has not been established in this repository; it is not a pass.

## Candidate shared dependencies

The planning record identifies `agent-workflow-orchestration-engine`, `optimization-simulation-engine`, and `ai-evaluation-model-operations-toolkit` as candidate shared dependencies. Verify ownership, contracts, permitted data, security, and operational status before integrating; no availability is assumed.

## Explicit non-claims and data boundary

The repository is a prepared engineering foundation, not a working renovation planning or execution service. It currently has no validated pricing data, supplier/contractor network, local code corpus, or production workflow connected.

Do not use this repository or a future prototype as a source of guaranteed construction costs, contractor endorsements, code compliance, or safety certification. Do not represent an estimate as accurate without independent source-grounded validation. Do not commit confidential property/site documents, private customer data, contractor records, credentials, or unlicensed source material to this public repository. Use synthetic fixtures or public/permissioned material only after data rights and permitted use have been verified.

The name RenovationExecutionForge remains provisional and is not legally or commercially cleared. Do not publish a package, product listing, or commercial commitment under this name until the naming gate is completed.

## Relationship to this repository's engineering baseline

This repository also contains the inherited GitHub Repository Bootstrap engineering and operating foundation. Its template-adoption, maintenance, command, Pending Work, and Gateway documentation describes repository infrastructure; it is not RenovationExecutionForge product functionality or evidence of construction/cost/safety readiness.

- [Product readiness gates](PRODUCT-READINESS.md) are the source of truth for the DEFER disposition and required evidence.
- [Project Execution Specification](EXECUTION-SPECIFICATION.md) remains a DRAFT scaffold; its OPEN fields are not commitments.
- [Bootstrap project positioning and repository metadata](project-positioning.md) describes GitHub Repository Bootstrap, not RenovationExecutionForge.

## Go/no-go rule

RenovationExecutionForge remains **NO-GO for verified cost estimation, contractor booking/endorsement, work supervision, code/safety certification, payment processing, deployment, package publication, and public project-performance claims** until the readiness gates have inspectable evidence and an accountable owner records an explicit decision. Documentation of a proposal, a green repository CI run, or the presence of Bootstrap engineering workflows does not satisfy those gates.
