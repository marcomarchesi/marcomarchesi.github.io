---
layout: post
title: "Magnets that can never agree"
date: 2026-12-14 22:19:00 +0000
permalink: /frustrated-pyramids/
summary: "A tighter limit on how calm a famously frustrated crystal can get."
color: "#a8321f"
art: /media/pyramids.svg
art_alt: "Pyramids touching at their corners"
published: true
---

Take tiny quantum magnets that all want to point the opposite way from their neighbours. In a line it's easy: up, down, up, down. Now put four of them on the corners of a pyramid, each one touching the other three. Someone always loses. Physicists really do call this **frustration**.

In three dimensions, the **pyrochlore lattice** is built entirely from such pyramids joined at their corners. Because every tetrahedron is frustrated, the crystal refuses to freeze cleanly even at absolute zero, making it a leading candidate for a 3D quantum spin liquid. Because quantum Monte Carlo hits the sign problem here, researchers bracket the true infinite-lattice ground-state energy per site from two sides: variational guesses (DMRG and neural quantum states) give upper bounds near `e_GS ≈ −0.490 J`, while mathematical lower bounds prove the energy cannot possibly go below a certified floor.

## Why single patches hit a wall

Since P. W. Anderson's 1951 trick, lower bounds have worked by slicing the infinite crystal into identical small overlapping clusters, solving one cluster exactly, and adding them up. The catch is that every open cluster has exposed boundary magnets with only 3 neighbours instead of the bulk 6. Left alone, the cluster cheats by pairing its outer boundary spins into overly strong singlets — something impossible to do everywhere at once on the infinite crystal. Going from an 18-spin cluster to 24 spins blows up Hilbert space by nearly 100×.

Instead of building a bigger cluster, I paired **two complementary small ones**:

- An **18-site hexagonal Crown** (`1.0 / site`), capturing six-spin ring resonances, and
- A **16-site Supertetrahedron Star** (`0.5 / site`), whose central pyramid is fully bulk-coordinated (`z = 6`).

<figure class="wide">
<img src="/media/pyrochlore-clusters.svg" alt="Diagram of the 18-site hexagonal Crown and 16-site Supertetrahedron Star showing bulk-coordinated interior spins and boundary tips" loading="lazy" decoding="async">
<figcaption>Complementary multi-cluster coupling: 41 exact zero-sum four-body counterterms penalize unphysical pairing on the Crown's outer tips (coral) and shift weight into the Star's bulk-coordinated core (blue).</figcaption>
</figure>

## A super-additive leap

To link the two shapes without changing the true infinite-lattice problem by even a hair, I added 41 SU(2)-invariant **four-body dimer–dimer counterterms** whose weights cancel to **exact rational zero** across the infinite crystal.

On its own, the 16-site Star manages only `−0.558592 J`, and coupling the Crown and Star with two-body terms alone barely improves on Kránitz & Penc's January 2026 18-site record (`−0.549832 J` → `−0.549738 J`). Turning on the joint zero-sum four-body terms unlocks a sudden **`+0.010164 J/site` leap** to **`e_GS ≥ −0.539668116433 J`** — closing roughly **17%** of the remaining gap to DMRG without touching any cluster larger than 18 spins.

<figure class="wide">
<img src="/media/pyrochlore-bounds-chart.svg" alt="Certified lower-bound progression on the 3D pyrochlore antiferromagnet highlighting the +0.010164 J/site jump from 4-body multi-cluster counterterms" loading="lazy" decoding="async">
<figcaption>Lower-bound ladder for the 3D spin-1/2 pyrochlore antiferromagnet: coupling the 18-Crown and 16-Star with 4-body terms produces a super-additive +0.0102 J/site jump.</figcaption>
</figure>

## One-minute exact verification

You don't have to trust the optimizer or floating-point rounding. Running `verify.py` builds a wrap-free L = 6 periodic supercell equivalent to the infinite lattice, sums exact `Fraction` weights to confirm all `2,592` nearest-neighbour bonds equal `1` while all `28,512` further pairs and `117,936` active four-body operators cancel to exact `0`, and checks the full sparse ground states of both clusters (`10⁻¹⁴` residuals) in about a minute on a laptop.

Made with Gemini 4 Neon and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://github.com/marcomarchesi/pyrochlore-bounds">Code and proof on GitHub</a><a href="https://doi.org/10.5281/zenodo.25214331">Read the preprint</a></p>
