# SveaFlow: presentation for Aeronautics Hackathon 2026

A single HTML slide deck, about 7 minutes, with room for a live walkthrough of SveaFlow in a separate window.

## Editing it

Read [AGENTS.md](AGENTS.md) first (it is written for people and AI assistants), and log every change in [CHANGELOG.md](CHANGELOG.md).

## Open it

Open `index.html` in Chrome or Edge. Full screen with `F`.

## Structure

One headline per slide states the point; read in order, the headlines tell the whole argument. Explanations and timing are in the speaker notes (`N`), not on the slides.

| # | Headline | Notes timing |
|---|---|---|
| 1 | Shape the factory together, and understand every change before it’s built. | about 30 s |
| 2 | A factory layout is never finished, and every change ripples into safety, flow and output. (four costs) | about 45 s |
| 3 | AI gives everyone at the table direct access to the factory’s single source of truth. (data, rules, AI, people) | about 40 s |
| 4 | Let's run a layout meeting, live. (screenshot; then the demo in the SveaFlow window) | about 15 s + 4 min |
| 5 | Everyone tests their ideas live in the meeting, while the layout can still change. (compare, measure, assess) | about 30 s |
| 6 | Nothing to install: the whole tool runs in a browser. (tech stack cards, offline line) | about 20 s |
| 7 | You can compare layouts today, before anyone simulates them. | about 40 s |
| 8 | Let us test it in one of your layout meetings. | end |
| B1 | The AI never produces a number, and people see every result before they decide. (if asked: What if the AI gets it wrong?) | if asked |
| B2 | The checks run offline, and the AI can run on a model Saab hosts itself. (if asked: Can Saab’s data stay inside Saab?) | if asked |
| B3 | The model reads from Saab’s systems and is where the team decides the layout. (if asked: Aren’t you building a second source of truth next to CAD and PLM?) | if asked |
| B4 | Simulation tests a chosen layout. SveaFlow is where the team chooses it. (if asked: Why not use the simulation tools you already have?) | if asked |
| B5 | The voices were scripted. Every command and every number ran live. (if asked: The demo was scripted. What is real?) | if asked |
| B6 | Heavy CAD is converted once, in advance: a 271 MB model became 3.3 MB. (if asked: Does it scale to heavy CAD and a whole factory?) | if asked |

The previous version of the deck is kept as `v1.html`.

## Speaker version and PDFs

- `speaker.html`: every slide from `index.html`, framed, with proposed talking points below. The slides are the live deck (`index.html?embed#n`), so they always match it; the talking points are written in `speaker.html`. Open it in Chrome or Edge, or print it to PDF.
- `SveaFlow-presentation.pdf`: the slides only, one per page.
- `SveaFlow-speaker-version.pdf`: the speaker version as a PDF.
- `SveaFlow-presentation.pptx`: the slides as pictures in PowerPoint, with the short speaker points as notes. Not editable.
- The PDFs are exports. After changing the deck, export them again (print `speaker.html` to PDF; screenshot each slide for the slides-only PDF).

## Keys

| Key | Action |
|---|---|
| ← → / Space | Move between slides |
| Home / End | First / last slide |
| N | Show speaker notes at the bottom |
| T | Show and start/stop the timer (small, bottom-right; orange after 7:00) |
| R | Reset and hide the timer |
| F | Full screen |

## Set the tool address

The button on slide 4 opens the tool. The address is set at the top of the script in `index.html`:

```js
const TOOL_URL = 'http://localhost:5173/?stage&meeting=browser';
```

Adjust it to the port and query you use when you run SveaFlow locally (see `5-kod` in the project folder, `npm run dev`).

## Assets

- `assets/logo/sveaflow-logo.png`: the SveaFlow logo as the app shows it (`src/assets/logo.png` in the `sveaflow-meeting` repo). Used on slide 1.
- `assets/logo/sveaflow-icon.svg`: the favicon (`app/public/favicon.svg`). Used only as the browser-tab icon.
- `assets/screens/sveaflow-hall.png`: tool screenshot for slide 4 (a generic demo workshop, no Saab material).
- `assets/3d/`: renders of the six aircraft build stages, the wing jig and the 271 MB turning centre, plus small thumbnails for the progress strip. The aircraft models are the app's own; the turning centre is a public GrabCAD model.
- `assets/screens/compare.jpg`, `measure.jpg`, `assess.jpg`: tool screenshots for slide 5.
- `assets/team/`: team photos from the project folder `bilder/`, cropped to squares.

## Notes

- The deck is in English. The tool's material is in Swedish.
- Demo figures and the meeting are prototype material. Slide 6 says so in one line.
- Team roles are not shown. Add them on slide 1 when confirmed.

## Demo files

- [demo/live-meeting-script.md](demo/live-meeting-script.md): the scripted meeting, beat by beat, with what to say between beats.
- [demo/A-site-plan.pdf](demo/A-site-plan.pdf): the mockup site plan to drop into SveaFlow at the start of the demo.
- The demo runs at `http://localhost:5173/?stage&meeting=cast` (no microphone). The "Open SveaFlow" button on slide 4 opens that address.
