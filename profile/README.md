# AI for Characterizing and Designing Biomolecular Interactions

A Boston University Focused Research Program (FRP) applying interpretable foundation-model methods to biomolecular interaction problems across three domains: olfactory receptor–odorant binding, antibody–antigen recognition, and enzyme-substrate biosensing.

## Overview

Foundation models trained on protein sequences, chemical structures, and interaction data are transforming biochemical science — but two obstacles limit their scientific value: we don't reliably know how to adapt them to new problems, and once adapted, we can't interrogate what they've learned. This program unifies three research thrusts around a shared goal: developing fine-tuning strategies and interpretability tools that generalize across biomolecular interaction types, and identifying where those methods diverge by domain.

## Research Thrusts

| Thrust | Focus | Lead |
|---|---|---|
| **1. Olfaction** | Odorant–receptor interaction prediction across invertebrate and mammalian species; evolutionary program synthesis for interpretable binding rules; physics-based binding-site priors | Brian DePasquale |
| **2. Antibody Design** | Antibody–antigen recognition using the AbCDR language model; developability prediction; epitope-based classification; scFv design for CAR T-cell delivery | Diane Joseph-McCarthy |
| **3. Biosensing** | Interpretability of enzyme embeddings; fine-tuning effects on representation geometry; engineering KSDH-family enzymes for steroid hormone biosensors | James Galagan |

## Repository Structure

This organization follows a "library of libraries" pattern:

- **`thrust-1-olfaction`** — odorant-receptor foundation model pipelines, program-synthesis interpretability tools
- **`thrust-2-antibody`** — AbCDR embeddings, developability and epitope-classification models
- **`thrust-3-biosensing`** — enzyme embedding interpretability, fine-tuning benchmarks, KSDH variant exploration
- **`integration`** — cross-thrust benchmarking harness and shared analysis pipelines that import each thrust repo as a dependency

Each thrust repository maintains domain-specific data handling, encoders, and fine-tuning code. The integration repository runs identical interpretability and benchmarking pipelines across all three, enabling direct comparison of which findings generalize and which are domain-specific.

## Team

**Program Leaders**
- [Brian DePasquale](mailto:bddepasq@bu.edu) — Assistant Professor, Biomedical Engineering
- [Diane Joseph-McCarthy](mailto:djosephm@bu.edu) — Executive Director, BTEC; Professor of the Practice
- [James Galagan](mailto:jgalag@bu.edu) — Professor, Biomedical Engineering / Microbiology / ECE

**Core Collaborators**: Meg Younger, Sandor Vajda, Wilson Wong, Karen Allen, Mark Grinstaff, and affiliated members from Biology, Chemistry, ECE, and BU Medicine.

## Contributing

All repositories follow shared conventions for documentation, testing, and CI/CD to keep cross-thrust comparisons reproducible. See individual repo READMEs for setup instructions. Contribution guidelines and coding standards are maintained centrally — see `integration/CONTRIBUTING.md`.

## Program Timeline

Kickoff July 2026, with core faculty meetings roughly every other month, quarterly workshops (Sept 2026, Dec 2026, Mar 2027), and a program symposium and final report in June 2027.

## Funding

Supported by a Boston University Hariri Institute Focused Research Program award.
