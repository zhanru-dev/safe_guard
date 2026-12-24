# Safe Guard

**A web app that detects falls from body movement**, using a webcam or recorded clips. It was my final-year project for BSc Computer Science at Goldsmiths, University of London.

> **Live demo:** [fall-detection-frontend.onrender.com](https://fall-detection-frontend.onrender.com/). No sign-in and no camera needed: see [Try it](#try-it).

![The Live Monitor page: a skeleton drawn from a recorded clip, the prediction "Fall", and a timeline that turns from green to red](artifacts/figures/report_current/ui_monitor_replay.png)

**In short:**

- **Frontend:** React and TypeScript, with live pose tracking in the browser.
- **Backend:** a FastAPI service that runs the model and stores events.
- **Machine learning:** a PyTorch model trained and compared on public fall datasets.

## Try it

1. Open the [Live Monitor](https://fall-detection-frontend.onrender.com/monitor).
2. Choose **Replay Mode**, and pick a clip. `corridor_back_1.mp4` shows a fall; `corridor_walk_1.mp4` shows normal walking.
3. Choose **Play Replay**. Watch the prediction and the timeline change as the clip plays.

To use your own webcam, choose **Realtime Mode** instead.

## What it does

| Page             | What you can do                                                      |
| ---------------- | -------------------------------------------------------------------- |
| **Live Monitor** | Run detection on a webcam or a recorded clip, and see each result    |
| **Events**       | Look through past events, review them, and replay the saved skeleton |
| **Dashboard**    | See whether monitoring is on and how fast the backend answers        |
| **Settings**     | Change the detection and notification settings                       |

## How it works

```mermaid
flowchart LR
  video["Webcam or clip"] --> pose["MediaPipe Pose<br/>in the browser"]
  pose -->|"body points over time"| api["FastAPI backend"]
  api --> model["PyTorch model (TCN)<br/>probability of a fall"]
  model --> rules["Alert rules"]
  rules -->|"normal, uncertain or fall"| ui["React interface"]
  rules --> db[("SQLite or MySQL<br/>event history")]
```

- **The browser finds the pose.** Detection uses body points (a skeleton), not the picture itself.
- **The model reads movement over time.** Each prediction uses a window of 48 frames, about two seconds.
- **One high score is not enough.** Scores are smoothed, and at least 2 of the last 3 must be high before the app reports a fall. A 30-second pause then stops repeated alerts. This reduces false alarms.

## Results

I compared two kinds of model, a TCN (temporal convolutional network) and CTR-GCN (a graph network for skeletons), each trained with five random seeds. The app uses the TCN.

On the 24 demo clips, with the settings chosen in May 2026:

|                   | Reported as a fall | Not reported |
| ----------------- | ------------------ | ------------ |
| **12 falls**      | 12                 | 0            |
| **12 non-falls**  | 2                  | 10           |

**Read these numbers with care.** The set is small, and I also used these clips to choose the final model, so this is not an independent test. Results on new people and rooms may be worse.

## Run it locally

You need Python 3.10 or later, and Node.js 22.

```bash
make bootstrap-dev     # installs everything, then starts the backend and frontend
```

Open <http://localhost:3000>. To stop, run `make stop-dev`.

- **On Windows:** `.\ops\scripts\dev.ps1 bootstrap`
- **With MySQL, in Docker:** `docker compose up`

**Tests:**

```bash
bash ops/scripts/run_canonical_tests.sh torch-free   # core Python tests, as in CI
bash ops/scripts/run_canonical_tests.sh frontend     # frontend tests
```

There are more than 200 Python tests for the API, the data pipeline and the alert rules. GitHub Actions runs a core set of them, with the frontend checks, on each push.

## Project layout

```text
applications/frontend   React interface
applications/backend    FastAPI service: routes, detection logic, storage
ml                      training, evaluation and calibration
qa/tests                Python tests
ops                     scripts, settings, and the deployed model and clips
```

The [backend README](applications/backend/README.md) describes the API.

## Limits

- **This is a prototype, not a medical or safety product.** It has not been tested in real care settings.
- Text messages and phone calls are not supported.
- The training datasets are not included. They are public research datasets (CAUCAFall, LE2i, URFD) and MUVIM, which has restricted access.
