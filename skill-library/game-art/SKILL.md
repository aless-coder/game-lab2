\---

name: game-art

description: Art direction for games. How to make a game look beautiful and realistic-looking on a weak PC.

\---



\# Game Art



"Realistic" and "beautiful" are not instructions. Translate them into concrete choices before writing code.



\## Art direction first

Before coding, write a short art spec and follow it:

\- Visual reference: name a game or film whose look we imitate

\- Palette: 4-6 colors maximum, reused everywhere

\- Lighting: time of day, sun angle, fog color and distance

\- Materials: what surfaces exist and how worn they are

\- Scale: human 1.8m, doors 2.1m, realistic proportions, nothing cartoon unless asked



\## Target: stylized realism, weak PC

True photorealism is impossible here. Aim for stylized realism: believable light, materials and proportions, simple geometry.

\- One directional light with shadows (1024 map max) plus hemisphere light. No many dynamic lights.

\- Fake what is expensive: gradient sky, fog for depth, dark gradient at wall bases instead of real ambient occlusion.

\- Cap pixel ratio at 1.5. Adaptive quality: if FPS drops, reduce shadows and effects automatically.

\- Textures: generate them procedurally on canvas (noise, stains, cracks, wood grain). Never flat solid colors on large surfaces.

\- Reuse geometries and materials. Instance repeated objects like trees, rocks, crates.



\## Composition rules

\- No empty flat ground: scatter props, paths, grass patches, debris. Density sells realism more than polygon count.

\- Bevel or trim edges where possible; perfectly sharp boxes look fake.

\- Player, enemies and interactables must stand out from the background by color or light.

\- Sky is half the screen: gradient, sun glow, clouds or stars, never a flat color.

\- Post effects only if cheap: vignette and slight color grading via CSS or a single shader pass. No heavy bloom on weak PCs.



\## Assets

\- Prefer procedural models built from primitives with good materials over bad downloaded models.

\- If downloading free assets, use only clear-license sources (Kenney, Poly Pizza, Quaternius) and list what was used.

\- Every downloaded model must match the palette and scale, or be recolored until it does.



\## Self-check with screenshots

Look at your own screenshot and ask: is the light believable, is anything flat or empty, can I tell player from background, does it match the reference? Fix and screenshot again.

