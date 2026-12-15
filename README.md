<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Enrico Pacheco Sanchez" src="assets/banner-dark.svg">
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/Python-0A0E1A?style=for-the-badge&logo=python&logoColor=4CC2F1" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-0A0E1A?style=for-the-badge&logo=pytorch&logoColor=F0A42B" alt="PyTorch">
  <img src="https://img.shields.io/badge/scikit--learn-0A0E1A?style=for-the-badge&logo=scikitlearn&logoColor=4CC2F1" alt="scikit-learn">
  <img src="https://img.shields.io/badge/FastAPI-0A0E1A?style=for-the-badge&logo=fastapi&logoColor=4CC2F1" alt="FastAPI">
  <img src="https://img.shields.io/badge/Java-0A0E1A?style=for-the-badge&logo=openjdk&logoColor=F0A42B" alt="Java">
  <img src="https://img.shields.io/badge/LaTeX-0A0E1A?style=for-the-badge&logo=latex&logoColor=F0A42B" alt="LaTeX">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cards-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/cards-light.svg">
  <img alt="Now, and how I work" src="assets/cards-dark.svg">
</picture>

> **A probe that fits proves nothing. A probe that transfers does.**

Final-year Computer Science student at FCUP (Porto), graduating June 2027.
Research intern at HumanISE / INESC TEC.

Most of what I build is about measurement: whether a model's internal state
actually carries the thing we claim it carries, and whether the evaluation we
ran is the one that answers the question.

## Current

**[hallu-probe](https://github.com/EnricoPacheco/hallu-probe)** &nbsp;·&nbsp; can you
tell that a language model is about to confabulate by reading its hidden states
instead of its output? Linear probes trained per layer on TruthfulQA. The score
that decides whether this is interesting is cross-category transfer, not
in-domain fit, so the split is by topic and by question rather than by row. The
measurement code is tested end to end on synthetic activations; no result on a
real model is claimed yet.

**Brain-region / CNN visualiser** &nbsp;·&nbsp; desktop app that puts cortical
regions next to the layers of a pretrained vision network and shows the
correspondence between them, derived from data instead of asserted by analogy.
Simulated data first, fMRI after.

**Brasilião** &nbsp;·&nbsp; Brazilian trivia game where the rarer your answer, the
more it scores, built as an 8-bit football arcade.

## Earlier

**[KNN-AlgorithmAnalysis](https://github.com/EnricoPacheco/KNN-AlgorithmAnalysis)**
&nbsp;·&nbsp; kNN and Local Outlier Factor implemented from scratch, benchmarked
across ~50 noisy datasets with Friedman and Wilcoxon tests. The adaptive variant
did not beat the fixed-k baseline; the reason it did not (a density estimator
cannot separate genuine noise from the natural sparsity of a decision boundary)
was the part worth writing down. Group project with
[@egrigorio](https://github.com/egrigorio) and
[@mtsguerra](https://github.com/mtsguerra).

**Truco with deep reinforcement learning** &nbsp;·&nbsp; MaskablePPO self-play,
FastAPI backend, SVG web interface.

<!-- CONTACTO: preencher o URL do LinkedIn e o email, depois apagar estas duas
     linhas de comentario para a seccao passar a aparecer.

## Contact

<p>
  <a href="LINK_LINKEDIN_AQUI"><img src="https://img.shields.io/badge/LinkedIn-0A0E1A?style=for-the-badge&logo=linkedin&logoColor=4CC2F1" alt="LinkedIn"></a>
  <a href="mailto:EMAIL_AQUI"><img src="https://img.shields.io/badge/Email-0A0E1A?style=for-the-badge&logo=maildotru&logoColor=F0A42B" alt="Email"></a>
</p>

-->

