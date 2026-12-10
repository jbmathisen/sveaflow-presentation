# SveaFlow live demo: meeting script (draft 2, natural language)

The scripted, voiced meeting used on stage (`?stage&meeting=cast`). It matches the app's `src/meeting/cast.ts` as of 2026-12-10. The people are fictional and the voices are generated.

## How to read this

- Each **beat** plays on one press of `.` and then waits for you.
- **Line** is what the voice says, in natural speech.
- **Runs** is the command the beat fires when that line plays. The app runs it directly, so the wording of the line doesn't matter to the app.
- **Cursor** is where the speaker's pointer goes while they talk.
- **You** is a suggested line for you between beats. Optional; keep it short.
- Every line that describes something on screen was checked against a real run on 2026-12-10.

## The people

Fictional teammates. English with a light Swedish accent. Each has a cursor with their role label, in the app's colour for that role.

| Name | Role (cursor label) | Cursor colour | Voice |
|---|---|---|---|
| **Karin** (F) | Layout owner: production planner, leads the meeting | Blue | Mid-40s, warm, calm, a bit of a smile in the voice |
| **Erik** (M) | Logistics | Teal | 30s, relaxed, talks a little fast |
| **Johan** (M) | Operator: assembly team leader on the floor | Orange | 50s, plain and conversational, few words (ElevenLabs voice "Erik - Clear & Conversational", picked 2026-12-09 so he sounds clearly different from Erik) |
| **Sara** (F) | Safety | Red | 30s, clear, friendly but firm |

## Before the first press (by hand)

1. You open SveaFlow. The site plan screen is empty.
2. You drop **A-site-plan.pdf**. The site rises.
3. You double-click the **aircraft assembly hall**. It's empty.
4. You press **Meeting**.
   - Over about 6 seconds, four cursors join, one by one, each with a small "… joined" notice: Karin, Erik, Sara, Johan.
   - Karin's cursor moves to the middle of the hall. Erik's drifts slowly near the doors. Sara's stays still for a moment, then moves. Johan's stays still.

> **You:** "Our team is joining the meeting now. The voices are generated and the meeting is scripted. Everything the tool does, it does live."

## The meeting

### Part 1. Bringing in the layout

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **1** | Karin | "Hi everyone, thanks for joining. So, this is the new assembly hall, still empty. Let me bring in the layout I've been working on." | *import drawing B* | Karin to the centre of the hall | Loading circle, the hall fills step by step |
| | Karin | "Let's start from above, so everyone gets the picture." | Show the floor plan | | Top view |

> **You:** "Karin's layout came from a PDF drawing. The tool turned it into objects: jigs, kitting, the AGV lane."

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **2** | Johan | "Hmm, could we see it in 3D? It's easier for me to see where my guys will actually stand." | Show it in 3D | Johan to the jigs | 3D view |
| | Karin | "Sure." | | | |
| | Erik | "And can we see how the material moves? I want to see the flow before we talk about anything else." | Show the material flow | Erik follows a route from kitting | Moving routes |
| | Erik | "Okay, so… kitting feeds the jigs from the west side. Hmm, some of these runs are quite long." | | Erik traces a long run | |

### Part 2. Options, and a decision

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **3** | Karin | "Right, so, ehm… let's see if we can do better. Can we get some suggestions for a better production flow?" | Optimize the production flow | Karin to the option cards | Three cards, A, B and C, each with before and after figures |
| | Karin | "Three options. Let's look at them on the floor." | | | |

> **You:** "Three proposals, each with figures computed from the layout. The tool proposes. The people in the room decide."

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **4** | Karin | "Let's look at A first." | Show option A | | A on the floor |
| | Johan | "Hmm. A cuts our walking a lot… but the forklifts still cross our aisle three times a day." | | Johan to the kitting table | |
| | Erik | "What about B?" | Show option B | | B on the floor |
| | Erik | "Yeah, B keeps the trucks away from people. Half the crossings. I'd go for B." | | Erik to the aisle crossing | |
| | Karin | "Johan, what do you think?" | | | |
| | Johan | "Yeah… the walk stays the same, but fewer trucks near my guys. B works for us." | | | |
| **5** | Karin | "Good, then we go with option B." *(1.5 s pause)* | Go with option B | | B applied |

> **You:** "One decision, made by people, with the figures in view. The AI never changes the layout by itself."

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **6** | Johan | "Ehm, one more thing from the floor. Quality check is a long walk from jig five. Can we move QC1 closer to J5?" | Can we move QC1 near J5? | Johan between QC1 and J5 | Three places for QC1 |
| | Karin | "It gives us three places." | | | |
| | Johan | "Let me see B." | Show option B | | Preview of B |
| | Johan | "Hm, no. A is better for us." | | | |
| **7** | Karin | "Okay, we go with A." *(1.5 s pause)* | Go with option A | | QC1 moves, routes update |

### Part 3. Safety

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **8** | Sara | "Ehm, before we lock this… people still cross the transport aisle down by kitting. Could we bring up the risk heatmap?" | Show the risk heatmap | Sara to the west end | Heatmap with numbered choke points |
| | Sara | "Remember, this is an estimate. But red means people and trucks share the same space." | | | |

> **You:** "This is a model estimate, not a measurement. Its job is to show the team where to look."

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **9** | Sara | "Where are the worst spots?" | Where are the choke points? | Sara follows the camera | Camera to choke point 1 |
| | Sara | "Yes, number one. Right by kitting at the west end, people walk across the transport aisle there. We need a marked crossing." | | Sara circles the spot | |
| | Erik | "Agreed. I'll take that one." | | | |
| **10** | Sara | "And let's check how people get out if something happens." | Show the escape routes | | Routes from each operator to an exit, the longest in orange |
| | Sara | "Okay, everyone has a way out. The orange one is the longest. Johan, that's on your side." | | Sara to the orange route | |
| | Johan | "Then we keep that path clear. No pallets there." | | | |
| | Erik | "Fair point. That pallet by the staff door is mine… I'll put it back with the kitting racks." | Move KP3 next to the K5 | Erik to pallet KP3 | A card with three spots for the pallet (A, B, C) |
| | Karin | "Good. A is fine, go with A." | Go with option A | | KP3 moves from beside the orange route to the kitting racks |

### Part 4. What we changed

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **11** | Karin | "Alright, let's clear that away…" | Back to normal | | Clean hall |
| | Karin | "…and compare where we started with where we are now." | Compare the versions | Karin to the table | "As imported" vs "Now", arrows on what moved |
| | Karin | "As imported, and now. The arrows show everything we moved today." | | | |
| | Johan | "Hm. That's a lot of changes for one meeting." | | | |
| | Karin | "And we haven't moved a single machine yet." | | | |

> **You (optional):** click **As imported** / **Now** to flip the floor, then `Esc`.

### Part 5. Outside the hall

| Beat | Who | Line | Runs | Cursor | On screen |
|---|---|---|---|---|---|
| **12** | Erik | "Ehm, can I take us outside for a second? There's something on the site I want to show." | Zoom out to the site view | Erik to the red flag | Whole site with routes and a red flag |
| | Erik | "Here. Our forklift run to the workshop crosses the walkway people use at shift change." | | Erik on the flag | |
| **13** | Erik | "What are our options to fix that crossing?" | Fix the logistics issue | | Three options |
| | Erik | "The ring road first." | Show option A | | Detour on the ring road |
| | Erik | "No crossing at all, but the forklift drives almost twice as far. About four kilometres a day becomes nearly eight." | | Erik traces the detour | |
| | Johan | "Hmm… that's a lot of driving just to avoid shift change." | | | |
| | Sara | "Then let's keep the route, and just no forklifts during shift change." | | | |
| **14** | Karin | "I like that. Let's go with B." *(1.5 s pause)* | Go with option B | | Flag becomes "No forklifts at shift change" |
| | Karin | "Great. Erik, the crossing goes into the logistics plan. Sara, the marking at the west end. Thanks, everyone." | | Cursors leave one by one | |

> **You:** switch back to the slides.

## Length

| | Words | Time |
|---|---|---|
| Team lines (44 lines) | about 490 | about 3:15 spoken, about 3:45 with pauses and the app's animations |
| Your lines | about 95 | about 0:40 |
| **Total** | | **about 4:25**, plus the setup by hand (about 20 s) |

That's about 45 s over the 4-minute slot. Ways to fit it, in order:
1. Drop your optional lines and let the screen speak (saves about 0:25).
2. Cut beats 6–7, the QC1 move (saves about 0:30).
3. Cut beat 10, the escape routes (saves about 0:20).

## Facts used, and where they come from

| Line | Source |
|---|---|
| Kitting crosses the transport aisle at the west end (choke point 1) | `dialogue.md`, Notes |
| About 4 to 8 km of forklift driving a day (option A outside) | `dialogue.md`: 4.1 to 7.7 km |
| "No forklifts at shift change" (option B outside) | `dialogue.md` |
| Heatmap and escape routes are estimates | `dialogue.md`, `demo-script.md` |
| Everything marked ⚠ | All checked on screen on 2026-12-10. |

## Open questions

1. Are the names Karin, Erik, Johan and Sara okay, or should the voices be named after your real team?
2. Do you say the "You" lines, or does someone else on the team?
3. Should the cursors show a name and role ("Karin · Layout owner") or the role only, as the app does today?

## How to run it (cast mode)

1. Start the app and open `http://localhost:5173/?stage&meeting=cast`.
2. Drop `A-site-plan.pdf`, double-click the aircraft assembly hall (empty), press **Meeting**.
3. Karin, Erik, Sara and Johan join one by one (+4 on the Join button).
4. Press **.** (or **]** / PageDown, so a presenter clicker works) to play the next beat. The team talks, the app runs the commands, then it waits for your next press.
5. **Esc** during a beat skips the rest of the talk but still runs its commands.

Checked in a full run on 2026-12-09: all 14 beats play and every command lands. Two lines did not match the screen and were rewritten and re-voiced: Erik in beat 4 (B halves the crossings; it does not shorten the runs) and Erik in beat 13 (the ring road takes forklift driving from 4.1 to 7.7 km a day). A clip that stalls (headset switched, tab hidden) now ends on its own a couple of seconds after its length, so a beat can never hang.

Checked line by line against the screen on 2026-12-10. Fixed: Johan in beat 4 (A cuts walking; B is picked for fewer crossings), Sara in beats 8 and 9 (choke point 1 is people walking across the transport aisle by kitting, a crossing that remains after B, not one B created). Removed "And the routes follow." Added beat 10: Erik moves pallet KP3 off the longest escape route.
