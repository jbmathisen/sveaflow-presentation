# Changelog

Newest first. Add an entry with every change; the format is in [AGENTS.md](AGENTS.md).

## 2026-12-10: PowerPoint version (Jonathan)
- New `SveaFlow-presentation.pptx`: the 14 slides (8 plus 6 backup) as full-slide pictures, with the short speaker points in each slide's notes. The text is not editable; export it again after changing the deck.

## 2026-12-10: backup slides (Jonathan)
- Six backup slides after the ask, one per hard jury question: the AI getting it wrong, keeping data inside Saab, a second source of truth, existing simulation tools, what was real in the demo, heavy CAD and scale.
- Each headline is the answer; the question sits above it. No progress strip on backup slides.
- speaker.html has a page per backup slide with keywords.

## 2026-12-10: short speaker points and new PDFs (Jonathan)
- speaker.html: talking points cut to short keywords per slide; no stage directions.
- Both PDFs exported again from the current deck.

## 2026-12-10: demo files and slide 4 (Jonathan)
- New `demo/` folder: the meeting script and the mockup site plan (generic, fictional; no Saab material).
- Slide 4: "Open SveaFlow" now opens the scripted meeting (`meeting=cast`, no microphone). Notes and speaker.html list the 14 beats in five parts.
- README links the demo files.

## 2026-12-10: title and AI slide (Jonathan)
- Slide 1: "Shape the factory together, and understand every change before it's built." New tag line above it, "Collaborative factory layout planning". Lead shortened to "Planners, logistics and operators in one shared workspace."
- Slide 3 replaced: "AI gives everyone at the table direct access to the factory's single source of truth." Picture: data in four families (filled dot = in use today, open dot = vision), fixed rules around the shared model (deterministic), AI as the bridge to the people (probabilistic), human decision.
- Why: the jury should see where the data comes from, what the AI does and what it does not do. "Understand" over "see", because the tool is about what a change means, not only how it looks.
- Slide 3 uses squares and rectangles only, with a white source-of-truth box and a violet people icon, matching the other icons.
- Progress strip: slides 3 and 4, and 5 and 6, share a build stage. The violet line now fills halfway on the first and fully on the second, so the strip moves on every slide.
- speaker.html and the README headline table updated. The speaker PDF is not re-exported.
- Still open: slide 6 notes and VOICEOVER.md say the assistant never changes the layout. In the app, the assistant can apply changes through checked tools. The team should agree on the wording before the final.

## 2026-12-09: 3D version (colleague's design, added by Jonathan)
- Every slide: a progress strip of six build stages of an aircraft, bottom right; the current stage is underlined in violet.
- Slides 1, 2, 3, 4, 8: renders of the build stages (the app's own unbranded aircraft models) and a wing jig.
- Slides 2, 3, 5, 6: lucide icons. Slide 5: three screenshots from the tool (plan, site logistics, risk heatmap). Slide 7: check and arrow markers, and the 271 MB turning centre (DMG Mori NTX 1000, a public GrabCAD model) with the caption "A real 271 MB STEP file, shown light in the browser".
- The presenter timer moved to the bottom-left corner, since the strip uses the bottom right.
- SveaFlow-presentation.pdf is now the colleague's 3D export. The speaker PDF still shows the previous look; export it again from speaker.html.
- No copy changes apart from the slide 7 caption.

## 2026-12-09: speaker version (Jonathan)
- New `speaker.html`: each slide framed, with proposed talking points below; exported as `SveaFlow-speaker-version.pdf`.
- `index.html?embed` hides the keyboard hint and the fade-in, for use inside `speaker.html`.
- The talking points are proposals, based on the notes and VOICEOVER.md. Who says what is still open.

## 2026-12-09: round 5 feedback (Jonathan)
- Slide 2: one slide again. Title from option C ("A factory layout is never finished, and every change ripples into safety, flow and output"), body from option A (time, friction, safety, output). Triggers in the notes are generic: a risk, an issue, a flow to improve. Options B and the option labels removed.
- Slide 5: "Layout", "Logistics" and "Safety" in bold at body size inside each column.
- Tech slide: the offline box sits under the title; spacing tightened so cards and legend fit.
- Voiceover slide 2 rewritten to match.
- Still open: slide 7 headline; offline not tested with Wi-Fi off; voiceover slides 3 to 8 predate the last rounds.

## 2026-12-09: round 4 feedback (Jonathan)
- Slide 1: title smaller (88px) with more line height, so lines no longer touch. Lead: "one shared workspace, each through their own lens" instead of "one 3D model".
- Slide 2: three versions in the deck for review, marked "Slide 2 · option A/B/C". A: the cost is time, friction, safety and output. B: a layout is a bet no one sees whole. C: a layout is never finished, and every change ripples. Delete the two not chosen.
- Slide 3: time labels removed; each step has vision copy. The today/next split is in the notes and on slide 7.
- Slide 5: "Everyone tests their ideas live in the meeting, while the layout can still change." Columns: Compare, Measure, Assess. No estimate/next labels.
- Tech slide: title on one line; "Works offline" sentence in bold with the connection note in smaller italics below.
- Still open: pick slide 2; slide 7 headline; offline not tested with Wi-Fi off.

## 2026-12-09: round 3 feedback (Jonathan)
- Slide 1: "Shape the factory together, before a single machine moves." Lead now says the team designs the factory layout.
- Slide 2: "Each discipline plans alone, so conflicts appear once the equipment is in place, when fixes cost the most." Replaces "until the floor", which was unclear.
- Slide 3: "shared hall" became "shared model", so the slide is about collaboration, not a building.
- Slide 4: "Let's run a layout meeting, live." with a screenshot of the tool (assets/screens/sveaflow-hall.png, a generic demo workshop, no Saab material). Demo beats moved into its notes.
- The "Live." holding slide is removed. The deck has 8 slides.
- Slide 5 (after the demo): visionary instead of a recap: "Every discipline can test its question in the meeting, while the layout can still change." Layout, logistics, safety as capabilities; the km figure stays in the notes.
- Tech slide: fixed a broken notes attribute that had swallowed the title. The flow line is now the offline line.
- Still open: slide 7 headline not decided; offline not tested with Wi-Fi off; voiceover slides 2 to 8 predate this round.

## 2026-12-09: slide 1 rewritten as the vision (Jonathan)
- Slide 1: under the logo, "Where the whole team designs the factory together." Spoken as "SveaFlow is where the whole team designs the factory together." Lead: planners, logistics and operators shape one 3D model, each in their own view, and see what every change does before anything is built.
- Why: the old title ("plan the hall before it is built") was true of any planning tool. The new one says what SveaFlow unlocks: the whole team designing together, at factory scale. It also points at the jury's interest in per-role views and multiple sites.
- Voiceover slide 1 and the one-sentence takeaway updated to match.

## 2026-12-09: round 2 feedback (Jonathan)
- Slide 1: vision title "SveaFlow lets a team plan the hall before it is built."; shorter lead; title size 100px so it fits.
- Slide 2: shorter title "Separate views hide problems until the floor, where they cost the most to fix."
- Slide 6 (after the demo): order layout, logistics, safety; logistics shows the ring-road detour (about 4.1 to 7.7 km of forklift drive a day); "Next" line removed.
- Tech slide: offline note moved under the flow line; says the checks run without internet, only weather and maps need it, and the assistant can run on an open or in-house model.
- Still open: offline not tested with Wi-Fi off. The 4.1 to 7.7 km figure is from 10-demo/dialogue.md (option A); the layout figures are not on the slide yet.

## 2026-12-09: jury feedback review (Jonathan)
- Tech slide: a legend line says editing works offline; weather, maps and the assistant need internet. Based on reading the code (no service worker; external services fail gracefully). Not yet tested with Wi-Fi off.
- Solution slide: the hall line now says each role opens its own view.
- Value slide, works today: "Several buildings on one site" (the New building command adds to the current site).
- Not addressed yet: multiple sites per project (not confirmed in code); the "axe to loaf" flow (start empty, draw premises, place machines) is built in part but not shown in the demo.

## 2026-12-09: round 1 feedback applied (Jonathan)
- Slide 1: title now says what the tool enables (plan the hall as one team, find problems before the floor).
- Slide 2: consequence-first title; the loop diagram is replaced by a four-step chain; the Saab quote moved to notes.
- Slide 3: vision title ("one shared hall where every discipline proposes, checks and decides together"); four-lens picture; "verify routes" labelled Next; the hanging "AI never changes the layout" line removed.
- Slide 4: title and three plain steps replace the instructions.
- New slide 6: after the demo, a summary of layout, safety and logistics, with the next step.
- Tech slide (now 7): title "Nothing to install: the whole tool runs in a browser"; flow line rewritten as a sentence.
- Still open: the voiceover file predates this round; the screenshot option for slide 4 is not used; the feedback is not finished.

## 2026-12-09: Timothy's lines in the notes and voiceover (Jonathan)
- Slide 2 notes: opens with "the cause is rarely missing skill", closes on the cost of gathering everyone.
- Slide 4 notes: the "place where planners, logistics and operators meet" line.
- Slide 8 notes: "one model, so everyone sees the same hall" and a rewritten closing paragraph without the "not X but Y" construction.
- Voiceover: matching lines, and a new section for the tech slide (slide 6). Slide numbers in the voiceover now match the deck.
- Not used: the paperwork claim (weeks of paperwork, rejected delivery) and "every logistician knows it". Neither is sourced.
- Not checked or still open: the spoken lines are not timed yet.

## 2026-12-09: tech stack slide (Jonathan)
- Added slide 6, "The numbers come from tested code in the browser. The AI only writes text.": nine cards covering the whole build (interface, 3D, checks, drawings and CAD, voice, assistant, state and storage, scripts and export, hosting and tests). Black items are in the live demo; grey items are built but not shown.
- Moved value to slide 7 (time about 40 s, was 1 min) and the close to slide 8, so the total stays near 7 minutes.
- Why: the jury asked how it is built and how it works. Status is kept separate so nothing built is presented as shown.
- Not checked or still open: confirm with the team that the assistant (Claude) is not called during the demo, then update its status. The row is marked Built for now.

## 2026-12-08: contributor guide and changelog (Jonathan)
- Added `AGENTS.md`, `CLAUDE.md` and this file, and linked them from `README.md`.
- Why: more people, and their AI tools, will be editing the deck.

## 2026-12-08: tighter slide copy (Jonathan)
- Slide 1: new subtitle.
- Slide 3: new headline; steps 2 and 5 reworded.
- Slides 4, 6 and 7: new headlines.
- Slide 7: removed "Questions welcome".
- Previous deck saved as `v1.html`.
- Why: to cut repetition and sentence patterns that read as machine-written, and to make the last slide a direct request.
- Still open: speaker notes were not rewritten, and slide 2 was left as it was.

## 2026-12-08: first version (Jonathan)
- Seven-slide pitch deck with speaker notes, timer and a button that opens SveaFlow.
