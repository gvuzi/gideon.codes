---
title: /dev/null
tags:
  - project
  - unity
  - csharp
  - blender
date: 2026-11-03
updated: 2026-11-20
---
first-person shooter built in unity that turns software development and startup building into a playable 3d experience.

[github](https://github.com/gvuzi/dev-null)

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 0.75rem; margin: 1rem 0;"> 
<img src="images/dev-null-hub.png" alt="/dev/null bedroom hub" style="width: 100%; border: 1px solid var(--lightgray); border-radius: 8px; margin: 0;"/> 
<img src="images/dev-null-gameplay.png" alt="/dev/null gameplay" style="width: 100%; border: 1px solid var(--lightgray); border-radius: 8px; margin: 0;"/> 
</div>


built core combat around raycast hit detection and a predictive projectile interception system that calculates lead trajectories from player velocity vectors rather than firing at static positions. 

structured gameplay across first-person combat missions and an isometric hub environment, pairing custom rigged blender models and animations with baked lighting, post-processing shaders, and scripted dialogue sequences. 

implemented distinct enemy state behaviors alongside regenerative pickups, fragment tracking, and custom pause, audio, and video settings menus.