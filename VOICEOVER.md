# SveaFlow: voiceover draft v1

Draft for discussion. Built from the slide headlines in `index.html` and the command script in `10-demo/demo-script.md`. Target: 7 minutes. Words are for speaking, so short sentences.

---

## Part 1: The story in bullets

- **One sentence the jury should repeat:** "Shape the factory together, before a single machine moves."
- **Arc:** a problem everyone recognises, then a shared view, then proof on Saab's own drawings, then an honest account of what is real, then a clear ask.
- **The jury's question is "would we move this forward?"** End on the ask, not on the feature list.
- **Show, don't tell.** The demo does most of the explaining. The voice says what the audience is looking at and why it matters, in one sentence per beat.
- **One idea per beat.** If a line needs a second sentence, cut it.
- **Say the prototype part once, calmly:** the meeting is scripted, and the heatmap and escape routes are estimates. Do not apologise for it.
- **Use numbers only where the app calculates them:** 26 objects from Saab's drawing, 271 MB down to 3.3 MB, figures from the layout.
- **Do not say:** "AI decides", "simulation", "production-ready", "tested with users". None of those are true yet.
- **Voice roles:** one lead voice for the structure. Team members can take the demo beats. Roles are still open.
- **Voiceover versus slides:** the slide states the point. The voice gives the "so what" for Saab.
- **In the demo, the commands are the script.** Say them exactly as written. Pause after "go with option ...", because the tool acts only on the command.

---

## Part 2: Slide by slide

### Slide 1: Shape the factory together (about 30 s)

**On screen:** *Shape the factory together, before a single machine moves.* Team photos.

**Say:**
> We are Shafir, Timothy, Gustaf and Jonathan. With SveaFlow, the whole team shapes the factory together, before a single machine moves. Planners, logistics and operators design the factory in one shared workspace, each through their own lens, and see the effect of every change before it is built.

---

### Slide 2: The challenge (about 45 s)

**On screen:** *A factory layout is never finished, and every change ripples into safety, flow and output.* Four costs: time, friction, safety, output.

**Say:**
> A factory layout is never finished. Someone spots a risk, an issue shows up on the floor, or the flow needs to improve, and the layout has to change.
>
> Every change ripples. A planner thinks in floor space, logistics in routes, the operator in the work at the station. Each sees only their part.
>
> So the bill comes late: time lost to rework, friction in every hand-off, safety risks found in daily work, and output lost while the fix is made.
>
> Saab put it well: the layout is not for a single person.

---

### Slide 3: Our solution (about 45 s)

**On screen:** *Everyone proposes in one hall, geometry checks it, and a person decides.*

**Say:**
> Management sets the brief as measurable requirements. Anyone makes a copy with their change, so nobody edits someone else's work.
>
> Everyone sees the same hall. Area, aisle width and clashes are calculated from the geometry.
>
> A person chooses. The AI never changes the layout itself.

---

### Slide 4: Hand-over to the demo (about 15 s)

**On screen:** *Now on Saab's own drawings, from empty site to full hall.* The Open SveaFlow button.

**Say:**
> We started with the place where planners, logistics and operators meet: the hall. Now we show it working, from an empty site to a full hall, on Saab's own drawings.

*Switch to the SveaFlow window. Setup: drop the site plan, enter the empty hall, import the assembly-hall drawing, press Meeting.*

---

### Slide 5: Live demo (about 4 min)

The holding slide stays up in the background. The live window does the work.

#### Beat 1: The new hall (about 45 s, lines 1 to 3)

| Command | Say around it |
|---|---|
| "Show us the floor plan of the new assembly hall." | "Here is the new assembly hall, built from Saab's drawing. Top view first." |
| "Show it in 3D." | "Now in 3D. Same hall, and every change shows up in both views." |
| "Show the material flow." | "And where material moves. The routes are drawn on the floor." |

#### Beat 2: Layout options (about 1 min 30 s, lines 4 to 10)

| Command | Say around it |
|---|---|
| "Optimize the production flow." | "The tool proposes three layouts. Each card shows figures, calculated from the layout." |
| "Show option A." | "Option A on the floor. Compare them on the drawing, not on paper." |
| "Show option B." | "Option B on the floor." |
| "Go with option B." | *Pause.* "A person has chosen. Nothing moves until someone does." |
| "Can we move QC1 near J5?" | "The operator asks: can inspection go next to J5? The tool shows three places." |
| "Show option B." | "A preview first." |
| "Go with option A." | "QC1 moves, and the routes update." |

#### Beat 3: Safety (about 1 min, lines 11 to 14)

| Command | Say around it |
|---|---|
| "Show the risk heatmap." | "The safety view. This is a model estimate, not a measurement." |
| "Where are the choke points?" | "Choke point 1 is where the kitting route crosses the transport aisle." |
| "Show the escape routes." | "A route from each operator to an exit. The longest one is orange. Also an estimate." |
| "Back to normal." | *Pause.* |

#### Beat 4: Result (about 15 s, line 15)

| Command | Say around it |
|---|---|
| "Compare the versions." | "As imported, and now. The arrows show what moved." |

#### Beat 5: Logistics outside (about 45 s, lines 16 to 19)

| Command | Say around it |
|---|---|
| "Zoom out to the site view." | "The whole site. The red flag is where the forklift run crosses the shift-change walkway." |
| "Fix the logistics issue." | "Three options for the crossing." |
| "Show option A." | "A drives round on the ring road. No crossing, but a few kilometres more each day." |
| "Go with option B." | "B is a rule: no forklift runs at shift change. The tool marks the rule. It does not enforce it or simulate it." |

---

### Slide 6: How it is built (about 20 s)

**On screen:** *The numbers come from tested code in the browser. The AI only writes text.* Nine cards: what we built with. Black is in the demo, grey is built but not shown.

**Say:**
> Everything you saw runs in the browser, as one codebase. The numbers come from plain code, and each rule is tested.
>
> The AI is Claude. It answers in writing and never changes the layout.
>
> The black items were in the demo. The grey ones are built but we did not show them.

---

### Slide 7: Value and what is next (about 40 s)

**On screen:** *Saab can agree on a layout before simulation, and the core already works.* Works today versus next. The one-line honesty note.

**Say:**
> What works today: the 3D hall, with drag, snap and clashes shown in red. Proposals side by side. Saab's drawing read in as 26 objects. A 271 MB model that opens at 3.3 MB.
>
> What is next: the flow between jigs and buildings, export to your simulation tools, and tests with planners and operators outside our team.
>
> The meeting you just saw is a scripted prototype, and the heatmap is an estimate.

---

### Slide 8: The ask (end)

**On screen:** *Next step: test it on a real hall, in a real layout meeting.*

**Say:**
> Our ask is simple. Test SveaFlow on a real hall, in a real layout meeting, with the people who use it.
>
> One model, so everyone sees the same hall.
>
> When the right people meet in the same place at the right time, different languages and expertise can become an advantage. Tools like this should strengthen that conversation, and leave the decisions to the people in it.
>
> Thank you. We are happy to take questions.

---

## Part 3: Prepared answers

Keep these short. Use them only when asked.

- **Are the figures real?** They are calculated from the layout. The layouts and the two drawings are prepared for this demo.
- **Is the heatmap real?** It is a model estimate, not a measurement.
- **Does the tool enforce the shift-change rule?** No. It marks the rule as a planned measure. It does not simulate or enforce it.
- **Does it replace simulation?** No. It gives a chosen layout to the heavy tools, which do the simulation.
- **Who has used it?** Only our team so far. Testing with planners and operators is the next step.

---

## Open questions for the team

- The paperwork claim ("weeks of paperwork and a rejected delivery") is not sourced. Check it before using it; until then, do not say it.
- "Every logistician knows it" is a generalisation. Keep it out unless we can back it with our own experience.

- Who speaks which lines? One voice, or hand-offs?
- Do we say the team names on slide 1, or wait for roles to be confirmed?
- Do we open the live demo with a question to the jury, or go straight to the drawing?
- How long is the run-through? The demo beats add up to about 4 minutes. Rehearse with a timer.
