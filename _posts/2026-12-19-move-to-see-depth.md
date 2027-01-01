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

The same geometry traps an AI that learns the world from a 360° camera. In pure-rotation world models (like `360°-JEPA`, which aligns rays under 3D rotations SO(3)), spinning a camera maps every incoming ray cleanly to another ray regardless of how far away the object is. That makes prediction neat and occlusion-free — and leaves metric distance completely unidentifiable.

## The 1-pixel parallax cliff

I worked out mathematically what a ray-aligned world model can and cannot identify under rotation alone versus full rigid motion (SE(3), rotation plus translation), and tested it across seven progressive benchmarks — without ever feeding the model a single depth label.

When the camera only rotates, depth collapses everywhere: probe R² = −0.324 on spherical rays and −0.222 on dense multi-object scenes. The moment the camera translates far enough to create just **one pixel of parallax**, depth snaps into focus: dense unsupervised depth jumps to **R² = +0.820** (and +0.899 on raw RGB panoramas), even with moving occluders in front of the scene or heavy odometry drift (`26°` / `0.86 m`).

<figure class="wide">
<img src="/media/depth-synthetic.jpg" alt="Comparison on unseen synthetic 360-degree panoramas showing input RGB, ground-truth inverse depth, collapsed SO(3) rotation-only predictions, RGB reprojection, and Dense SE(3) 360-JEPA" loading="lazy" decoding="async">
<figcaption>Unseen synthetic 360° frames (no depth labels, no RGB decoder): pure rotation SO(3) collapses into noise, while adding translation parallax recovers dense inverse depth cleanly across objects and sky.</figcaption>
</figure>

## What happened on real buildings (and an honest reversal)

Simulated rooms are tidy; real buildings are messy. I moved next to **Holo360D**, a real-world dataset of indoor 360° LiDAR trajectories, training pretrained DINOv2 ViT-S/14 encoders purely from camera motion.

On an initial 6-scene test split, latent warping looked like a clear winner over direct RGB reprojection (unseen depth R² = +0.420 vs +0.005, while rotation-only collapsed to −0.836). Rather than stopping there, I ran a pre-specified, **unscreened replication across all 16 official test buildings** (576 panoramas, 17.46 million valid pixels, 3 seeds).

<figure class="wide">
<img src="/media/depth-holo360d.jpg" alt="Zero-shot unseen-building Holo360D depth recovery comparing real indoor 360-degree panoramas, LiDAR ground truth, SO(3) failure, Photometric SfM RGB reprojection, and Dense SE(3) ViT models" loading="lazy" decoding="async">
<figcaption>Zero-shot depth recovery on unseen real indoor buildings (Holo360D): pure rotation SO(3) fails completely, while both RGB reprojection and Dense SE(3) recover walls, columns and rooms from camera motion alone.</figcaption>
</figure>

On the full unscreened 16-scene test set, the early six-scene latent advantage **reversed**: simple RGB photometric reprojection beat latent warping on pooled R² in every seed (`+0.548` vs `+0.221`, MAE `0.231` vs `0.273`). That is an important result in its own right: camera translation supplies the geometric parallax signal to *both* methods, and identifiability theory alone does not guarantee that latent warping beats raw pixels on clean real video.

The project page has a small interactive demo where you can spin or step the camera yourself and watch depth appear.

<p class="links"><a href="https://marcomarchesi.github.io/se3-360jepa/">Open the interactive project page</a><a href="https://github.com/marcomarchesi/se3-360jepa">Code on GitHub</a><a href="https://doi.org/10.5281/zenodo.25417230">Read the preprint</a></p>
