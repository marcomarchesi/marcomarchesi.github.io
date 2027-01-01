---
layout: post
title: "To see depth, a camera has to move"
date: 2026-12-19 11:34:00 +0000
permalink: /move-to-see-depth/
summary: "Spinning a 360° camera tells you nothing about distance. Taking one step does."
color: "#0b6268"
art: /media/parallax.svg
art_alt: "Two viewpoints looking at a near object and a far one"
published: true
---

Close one eye and turn your head. Near and far things sweep past together, so turning alone doesn't tell you how far away they are. Now take a step to the side. The chair shifts a lot, the mountain hardly moves. That difference is depth.

The same goes for an AI that learns from a 360° camera. If the camera only spins, distance stays hidden, however much video you show it. I worked out what the AI can and can't know in each case, then let it learn from cameras that move, without ever telling it a distance.

It works in simulated rooms and, less neatly, on real scans of buildings. On the full set of 16 real scenes, simply comparing the colour images did better overall than my version, which compares what the AI has learned to see. The movement is what matters, and both methods use it.

The project page has a small demo where you can spin or move the camera yourself.

<p class="links"><a href="https://marcomarchesi.github.io/se3-360jepa/">Open the interactive project page</a></p>
