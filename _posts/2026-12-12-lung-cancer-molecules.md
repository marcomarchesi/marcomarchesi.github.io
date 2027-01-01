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

Some lung cancers are driven by a protein called EGFR that gets stuck in the "on" position. Several drugs work by blocking it. Before testing thousands of molecules in a lab, it helps to have a computer guess which ones are worth trying.

The hard part is guessing about molecules that look like nothing the computer has seen before. That's what these public tests from Polaris measure: the practice molecules and the exam molecules never share the same skeleton.

I built a mix of models, settled every choice using the practice molecules only, and then took each exam once. On three of the four tests the main score beat the previous number one. On one of them, a score that balances missed hits and false alarms went from 0.47 to 0.80, where 1 is perfect.

It's a benchmark, not a medicine. But better guesses mean fewer wasted experiments.

Made with Gemini 4 Neon and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://github.com/marcomarchesi/polaris-egfr">Code and results on GitHub</a><a href="https://polarishub.io/user/marcomarchesi">My results on Polaris</a></p>
