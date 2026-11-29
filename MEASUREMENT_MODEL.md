# Measurement model: trust, coverage and cost

Version 2.1 — conceptual measurement definitions. Historical protocols and results retain their original labels, units and denominators.

## 1. Define the population before measuring

Specify the unit (for example, one assigned task and one fixed decision opportunity), selection rules, candidate version, workflow and decision policy, evaluator and its limitations, scoring horizon, exclusions, treatment of non-completions, and reporting rules before observing outcomes. Distinguish the generator's ability to solve tasks from the admission process's ability to decide which changes to accept. Both can depend on the model, tools, environment and task distribution. They are distinct questions, not statistically independent variables.

Use a reference outcome independent of the process being assessed, insofar as that independence can be established. A benchmark reference test is a proxy for conformance within its scope, not universal ground truth. Record which outcomes are definitive and which remain unknown.

## 2. Keep denominators explicit

For an illustrative finite population of N assigned opportunities, let A be the number automatically admitted; C and W the admitted changes with independently assessed correct and wrong outcomes; U the admitted changes without a definitive outcome. Thus A = C + W + U. Other dispositions (escalated, rejected, missing, error, not applicable or otherwise unresolved) must be counted under the predeclared protocol rather than silently removed.

| Metric | Definition | Interpretation |
|---|---|---|
| Conditional observed false-accept | W / (C + W), if C + W > 0 | Wrong among scored automatic admissions, not among all tasks |
| Automatic admission coverage | A / N, if N > 0 | How much of the assigned population is automatically admitted |
| Scored admission coverage | (C + W) / N, if N > 0 | Share both automatically admitted and definitively scored |
| Correct automatic yield | C / N, if N > 0 | Known correct automatic admissions per assigned opportunity |
| Observed wrong automatic yield | W / N, if N > 0 | Known wrong automatic admissions per assigned opportunity |
| Unknown admitted outcomes | U, and U / A when A > 0 | Unresolved admissions, not implicitly correct or wrong |

When no scored admissions exist, conditional false-accept and its complement are undefined, not zero or one. When U > 0, W/(C+W) describes the scored subset only; bounds on the realized wrong share among admissions under all possible assignments of U are W/A to (W+U)/A, when A > 0. These are simple identification bounds, not confidence intervals or predictions.

For a prespecified reference-evaluated cohort of correct proposals, false-block frequency can be reported as the number rejected by the policy divided by the number of correct proposals in that cohort. Report correct escalations separately; escalation is not necessarily rejection. If that cohort or denominator is not established, report counts and unknowns instead of an invented rate. Report total correct outcomes, review burden, decision latency and operational costs separately as appropriate. Do not treat proposed, escalated or flagged changes as silently shipped.

## 3. Trust is bounded

The original framework's 1 − false-accept rate is an operational proxy for the observed correctness share among scored automatic admissions, under a specified reference and population. It is not a universal trust score, an individual-change guarantee, a measure of security, or a proof of correctness. A process that admits nothing can have zero observed wrong automatic yield while having an undefined conditional score and zero coverage.

A toy arithmetic example (not empirical performance): 100 assigned opportunities, 40 automatically admitted, all scored, 38 correct and 2 wrong. Conditional false-accept is 2/40 = 5%; coverage 40%; known correct automatic yield 38%; observed wrong automatic yield 2%. A policy that admits none would have zero coverage and zero wrong automatic yield, but no conditional false-accept estimate.

Report uncertainty appropriate to the actual design and population, and the assumptions behind interval estimates. Do not pool incomparable tasks, model configurations, repeats or different evaluators into an unsupported ranking.

## 4. Historical illustration — not a new result

The [July 5, 2026 held-out evaluation](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/RESULTS.md) used 50 Python SWE-bench Lite tasks per arm and [preregistered rules](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/PREREGISTRATION.md).

| Published disposition | Ungated | Gated |
|---|---:|---:|
| Wrong silent shipments / assigned tasks | 17/50 | 0/50 |
| Correct silent shipments | 33 | 0 |
| Verified | not a separate label | 0 |
| Needs review, correct / wrong | not applicable | 24 / 14 |
| Blocked, wrong / correct | not applicable | 7 / 5 |

The gated arm had zero Verified verdicts. Its conditional false-accept among automatically admitted Verified changes is undefined. The 24 correct review-flagged fixes are not 24 automatic admissions. The published pessimistic sensitivity (if all wrong review-flagged fixes merge anyway) is 14/50 versus 17/50; it is a scenario, not observed production behavior. The historical result does not establish improved automatic correct yield, calibrated individual confidence or a production safety effect.

This page does not rescore the historical run, recompute its statistics or claim a replication. See [published results and costs](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/RESULTS.md) and [historical measurement limits](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/CURRENT_SCOPE_AND_LIMITATIONS.md). The independent reference is a benchmark-specific proxy and the historical report uses a per-task headline denominator.

## 5. Compare against what already works

A new control is a hypothesis, not a benefit by definition. Predeclare the strongest practical native baseline, common requirements, task population, available evidence, decision rules, outcome evaluator and acceptable cost/benefit trade-offs. Preserve missing outcomes, cases favoring the baseline and failures of the added control. Compare like decision opportunities; if the process changes generation as well as admission, label that fact and avoid claiming an isolated admission effect.

The historical [measurement protocol](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/MEASUREMENT_PROTOCOL.md) is a separate proposed client-perimeter method. It is not proof that the public benchmark result transfers to production. Any real engagement needs a separately authorized scope and adequate independent reference evidence. [Current scope and limitations](CURRENT_SCOPE_AND_LIMITATIONS.md).
