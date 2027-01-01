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

Picture a robot on a cart. The cart glides slowly while its wrist spins fast. An AI that learns by predicting the next moment has a lazy way out: follow the cart, which hardly changes, and ignore the wrist.

The worrying part is that the usual health checks can still pass. Everything looks fine, and the wrist is simply gone.

I worked out when this happens, and a simple remedy: look two steps ahead as well as one, and check that the two predictions agree. A faked picture of the world gives itself away. In small simulated worlds, the score for the fast signal went from 0.17 to 0.92, where 1 is perfect.

These are theory and toy worlds, not real robots yet. The project page lets you play with the effect.

Made with Gemini 4 Neon, GPT Astra-6.3 and NOD, an undisclosed project (IYKYK).

<p class="links"><a href="https://marcomarchesi.github.io/jepa-identifiability/">Open the interactive project page</a></p>
