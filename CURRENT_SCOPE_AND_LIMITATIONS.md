# Current scope and limitations

Version 2.1. The framework describes a conceptual architecture and bounded measurement approach, not a validated production system, product, standard or certification.

## Evidence actually published

- The historical [July 5 held-out evaluation](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/RESULTS.md) used 50 Python SWE-bench Lite tasks per arm. It reported 17/50 versus 0/50 wrong silent shipments per assigned task. The gated arm made zero Verified decisions; its conditional false-accept among automatic admissions is undefined. It flagged 24 correct and 14 wrong fixes for review and blocked five correct fixes. The pessimistic sensitivity was 14/50 versus 17/50 under the published scenario. These figures belong to that study, not the performance of any standalone public tool.
- The historical detector [Study #1](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/check/study-artifacts/RESULTS.md) and self-report [Study #3](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/selfreport/RESULTS.md) examine separate questions, with limitations including LLM-rated labels. They do not replicate the held-out gate evaluation.
- [Versioned preprint](https://doi.org/10.5281/zenodo.21721312). The historical results and [measurement-level limitations](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/CURRENT_SCOPE_AND_LIMITATIONS.md) remain the source of record. No new empirical run or independent replication is supplied by v2.1.

## Threats to validity

**Construct:** reference tests are a proxy for conformance, not all correctness, risk or security. Source identity and successful execution are not automatically sufficient evidence.

**External:** the held-out result concerns one benchmark, one ecosystem and one experimental configuration. Production transfer, other languages, tasks and policies are unestablished.

**Selection and denominator:** conditional false-accept is tied to scored admissions; non-admissions and unknowns affect interpretation. Zero admissions cannot establish perfect trust. The historical per-task rate is a different quantity.

**Process:** proposal stochasticity, evaluator limitations, independence, provenance, costs and potential correlated errors affect the interpretation. A second model, a hash, or a deterministic policy does not guarantee an independent or complete measurement.

**Comparison:** adding a control is not necessarily better than existing CI and review. Establish incremental value against an appropriate baseline; retain evidence against the hypothesis and the burden of false blocks and escalation.

## Publication boundary

The conceptual documents do not publish or specify a proprietary controller implementation. Standalone public reference-verification tools and benchmark instruments answer limited questions, not general correctness or safe-to-ship. The framework neither mandates an extra tool nor certifies an adopter's implementation. No model ranking, improved solve rate, industry adoption or claim of novelty of admission control is asserted. Commercial engagements require separately agreed scope and authority.

See [Measurement model](MEASUREMENT_MODEL.md) for definitions; [Reference architecture](REFERENCE_ARCHITECTURE.md) for conceptual responsibilities. Negative and inconclusive evidence should remain visible.
