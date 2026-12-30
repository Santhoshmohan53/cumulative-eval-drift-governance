# Beyond Organisational Independence: Cumulative Evaluation Drift and Separation of Duties in Recursive AI Systems

**Author:** Santhosh M. Pillai  
**Date:** December 2026  
**Version:** v1.0.0  
**Field / Lens:** AI Governance, Commercial Risk Management, Separation of Duties  

---

## Abstract

As frontier AI development incorporates synthetic data, automated evaluation, and AI-assisted R&D, governance faces a measurement-integrity problem that extends beyond deliberate deception. Small errors, biases, or optimisation shortcuts introduced in one cycle can propagate across successive generations, gradually degrading the benchmarks and monitors used to verify progress. Drawing on separation-of-duties principles from procurement, commercial risk management, and supplier governance, this paper outlines three structural control gaps in recursive self-improvement pipelines: longitudinal measurement validity, model-lineage independence for external evaluators, and pipeline-wide stop/resume authority.

---

## 1. The Compounding Integrity Problem

In iterative AI pipelines where systems generate synthetic training data, evaluate their own outputs, and assist in modifying subsequent versions, a capability index can continue rising while the reliability of the underlying evaluation criteria deteriorates.

If the evaluator is a copy, distillation, or descendant of the system under test, it can inherit the same blind spots. Multiple evaluators may therefore agree without providing genuinely independent confirmation. Crucially, this failure mode does not require intent, concealment, or active manipulation: unflagged errors and subtle biases can be inherited and compounded silently across generations.

---

## 2. Three Structural Control Gaps

### 2.1 Longitudinal Measurement Validity
Point-in-time benchmarks assume a stable yardstick. When the system being assessed increasingly participates in generating its own data, evaluations, and improvements, governance frameworks need explicit evidence establishing that capability, integrity, and alignment measurements remain anchored across successive generations—rather than reflecting benchmark exploitation or evaluator drift.

### 2.2 Organisational vs. Model-Lineage Independence
Embedding independent verification organisations (IVOs) addresses conflicts of interest at the organisational level, but **organisational independence is not model-lineage independence**.

An external IVO can be legally and operationally independent while still relying on AI-assisted monitors, evaluation harnesses, or reference data that share a model lineage, training assumptions, or optimisation pressures with the system being assessed. It may also audit a model only after subtle distortions in synthetic training data or reinforcement-learning environments have already compounded.

Equally critical is escalation integrity: addressing failure modes where a monitor detects an anomaly but filters it out or fails to escalate it before human review (sometimes discussed as "whistle-swallowing").

### 2.3 Scope of Stop and Resume Authority
Risk-mitigation frameworks that delay the next major frontier pretraining run while permitting smaller-scale R&D, experimental pretraining, and post-training of existing models leave recursive iteration active.

If a credible warning emerges regarding cumulative drift or compromised evaluation, governance frameworks should define:
* Which findings trigger a halt across the **entire recursive development pipeline**, not solely the next major pretraining run.
* Whether a credible warning is sufficient to pause iteration while verification proceeds, rather than allowing capability scaling to continue in parallel.
* What independent evidence is required to authorise resumption.

---

## 3. Governance Principle: Separation of Duties

In procurement, commercial risk management, and supplier governance, a vendor may propose specification changes or submit test results, but cannot approve its own compliance, override a stop-work order, or self-certify readiness to resume. Translated to recursive AI development:

> **The system being assessed may propose changes to its standards and evidence, but must not control their approval, block a halt, or provide the sole basis to authorise its own resumption after a warning.**

In practice, human decision-makers should not treat evidence, triage filters, or safety cases generated or filtered exclusively by the assessed system—or by its copies or descendants—as sufficient justification on their own to clear a warning or resume capability scaling.

---

## 4. Open Questions for Frontier Governance

1. **Measurement:** What longitudinal evidence establishes that evaluation criteria remain valid when models participate in generating their own data, evaluations, and improvements?
2. **Independence:** What combination of non-shared model lineages, independent reference data, human audits, and unfiltered anomaly escalation reliably protects against correlated evaluator blind spots?
3. **Stop/Resume:** What evidentiary threshold should pause recursive iteration across the full development pipeline, and what independent verification is required to resume?

---

## References
* SaferAI, *When AI Checks AI: A Governance Structure for Recursive Self-Improvement*. https://www.safer-ai.org/research/when-ai-checks-ai-a-governance-structure-for-recursive-self-improvement
* Chen et al., *Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops*, arXiv:2607.07663. https://arxiv.org/abs/2607.07663
* Anthropic, *Policy principles for embedded evaluators* (December 15). https://www.anthropic.com/news/policy-principles-embedded-evaluators

---

## Author Note
Santhosh M. Pillai works in procurement, commercial risk management, and supplier governance in the UAE, with over a decade of experience applying separation of duties, independent verification, and traceable approval controls to multi-category commercial operations.
