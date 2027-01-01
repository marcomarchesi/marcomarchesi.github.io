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

Quantum computers make mistakes all the time. A bit of heat or noise is enough to scramble them, and you can't simply keep a backup, because quantum information can't be copied.

The way out is to spread the information over many fragile pieces and keep checking that they still agree. If one or two break, the pattern of failed checks tells you how to repair them. Inventing good patterns is a puzzle, and there is a public challenge for it, run by the Unitary Foundation.

I sent in nine patterns, and all nine were accepted. They use between 26 and 42 pieces and can repair any two errors. They are also flat: every check only touches pieces that sit close together, which is easier to imagine on a real chip. When I submitted them, no other flat, single-layer entry beat any of them on every count.

The drawing above is the real layout of the smallest one, with one of its checks lit up. My laptop found it in under ten seconds.

Made with Gemini 4 Neon and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://github.com/unitaryfoundation/qldpc-challenge/pulls?q=is%3Apr+author%3Amarcomarchesi">See my nine codes</a><a href="https://unitaryfoundation.github.io/qldpc-challenge/">Visit the challenge</a></p>
