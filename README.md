# Verdict Layer Framework

**English | [简体中文 — historical translation](README_zh.md)**

**Evidence, verification and admission architecture for AI-assisted software engineering.**

Version 2.1 — a public conceptual framework by Dmitriy Kolesnikov.

## The reframe

> **Capability asks: can the agent solve the task?**  
> **Trust asks: can the organization justify accepting the change?**

Capability and admission are distinct engineering questions. Trust in an admission decision is a property of the engineering process, its evidence and policy within a stated scope; it is not a global model rating. More capable agents do not remove the need to know what evidence supports a particular decision.

The framework separates a proposed change, the evidence about it, independent assessment, authorized admission and measurement of the process. Its decision vocabulary is **accept · escalate · reject**, with review as a deliberate escalation outcome. An unresolved check is not a pass.

## Start here

| Document | Question |
|---|---|
| [Manifesto](MANIFESTO.md) | Why separate generation from judgment? |
| [Reference architecture](REFERENCE_ARCHITECTURE.md) | Which responsibilities and boundaries make admission accountable? |
| [Evidence and decision model](EVIDENCE_AND_DECISION_MODEL.md) | What does evidence establish, and who can decide? |
| [Measurement model](MEASUREMENT_MODEL.md) | How do we measure false-accept, coverage, yield and costs without confusing denominators? |
| [Current scope and limitations](CURRENT_SCOPE_AND_LIMITATIONS.md) | What is known, unknown and not claimed? |
| [Glossary](GLOSSARY.md) | Shared definitions |
| [Changelog](CHANGELOG.md) | Evolution of the framework |

The architecture is technology-neutral. Existing CI, review and organizational controls may already satisfy its responsibilities. A new control is justified only by a demonstrated residual need and proportionate value.

## Evidence, not a product-performance claim

The [July 2026 held-out study](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/RESULTS.md) reported 17/50 wrong silent shipments without the gate versus 0/50 with the gate, per assigned task. The gated arm produced **zero Verified verdicts**, 24 correct and 14 wrong fixes flagged for review, and five correct fixes blocked. Its conditional false-accept among automatic admissions is therefore undefined, not zero. The historical pessimistic sensitivity is 14/50 versus 17/50 if wrong review-flagged changes merge anyway.

This is one Python SWE-bench Lite evaluation with a benchmark-specific reference proxy, not a production result, model ranking or proof of a new control's general effectiveness. See the [historical protocol](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/PREREGISTRATION.md), [limitations](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/CURRENT_SCOPE_AND_LIMITATIONS.md) and [preprint, version 0.2](https://doi.org/10.5281/zenodo.21721312). No new experiment is reported in this framework version.

## Where the practical work lives

- [Historical Patchward research](https://github.com/kolesnikov-arch/patchward) — original studies, artifacts and historical tools.
- [Verdict logic simulator](https://kolesnikov-arch.github.io/patchward/sim/) — an educational illustration, not an operational gate.
- [Patchward organization](https://github.com/patchward) — standalone tools and current ecosystem documentation as they become publicly available. Reference verification, benchmark measurement, research and control are distinct; no public tool is represented as a complete admission controller.

This repository contains conceptual documents, not runnable controller software. It is not an industry standard, certification program or promise of production assurance. Proprietary implementation details are not part of the publication.

## Who this is for

CTOs, engineering directors, enterprise and solution architects, platform engineering and AI enablement teams designing or evaluating AI-assisted delivery. The intended outcome is a clearer, evidence-based engineering decision, not an additional approval layer for its own sake.

## From Research to Engineering Practice

The Verdict Layer Framework provides conceptual foundations for independent admission decisions in AI-assisted software engineering.

For organizations evaluating their own AI delivery processes, I offer a scoped **AI Coding Delivery Audit** focused on evidence quality, verification boundaries and engineering decision authority. The engagement is an evidence-based diagnostic, not certification or a guarantee of defect discovery. Contact the author below for a short fit conversation.

[AI Coding Delivery Audit — scope and deliverables](https://github.com/patchward/docs/blob/main/PRODUCTS.md#ai-coding-delivery-audit--evidence--admission-diagnostic) (subject to public availability). The historical [measurement protocol](https://github.com/kolesnikov-arch/patchward/blob/44f45731603bebfd4d07a222e17a9b9af1d0059e/MEASUREMENT_PROTOCOL.md) is a separate method, not the audit itself.

## Author

**Dmitriy Kolesnikov — Solution & Enterprise Architect | AI Coding Evaluation.**  
**Contact:** [kolesnikov.arch@gmail.com](mailto:kolesnikov.arch@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/dmitriy-kolesnikov-631b67169) ·
[X @kolesnikov_arc](https://x.com/kolesnikov_arc) ·
[Newsletter: Trust in AI Delivery](https://dmitriykolesnikov.substack.com)

## License and language

The framework is published under **CC BY-NC 4.0**, with the existing author permissions and commercial-use conditions in [LICENSE](LICENSE). Linked materials and software have their own terms; this framework does not relicense them. English is canonical. Chinese documents are frozen translations dated 2026-07-25 and do not describe every v2.1 change.
