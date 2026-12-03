# Twistbox

A 3D twisty-cube puzzle for phones and desktop browsers, with 2×2, 3×3 and 4×4 sizes.
Plain HTML + JavaScript with Three.js r128. No build step.

## Play
https://keeper575.github.io/twistbox/ (on Android Chrome: menu > "Add to Home screen" to install it; it then works offline)

## Files (`docs/`, served by GitHub Pages)
- `index.html` – the whole game (UI, 3D scene, controls, timer, solved check)
- `three.min.js` – Three.js r128, bundled so the game works offline
- `manifest.webmanifest`, `icons/` – lets Android "Add to Home screen" install it as an app
- `sw.js` – service worker that caches everything after the first visit (bump `VERSION` when you change a file)

## Controls
- Swipe across a face to turn that layer (the swipe direction decides which way it turns)
- Drag the empty background to rotate the view; pinch (or mouse wheel) to zoom
- Scramble, Undo, Center (reset view), Reset (solved cube). Timer starts on your first move after a scramble.
- Best time per size is kept on the device.

## Run it locally
Any static web server works, e.g. `cd docs && python3 -m http.server 8080`, then open http://localhost:8080.
Install as an app (offline) needs HTTPS or localhost, e.g. this repo already does that with GitHub Pages from `docs/`, then on Android Chrome use the menu > "Add to Home screen".

## Turning it into an Android APK later (Capacitor)
```
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init Twistbox com.example.twistbox --web-dir docs
npx cap add android
npx cap open android   # build the APK in Android Studio
```
All assets are local, so the app works without a network inside the APK.
