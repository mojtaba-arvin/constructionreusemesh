# Product scope

## Product boundary

ConstructionReuseMesh is intended to support reuse of surplus construction materials by connecting material availability with project demand, organizing condition and suitability review, supporting fair-value discussions, and coordinating exchange and transport information.

The product focus is a material-reuse marketplace and coordination workflow. It is not ordinary procurement of new materials, a complete construction project-management suite, a material-certification authority, or a logistics provider.

## Capability areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Surplus listings | Describe available material, quantity, specification, condition, location, and availability. | Part of the stated concept; listing policy and source authorization remain open. |
| Project demand | Capture material requirements, quantity, intended use, location, and timing. | Part of the stated concept; source and revision handling remain open. |
| Matching | Identify potentially suitable supply for stated demand. | Intended capability; no automatic suitability determination is established. |
| Condition review | Organize inspection, photographs, provenance, and quality evidence. | Intended capability; no universal certification or grade standard is selected. |
| Fair-value estimation | Help parties discuss value using explicit assumptions and relevant factors. | Intended capability; no binding appraisal or price model is established. |
| Exchange coordination | Support reservation, transfer, collection, and delivery information. | Part of the stated concept; no transaction or transport service is claimed. |
| Traceability | Preserve listing, demand, review evidence, assumptions, and approvals. | Product expectation; exact record and audit contract remain open. |

## Product-level expectations

Future outputs should:
- identify material description, quantity, condition, provenance, and availability source;
- distinguish seller-provided statements from inspected or independently verified evidence;
- show why a potential match was surfaced and which requirements remain unverified;
- expose valuation assumptions and avoid presenting estimates as binding prices;
- make location, timing, handling, and transport dependencies visible;
- preserve human review and approval before any exchange; and
- avoid implying environmental benefits without a defined evidence method.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human and organizational authority boundary

Material owners, buyers, project teams, qualified inspectors, engineers, and authorized commercial personnel retain responsibility for verifying ownership and condition, confirming suitability, negotiating prices, approving exchanges, transferring materials, arranging transport, making payments, and accepting materials for construction use.

ConstructionReuseMesh is not documented as an autonomous marketplace transaction executor or material-certification authority.

## Non-goals and boundaries

- **Not new-material procurement.** The product focus is reuse of surplus or recovered construction materials.
- **Not a full construction-management suite.** The product does not manage every project, schedule, or site workflow.
- **Not material certification.** A listing or document does not prove that a material is safe or suitable for a use.
- **Not guaranteed matching.** A suggested match requires technical and commercial review.
- **Not a binding valuation.** Value estimates are references for human negotiation, not guaranteed prices.
- **Not autonomous transaction execution.** The product does not independently negotiate, reserve, sell, purchase, or transfer ownership.
- **Not a logistics provider.** It does not guarantee collection, transport, or delivery.
- **Not a quantified environmental claim.** No carbon, waste, or circularity result is established.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, or measured commercial or environmental outcomes.

## Scope still to be resolved

Initial buyer/seller workflows; project and material categories; supported regions and standards; listing and demand requirements; ownership and source authorization; inspection and condition evidence; suitability criteria; valuation and negotiation; reservation and transaction policies; payment, insurance, and disputes; logistics and transfer; commercial-data access and retention; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe marketplace architecture, catalog or matching algorithms, material grading models, valuation formulas, payment services, logistics integrations, data schemas, APIs, databases, programming languages, or deployment topology.
