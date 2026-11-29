# 3D Duniya

231 low-poly, code-built 3D entries across 29 collections. Roman Urdu + English learning gallery, with one selected scene rendered at a time.

Live: https://mohdsohailbaig786-lab.github.io/3d-duniya/

## Collections

1. Kirdar / Characters — 17 entries: Player hero, NPC dost, Enemy guard, Horse, Dog, Goat, Bird, Fish, Snake, Cat, Cow, Rabbit, Robot, Wizard, Skeleton, Soldier, Butterfly
2. Zameen / Terrain & nature — 18 entries: Ground, Grass, Mountain, Path, Big tree, Palm tree, Pine tree, Bush, Flower, River, Lake, Rock, Cave, Cactus, Mushroom, Waterfall, Log, Snow hill
3. Imaratein / Buildings — 14 entries: House, Wall, Door, Window, Stairs, Roof, Tower, Bridge, Tent camp, Fence, Gate, Watchtower, Well, Arch
4. Samaan / Props — 21 entries: Box, Barrel, Crate, Table, Chair, Bed, Cupboard, Lantern, Lamp, Pot, Food bread, Flag, Chest, Bench, Books, Bottle, Bucket, Camp kettle, Signpost, Basket, Apple
5. Sawari / Vehicles — 10 entries: Car jeep, Bike, Boat, Helicopter, Train, Cart, Truck, Bus, Tractor, Sailboat
6. Hathyar / Weapons & items — 16 entries: Gun, Sword, Bow arrow, Shield, Bomb, Health pack, Coins, Axe, Spear, Hammer, Key, Gem, Potion, Helmet, Treasure bag, Torch
7. Asraat / Effects — 9 entries: Fire, Smoke, Rain, Particles, Snow, Spark, Magic ring, Explosion, Water ripple
8. Madadgar / Invisible helpers — 5 entries: Collision box, Invisible wall, Trigger zone, Navigation path, Spawn point
9. Aasman / Sky — 6 entries: Sky dome, Sun, Moon, Stars, Clouds, Night sky
10. Nazar aur roshni / Camera & lighting — 6 entries: Light shadow, Warm cool light, Orbit camera, Perspective, Day night, Spotlight
11. Taareekh / History — 10 entries: Dhaal shield, Talwar sword, Naala cannon, Manjaniq catapult, Tareekhi tent, Tareekhi jhanda, Be-chehra sawar, Masjid, Gumbad dome, Minarat
12. Registan / Desert — 5 entries: Oont camel, Ret ka teela, Oasis, Khaema, Karwaan
13. Machine / Mechanical — 10 entries: Gear, Pulley, Crank, Piston, Lever, Engine parts, Mechanic hammer, Chisel, Spanner, Wrench
14. Khala / Space — 5 entries: Rocket, Satellite, Planets, Chaand, Telescope
15. Samandar / Underwater — 4 entries: Machhli, Coral, Submarine, Jaal net
16. Gaon / Farm & village — 6 entries: Gaon tractor, Khet, Windmill, Pakha fan, Bail gaadi, Kuan
17. Sheher / City — 5 entries: Traffic light, Fountain, Stadium, Ferris wheel, Flyover
18. Robot aur khayal / Fantasy — 3 entries: Friendly robot, Drone, Friendly dragon
19. Mausam / Nature & weather — 5 entries: Tornado, Bijli lightning, Barf ka pahad, Jharna, Jungle
20. Jughrafiya / Geography — 11 entries: Volcano, Pani ka cycle, Glacier, Garmi summer, Sardi winter, Bahar spring, Khizan autumn, Solar system, Dam, Solar panel, Wind turbine
21. Hyderabad / Local — 4 entries: Charminar, Hyderabadi auto, Rickshaw, Chai dukaan
22. Qadeem duniya / Prehistoric — 3 entries: Dinosaur, Dinosaur anda, Fossil
23. Tameer / Construction — 4 entries: Crane, Cement mixer, Bulldozer, Scaffold
24. Tajurba gah / Science lab — 4 entries: Microscope, Test tube, Beaker, Prism spectrum
25. Khel / Sports — 4 entries: Cricket bat ball, Football, Kabaddi akhada, Gilli danda
26. Bazaar / Market — 5 entries: Dukaan, Thela, Tarazu, Bartan, Masala dani
27. Pathar / Minerals — 3 entries: Heera diamond, Coal, Salt crystals

## Edit and run

Edit the clearly marked CONFIG and NOTES at the top of index.html for labels, colors and the category list. Model builders and animation functions are in the same HTML file. Adding a label alone does not create a new model: add its builder too. Serve this folder with any static HTTP server, or enable GitHub Pages from main/root. No package installation, build process, external models, images or fonts.

The only runtime dependency is the local three.min.js: vendored Three.js r128 with its MIT license included. Keep this file next to index.html. There is no runtime CDN dependency. The vendored library is approximately 604 KB; the HTML and documentation add a small amount. Transfer compression may reduce the download.

## Controls and learning

Phone: select a category and item, drag to rotate, pinch to zoom. Desktop: drag and mouse wheel. Previous/next, reset, animation pause and automatic orbit controls are included. Model = shakal; texture = jild/rang; animation = harkat. Colored materials replace image textures.

## Lightweight design and testing

One selected scene only; old geometry disposed; low-poly primitives; pixel ratio capped at 1.5; animation throttled to about 30 FPS. Shadows are limited to the lighting demo. No post-processing.

Browser QA at 390px tested all 231 selection and animation paths, no captured JavaScript or WebGL errors, no horizontal overflow, and synthetic touch drag/pinch camera changes. Largest tested scene after the cartoon expansion: 19,678 triangles including the platform (the richer cartoons use the owner-approved higher budget; most other scenes are much smaller). This is not a physical Redmi 8 benchmark. Automated screenshots masked the WebGL canvas, so the actual visual appearance still needs owner review on a real device.

History models are generic educational objects. The faceless rider does not represent any sacred historical personality. No sacred personalities are depicted.


## Phase four: original cartoons and stylized trees

Ten original cartoon kids have rounded heads, big eyes, hair, clothes, shoes and wave/walk/bounce/head-turn animation. Eight stylized trees have curved trunks, varied layered foliage and wind sway. The whole collection shares brighter harmonious materials, selected softened box edges, category-specific details and gentle idle motion. Models remain intentionally low-poly, not production sculpted assets. Visual quality and real-device performance require owner review.

28. Cartoon kirdar / Animated characters: Topi wala dost, Do choti wali bachi, Basta wala musafir, Khel ka saathi, Chhoti scientist, Bagh ka maali, Patang wali bachi, Sitaron ka musafir, Kitab wali dost, Barish ka saathi
29. Rangeen darakht / Stylized trees: Lehrata oak, Sunehra oak, Khajoor palm, Pahari pine, Mota baobab, Gulabi bahar tree, Chhatri acacia, Neela sabz willow

## Reuse in another website

Every item has a stable readable model ID (listed below). Use ?model=ID to open that item, adding &embed=1 for minimal chrome. ?category=1 opens a collection (1-based, up to 29). Keep the HTML and local Three.js file together when self-hosting. Existing IDs depend on labels: changing an item label changes its slug. Embedding loads the site, not an exported GLB file. No account or API key required.

Copy this example, replacing the model ID as desired:

```html
<iframe src="https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=topi-wala-dost&amp;embed=1&amp;v=style-231" title="Animated 3D character" width="100%" height="480" style="border:0;border-radius:18px" loading="lazy"></iframe>
```

Every model also has its own ready-to-copy iframe snippet under “Apni website mein lagao / Embed” in the full gallery. Change v=style-231 after a deployment to request a fresh URL; this does not guarantee that every intermediary cache has already refreshed. Embed mode preserves rotate, pinch, reset and animation controls.

| Category | Model | ID |
|---|---|---|
| 1 | Player hero | `player-hero` |
| 1 | NPC dost | `npc-dost` |
| 1 | Enemy guard | `enemy-guard` |
| 1 | Horse | `horse` |
| 1 | Dog | `dog` |
| 1 | Goat | `goat` |
| 1 | Bird | `bird` |
| 1 | Fish | `fish` |
| 1 | Snake | `snake` |
| 1 | Cat | `cat` |
| 1 | Cow | `cow` |
| 1 | Rabbit | `rabbit` |
| 1 | Robot | `robot` |
| 1 | Wizard | `wizard` |
| 1 | Skeleton | `skeleton` |
| 1 | Soldier | `soldier` |
| 1 | Butterfly | `butterfly` |
| 2 | Ground | `ground` |
| 2 | Grass | `grass` |
| 2 | Mountain | `mountain` |
| 2 | Path | `path` |
| 2 | Big tree | `big-tree` |
| 2 | Palm tree | `palm-tree` |
| 2 | Pine tree | `pine-tree` |
| 2 | Bush | `bush` |
| 2 | Flower | `flower` |
| 2 | River | `river` |
| 2 | Lake | `lake` |
| 2 | Rock | `rock` |
| 2 | Cave | `cave` |
| 2 | Cactus | `cactus` |
| 2 | Mushroom | `mushroom` |
| 2 | Waterfall | `waterfall` |
| 2 | Log | `log` |
| 2 | Snow hill | `snow-hill` |
| 3 | House | `house` |
| 3 | Wall | `wall` |
| 3 | Door | `door` |
| 3 | Window | `window` |
| 3 | Stairs | `stairs` |
| 3 | Roof | `roof` |
| 3 | Tower | `tower` |
| 3 | Bridge | `bridge` |
| 3 | Tent camp | `tent-camp` |
| 3 | Fence | `fence` |
| 3 | Gate | `gate` |
| 3 | Watchtower | `watchtower` |
| 3 | Well | `well` |
| 3 | Arch | `arch` |
| 4 | Box | `box` |
| 4 | Barrel | `barrel` |
| 4 | Crate | `crate` |
| 4 | Table | `table` |
| 4 | Chair | `chair` |
| 4 | Bed | `bed` |
| 4 | Cupboard | `cupboard` |
| 4 | Lantern | `lantern` |
| 4 | Lamp | `lamp` |
| 4 | Pot | `pot` |
| 4 | Food bread | `food-bread` |
| 4 | Flag | `flag` |
| 4 | Chest | `chest` |
| 4 | Bench | `bench` |
| 4 | Books | `books` |
| 4 | Bottle | `bottle` |
| 4 | Bucket | `bucket` |
| 4 | Camp kettle | `camp-kettle` |
| 4 | Signpost | `signpost` |
| 4 | Basket | `basket` |
| 4 | Apple | `apple` |
| 5 | Car jeep | `car-jeep` |
| 5 | Bike | `bike` |
| 5 | Boat | `boat` |
| 5 | Helicopter | `helicopter` |
| 5 | Train | `train` |
| 5 | Cart | `cart` |
| 5 | Truck | `truck` |
| 5 | Bus | `bus` |
| 5 | Tractor | `tractor` |
| 5 | Sailboat | `sailboat` |
| 6 | Gun | `gun` |
| 6 | Sword | `sword` |
| 6 | Bow arrow | `bow-arrow` |
| 6 | Shield | `shield` |
| 6 | Bomb | `bomb` |
| 6 | Health pack | `health-pack` |
| 6 | Coins | `coins` |
| 6 | Axe | `axe` |
| 6 | Spear | `spear` |
| 6 | Hammer | `hammer` |
| 6 | Key | `key` |
| 6 | Gem | `gem` |
| 6 | Potion | `potion` |
| 6 | Helmet | `helmet` |
| 6 | Treasure bag | `treasure-bag` |
| 6 | Torch | `torch` |
| 7 | Fire | `fire` |
| 7 | Smoke | `smoke` |
| 7 | Rain | `rain` |
| 7 | Particles | `particles` |
| 7 | Snow | `snow` |
| 7 | Spark | `spark` |
| 7 | Magic ring | `magic-ring` |
| 7 | Explosion | `explosion` |
| 7 | Water ripple | `water-ripple` |
| 8 | Collision box | `collision-box` |
| 8 | Invisible wall | `invisible-wall` |
| 8 | Trigger zone | `trigger-zone` |
| 8 | Navigation path | `navigation-path` |
| 8 | Spawn point | `spawn-point` |
| 9 | Sky dome | `sky-dome` |
| 9 | Sun | `sun` |
| 9 | Moon | `moon` |
| 9 | Stars | `stars` |
| 9 | Clouds | `clouds` |
| 9 | Night sky | `night-sky` |
| 10 | Light shadow | `light-shadow` |
| 10 | Warm cool light | `warm-cool-light` |
| 10 | Orbit camera | `orbit-camera` |
| 10 | Perspective | `perspective` |
| 10 | Day night | `day-night` |
| 10 | Spotlight | `spotlight` |
| 11 | Dhaal shield | `dhaal-shield` |
| 11 | Talwar sword | `talwar-sword` |
| 11 | Naala cannon | `naala-cannon` |
| 11 | Manjaniq catapult | `manjaniq-catapult` |
| 11 | Tareekhi tent | `tareekhi-tent` |
| 11 | Tareekhi jhanda | `tareekhi-jhanda` |
| 11 | Be-chehra sawar | `be-chehra-sawar` |
| 11 | Masjid | `masjid` |
| 11 | Gumbad dome | `gumbad-dome` |
| 11 | Minarat | `minarat` |
| 12 | Oont camel | `oont-camel` |
| 12 | Ret ka teela | `ret-ka-teela` |
| 12 | Oasis | `oasis` |
| 12 | Khaema | `khaema` |
| 12 | Karwaan | `karwaan` |
| 13 | Gear | `gear` |
| 13 | Pulley | `pulley` |
| 13 | Crank | `crank` |
| 13 | Piston | `piston` |
| 13 | Lever | `lever` |
| 13 | Engine parts | `engine-parts` |
| 13 | Mechanic hammer | `mechanic-hammer` |
| 13 | Chisel | `chisel` |
| 13 | Spanner | `spanner` |
| 13 | Wrench | `wrench` |
| 14 | Rocket | `rocket` |
| 14 | Satellite | `satellite` |
| 14 | Planets | `planets` |
| 14 | Chaand | `chaand` |
| 14 | Telescope | `telescope` |
| 15 | Machhli | `machhli` |
| 15 | Coral | `coral` |
| 15 | Submarine | `submarine` |
| 15 | Jaal net | `jaal-net` |
| 16 | Gaon tractor | `gaon-tractor` |
| 16 | Khet | `khet` |
| 16 | Windmill | `windmill` |
| 16 | Pakha fan | `pakha-fan` |
| 16 | Bail gaadi | `bail-gaadi` |
| 16 | Kuan | `kuan` |
| 17 | Traffic light | `traffic-light` |
| 17 | Fountain | `fountain` |
| 17 | Stadium | `stadium` |
| 17 | Ferris wheel | `ferris-wheel` |
| 17 | Flyover | `flyover` |
| 18 | Friendly robot | `friendly-robot` |
| 18 | Drone | `drone` |
| 18 | Friendly dragon | `friendly-dragon` |
| 19 | Tornado | `tornado` |
| 19 | Bijli lightning | `bijli-lightning` |
| 19 | Barf ka pahad | `barf-ka-pahad` |
| 19 | Jharna | `jharna` |
| 19 | Jungle | `jungle` |
| 20 | Volcano | `volcano` |
| 20 | Pani ka cycle | `pani-ka-cycle` |
| 20 | Glacier | `glacier` |
| 20 | Garmi summer | `garmi-summer` |
| 20 | Sardi winter | `sardi-winter` |
| 20 | Bahar spring | `bahar-spring` |
| 20 | Khizan autumn | `khizan-autumn` |
| 20 | Solar system | `solar-system` |
| 20 | Dam | `dam` |
| 20 | Solar panel | `solar-panel` |
| 20 | Wind turbine | `wind-turbine` |
| 21 | Charminar | `charminar` |
| 21 | Hyderabadi auto | `hyderabadi-auto` |
| 21 | Rickshaw | `rickshaw` |
| 21 | Chai dukaan | `chai-dukaan` |
| 22 | Dinosaur | `dinosaur` |
| 22 | Dinosaur anda | `dinosaur-anda` |
| 22 | Fossil | `fossil` |
| 23 | Crane | `crane` |
| 23 | Cement mixer | `cement-mixer` |
| 23 | Bulldozer | `bulldozer` |
| 23 | Scaffold | `scaffold` |
| 24 | Microscope | `microscope` |
| 24 | Test tube | `test-tube` |
| 24 | Beaker | `beaker` |
| 24 | Prism spectrum | `prism-spectrum` |
| 25 | Cricket bat ball | `cricket-bat-ball` |
| 25 | Football | `football` |
| 25 | Kabaddi akhada | `kabaddi-akhada` |
| 25 | Gilli danda | `gilli-danda` |
| 26 | Dukaan | `dukaan` |
| 26 | Thela | `thela` |
| 26 | Tarazu | `tarazu` |
| 26 | Bartan | `bartan` |
| 26 | Masala dani | `masala-dani` |
| 27 | Heera diamond | `heera-diamond` |
| 27 | Coal | `coal` |
| 27 | Salt crystals | `salt-crystals` |
| 28 | Topi wala dost | `topi-wala-dost` |
| 28 | Do choti wali bachi | `do-choti-wali-bachi` |
| 28 | Basta wala musafir | `basta-wala-musafir` |
| 28 | Khel ka saathi | `khel-ka-saathi` |
| 28 | Chhoti scientist | `chhoti-scientist` |
| 28 | Bagh ka maali | `bagh-ka-maali` |
| 28 | Patang wali bachi | `patang-wali-bachi` |
| 28 | Sitaron ka musafir | `sitaron-ka-musafir` |
| 28 | Kitab wali dost | `kitab-wali-dost` |
| 28 | Barish ka saathi | `barish-ka-saathi` |
| 29 | Lehrata oak | `lehrata-oak` |
| 29 | Sunehra oak | `sunehra-oak` |
| 29 | Khajoor palm | `khajoor-palm` |
| 29 | Pahari pine | `pahari-pine` |
| 29 | Mota baobab | `mota-baobab` |
| 29 | Gulabi bahar tree | `gulabi-bahar-tree` |
| 29 | Chhatri acacia | `chhatri-acacia` |
| 29 | Neela sabz willow | `neela-sabz-willow` |


### Detailed cartoon update
Curly/layered hair, inner ears, eyebrows, eyes with pupil highlights, cheeks and nose, collars, pockets, belts, shoe accents and mitten/finger details were added. Clothing/accessories distinguish each character. Breathing/sway and a squash/stretch jump supplement the wave/walk motions. The default gallery opens on the detailed cartoon collection; use ?category=1 for the original characters. Latest full-path test: 231 entries, 29 categories, max 19,678 scene triangles, no captured JS/WebGL errors at 390px. The owner reported the earlier live viewer working on the phone; the richer version still needs visual/performance review.


## Advanced procedural character module

The cartoon builder is organized into primitive/detail builders, a named bone hierarchy, smooth skin-weight generation, facial morph targets, generated toon materials, procedural motion and static-geometry packing. Each cartoon has 17 rig bones (root, spine, chest, neck, head, shoulders, elbows, hands, hips, knees and feet), seven THREE.SkinnedMesh surfaces for the torso/limbs, and 12 morph-enabled facial meshes for blink/open-mouth expressions. Hair and clothing details attach to the rig; they are not all individually skinned. Skinning uses smooth interpolated two-bone weights. No external rig, animation, texture or model files.

Three-tone lighting comes from a generated 3-pixel DataTexture ramp, with per-vertex color modulation. CONFIG.characterRim controls a subtle custom rim-light shader: enabled on desktop widths above 650px and omitted on smaller screens. No expensive outline pass or post-processing. Local static detail meshes are merged by material within rig nodes to reduce draw calls; bones, skinned surfaces and morph meshes remain separate.

Motion includes breathing, head turns, weight shift, blinking, waving, walking with bending knees/elbows, squash/stretch jumping, hand gestures, a clap-like sports gesture, dancing raincoat motion, and secondary hair/scarf sway. Each character combines a few motions, with a small themed stage. This is procedural animation, not motion capture or authored film-quality animation.

Latest 390px QA: 231 model/animation paths, 29 categories, maximum scene 19,678 triangles; cap character 18,554 triangles, 89 draw calls, about 61 frames per two-second browser sample at pixel ratio 1. Skinning returned finite changing vertex positions; all seven skinned meshes and 12 facial morph meshes were detected. No captured JavaScript/WebGL errors. Desktop rim shader also compiled without captured errors. These browser signals do not guarantee Redmi 8 performance or visual quality. The owner reported the earlier live viewer working, but this advanced version still needs real-device review.
