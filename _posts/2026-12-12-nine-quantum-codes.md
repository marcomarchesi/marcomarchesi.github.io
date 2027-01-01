---
layout: post
title: "Nine tiny shields for quantum computers"
date: 2026-12-12 10:27:00 +0000
permalink: /nine-quantum-codes/
summary: "Nine small error-correcting codes, found on a laptop and accepted by a public challenge."
color: "#12297f"
art: /media/quantum-codes.svg
art_alt: "Twenty-six dots on a triangular grid, six of them lit and joined together"
published: true
---

Quantum computers make mistakes all the time. A bit of heat or stray noise is enough to scramble their qubits, and you can't keep a plain backup copy because quantum information cannot be cloned.

The way out is to spread *k* logical qubits across *n* physical ones and keep checking local parity rules (stabilizers) to see if they still agree. If one or two qubits break, the pattern of failed checks tells you how to repair them. The day before this, I [broke 72 records on Grassl's global code table](/seventy-two-quantum-records/) — but those codes used dense, all-to-all checks that reach across the entire block. On a real superconducting chip, qubits sit flat on a wafer and mostly talk to their immediate neighbours.

## Packing multiple logical qubits onto one flat layer

Inventing compact, **flat, single-layer 2D-local** codes is a much tighter geometric puzzle, tracked publicly by the Unitary Foundation's **qLDPC Challenge**. A classic rotated surface code of distance 5 spends 25 physical qubits to protect just **1** logical qubit against any two simultaneous errors (a 4% encoding rate).

I searched specifically for small, single-layer planar codes on triangular grids and submitted nine patterns (`n = 26` to `42` physical qubits, distances `d = 5` and `d = 6`). All nine were accepted. At the time of submission, no other flat, single-layer entry beat any of them on every count.

<figure class="wide">
<img src="/media/qldpc-nine-codes.svg" alt="Plot of all nine accepted Unitary Foundation flat 2D-local codes from [[26,6,5]] to [[42,13,6]] compared against the [[25,1,5]] surface code" loading="lazy" decoding="async">
<figcaption>All nine accepted flat 2D-local codes: protecting 6 to 16 logical qubits in 26 to 42 physical qubits (up to 40% encoding rate), compared with 4% for a single-logical-qubit [[25,1,5]] surface code.</figcaption>
</figure>

## All nine accepted codes

Every code below corrects any two simultaneous single-qubit errors (`d = 5` also detects 4; `d = 6` detects up to 5) using only short-range, single-layer planar checks:

| Code `[[n, k, d]]` | Physical qubits (`n`) | Logical qubits (`k`) | Distance (`d`) | Encoding rate (`k / n`) |
| :--- | ---: | ---: | ---: | ---: |
| **`[[26, 6, 5]]`** | 26 | 6 | 5 | 23.1% |
| **`[[34, 8, 5]]`** | 34 | 8 | 5 | 23.5% |
| **`[[36, 12, 5]]`** | 36 | 12 | 5 | 33.3% |
| **`[[38, 13, 5]]`** | 38 | 13 | 5 | 34.2% |
| **`[[40, 16, 5]]`** | 40 | 16 | 5 | **40.0%** |
| **`[[36, 8, 6]]`** | 36 | 8 | 6 | 22.2% |
| **`[[40, 12, 6]]`** | 40 | 12 | 6 | 30.0% |
| **`[[40, 13, 6]]`** | 40 | 13 | 6 | 32.5% |
| **`[[42, 13, 6]]`** | 42 | 13 | 6 | 31.0% |

The drawing at the top of this page is the real layout of the smallest one (`[[26, 6, 5]]`), with one of its six-qubit local checks lit up. My laptop found it in under ten seconds — six protected logical qubits on 26 physical qubits, where a single-logical-qubit surface code of the same distance spends 25.

Made with Gemini 4 Neon and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://github.com/unitaryfoundation/qldpc-challenge/pulls?q=is%3Apr+author%3Amarcomarchesi">See my nine codes</a><a href="https://unitaryfoundation.github.io/qldpc-challenge/">Visit the challenge</a></p>
