---
layout: page
title: Bilingual Critical-Period Modeling
description: Exploring second-language acquisition and representational stability through language model training.
importance: 0
---

## Overview

This exploratory computational study investigates critical-period effects in second-language acquisition by examining the internal representations of neural language models.

The project examines how previously acquired first-language knowledge changes during second-language learning and whether constraints on parameter updates influence representational stability.

This research was conducted in collaboration with Tristan Whipps under the supervision of Professor Armita Ghobadi.

**Publication:** arXiv preprint, 2026 (arXiv:2611.32997).

**Links:** [Paper (arXiv)](https://arxiv.org/abs/2611.32997) · [GitHub Repository](https://github.com/urielbenymon/bilingual-critical-period-modeling)

## Methodology

A small two-layer GPT-2 model was initially trained on English and subsequently trained on either German or Finnish.

We compared two training approaches:

1. **Sequential training:** Continued training on the second language without explicit constraints on parameter updates.
2. **Elastic Weight Consolidation (EWC):** Continued training while penalizing changes to parameters important for first-language learning.

Mean-pooled hidden-state representations were compared with those of the English-only model using cosine similarity at the embedding layer and both transformer layers.

The analysis used 20 held-out probe sentences per language and examined representations after one and two second-language training epochs.

## Key Findings

- English representational similarity remained high in the transformer layers but became negative at the embedding layer.
- Second-language representational similarity increased in the transformer layers.
- German and Finnish exhibited greater differences in the second transformer layer than in the first.
- EWC reduced Fisher-weighted parameter drift by approximately 6%, while changing transformer-layer similarity by less than 0.001.

## Limitations

The study used a single training run per condition and a relatively small language model.

The findings are exploratory and should not be interpreted as direct evidence of human critical-period mechanisms.

## Reproducibility

The accompanying GitHub repository provides research materials and implementation details for the computational experiments.
