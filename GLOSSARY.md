# Glossary

Version 2.1 — canonical conceptual vocabulary. Historical study and tool-specific status labels retain their original definitions.

## The questions

**Capability** — Ability of an agent and its surrounding configuration to solve a specified task under stated conditions. Resolve rate and pass rate are common proxies, not universal model properties independent of context.

**Trust** — Bounded, justified confidence in a specified engineering admission decision. The original operational proxy, 1 − conditional false-accept, applies only to definitively scored automatic admissions under a specified population and reference. It is undefined when none are scored; it is not a global trust or safety score.

**Conformance** — Agreement with declared requirements or reference outcomes within stated scope. A benchmark proxy can differ from real-world correctness.

## Evidence and verification

**Evidence** — An inspectable artifact or observation offered in support of a claim. Its identity, provenance, relevance and sufficiency are distinct.

**Reference match** — A specified citation or quotation corresponds to the identified source/version. Does not establish semantic sufficiency or execution.

**Provenance** — Information and assurance about the origin, identity and handling of an artifact. A digest binds content but does not by itself authenticate the author or process.

**Semantic sufficiency** — Whether the evidence justifies a particular conclusion given its scope, assumptions and unresolved information.

**Independent verification** — Assessment using appropriately controlled evidence and reference conditions, not relying solely on the proposer's account. Independence is scoped to the claim; using another agent or tool does not prove it.

**Self-referential test** — A test authored in the same proposal process as the change it judges. It may be valuable functional evidence but does not by itself establish independent confirmation.

**Fix-blind acceptance test** — A requirements-based check designed without seeing the proposed solution, under a protocol that controls access to evaluation reference material. This design supports independence; its quality and sufficiency remain separate questions.

**Regression check** — A stated check for unintended change to existing behavior. Coverage and relevance limit what passing establishes.

**Independent oracle / reference outcome** — An external reference for the outcome being measured, protected from influence as required by the evaluation protocol. It may be an imperfect proxy, and independence must be substantiated.

**Leak-safety** — Evidence that evaluation reference information was appropriately separated from the assessed process under the declared protocol; not an absolute guarantee from a label.

**Reproducibility** — The ability to reproduce a specified result under identified inputs and method. Distinguish recomputing recorded outputs, reevaluating saved proposals and regenerating proposals.

## Decision and authority

**Assessment** — A reasoned statement of what the available evidence supports, contradicts or leaves unresolved about a requirement and revision.

**Admission** — An authorized policy or human decision permitting a specific change within a declared scope. Assessment or a tool receipt is not automatically admission authority.

**Tri-state decision** — Accept, escalate (needs review), or reject. Accept is scoped permission; escalation is not automatic admission; reject withholds permission under stated criteria, which need not imply a proven code defect.

**Unknown / not checked** — A required property is unresolved or not evaluated. It is neither a verified pass nor necessarily a demonstrated failure.

**False-block** — In a defined evaluation, rejection of a proposal independently assessed correct. Keep escalation of correct proposals separate, and state denominator when reporting a rate. Historical study labels follow their own contracts.

## Measurement

**False-accept** — An automatically admitted change independently assessed wrong relative to the declared reference.

**Conditional observed false-accept rate** — Wrong scored automatic admissions divided by all scored automatic admissions. Undefined if there are none. Unscored admissions remain explicit. See [Measurement model](MEASUREMENT_MODEL.md).

**Automatic admission coverage** — Automatic admissions divided by assigned opportunities.

**Correct automatic yield** — Independently assessed correct automatic admissions divided by assigned opportunities.

**Observed wrong automatic yield** — Known wrong automatic admissions divided by assigned opportunities. Distinct from conditional false-accept. A zero count at zero coverage is not evidence of a reliable accepting process.

**Held-out evaluation** — An evaluation on a designated set kept separate from development/tuning under a declared protocol; its actual selection and separation must be documented.

**Calibration** — Assessing whether a stated confidence or acceptance policy is consistent with independently evaluated outcomes over a specified scope. Calibration is not established by an empty accepting set.

**Native baseline** — The existing practical engineering process or control configuration against which additional controls are assessed.

## The public framework

The conceptual responsibilities, public measurement method and published research evidence are related but distinct. Neither a reference checker nor a benchmark instrument supplies admission authority. See [Reference architecture](REFERENCE_ARCHITECTURE.md), [Evidence and decision model](EVIDENCE_AND_DECISION_MODEL.md) and [Current scope and limitations](CURRENT_SCOPE_AND_LIMITATIONS.md).
