# Reference architecture: evidence, verification and admission

Version 2.1 — conceptual reference, not a deployed product or an industry standard.

The objective is an engineering process that can justify an admission decision about a specific AI-assisted change, within declared requirements and evidence limits. The architecture describes responsibilities and boundaries. It does not prescribe a particular controller, agent topology, prompt, storage design, implementation sequence or proprietary verification mechanism.

## 1. Separate the questions

| Responsibility | Question | Result |
|---|---|---|
| Requirement and authority | What is requested, and who can accept it? | Declared scope, acceptance criteria and decision owner |
| Proposal | What change is offered? | Identified candidate revision |
| Evidence | What observations support or contradict the claim? | References, check outcomes and limitations |
| Independent assessment | Which requirements are supported, contradicted or unresolved? | A bounded assessment with reasons |
| Admission | Given the assessment and policy, what may enter the engineering system? | Accept, escalate or reject |
| Measurement | How well does this process perform on a defined population? | Outcomes, coverage, costs and uncertainty |

These are logical responsibilities, not required services or a mandated execution pipeline. An existing CI system and review policy may already implement them. Independence is a property of the evidence, its control and decision authority, not a requirement to deploy a separate machine, model or product.

```mermaid
flowchart TD
  R[Requirements and decision authority] --> P[Identified proposal]
  R --> E[Evidence and independent checks]
  P --> E
  E --> A[Bounded assessment]
  R --> D[Authorized admission decision]
  A --> D
  D --> Y[Accept]
  D --> U[Escalate]
  D --> N[Reject]
  D -. recorded outcomes .-> M[Independent process measurement]
```

The arrows describe conceptual dependencies, not an implementation. Measurement is retrospective or experimental and does not grant admission authority.

## 2. Boundaries

- **Identity:** a decision refers to a specified requirement, candidate version, evidence scope and relevant environment. Evidence about another revision is not automatically evidence about this one.
- **Independence:** the proposer may contribute tests, explanations and observations. For the claim under assessment, these are not a substitute for an appropriately controlled independent reference. A second model is not independent merely because it is a different model.
- **Sufficiency:** a true observation may be irrelevant or incomplete. Matching a source quote establishes only the stated reference property, not functional behavior.
- **Authority:** an assessment is not a release permission. The organization's authorized decision maker or policy determines admission; an advisory tool cannot silently inherit that authority.
- **Uncertainty:** a missing, unavailable or inapplicable check is not a pass. Escalation must be possible without inventing evidence.
- **Measurement:** use independently evaluated outcomes and declared denominators; report correct yield, abstention, false blocks, costs and uncertainty alongside adverse outcomes.

## 3. Integration with existing engineering controls

Start by mapping what the team already has: requirements, code ownership, review, tests, CI, artifact provenance and admission policy. Ask what question each control answers, who controls the evidence, which revision it concerns, and what happens when it cannot answer. Do not equate a green pipeline with a guarantee of correctness; also do not assume a green pipeline is weak.

Where existing controls answer the relevant questions and preserve authority, there is no architectural requirement to add a new layer or tool. Where a material gap remains, propose the smallest justified change, compare it with the strongest practical baseline, and include the burden of additional review and false blocks. See [Measurement model](MEASUREMENT_MODEL.md).

## 4. Three distinct outcomes

Accept is permission under a declared policy for a stated scope, not proof of universal correctness or safety. Escalate is a deliberate decision to seek additional evidence or authorized human judgment; it is not silent acceptance. Reject withholds admission because a requirement or policy is contradicted or a required condition is not met; the reason must distinguish a demonstrated defect from a policy or evidence limitation.

These are conceptual decision outcomes. Tool-specific labels and historical study dispositions retain their original definitions. A human override, if policy permits one, is a separate accountable decision, not a retroactive change to an earlier observation.

## 5. Practical orientation

A small example and the minimum information a reviewer needs are in [Evidence and decision model](EVIDENCE_AND_DECISION_MODEL.md). The public [Patchward research repository](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/RESULTS.md) contains historical evidence. The [Patchward organization](https://github.com/patchward) provides a separate home for standalone tools and documentation as publicly available. Reference checking, benchmark measurement, research and admission governance answer different questions; none of the first three alone is an admission controller.

Read [Current scope and limitations](CURRENT_SCOPE_AND_LIMITATIONS.md) before interpreting any measurement. This architecture is a proposal for organizing decisions, not evidence that introducing a new control improves a production workflow.
