# 3D Duniya — advanced collection

Live: https://mohdsohailbaig786-lab.github.io/3d-duniya/

## Current published collection
18 items in 2 categories: 10 advanced cartoon characters and 8 stylized wind-rigged trees. The 213 earlier basic items are removed from the selectable gallery, not shown as duplicates or empty categories. Their procedural builders and PENDING_CATEGORIES archive remain in index.html for advanced rebuilding.

## Technology
Local vendored Three.js r128 (MIT); no runtime CDN, downloaded models, textures or fonts. Single editable CONFIG at the top of index.html. Only selected scene is built; resources disposed on selection. Pixel ratio <=1.5, 30fps target.

Cartoons: 17-bone hierarchy, 7 smoothly skinned surfaces, 12 facial morph meshes, generated three-tone ramp, optional desktop rim light (CONFIG.characterRim). Hair, fingers, layered outfits, shoes and themed small stages. Trees: curved trunks, varied foliage and four-bone smooth wind skinning. All shared primitive materials now use generated toon ramps and vertex-color modulation.

## Reuse
Each ID below can be linked with ?model=ID. Add &embed=1 for minimal chrome. Category links: ?category=1 (cartoons), ?category=2 (trees). A v parameter is a cache-bust note, not a pinned version.

```html
<iframe src="https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=topi-wala-dost&amp;embed=1&amp;v=advanced-only-18-r1" title="3D cartoon model" width="100%" height="480" style="border:0;border-radius:18px" loading="lazy"></iframe>
```

## Published model IDs

### Cartoon kirdar / Animated characters
- `topi-wala-dost` — Topi wala dost
- `do-choti-wali-bachi` — Do choti wali bachi
- `basta-wala-musafir` — Basta wala musafir
- `khel-ka-saathi` — Khel ka saathi
- `chhoti-scientist` — Chhoti scientist
- `bagh-ka-maali` — Bagh ka maali
- `patang-wali-bachi` — Patang wali bachi
- `sitaron-ka-musafir` — Sitaron ka musafir
- `kitab-wali-dost` — Kitab wali dost
- `barish-ka-saathi` — Barish ka saathi

### Rangeen darakht / Stylized trees
- `lehrata-oak` — Lehrata oak
- `sunehra-oak` — Sunehra oak
- `khajoor-palm` — Khajoor palm
- `pahari-pine` — Pahari pine
- `mota-baobab` — Mota baobab
- `gulabi-bahar-tree` — Gulabi bahar tree
- `chhatri-acacia` — Chhatri acacia
- `neela-sabz-willow` — Neela sabz willow

## QA and limitations
390px programmatic tests exercised all 18 selections and animation callbacks: no captured errors, WebGL error 0, no horizontal overflow. Simulated touch drag and pinch changed camera rotation and distance. Peak 19,678 triangles; browser timing approximately30fps. These are software signals, not physical Redmi 8 measurements. Automated screenshots show a black WebGL region, so visual quality and physical-phone smoothness need owner review.

## Pending advanced rebuilds
Terrain/nature, legacy animals/characters, buildings, vehicles, props, weapons, effects, helpers, sky/lighting, history, desert, mechanical, space, underwater, farm, city, robots, weather, geography, local landmarks, dinosaurs, construction, science, sports, bazaar and gems. No basic item should return until upgraded.
