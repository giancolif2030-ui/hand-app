# Hand — AI interactive interface (project memory)

Browser app: control floating diagrams with your hands via webcam, and play "air strings" in music mode.
Ask a question (hold Space to speak, or T to type) and Claude Code (headless, Haiku) answers as a diagram
you can grab, throw and pinch-pull open into sub-diagrams.

## Stack
- Plain ES modules, no build step, no npm deps. Entry: `index.html` -> `public/main.js` (render loop, keys, mouse).
- Hand tracking: Google MediaPipe Hand Landmarker, vendored in `vendor/` (`vision_bundle.mjs`, `hand_landmarker.task`, `wasm/`), runs locally.
- Speech: Chrome Web Speech API (`public/voice.js`).
- Questions: `public/levels.js` POSTs to `/api/diagram`. The original backend (`server.mjs` + `./go`, port 4817,
  shells out to the `claude` CLI) is NOT in this repo — this repo is the static GitHub Pages version, so
  `/api/diagram` has no backend here. Built-in diagrams (D, W) and music mode work without it.

## Key modules (public/)
- Tracking & gestures: `tracking.js`, `gestures.js`, `holdring.js`, `swipe.js`, `clap.js`, `clapsound.js`, `clap-worklet.js`, `frame.js` (L-shape frame)
- Diagrams: `levels.js` (levels/back/forward, fetch), `diagram.js`, `demo.js` (D demo + W "How this works"), `reveal.js`, `flow.js`
- Look: `look.js`, `glass.js`, `glass.css`, `glass-tune.js`, `glasslinks.js`, `cursors.js`, `tags.js`, `sparks.js`, `style.css`
- Screen share / live panes: `panel.js`, `live.js`, `livejson.js`
- Music: `music.js`, `musicdraw.js`, `musiclook.js`, `musicbus.js`, `pluck.js`, `phrase.js`, `voices.js`, `metal.js`, `sound.js`

## Main gestures
Pinch pane = grab/throw · two hands pinch & pull apart = open pane · two pinches pushed together/apart = back/forward ·
open-hand swipe = clear · clap = toggle music mode · two L shapes = show armed window (Shift+S).
Music: pull two pinches apart = new string (length = pitch), fingertip across = pluck.

## Keys (short)
Space speak · T type · D demo · W how-it-works · C clear · B/F back/forward · K music · 1–7/V voices · P harp ·
R reveal · U look · G blur · H skeletons · I explain · L legend · M mute. Full table in README.md.
