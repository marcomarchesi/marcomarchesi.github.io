---
layout: post
title: "Beating 72 supercomputer records for quantum codes on a laptop"
date: 2026-12-11 16:46:00 +0000
permalink: /seventy-two-quantum-records/
summary: "Sixty-three new quantum error-correcting codes, found on a laptop and certified against a 20-year scoreboard and an Argonne supercomputer sweep."
art: /media/qecc-shield.svg
art_alt: "Concentric polygonal stabilizer rings surrounding a central logical qubit diamond"
published: true
---

Quantum bits are fragile, and quantum mechanics forbids simply making backup copies of them. Instead, you spread *k* usable logical qubits across *n* physical hardware qubits and keep checking *n − k* parity rules called stabilizers. When noise hits, the pattern of tripped checks tells you what broke and how to fix it — without ever looking directly at the protected quantum state.

For twenty years, the main global scoreboard for how tightly you can pack those shields has been Markus Grassl's table at `codetables.de`. In November 2026, Marin Girard ran a large campaign on Argonne National Laboratory's **Aurora supercomputer**, improving 1,873 entries of that table and publishing the 71 remaining open slots across distances 5, 6 and 7 that looked beatable.

On a single 10-core laptop, I found **63 new pure quantum codes** that raise **72 entries** above both Grassl's table and Girard's post-Aurora scoreboard — sweeping **100% of the open distance-6 slots** (6 of 6), **96% of the open distance-7 slots** (24 of 25), and 32 of 40 open distance-5 slots (plus `[[136, 113, 5]]`), including nine double-qubit `+2k` jumps.

## Why a laptop caught what a supercomputer left behind

The search method is called **expurgation**. You start from a random quantum code that has a few extra logical qubits — and tens of thousands of low-weight weak spots — then carefully promote a handful of commuting operators into new stabilizer checks so that every single weak spot gets caught.

Standard 1-bit hill-climbing does well for the first few steps, then stalls around a 58% kill rate with hundreds of weak spots still alive. Replacing those stuck endgame steps with **Subset-Exact GF(2) Gaussian elimination** changes the curve completely: instead of nudging one bit at a time, each step picks a random batch of weak spots and solves an exact binary linear system to wipe out 75–96% of them at once. Once the survivor count drops below a few hundred, a single exact solve finishes the job in a fraction of a second.

<figure class="wide">
<img src="/media/qecc-expurgation.svg" alt="Measured expurgation trace on the [[244, 219, 5]] record showing 1-bit hill-climbing stalling at 203 survivors while Subset-Exact GF(2) drops to zero in 0.21 seconds" loading="lazy" decoding="async">
<figcaption>Measured trace on the +2k record [[244, 219, 5]]: 1-bit hill-climbing stalls with 203 surviving errors, while Subset-Exact GF(2) elimination hits zero in 0.21 seconds.</figcaption>
</figure>

To check whether a distance-6 or distance-7 code truly has zero hidden low-weight errors, you have to test up to 74 million Pauli operators. A 10-core cache-resident 256-bucket meet-in-the-middle engine in C kept that inner loop fast enough to run thousands of trials on a laptop.

## Efficiency gains and an honest hardware caveat

Encoding rate *k / n* measures how much of your quantum machine does useful work rather than error checking. A standard 2D rotated surface code spends 96–98% of its hardware on overhead (2–4% rate). These codes reach **90.2%** at distance 5 (`[[254, 229, 5]]`, correcting any 2 simultaneous errors) and **84.7%** at distance 7 (`[[255, 216, 7]]`, correcting any 3) — 22× to 41× fewer physical qubits per logical qubit.

<figure class="wide">
<img src="/media/qecc-frontier.svg" alt="Encoding rate comparison versus 2D surface codes and sweep progress across Marin Girard's 71 open Aurora slots" loading="lazy" decoding="async">
<figcaption>Left: encoding rate compared with 2D rotated surface codes. Right: 62 of 71 open post-Aurora slots swept across distances 5, 6 and 7, raising 72 cells in total.</figcaption>
</figure>

There is an important catch. Because these codes come from random Clifford encoders, their stabilizer checks are **dense** — each check touches many qubits across the block. That fits all-to-all hardware (such as trapped ions, shuttled neutral atoms or photonic networks), not a flat chip where qubits only talk to nearest neighbours. For flat, single-layer 2D-local codes built for planar chips, see [the nine codes from the following day](/nine-quantum-codes/).

## Three independent layers of verification

You do not need to trust the search code at all. Every one of the 63 codes passed three independent checks with zero shared code:

- **63 / 63 PASS** on Marin Girard's unmodified external verifier (`certify_distance.py`), confirming both minimum distance and purity (`low_weight_stabilizers = 0`).
- **63 / 63 PASS** on a standalone zero-shared-code C verifier (`verify_mitm.c`), which exhaustively certifies all 63 codes in about 17 seconds.
- **Lean 4 kernel proofs** (`QeccCert.lean`, zero Mathlib) formalizing the symplectic algebra, universal expurgation soundness, and exact algebraic certificates for flagship codes.

Made with Gemini 4 Neon and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://github.com/marcomarchesi/qecc">Code, proofs and verifier on GitHub</a><a href="https://doi.org/10.5281/zenodo.25215058">Read the preprint</a></p>
