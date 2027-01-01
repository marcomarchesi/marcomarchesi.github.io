---
layout: post
title: "A Japanese basket and a limit from 2005"
date: 2026-12-16 00:45:00 +0000
permalink: /basket-weave-magnets/
summary: "The same idea as the pyramids, on a pattern borrowed from basket weaving."
color: "#dcb670"
dark_text: true
art: /media/kagome.svg
art_alt: "The kagome pattern: woven strips forming triangles and hexagons"
published: true
---

*Kagome* is a Japanese basket weave made of corner-sharing triangles and hexagons. It is also one of the most famous unsolved puzzles in condensed matter physics. Put a tiny spin-1/2 quantum magnet at every crossing, ask each one to point the opposite way from its neighbours, and every triangle gets stuck — making the kagome antiferromagnet a prime candidate for a 2D quantum spin liquid.

As with [the 3D pyramids](/frustrated-pyramids/), variational methods (DMRG, tensor networks, neural quantum states) give tight **upper bounds** on the infinite-lattice ground-state energy around `e_GS ≈ −0.4387 J`. Proving equally sharp **lower bounds** from below had been stuck for 21 years at Misguich & Bernu's 2005 record (`−0.454976 J`), which diagonalized a 24-site open patch with a Hilbert space of 2.70 million states. Pushing to the next symmetric open cluster blows up exponentially.

## Going smaller, from three centers at once

Instead of one huge patch whose outer tips cheat by forming unphysical boundary pairs, I coupled patches centered on all **three** natural symmetry centers of the weave:

- **Triangle-centered** 21-site Tri-Hexagon (`TH21`, 3 complete hexagons, 33 bonds),
- **Vertex-centered** 19-site Double Star (`DS19`, two fused Stars of David, 58% bulk-coordinated sites), and
- **Hexagon-centered** 12-site Star of David (`S12`, 18 bonds).

<figure class="wide">
<img src="/media/kagome-clusters.svg" alt="Blueprint of the three-center kagome cluster duality: 21-site Tri-Hexagon, 19-site Double Star, and 12-site Star of David" loading="lazy" decoding="async">
<figcaption>Three-center cluster duality: pairing triangle-, vertex- and hexagon-centered patches lets bulk-coordinated interior sites (blue, z=4) constrain the exposed tips (coral, z=2) of neighbouring patches.</figcaption>
</figure>

Alongside two-body pairs and four-body dimer–dimer operators, I introduced exact zero-sum **six-body hexagon Kekulé ring-exchange counterterms** shared across all complete hexagons. When summed over the infinite lattice, every single counterterm cancels to exact rational zero — yet inside each finite patch it penalizes fake boundary pairing and transfers weight into the bulk.

## Breaking the 2005 wall twice

Two-body terms alone stayed below the 2005 limit (`−0.456031 J`). Turning on the exact zero-sum 4- and 6-body terms broke the 24-site barrier **twice**:

- **`e_GS ≥ −0.453345290336 J`** using clusters of at most **19 spins** — a **29.3× smaller Hilbert space** than the 2005 24-site calculation (`+0.001631 J/site` gain).
- **`e_GS ≥ −0.452432292647 J`** using the 3-center **≤ 21-spin** family — a **7.7× smaller Hilbert space**, improving on 2005 by **`+0.002544 J/site`** and closing roughly **15.7%** of the remaining gap to variational estimates.

<figure class="wide">
<img src="/media/kagome-bounds-chart.svg" alt="Certified lower-bound progression on the 2D kagome antiferromagnet showing the 19-site and 21-site records surpassing Misguich and Bernu 2005" loading="lazy" decoding="async">
<figcaption>Certified infinite-lattice lower bounds (higher is tighter): both the ≤19-site and ≤21-site decompositions strictly surpass the 2005 24-site benchmark.</figcaption>
</figure>

## Independent verification in exact rational arithmetic

You do not need to trust the optimizer. A standalone script (`verify.py`) reads the exact `Fraction` certificates, verifies that all 384 nearest-neighbour bonds sum to `1` while all 5,952 further pairs, 18,432 four-body terms and 128 six-body Kekulé terms sum identically to `0` on a wrap-free supercell equivalent to the infinite lattice, and diagonalizes the full unreduced sparse Hamiltonians to `10⁻¹⁴` residuals. Checking the ≤19-site record takes about 3 minutes on a laptop; the ≤21-site record takes about 11 minutes.

Made with Gemini 4 Neon and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://github.com/marcomarchesi/kagome-bounds">Code and proof on GitHub</a><a href="https://doi.org/10.5281/zenodo.25262294">Read the preprint</a></p>
