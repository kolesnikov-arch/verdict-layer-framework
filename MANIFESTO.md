# The Verdict Layer Manifesto

*Independent evidence over self-report; accountable admission over a green status alone.*

## The shift

Agents can propose useful changes. Capability asks whether an agent can solve a task in a particular setting. Trust asks whether an organization can justify admitting a particular change under its requirements and policy.

The two questions are distinct, not mutually exclusive or statistically independent. A model's capability can affect the set of proposed changes; the engineering process determines how proposals are assessed and admitted. Better models may improve outcomes, but do not by themselves establish the evidence or authority for an individual decision.

The original framework defined trust through the complement of false-accept rate. Version 2.1 retains that as a bounded measurement proxy when its denominator is defined, not a universal trust score. See [Measurement model](MEASUREMENT_MODEL.md).

## The proposer is not the final authority

An agent's tests, report and rationale can be useful evidence. They may also share the assumptions or errors of its proposed fix. A second model can provide useful review, but using two models alone does not establish independent verification. For the claim at issue, independence depends on the control of the evidence, reference, verification process and decision authority.

"The agent said it works" is a claim to assess, not proof of its own conclusion.

## Evidence is not all one thing

A matching quotation, a valid artifact digest, a test outcome, and a justified conclusion answer different questions. Accurate evidence may be insufficient. An independent assessment can establish a bounded property without establishing everything else about the change.

Separate the requirement, exact candidate, observations, assessment and authorized decision. Make missing information visible. See [Evidence and decision model](EVIDENCE_AND_DECISION_MODEL.md).

## The decision is tri-state

**Accept · escalate · reject.**

Accept is permission within stated policy and scope. Escalate preserves uncertainty and obtains additional evidence or accountable judgment; it is not an automatic admission. Reject withholds admission when the stated conditions are not met; distinguish demonstrated contradictions from missing evidence or policy conditions.

A reviewer should not need to manufacture certainty to complete a task. A good process makes uncertainty actionable and records the reasons for decisions.

## Independence, reproducibility and limits

Appropriately independent verification can include requirements-based checks designed without relying on the proposed solution, regression checks and existing controlled tests. The external evaluation reference must be separate from the process being measured where the protocol requires that separation. Whether these properties actually hold is an evidence question, not a guarantee inferred from architectural labels.

Given the same inputs and a defined deterministic policy, a decision may be reproducible. Probabilistic evidence and human judgment can also be documented and audited; record their limitations rather than claiming determinism for the entire process.

## Respect the existing engineering system

CI, code review, code ownership, independent tests and admission policy may already meet the relevant responsibilities. The claim is not that every team needs a new gate, or that an extra layer always adds value. Evaluate the strongest practical existing process, identify a material gap and justify any proposed control against its cost and false-block risk.

A control that cannot show added value should not be introduced merely because an agent was involved. See [Reference architecture](REFERENCE_ARCHITECTURE.md).

## The measurement must be trustworthy

A low observed count of wrong automatic admissions can be obtained by admitting nothing. Report coverage, correct yield, wrong yield, unknown outcomes, escalations, false blocks and costs along with conditional false-accept and uncertainty. If no scored admissions exist, the conditional rate is undefined. Protect the evaluation design from leakage and preserve negative and contrary evidence.

A reproducible count is not a reproduced experiment, and neither automatically establishes production benefit.

## Evidence status

The [July 2026 held-out evaluation](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/RESULTS.md) reported 17/50 versus 0/50 wrong silent shipments per assigned task, with zero gated Verified verdicts and disclosed correct-yield/review/false-block costs. The reference is a thin benchmark proxy, not universal ground truth. No new experiment, calibrated general controller or production validation is claimed here. See [Current scope and limitations](CURRENT_SCOPE_AND_LIMITATIONS.md).

## One line

> An AI-generated change deserves an admission decision justified by relevant evidence, stated uncertainty and authorized policy — not by the confidence of its proposer.

*The framework describes public principles, not the implementation of a particular controller.*
