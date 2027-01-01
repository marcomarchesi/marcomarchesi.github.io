---
layout: post
title: "Predicting which molecules block a lung cancer protein"
date: 2026-12-12 14:32:00 +0000
permalink: /lung-cancer-molecules/
summary: "Can a computer guess which molecules will work, when it has never seen anything shaped like them?"
color: "#0f5b46"
art: /media/molecule.svg
art_alt: "A simple drawing of a molecule made of three rings"
published: true
---

Some non-small-cell lung cancers are driven by a protein called **EGFR** that gets stuck in the "on" position — often via a specific point mutation called **L858R** in its activation loop. Several targeted drugs work by fitting into the protein's ATP-binding pocket and blocking it. Before synthesizing and testing thousands of candidates in a wet lab, it helps to have a computer rank which molecules are worth trying.

The catch in real medicinal chemistry is **scaffold hopping**. Memorizing slight variations of known drugs is easy; predicting whether a completely unfamiliar molecular skeleton will still bind the pocket is hard. That is what the four public **Polaris Hub** EGFR benchmarks (built from PKIS1 and PKIS2) test: **zero Murcko-scaffold overlap** between training molecules and the blind test exam, with severe class imbalance (just 19 active L858R training compounds out of 290).

## Looking at each molecule from four angles

Every feature was computed strictly from each molecule's SMILES string alone — zero label leakage — combining four complementary views:

- **2D pharmacophore fingerprints** (count ECFP/FCFP, atom pairs, Gobbi pharmacophore triangles) that survive core skeleton swaps;
- **39 explicit kinase/EGFR structural motifs** (quinazolines, aminopyrimidines, hydrogen-bond hinge pairs, covalent warheads);
- **3D conformer geometry** (`ETKDGv3` + `MMFF94`), including Plane of Best Fit flatness and 60D `USRCAT` 3D shape vectors for fitting inside the flat ATP cleft;
- **Self-supervised SMILES foundation models** (`ChemBERTa-77M` and `MoLFormer-XL`) pretrained purely on unlabeled chemical corpora.

## Two distinct regimes — and two clean failures

Every model family, kernel weight and threshold was locked using strict **Repeated 5×5 Stratified Murcko-Scaffold Cross-Validation** on the training split alone, then submitted to Polaris for a single-shot blind test evaluation.

The cross-validation revealed two very different regimes. On tiny-sample mutant prediction (`PKIS1 L858R`, only 19 positives), standalone boosted trees overfit badly (`LightGBM PR-AUC 0.553` CV). Because wild-type and L858R inhibition correlate strongly (`r = 0.83`), an exact **Multi-Task Intrinsic Coregionalization kernel** sharing strength across both targets dominated. On the larger, zero-inflated `PKIS2` benchmarks, feeding strict inner-scaffold out-of-fold kernel predictions into boosted trees — paired with a Hellinger multi-view linear model and OOF-calibrated thresholds — worked best. A two-stage Hurdle model (`P(y > 0) × E[y | y > 0]`) failed cleanly in CV (`MSE 495.1` vs `461.6` random forest) because multiplying two noisy estimates compounded variance, so I dropped it before touching the test set.

<figure class="wide">
<img src="/media/egfr-results.svg" alt="Polaris Hub single-shot blind test comparison across PKIS2 WT Classification F1, PKIS1 L858R Mutant PR-AUC, and PKIS2 WT Regression MSE" loading="lazy" decoding="async">
<figcaption>Single-shot blind test results on Polaris Hub (zero Murcko-scaffold overlap): new #1 main scores on three of the four EGFR benchmarks.</figcaption>
</figure>

On the blind exams, the locked pipelines set new #1 main scores on three of the four benchmarks:

- **`pkis2-egfr-wt-c-1` (Classification):** F1 jumped from `0.4688` (prior #1) to **`0.8000`** (`MCC 0.7790`, accuracy `95.8%`, `ROC-AUC 0.9390`).
- **`pkis1-egfr-wt-mut-c-1` (WT & L858R):** L858R `PR-AUC` rose from `0.5860` (prior #1) to **`0.7221`** (`ROC-AUC 0.8802`, mean `PR-AUC 0.8308`).
- **`pkis2-egfr-wt-r-1` (Regression):** `MSE` dropped 11.6% from `431.96` (prior #1) to **`381.80`** (`R² = 0.5262`, `r = 0.7318`).
- **`pkis1-egfr-wt-mut-r-1` (Regression):** Wild-type `R² = 0.8003` (`MSE 204.66`) and L858R `r = 0.7381`.

It is a public benchmark, not a medicine. Real drug discovery still depends on synthesis, selectivity, toxicity and clinical trials — but sharper out-of-scaffold guesses mean fewer wasted experiments at the bench.

Made with Gemini 4 Neon and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://github.com/marcomarchesi/polaris-egfr">Code and results on GitHub</a><a href="https://polarishub.io/user/marcomarchesi">My results on Polaris</a></p>
