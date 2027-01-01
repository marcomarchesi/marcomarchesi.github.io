---
layout: post
title: "When an AI quietly forgets the fast things"
date: 2026-12-16 17:30:00 +0000
permalink: /forgetting-fast-things/
summary: "Some AIs learn the world by predicting what comes next. They can look healthy while ignoring everything that moves quickly."
color: "#4b2f91"
art: /media/slow-fast.svg
art_alt: "A slow wave above a fast one"
published: true
---

Picture a robot on a cart. The cart glides slowly while its wrist spins fast. An AI that learns the world by predicting the next moment — the core idea behind JEPA and LeJEPA — has a lazy way out: follow the cart, which hardly changes from frame to frame, and quietly discard the wrist.

To stop representations from collapsing to a constant, modern world models add a health check: either second-order whitening (`VICReg`) or matching an isotropic Gaussian cloud (`SIGReg`). The worrying part is that **both health checks can pass with zero loss while the fast variable is completely gone**.

## How a perfect Gaussian erases reality

Under whitening, temporal alignment reduces to Slow Feature Analysis: whenever the fast mode moves faster than the square of the slow persistence (ρ₂ < ρ₁²), the model fills its extra dimension with a slow nonlinear harmonic (z₁² − 1) instead of the fast variable.

Even stricter single-time Gaussian matching (`SIGReg = 0`) does not close the loophole. I constructed explicit maps — both a smooth fold and an *n*-dimensional Hilbert space-filling curve — that keep an exact, textbook Gaussian distribution while folding distinct physical states right on top of each other, reducing mutual information about the fast state to zero.

<figure class="wide">
<img src="/media/jepa-fold.svg" alt="Side-by-side diagram of the Exact-SIGReg fold counterexample showing distinct fast states colliding to a single point inside an exact Gaussian cloud" loading="lazy" decoding="async">
<figcaption>The Exact-SIGReg fold counterexample: two distinct physical states (z1, +z2) and (z1, −z2) map to the exact same latent point, yet the output distribution remains a perfect Gaussian with zero SIGReg loss.</figcaption>
</figure>

Mapping out the exact phase diagram revealed a sharp tricritical point at r<sub>tri</sub> = (11 − √57) / 4 ≈ 0.8625 and an analytic global recovery curve, backed by 31 Mathlib-free algebraic checks in Lean 4.37.

## Catching the fake with a two-step check

Why do these fakes survive? Because looking only one step ahead never tests whether the learned space actually behaves like a consistent dynamical system.

The remedy (`CK-SIGReg+`) is simple and passive — it needs no robot actions or decoder. Alongside single-time Gaussian matching, you look **two steps ahead as well as one**, and measure the Chapman–Kolmogorov subspace-closure defect: does predicting two steps directly agree with applying the one-step linear predictor twice? A folded or space-filled counterfeit fails that consistency check immediately, while slow harmonics fail the Gaussian check. Combining both closes both loopholes at once.

<figure class="wide">
<img src="/media/jepa-benchmarks.svg" alt="Held-out fast-variable R-squared comparison across VICReg, SIGReg, PairSIGReg and CK-SIGReg+ on 2D extreme, 4D coupled nonlinear and unseen OOS 4D benchmarks" loading="lazy" decoding="async">
<figcaption>Held-out fast-variable recovery (median R² across 5 seeds, 1.00 = perfect): hinge CK-SIGReg+ recovers fast modes where VICReg and single-time SIGReg collapse.</figcaption>
</figure>

Across five paired seeds on synthetic multi-timescale systems, median fast-variable R² jumped from `0.17` (SIGReg) to **`0.99`** on extreme 2D dynamics `(0.97, 0.15)`, from `0.16` to **`0.91`** on fixed-dataset 4D coupled nonlinear observations, and from `0.11` to **`0.84`** on unseen out-of-sample 4D validation.

## Scope and honest caveats

These are theory and small 2D/4D synthetic worlds, not real robots yet. Clamping the finite-batch CK estimate to a hinge (`CK-SIGReg+`) lifts every median substantially, with a real worst-seed trade-off on extreme 2D where one seed dips to `0.49` versus `0.77` for raw `CK-SIGReg`. The interactive project page lets you morph the fold and explore the phase diagram yourself.

Made with Gemini 4 Neon, GPT Astra-6.3 and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://marcomarchesi.github.io/jepa-identifiability/">Open the interactive project page</a><a href="https://github.com/marcomarchesi/jepa-identifiability">Code and Lean checks on GitHub</a><a href="https://doi.org/10.5281/zenodo.25328700">Read the preprint</a></p>
