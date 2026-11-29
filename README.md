# 3D Duniya — advanced procedural collection

Live: https://mohdsohailbaig786-lab.github.io/3d-duniya/?v=advanced-231-r1

## Collection
231 individually selectable models in 29 collections. Only the selected scene is built and rendered. Earlier basic builders and hidden basic categories have been removed, rather than retained as duplicates or a pending archive.

## Reuse in another website
Each model has a stable readable ID. `?model=topi-wala-dost&embed=1` opens a minimal viewer. Use the model links below, or copy the iframe code shown in the gallery. `?category=1` opens a numbered collection. Keep the local three.min.js beside index.html. Add or change `&v=your-version` after an update to bypass stale HTML caches.

```html
<iframe src="https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=topi-wala-dost&amp;embed=1&amp;v=advanced-231-r1" title="3D Duniya model" width="100%" height="480" style="border:0;border-radius:18px" loading="lazy"></iframe>
```

## Editing and deployment
Edit CONFIG near the top of index.html for labels, colors, categories and HIGH_FX. All geometry, animation, generated textures and shaders are in index.html; there are no downloaded model files, image assets, fonts or runtime CDN requests. three.min.js is the local Three.js r128 library (MIT; retain its license notice). GitHub Pages serves the main branch root.

## Rendering and animation
HIGH_FX defaults ON and has a visible OFF button. ACES Filmic tone mapping, soft shadow maps, generated environment reflections and hybrid toon/PBR materials are used where applicable. Screen-space grading includes vignette, threshold bloom for emissive showcase scenes, depth-aware contact occlusion and selected depth-of-field. Contact occlusion is a cheap approximation, not full SSAO; radial shafts are stylized, not volumetric path tracing. Depth-dependent features require depth-texture support and the UI reports when unavailable. Water has shader waves/caustic-style bands and physical shading, not true screen-space refraction. Procedural sky, foliage wind and flame distortion are shader driven. Instanced GPU particles are used for several rain/snow/star/ember effects; other geometry effects use transforms or morphs.

Cartoons use skinned surfaces, bone hierarchy, facial morphs, idle/wave/walk blending, gaze and procedural foot placement. Trees have wind rigs; joints/pivots/skinning are used where useful in animals, mechanisms and vehicles. City, caravan and field showcase scenes include day/night lighting. Not every technique applies to every object.

## Performance and verification
One selected scene, pixel ratio capped at 1.5, approximately 30fps render target, background-tab pause. HIGH_FX is never automatically disabled on a small screen. OFF removes the premium rendering pass. Latest software QA covered 231 item builders at 390px with High FX ON and OFF, no captured JS/shader errors or GL errors, no horizontal overflow, and simulated touch drag/pinch camera changes. Peak tested scene: 36,768 triangles. Software results are not a physical Redmi 8 benchmark. Some automation screenshots have shown a black canvas despite render counters; actual appearance/performance must be reviewed on the owner’s device.

## Model directory
Replace the iframe src above with any model link plus `&embed=1`.

### 1. Cartoon kirdar / Animated characters

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=1)

- [Topi wala dost](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=topi-wala-dost) — `topi-wala-dost`
- [Do choti wali bachi](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=do-choti-wali-bachi) — `do-choti-wali-bachi`
- [Basta wala musafir](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=basta-wala-musafir) — `basta-wala-musafir`
- [Khel ka saathi](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=khel-ka-saathi) — `khel-ka-saathi`
- [Chhoti scientist](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=chhoti-scientist) — `chhoti-scientist`
- [Bagh ka maali](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bagh-ka-maali) — `bagh-ka-maali`
- [Patang wali bachi](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=patang-wali-bachi) — `patang-wali-bachi`
- [Sitaron ka musafir](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=sitaron-ka-musafir) — `sitaron-ka-musafir`
- [Kitab wali dost](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=kitab-wali-dost) — `kitab-wali-dost`
- [Barish ka saathi](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=barish-ka-saathi) — `barish-ka-saathi`

### 2. Rangeen darakht / Stylized trees

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=2)

- [Lehrata oak](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=lehrata-oak) — `lehrata-oak`
- [Sunehra oak](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=sunehra-oak) — `sunehra-oak`
- [Khajoor palm](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=khajoor-palm) — `khajoor-palm`
- [Pahari pine](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=pahari-pine) — `pahari-pine`
- [Mota baobab](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=mota-baobab) — `mota-baobab`
- [Gulabi bahar tree](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gulabi-bahar-tree) — `gulabi-bahar-tree`
- [Chhatri acacia](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=chhatri-acacia) — `chhatri-acacia`
- [Neela sabz willow](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=neela-sabz-willow) — `neela-sabz-willow`

### 3. Zameen / Terrain & nature

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=3)

- [Ground](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=ground) — `ground`
- [Grass](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=grass) — `grass`
- [Mountain](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=mountain) — `mountain`
- [Path](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=path) — `path`
- [Big tree](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=big-tree) — `big-tree`
- [Palm tree](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=palm-tree) — `palm-tree`
- [Pine tree](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=pine-tree) — `pine-tree`
- [Bush](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bush) — `bush`
- [Flower](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=flower) — `flower`
- [River](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=river) — `river`
- [Lake](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=lake) — `lake`
- [Rock](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=rock) — `rock`
- [Cave](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cave) — `cave`
- [Cactus](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cactus) — `cactus`
- [Mushroom](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=mushroom) — `mushroom`
- [Waterfall](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=waterfall) — `waterfall`
- [Log](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=log) — `log`
- [Snow hill](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=snow-hill) — `snow-hill`

### 4. Kirdar / Characters

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=4)

- [Player hero](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=player-hero) — `player-hero`
- [NPC dost](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=npc-dost) — `npc-dost`
- [Enemy guard](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=enemy-guard) — `enemy-guard`
- [Horse](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=horse) — `horse`
- [Dog](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=dog) — `dog`
- [Goat](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=goat) — `goat`
- [Bird](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bird) — `bird`
- [Fish](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=fish) — `fish`
- [Snake](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=snake) — `snake`
- [Cat](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cat) — `cat`
- [Cow](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cow) — `cow`
- [Rabbit](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=rabbit) — `rabbit`
- [Robot](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=robot) — `robot`
- [Wizard](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=wizard) — `wizard`
- [Skeleton](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=skeleton) — `skeleton`
- [Soldier](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=soldier) — `soldier`
- [Butterfly](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=butterfly) — `butterfly`

### 5. Imaratein / Buildings

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=5)

- [House](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=house) — `house`
- [Wall](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=wall) — `wall`
- [Door](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=door) — `door`
- [Window](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=window) — `window`
- [Stairs](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=stairs) — `stairs`
- [Roof](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=roof) — `roof`
- [Tower](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=tower) — `tower`
- [Bridge](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bridge) — `bridge`
- [Tent camp](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=tent-camp) — `tent-camp`
- [Fence](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=fence) — `fence`
- [Gate](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gate) — `gate`
- [Watchtower](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=watchtower) — `watchtower`
- [Well](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=well) — `well`
- [Arch](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=arch) — `arch`

### 6. Sawari / Vehicles

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=6)

- [Car jeep](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=car-jeep) — `car-jeep`
- [Bike](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bike) — `bike`
- [Boat](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=boat) — `boat`
- [Helicopter](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=helicopter) — `helicopter`
- [Train](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=train) — `train`
- [Cart](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cart) — `cart`
- [Truck](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=truck) — `truck`
- [Bus](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bus) — `bus`
- [Tractor](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=tractor) — `tractor`
- [Sailboat](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=sailboat) — `sailboat`

### 7. Samaan / Props

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=7)

- [Box](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=box) — `box`
- [Barrel](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=barrel) — `barrel`
- [Crate](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=crate) — `crate`
- [Table](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=table) — `table`
- [Chair](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=chair) — `chair`
- [Bed](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bed) — `bed`
- [Cupboard](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cupboard) — `cupboard`
- [Lantern](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=lantern) — `lantern`
- [Lamp](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=lamp) — `lamp`
- [Pot](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=pot) — `pot`
- [Food bread](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=food-bread) — `food-bread`
- [Flag](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=flag) — `flag`
- [Chest](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=chest) — `chest`
- [Bench](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bench) — `bench`
- [Books](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=books) — `books`
- [Bottle](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bottle) — `bottle`
- [Bucket](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bucket) — `bucket`
- [Camp kettle](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=camp-kettle) — `camp-kettle`
- [Signpost](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=signpost) — `signpost`
- [Basket](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=basket) — `basket`
- [Apple](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=apple) — `apple`

### 8. Hathyar / Weapons & items

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=8)

- [Gun](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gun) — `gun`
- [Sword](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=sword) — `sword`
- [Bow arrow](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bow-arrow) — `bow-arrow`
- [Shield](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=shield) — `shield`
- [Bomb](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bomb) — `bomb`
- [Health pack](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=health-pack) — `health-pack`
- [Coins](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=coins) — `coins`
- [Axe](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=axe) — `axe`
- [Spear](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=spear) — `spear`
- [Hammer](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=hammer) — `hammer`
- [Key](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=key) — `key`
- [Gem](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gem) — `gem`
- [Potion](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=potion) — `potion`
- [Helmet](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=helmet) — `helmet`
- [Treasure bag](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=treasure-bag) — `treasure-bag`
- [Torch](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=torch) — `torch`

### 9. Asraat / Effects

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=9)

- [Fire](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=fire) — `fire`
- [Smoke](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=smoke) — `smoke`
- [Rain](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=rain) — `rain`
- [Particles](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=particles) — `particles`
- [Snow](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=snow) — `snow`
- [Spark](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=spark) — `spark`
- [Magic ring](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=magic-ring) — `magic-ring`
- [Explosion](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=explosion) — `explosion`
- [Water ripple](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=water-ripple) — `water-ripple`

### 10. Taareekh / History

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=10)

- [Dhaal shield](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=dhaal-shield) — `dhaal-shield`
- [Talwar sword](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=talwar-sword) — `talwar-sword`
- [Naala cannon](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=naala-cannon) — `naala-cannon`
- [Manjaniq catapult](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=manjaniq-catapult) — `manjaniq-catapult`
- [Tareekhi tent](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=tareekhi-tent) — `tareekhi-tent`
- [Tareekhi jhanda](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=tareekhi-jhanda) — `tareekhi-jhanda`
- [Be-chehra sawar](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=be-chehra-sawar) — `be-chehra-sawar`
- [Masjid](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=masjid) — `masjid`
- [Gumbad dome](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gumbad-dome) — `gumbad-dome`
- [Minarat](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=minarat) — `minarat`

### 11. Registan / Desert

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=11)

- [Oont camel](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=oont-camel) — `oont-camel`
- [Ret ka teela](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=ret-ka-teela) — `ret-ka-teela`
- [Oasis](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=oasis) — `oasis`
- [Khaema](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=khaema) — `khaema`
- [Karwaan](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=karwaan) — `karwaan`

### 12. Machine / Mechanical

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=12)

- [Gear](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gear) — `gear`
- [Pulley](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=pulley) — `pulley`
- [Crank](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=crank) — `crank`
- [Piston](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=piston) — `piston`
- [Lever](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=lever) — `lever`
- [Engine parts](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=engine-parts) — `engine-parts`
- [Mechanic hammer](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=mechanic-hammer) — `mechanic-hammer`
- [Chisel](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=chisel) — `chisel`
- [Spanner](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=spanner) — `spanner`
- [Wrench](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=wrench) — `wrench`

### 13. Khala / Space

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=13)

- [Rocket](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=rocket) — `rocket`
- [Satellite](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=satellite) — `satellite`
- [Planets](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=planets) — `planets`
- [Chaand](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=chaand) — `chaand`
- [Telescope](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=telescope) — `telescope`

### 14. Samandar / Underwater

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=14)

- [Machhli](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=machhli) — `machhli`
- [Coral](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=coral) — `coral`
- [Submarine](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=submarine) — `submarine`
- [Jaal net](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=jaal-net) — `jaal-net`

### 15. Gaon / Farm & village

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=15)

- [Gaon tractor](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gaon-tractor) — `gaon-tractor`
- [Khet](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=khet) — `khet`
- [Windmill](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=windmill) — `windmill`
- [Pakha fan](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=pakha-fan) — `pakha-fan`
- [Bail gaadi](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bail-gaadi) — `bail-gaadi`
- [Kuan](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=kuan) — `kuan`

### 16. Sheher / City

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=16)

- [Traffic light](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=traffic-light) — `traffic-light`
- [Fountain](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=fountain) — `fountain`
- [Stadium](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=stadium) — `stadium`
- [Ferris wheel](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=ferris-wheel) — `ferris-wheel`
- [Flyover](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=flyover) — `flyover`

### 17. Robot aur khayal / Fantasy

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=17)

- [Friendly robot](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=friendly-robot) — `friendly-robot`
- [Drone](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=drone) — `drone`
- [Friendly dragon](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=friendly-dragon) — `friendly-dragon`

### 18. Mausam / Nature & weather

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=18)

- [Tornado](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=tornado) — `tornado`
- [Bijli lightning](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bijli-lightning) — `bijli-lightning`
- [Barf ka pahad](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=barf-ka-pahad) — `barf-ka-pahad`
- [Jharna](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=jharna) — `jharna`
- [Jungle](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=jungle) — `jungle`

### 19. Jughrafiya / Geography

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=19)

- [Volcano](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=volcano) — `volcano`
- [Pani ka cycle](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=pani-ka-cycle) — `pani-ka-cycle`
- [Glacier](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=glacier) — `glacier`
- [Garmi summer](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=garmi-summer) — `garmi-summer`
- [Sardi winter](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=sardi-winter) — `sardi-winter`
- [Bahar spring](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bahar-spring) — `bahar-spring`
- [Khizan autumn](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=khizan-autumn) — `khizan-autumn`
- [Solar system](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=solar-system) — `solar-system`
- [Dam](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=dam) — `dam`
- [Solar panel](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=solar-panel) — `solar-panel`
- [Wind turbine](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=wind-turbine) — `wind-turbine`

### 20. Hyderabad / Local

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=20)

- [Charminar](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=charminar) — `charminar`
- [Hyderabadi auto](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=hyderabadi-auto) — `hyderabadi-auto`
- [Rickshaw](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=rickshaw) — `rickshaw`
- [Chai dukaan](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=chai-dukaan) — `chai-dukaan`

### 21. Qadeem duniya / Prehistoric

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=21)

- [Dinosaur](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=dinosaur) — `dinosaur`
- [Dinosaur anda](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=dinosaur-anda) — `dinosaur-anda`
- [Fossil](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=fossil) — `fossil`

### 22. Tameer / Construction

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=22)

- [Crane](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=crane) — `crane`
- [Cement mixer](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cement-mixer) — `cement-mixer`
- [Bulldozer](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bulldozer) — `bulldozer`
- [Scaffold](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=scaffold) — `scaffold`

### 23. Tajurba gah / Science lab

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=23)

- [Microscope](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=microscope) — `microscope`
- [Test tube](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=test-tube) — `test-tube`
- [Beaker](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=beaker) — `beaker`
- [Prism spectrum](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=prism-spectrum) — `prism-spectrum`

### 24. Khel / Sports

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=24)

- [Cricket bat ball](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=cricket-bat-ball) — `cricket-bat-ball`
- [Football](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=football) — `football`
- [Kabaddi akhada](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=kabaddi-akhada) — `kabaddi-akhada`
- [Gilli danda](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=gilli-danda) — `gilli-danda`

### 25. Bazaar / Market

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=25)

- [Dukaan](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=dukaan) — `dukaan`
- [Thela](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=thela) — `thela`
- [Tarazu](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=tarazu) — `tarazu`
- [Bartan](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=bartan) — `bartan`
- [Masala dani](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=masala-dani) — `masala-dani`

### 26. Pathar / Minerals

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=26)

- [Heera diamond](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=heera-diamond) — `heera-diamond`
- [Coal](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=coal) — `coal`
- [Salt crystals](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=salt-crystals) — `salt-crystals`

### 27. Madadgar / Invisible helpers

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=27)

- [Collision box](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=collision-box) — `collision-box`
- [Invisible wall](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=invisible-wall) — `invisible-wall`
- [Trigger zone](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=trigger-zone) — `trigger-zone`
- [Navigation path](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=navigation-path) — `navigation-path`
- [Spawn point](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=spawn-point) — `spawn-point`

### 28. Aasman / Sky

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=28)

- [Sky dome](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=sky-dome) — `sky-dome`
- [Sun](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=sun) — `sun`
- [Moon](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=moon) — `moon`
- [Stars](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=stars) — `stars`
- [Clouds](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=clouds) — `clouds`
- [Night sky](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=night-sky) — `night-sky`

### 29. Nazar aur roshni / Camera & lighting

[Open collection](https://mohdsohailbaig786-lab.github.io/3d-duniya/?category=29)

- [Light shadow](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=light-shadow) — `light-shadow`
- [Warm cool light](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=warm-cool-light) — `warm-cool-light`
- [Orbit camera](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=orbit-camera) — `orbit-camera`
- [Perspective](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=perspective) — `perspective`
- [Day night](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=day-night) — `day-night`
- [Spotlight](https://mohdsohailbaig786-lab.github.io/3d-duniya/?model=spotlight) — `spotlight`
