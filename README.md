# ECG XAI Discussions

This repository supports discussions for the organization and serves as a central place to exchange ideas, share updates, and connect work across repositories.

The organization explores explainable AI methods and tools for ECG data, with a focus on interpretable machine learning, clinically meaningful representations, and transparent approaches to cardiac signal analysis. The goal is to support research on models that are not only accurate, but also understandable, trustworthy, and useful in practice.

## Topics

Discussions may include:

- Explainable models for ECG analysis
- Concept bottleneck models (CBMs)
- Unsupervised self-organizing maps (SOMs)
- Post-hoc explainability methods for deep learning time-series models
- Attribution methods and counterfactual explanations
- Interpretation, visualization, and interactive applications
- Synthetic generators for trustworthy ECG data
- Curated ECG datasets and data pipelines
- Reproducible research workflows for cardiac AI

## Purpose

This repository is intended for broader organization-level discussion rather than code tied to a single project. It can be used for research exchange, questions, announcements, ideas, and cross-repository coordination.

## Repositories & Demos

| Repository | Focus | Demo / Docs |
| --- | --- | --- |
| [`ecg-heartbeat-cbm`](https://github.com/explainable-ecg-learning/ecg-heartbeat-cbm) | Interpretable 12-lead ECG analysis on PTB-XL using per-timestamp dense 1D U-Net soft-segmentation CBMs & CEMs with uncertainty decomposition and causal interventions | [Live Demo](https://ecg-heartbeat-cbm.vercel.app) |
| [`ecg-conditions-cbm`](https://github.com/explainable-ecg-learning/ecg-conditions-cbm) | Interpretable 12-lead ECG multi-label cardiac condition classification (`superdiagnostic`, `subdiagnostic`, `rhythm`) with CBMs, CEMs, and zero-leakage concept pruning | [Live Demo](https://ecg-conditions-cbm.vercel.app) |
| [`ecg-age-sex-cbm`](https://github.com/explainable-ecg-learning/ecg-age-sex-cbm) | Interpretable 12-lead ECG age and sex prediction with CBMs, continuous CEMs, leakage auditing, causal interventions, and counterfactual explanations | [Live Demo](https://ecg-age-sex-cbm.vercel.app) |
| [`ecg-fm-cbm`](https://github.com/explainable-ecg-learning/ecg-fm-cbm) | ECG foundation-model concept bottleneck experiments *(work in progress)* | — |
| [`ecg-som`](https://github.com/explainable-ecg-learning/ecg-som) | Disentangled 12-lead ECG representation learning using Deep Probabilistic Self-Organizing Maps (DPSOM) | [Live Demo](https://ecg-som.vercel.app) |
| [`ecg-data-repo`](https://github.com/explainable-ecg-learning/ecg-data-repo) | PyTorch dataset classes, data-quality audits, and per-record error labels across PTB-XL, MIMIC-IV-ECG, Chapman-Shaoxing, Georgia 12-Lead ECG, and CODE-15% | [Docs & Explorer](https://ecg-data-repo-docs.vercel.app) |
| [`.github`](https://github.com/explainable-ecg-learning/.github) | Organization profile and cross-repository discussions | [Discussions](https://github.com/explainable-ecg-learning/.github/discussions) |

## Maintainer

Maintained by **Udo Schlegel** ([@merowech](https://github.com/merowech)):

- Personal & research website: [merowech.github.io](https://merowech.github.io/)
- Consulting & applied AI (Data Science, Machine Learning & XAI): [Merowech Solutions](https://merowech-solutions.de/)
