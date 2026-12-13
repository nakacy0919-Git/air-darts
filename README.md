# AIR DARTS — Motion Arena

iPad / PC browser-based virtual darts with camera hand tracking or touch/mouse controls. No build step, application server, account or database.

## Play

- Open the HTTPS published page in Safari or Chrome. Touch mode is available immediately.
- Camera mode: fix the iPad on a stable stand, allow camera access, keep your whole hand visible, and calibrate the center while holding your hand where you want to aim at the bull. Pinch thumb and index finger, move the hand lightly forward and release the pinch. The game estimates aim and power from hand position, movement and apparent palm size. Never throw the device or a real object.
- Touch mode: press and drag on the board, then release.
- Practice: nine darts, local best score.
- 301: one or two players, three darts per turn, straight-out (exactly zero wins; a bust restores the turn-start score).
- Sound can be disabled.

## GitHub Pages

In repository Settings → Pages, choose Deploy from a branch, main, / (root), then Save. Once GitHub reports deployment success, the expected URL is https://nakacy0919-git.github.io/air-darts/

## Technology and privacy

Canvas 2D renders the sisal board, metal darts and effects. MediaPipe Tasks Vision Hand Landmarker uses 21 landmarks, a pinch/release state machine, smoothing and approximate motion estimation. It uses a version-pinned jsDelivr library and a Google-hosted model, so the first camera initialization requires network access. No camera video is uploaded by the application. Camera tracks are stopped when the user stops the camera or leaves/hides the page. Touch mode does not require the ML model. Personal best is stored locally in the browser.

## Validation and limitations

JavaScript syntax checked, and scoring checked for all 20 single, triple and double sectors plus bull, outer bull and miss. Real-device Safari camera compatibility, gesture thresholds and latency still need practical testing. The camera is monocular; it estimates virtual aim and power rather than measuring a true 3D projectile. Two-player mode is local, not online.

MediaPipe docs: https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker/web_js
