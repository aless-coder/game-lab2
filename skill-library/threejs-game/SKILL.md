\---

name: threejs-game

description: Three.js browser game rules. Performance on weak PCs, chunk loading, render distance, full keyboard capture.

\---



\# Three.js Game



Single HTML file, Three.js from CDN with importmap, no build step. Must run by opening the file or a local server.



\## Keyboard: the game owns the keys

\- Default controls: WASD move, mouse look with Pointer Lock, Ctrl crouch, Shift sprint, Space jump. Crouch is Ctrl, never C.

\- On start click: request fullscreen, then lock the keyboard so browser shortcuts do not fire:

&#x20; await document.documentElement.requestFullscreen();

&#x20; await navigator.keyboard.lock(\['ControlLeft','KeyW','KeyS','KeyN','KeyT','Tab']);

\- Also preventDefault on keydown for Ctrl combos as backup, and disable the context menu.

\- Handle combined keys correctly: crouch plus strafe, sprint plus jump. Track pressed keys in a Set, never single-key checks.

\- If keyboard lock is unavailable, warn the player in the menu.



\## Performance on a weak PC

\- Renderer: antialias on, pixel ratio min(devicePixelRatio, 1.5), powerPreference high-performance.

\- Adaptive quality: measure FPS, if below 45 for 3 seconds step down pixel ratio, then shadow size, then effects. Step back up if FPS is high.

\- Reuse geometries, materials and vectors. No allocations inside the render loop.

\- Repeated objects (trees, rocks, crates, grass) use InstancedMesh, never individual meshes.

\- Merge static geometry where possible. Keep draw calls under 200.



\## Chunk world with render distance

\- Divide the world into chunks (16x16 units). Load chunks within render distance of the player, unload beyond it plus one chunk margin.

\- Generate chunk content procedurally from a seed so unloaded chunks rebuild identically.

\- Fog ends at render distance so chunk pop-in is hidden.

\- LOD: far chunks use simplified objects, no small props, no shadows cast.

\- Shadow camera is small (40 units) and follows the player. Only near objects cast shadows.

\- Render distance is a setting in the menu: Low, Medium, High.



\## Structure

Separate sections: config, input, world/chunks, player, enemies, UI, main loop with fixed timestep for physics and delta time for movement.

Collision: simple AABB or capsule against boxes and ground height. Player must never fall through the world.



\## Verify

Zero console errors. Test: fullscreen keyboard lock works, Ctrl+S does not open save dialog, crouch plus strafe works, FPS stable while walking across chunk borders, screenshots taken and checked.

