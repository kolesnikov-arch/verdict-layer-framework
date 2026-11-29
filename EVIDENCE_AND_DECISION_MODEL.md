# Evidence and decision model

Version 2.1 — public conceptual guidance with a fictional functional example.

A precise citation may support an observation without supporting the conclusion drawn from it. Independent assessment and admission authority are also different responsibilities.

## 1. Do not collapse these properties

| Property | Question | What it does not establish |
|---|---|---|
| Reference identity and match | Is the claimed quotation present at the specified source and revision? | Authorship, semantic relevance, execution or correctness |
| Evidence provenance | Can the artifact and its origin be established to the required standard? | That the artifact answers the requirement |
| Semantic sufficiency | Do the relevant observations justify this conclusion under stated assumptions? | Unobserved behavior or universal correctness |
| Functional verification | Does a specified behavior satisfy a relevant check in the stated environment? | Untested behavior, security or unrelated requirements |
| Independent assessment | What is supported, contradicted or unresolved within scope? | Permission to integrate or deploy |
| Authorized admission | Has the decision owner or applicable policy permitted this exact change? | That all possible failures have been excluded |

The properties are related but not interchangeable. A hash can bind bytes without proving who created them or whether the underlying claim is true. A check outcome can be reproducible without being a sufficient oracle. A reviewer can produce a useful probabilistic judgment, but its existence does not establish independence. A policy can accept known uncertainty without making that uncertainty disappear.

## 2. Illustrative scenario: a library reservation

This is an invented example, not a historical experiment, client case or product benchmark.

Requirement: cancelling a pending library reservation must make the reserved copy available again.

A reviewer cites a line at the proposed commit showing that the inventory currently contains three available copies. Suppose the reference is exact. This establishes what the cited text says, not what cancellation does.

| Evidence presented | Bounded conclusion |
|---|---|
| Exact inventory quotation | Reference matches; cancellation behavior remains unresolved |
| Independently controlled functional check observing one pending reservation return to available on cancellation at the same revision | Supports that declared behavior in the tested environment; other cases and environments remain outside the observation |
| Check cannot execute or required source is unavailable | Unknown, not a pass and not automatically a product defect |
| Independent observation contradicts the cancellation requirement | Evidence of a functional discrepancy within that scope |

A decision owner may require other controls before admission. The first observation alone should not be presented as proof of the requirement. The second can justify a bounded assessment without granting release permission by itself.

## 3. Practical review record

For a decision opportunity, a useful record identifies:

- the requirement and what is outside scope;
- the exact candidate revision and relevant evidence identities;
- observations, references and check outcomes, separated from interpretation;
- independence and provenance assumptions, missing evidence and competing explanations;
- the bounded assessment and its reasons;
- the authorized decision, its scope and any unresolved conditions.

This is a conceptual checklist, not an executable schema or a particular product's interface. Record unknowns honestly. An approval of a later revision needs evidence appropriate to that revision; do not assume an earlier decision transfers unchanged.

## 4. Relation to public tools

Reference verification is a narrow useful capability, not semantic adjudication. A benchmark measurement instrument estimates specified process outcomes on a defined population, not the correctness of an arbitrary private change. Historical studies provide bounded evidence about the conditions actually studied. An organization retains authority over its engineering admission policy.

See [Reference architecture](REFERENCE_ARCHITECTURE.md), [Measurement model](MEASUREMENT_MODEL.md), and [Current scope and limitations](CURRENT_SCOPE_AND_LIMITATIONS.md). The [Patchward organization](https://github.com/patchward) houses separate standalone tools as publicly available; none is represented here as a complete admission controller.
