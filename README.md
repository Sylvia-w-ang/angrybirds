# Angry Birds Game

An angry birds game you play with your hand. A webcam tracks your hand and fingers, and your gestures fire angry birds at towers of wood, stone and glass to knock out the minion pigs hiding in them.

Everything is in one file, `index.html`. It runs in the browser, with no install or build step.

## How to play

1. Hold one hand up in front of the camera.
2. **Pinch** your thumb and index finger together to grab the angry bird.
3. Keep pinching and **pull your hand back** to aim. A dotted line shows where the angry bird will fly.
4. **Open your fingers** to launch.

On screen, a ring follows your fingertips and turns orange while you're pinching. A small camera preview in the top-left corner shows the hand the tracker sees. When a level ends, pinch again (or click) to continue.

There's no camera? Choose **Play with mouse** on the start screen: drag the angry bird back from the slingshot and let go.

### Scoring

| What | Points |
| --- | --- |
| Minion pig knocked out | 5,000 |
| Stone block broken | 800 |
| Wood or glass block broken | 500 |
| Each angry bird left unused when you clear a level | 10,000 |

Blocks crack as they take hits and break when they've taken enough. Glass breaks easily, wood takes a few hits, and stone is tough. **Restart** replays the current level and puts your score back to what it was when the level started.

## Levels

| # | Name | Angry Birds | Targets |
| --- | --- | --- | --- |
| 1 | Wooden frame | 3 | 3 |
| 2 | Glass tower | 4 | 5 |
| 3 | Pyramid | 5 | 6 |
| 4 | Stone wall | 5 | 5 |
| 5 | Cliff fort | 4 | 5 |
| 6 | Twin towers | 4 | 6 |
| 7 | Glass house | 5 | 7 |
| 8 | Stone bunker | 5 | 5 |
| 9 | Hilltop skyline | 6 | 7 |
| 10 | Grand castle | 6 | 8 |

Some levels have raised dirt hills, which can't be destroyed. After level 10 you can play again from the start.

## Running it

Browsers often block the camera for a page opened straight from disk, so serve the folder locally:

```bash
git clone https://github.com/Sylvia-w-ang/angrybirds.git
```

```bash
cd angrybirds
```

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in Chrome or Edge, click **Start with camera**, and allow camera access. You need an internet connection the first time, because the page loads its libraries and the hand-tracking model from the web.

Any `https://` host works too, for example GitHub Pages (Settings → Pages → deploy from the `main` branch).

## How it works

- **Hand tracking:** [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) runs in the browser and finds 21 points on your hand in each video frame. Nothing is uploaded; the video stays on your computer.
- **Pinch detection:** the game measures the distance between your thumb tip and index tip, divided by the size of your hand, so it works near or far from the camera. Two thresholds (one to grab, a looser one to release) stop the angry bird from slipping out mid-aim.
- **Aiming:** while you pinch, your hand's movement from where the pinch started moves the angry bird in the slingshot. The image is mirrored, so moving your hand left moves the bird left.
- **Physics:** [Matter.js](https://brm.io/matter-js/) handles gravity, collisions and stacking. Damage comes from how hard two things hit each other and how heavy they are.
- **Drawing:** everything is drawn on an HTML canvas; there are no image files.

## Tuning

These settings are near the top of the code in `index.html`:

| Setting | Default | What it does |
| --- | --- | --- |
| `PINCH_ON` | `0.33` | How tight a pinch must be to grab. Raise it if grabbing is hard. |
| `PINCH_OFF` | `0.5` | How far your fingers must open to launch. Lower it to launch sooner. |
| `HAND_GAIN` | `1.6` | How far the angry bird moves per bit of hand movement. Raise it for smaller gestures. |
| `MAX_PULL` | `150` | How far back the slingshot stretches. |
| `POWER` | `0.21` | Launch strength. |

Levels are defined in the `LEVELS` list. Each one is a short `build()` function that uses `frameAt()` (two posts and a beam), `addBlock()`, `addTarget()` and `addLedge()`.

## Troubleshooting

- **"Could not start the camera":** open the page from `http://localhost` or `https://`, not by double-clicking the file, and allow camera access in the browser's address bar.
- **The bird won't grab:** keep your whole hand in view with good lighting, and pinch firmly. If it still struggles, raise `PINCH_ON`.
- **It launches too early:** lower `PINCH_OFF`, or hold the pinch more firmly while you pull back.
- **Slow or laggy tracking:** close other tabs that use the camera. The game switches to the CPU automatically if the graphics card can't be used.
