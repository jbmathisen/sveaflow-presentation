# Working on this deck

For everyone who edits this repo, and for any AI assistant helping them. Read this and [CHANGELOG.md](CHANGELOG.md) before changing anything.

## What this is

The SveaFlow pitch deck for Aeronautics Hackathon 2026: about 7 minutes, including a live demo run in a separate window. SveaFlow itself is not in this repo.

**This repo is public.** Do not add Saab material (drawings, kickoff slides, CAD files), private notes, contact details, passwords or keys.

## Files

| File | What it is |
|---|---|
| `index.html` | The current deck. One file: styles, slides and script. No build step. |
| `v1.html` | The previous deck, kept for reference. Do not edit. |
| `README.md` | How to open and run it, and the list of headlines. |
| `CHANGELOG.md` | What changed, when, who and why. |
| `assets/` | Logo, icon and team photos. |

## How the deck is built

- Each slide is a `<section class="slide ...">` inside `#stage`, in presentation order.
- Speaker notes are the `data-notes` attribute and timing is `data-time`. If you change a slide, check that its notes still match.
- `<span class="v">` marks the violet part of a headline.
- Colours and fonts are CSS variables at the top of the file. Fonts load from Google Fonts, with system fallbacks offline.
- Slides are laid out at 1600×900 and scaled to the window.
- `TOOL_URL` at the top of the script is the address the "Open SveaFlow" button opens.
- Speaker notes mention `10-demo/demo-script.md`. That file is not in this repo; ask the team for it.

## Writing rules

- One point per slide, stated in the headline. Read in order, the headlines tell the argument.
- Explanations go in the speaker notes, not on the slide.
- Use plain, specific words. Avoid "not X, but Y", lists of three used for rhythm, slogans and filler such as "seamless" or "unlock".
- Slides are in English.

## Claims

- Do not invent figures, quotes, features or customer statements. Ask if you don't know.
- Keep "Works today" and "Next" apart. Only move something to "Works today" when someone has seen it work.
- Keep the line saying the demo meeting is a scripted prototype and that the heatmap and escape routes are model estimates.
- "Not for a single person" on slide 2 is attributed to Saab's kickoff. The headline on that slide is the team's own reading, so do not present it as Saab's words.
- The AI never changes the layout itself. Do not write or imply otherwise.

## Making a change

1. Pull first. The whole deck is one file, so tell others which slide you are working on.
2. Make the change.
3. Open `index.html` in Chrome or Edge and look at every slide you touched, plus its notes (`N`).
4. Add an entry at the top of `CHANGELOG.md`.
5. If a headline or timing changed, update the table in `README.md`.
6. Check `git diff`, then commit with a message that says what changed.

AI assistants: ask before you commit or push, and do not add AI co-author or "generated with" lines to commits.

## Changelog entry

```
## YYYY-MM-DD: short title (your name)
- What changed, with slide numbers.
- Why.
- Not checked or still open (leave out if nothing).
```
