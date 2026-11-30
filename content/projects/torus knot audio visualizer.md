---
title: torus knot audio visualizer
date: 2026-11-04
updated: 2026-11-09
tags:
  - project
  - javascript
  - threejs
  - web-audio-api
---
real-time point cloud audio visualizer mapping frequency energy to traveling ring buffers on torus knot geometry.

[github](https://github.com/gvuzi/torus-knot-audio-visualizer)

<iframe 
  src="https://torus-knot-audio-visualizer.vercel.app/" 
  width="100%" 
  height="450" 
  style="border: 1px solid var(--lightgray); border-radius: 8px; margin: 1rem 0;" 
  loading="lazy" 
  allow="autoplay *; encrypted-media *">
</iframe>

rendered a torus knot as a 4,221-vertex point cloud and modulates color attributes dynamically.

the vertex array maps sequentially along the knot's parametric curve, which i segmented into 200 concentric rings of 21 points. during playback, an animation loop propagates rgb values forward from ring to ring along the curve, while the leading ring samples incoming frequency amplitude from AudioAnalyser to inject new pulses of red, blue, or white.

to keep performance steady across browsers, geometry rotation updates on every request frame while the heavier buffer re-flattening is throttled to a fixed 45 fps budget to prevent garbage collection stutters.



