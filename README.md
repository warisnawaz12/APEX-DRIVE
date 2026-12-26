# APEX DRIVE

**Japanese open-world driving prototype · iOS and Android-first**

## Prototype 0.1 currently includes
- Procedurally generated 3D Japanese mountain road and landscape.
- Original placeholder sports coupe assembled from 3D primitives (not a licensed real-world car model).
- Touch steering, accelerator and brake controls; WASD / arrow-key controls for desktop testing.
- Speed and gear HUD, pause menu, camera-follow driving view.
- Corrected forward vehicle movement so throttle follows the car's facing direction.
- Quality toggle and mobile-responsive layout.
- Installable web-app manifest, square app icon and service-worker caching for offline use after the first successful online load.

## Run
Deploy this repository to a static HTTPS host. Open the site while online once so the browser can download and cache the Three.js engine, then use Add to Home Screen / Install app. After the cache is populated, the app shell and engine are available offline.

## Honest project status
This is an early playable prototype, not a finished Forza-scale game or a native App Store / Play Store release. The car and scenery are procedural placeholders. Detailed vehicle models, realistic suspension/tyre physics, collision deformation and dents, dust and dirt simulation, repair shop, car purchases, customization, mission progression, audio, persistent saves, expanded streaming world, device testing and native packaging remain future stages. A 60 FPS target cannot be guaranteed on every phone; quality settings and profiling are required.

## Controls
- Touch: hold left/right, GAS and BRAKE.
- Keyboard: WASD or arrow keys.
- Pause: top-right PAUSE button.
