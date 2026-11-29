# 3D Duniya — Naya naqsh

The rejected 231-model generation and ALL its model builders have been removed from the current source. Git history alone preserves earlier versions. This is a clean design remake, not the old models with another effects layer.

## First design-review batch: 2 models / 2 collections

- [Bagh ka chhota musafir](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=rayyan-garden&v=remake-design-2-r1): newly sculpted cheek/jaw silhouette, swept curly hair locks, inset layered eyes with blink morphs, tailored waistcoat/lapels/piping/pockets, articulated fingers, stitched shoes, satchel, garden path. Smooth-skinned arm/leg surfaces and joint hierarchy, idle/wave/walk transitions.
- [Sunehri chhaon ka oak](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=amber-oak&v=remake-design-2-r1): new continuous tapered curved trunk and branches, buttress roots, sculpted irregular canopy masses, bark grooves/knot, layered foliage colors and wind sway.

Only these two new designs are published. All other requested models/categories remain pending remake; there are no empty category menus or dormant rejected model builders. Phone review is the design-quality gate before expanding this generation.

## Embed/reuse


the local Three.js file and index.html work together. No external models, images, fonts or runtime CDNs. Each model has a stable ID: rayyan-garden, amber-oak. Add embed=1 for minimal chrome. Update v after a new release when a stale HTML cache is suspected.


a character:

```html
<iframe src="https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=rayyan-garden&amp;embed=1&amp;v=remake-design-2-r1" title="Bagh ka chhota musafir" width="100%" height="520" style="border:0;border-radius:20px" loading="lazy"></iframe>
```

For the tree, change model=rayyan-garden to model=amber-oak. The gallery also provides each iframe snippet.

## Editing

CONFIG is at the top of index.html: labels, colors, item list, HIGH_FX and pixel ratio. Model builders are separate from reusable geometry/rig/rendering utilities. Everything in code is this new generation; no commented old-model archive. three.min.js is locally vendored Three.js r128; keep the MIT license notice in the file. Only this repo is modified.

## Rendering and runtime

Generated toon ramp, ACES Filmic mapping, soft shadow maps, generated cube environment and PBR accents, custom threshold glow/vignette pass, GPU-instanced shader pollen, skinning and facial morph targets. The design work is primarily silhouette/proportions/material-color/detail, not a claim that extra rendering features alone make it polished. Not every previous experimental post effect is active in this first batch. HIGH_FX defaults ON everywhere and the visible OFF button disables shadows and post-processing. One selected scene, capped pixel ratio 1.5, 30fps target and background-tab pause. No automatic small-screen quality downgrade.

## Verification and limitations

Private 390px software checks covered both new models, High FX ON/OFF, idle/wave/walk paths, no captured JS/shader errors, GL error 0, no horizontal overflow, simulated touch rotate/pinch. Approx scene triangles: traveler 31,421; oak 24,545. These are not Redmi 8 benchmarks; software throughput is variable and below target in some runs. Automated screenshots still show a black canvas, so visual quality and physical-phone smoothness must be reviewed by the owner. Neither is claimed verified.
