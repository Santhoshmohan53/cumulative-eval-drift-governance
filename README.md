# Beyond Organisational Independence: Cumulative Evaluation Drift and Separation of Duties in Recursive AI Systems

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
[![Version](https://img.shields.io/badge/version-v1.0.0-blue.svg)](https://github.com/Santhoshmohan53/cumulative-eval-drift-governance/releases)

> **Status:** Working position paper (`v1.0.0` draft). DOI badge above is a placeholder—replace `XXXXXXX` once the first GitHub Release is archived via Zenodo.

## Overview

As frontier AI development incorporates synthetic data, automated evaluation, and AI-assisted R&D, safety governance faces a measurement-integrity problem that extends beyond deliberate deception. Small errors, biases, or optimisation shortcuts can propagate across successive generations, degrading the very benchmarks and monitors used to verify progress.

Applying **separation-of-duties** principles from procurement, commercial risk management, and supplier governance, this paper examines three structural control gaps:

1. **Longitudinal Measurement Validity** — ensuring evaluation criteria remain anchored when systems participate in generating their own data, evaluations, and improvements.
2. **Organisational vs. Model-Lineage Independence** — distinguishing legal/organisational independence of external evaluators (IVOs) from correlated blind spots caused by shared model lineages, reference data, or optimisation pressures, alongside unfiltered anomaly escalation ("whistle-swallowing").
3. **Scope of Stop and Resume Authority** — defining criteria that halt recursive iteration across the full development pipeline rather than delaying only the next major pretraining run, and specifying independent evidence required to resume.

## Repository Contents

* [`PAPER.md`](./PAPER.md) — Full position paper (Markdown source).
* `cumulative-eval-drift-governance-v1.0.0.pdf` — Clean PDF export for preprint archival *(add before tagging `v1.0.0`)*.

## Core Principle

> *The system being assessed may propose changes to its standards and evidence, but must not control their approval, block a halt, or provide the sole basis to authorise its own resumption after a warning.*

## References

* SaferAI, *When AI Checks AI: A Governance Structure for Recursive Self-Improvement*. https://www.safer-ai.org/research/when-ai-checks-ai-a-governance-structure-for-recursive-self-improvement
* Chen et al., *Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops*, arXiv:2607.07663. https://arxiv.org/abs/2607.07663
* Anthropic, *Policy principles for embedded evaluators* (December 15). https://www.anthropic.com/news/policy-principles-embedded-evaluators

## How to Cite

Once `v1.0.0` is released on Zenodo, replace the DOI placeholder below:

```bibtex
@misc{pillai2026cumulative_eval_drift,
  author       = {Pillai, Santhosh M.},
  title        = {Beyond Organisational Independence: Cumulative Evaluation Drift and Separation of Duties in Recursive AI Systems},
  year         = {2026},
  month        = dec,
  version      = {v1.0.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.XXXXXXX},
  url          = {https://doi.org/10.5281/zenodo.XXXXXXX}
}
```

## Feedback & Prior Art

Constructive critique, counterexamples, and pointers to related literature on model-lineage independence, longitudinal benchmark integrity, or pipeline-wide stop/resume controls are welcome via GitHub Issues.

## Author

Santhosh M. Pillai

Procurement, commercial risk management, and supplier governance professional based in Dubai, UAE, with 10–12 years of experience applying separation of duties, independent verification, and traceable approval controls across multi-category operations.

GitHub: @Santhoshmohan53

## License

Text and governance framework published for public review and citation under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See [`LICENSE`](./LICENSE).
