# 3D Duniya

213 low-poly, code-built 3D entries across 27 collections. Roman Urdu + English learning gallery, with one selected scene rendered at a time.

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

The only runtime dependency is the local three.min.js: vendored Three.js r128 with its MIT license included. Keep this file next to index.html. There is no runtime CDN dependency. Total source is approximately 660 KB before transfer compression.

## Controls and learning

Phone: select a category and item, drag to rotate, pinch to zoom. Desktop: drag and mouse wheel. Previous/next, reset, animation pause and automatic orbit controls are included. Model = shakal; texture = jild/rang; animation = harkat. Colored materials replace image textures.

## Lightweight design and testing

One selected scene only; old geometry disposed; low-poly primitives; pixel ratio capped at 1.5; animation throttled to about 30 FPS. Shadows are limited to the lighting demo. No post-processing.

Browser QA at 390px tested all 213 selection and animation paths, no captured JavaScript or WebGL errors, no horizontal overflow, and synthetic touch drag/pinch camera changes. Largest tested scene: 824 triangles including the platform. This is not a physical Redmi 8 benchmark. Automated screenshots masked the WebGL canvas, so the actual visual appearance still needs owner review on a real device.

History models are generic educational objects. The faceless rider does not represent any sacred historical personality. No sacred personalities are depicted.
