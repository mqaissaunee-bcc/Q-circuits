# Q Circuits

Browser-based schematic capture and circuit simulation for electronics teaching.
Draw a circuit, and it runs on real ngspice compiled to WebAssembly — no server,
no account, no install. Circuits are simulated in the tab and are never uploaded.

Built as a replacement for PSpice in lab sections where site licences, Windows-only
installers, and lab-machine lockdown get in the way.

## Running it

```bash
npm install
npm run dev        # http://localhost:5173
```

```bash
npm run build      # writes dist/
npm run preview    # serves dist/ at http://localhost:4173
node test/e2e.mjs        # the editor, engine and exploration labs, against dist/
node test/labs101.mjs    # every ELEC 101 exercise: fails as supplied, passes when solved
```

`dist/` is a static site. It deploys to GitHub Pages, Netlify, or any web root
with no configuration; `base` is set to `./` so it works from a subdirectory.

## Deploying to GitHub Pages

The repository is `Q-Circuits`; `base` is `./`, so the app runs from whatever
path it is served at and the `homepage` field is documentation only.

Push to `main`. `.github/workflows/deploy.yml` builds the site and publishes it
as a Pages artifact. In the repository settings, set Pages → Source to
**GitHub Actions** once; nothing else is needed.

**Do not commit `dist/`.** Git keeps every version forever, so each rebuild
would add another ~19 MB blob permanently and cross GitHub's 1 GB repository
recommendation in about fifty builds. The workflow builds on CI so `dist/`
never enters history, and it avoids the ten-builds-per-hour cap on the classic
Jekyll path.

Four things that usually break WASM projects on Pages, and why they don't here:

- **No cross-origin isolation.** Pages cannot set COOP/COEP headers. ngspice
  here is single-threaded and needs no `SharedArrayBuffer`.
- **No `.wasm` MIME type to get wrong.** The binary is base64-inlined in the JS
  module, so Pages never serves a `.wasm` file at all.
- **Under the file limits.** The engine chunk is ~19 MB: below GitHub's 50 MiB
  warning and its 100 MiB hard block. Pages gzips JavaScript in transit, so a
  cold load pulls about 5.4 MB, and the filename is content-hashed so it caches
  until the next build.
- **Jekyll is disabled.** The workflow writes `dist/.nojekyll` after the build.
  It used to live at `public/.nojekyll`, but an empty dotfile is invisible in
  Finder and went missing every time the project was copied by hand, so it is
  generated in CI instead. The favicon is inlined in `index.html` for the same
  reason, which removes the `public/` folder altogether.

The build job fails loudly if any of that regresses — a missing `.nojekyll`, an
engine chunk over 50 MiB, or absolute asset paths that would 404 on a project
site.

At 5.4 MB per cold load, the soft 100 GB monthly bandwidth limit works out to
roughly 18,000 first visits.

### Smoke checklist for a new deployment

Run this on the weakest device you actually support, not just your desk.

1. The page paints before the engine downloads — parts palette and sheet visible.
2. First **Run simulation** finishes; note how long it takes on campus wifi.
3. A second run is immediate (the engine chunk cached).
4. Waveforms draw and the hover cursor reads values.
5. Reload: the circuit comes back from autosave.
6. **Save** downloads a `.json`, **Open** restores it.
7. It loads inside a Canvas page as an iframe.
8. On a tablet: parts can be placed and the sheet can be read. There is no
   pinch-zoom or touch pan yet, so panning needs a mouse.

## What it does

**Moving parts keeps the wiring.** Drag a part and any wire end sitting on one
of its pins travels with it. On release each stretched wire is bent into an
elbow along its original axis, so the schematic never ends up full of diagonals.
A wire that is itself selected moves whole instead of stretching.

**Move versus drag.** A plain drag keeps the wiring: attached ends follow and
stretch. **Command-drag, or Control-drag, moves the part and leaves every wire
exactly where it is** — the way KiCad's Move differs from its Drag. Because
connectivity is decided by geometry, a part slid *along* a wire stays connected
to it, which makes this the right gesture for adjusting spacing on a bus. A pin
that leaves its wire genuinely comes off, and the sheet marks it.

Shift is not this modifier. Shift means "add to the selection", and nothing
else; see the note below.

**Broken connections are shown on the drawing.** An unconnected pin is drawn as
a filled red circle and a wire end touching nothing gets a dashed red ring, so a
detached move that pulled something loose is obvious where it happened rather
than only in the messages under the parts table.

**Wire editing.** Select a wire and drag either end to reroute it. Ends resting
on a pin are left alone, so grabbing near a part moves the part rather than
pulling the wire off it. Dragging an end onto its other end removes the wire.

**Alt-drag duplicates.** Hold Alt and drag a selection to peel off a copy,
designators and all.

**Keyboard placement.** With a part, wire or text tool active, the arrow keys
move a placement cursor across the grid and Enter drops the part there. Hold
Shift for five-square steps. Nothing on the sheet needs a mouse.

**Shortcuts panel.** The Shortcuts button, or `?`, opens the full list.

**Lab progress.** A lab that passes every check is ticked in the list and dated
in the panel, with a running tally in the heading. Progress lives in the
browser, so it is per machine rather than per student account.

**Navigation.** A hand tool for dragging the view and a zoom-area tool for
framing a rectangle, alongside middle-drag pan and Fit. Dragging with the zoom
tool frames that region; clicking with it steps in.

**Scrolling past the sheet.** A plain two-finger scroll over the schematic
scrolls the *page*. Only a pinch — which macOS reports as a wheel event with
`ctrlKey` set — or Command/Control plus wheel zooms the sheet. Swallowing every
wheel event, as this first did, traps the page behind the canvas and there is no
way to scroll past it. **Lock view**, or `L`, additionally freezes pinch-zoom
and middle-drag, which is worth setting when the app is embedded in a page that
scrolls. The zoom buttons and Fit keep working while locked, and the setting
persists.

**Annotations.** A text tool for putting notes on the sheet — what a stage does,
what to measure, a formula worth remembering. Annotations are selected, moved,
copied, and deleted like anything else, and they travel through saves, links,
and PNG exports. They never reach the netlist, so they cannot create a node or
a dangling-connection warning.

**Schematic editor.** Fourteen parts: R, C, L, voltage and current sources,
diodes with four models, a switch, an ammeter, ground, NPN and PNP transistors,
N- and P-channel MOSFETs, and an op-amp with supply rails. Rotation in 90° steps, box select,
shift-click, drag to move, undo/redo, copy/paste, arrow-key nudging, pan and
zoom.

**Connectivity.** Pins and wire endpoints are merged with a union-find. Points
that share coordinates merge, and any point lying along a wire's span merges
with that wire — which is what makes a wire ending part-way along another wire
behave as a real tee rather than a crossing.

**Netlist.** Regenerated on every edit and always visible. Model cards are
emitted only for the parts that need them. Copy it or download a `.cir`.

**Simulation.** Operating point, DC sweep, transient, and AC sweep, run by
ngspice itself.

**Measuring current.** ngspice only reports `i(...)` for voltage sources and
inductors, so measuring current in an arbitrary branch normally means hand-
inserting a zero-volt source as an ammeter. The **Ammeter** part does that for
you: it draws as a meter, emits `V<label> n+ n- DC 0`, and is electrically a
perfect wire. Drop it in a branch, switch to the Probe tool, and click it.

The sign is worth pointing out to students, because it is the opposite of what
they see on a source. An ammeter reads **positive when conventional current
flows from its + pin to its − pin**, marked by the arrow on the symbol. A
voltage source reads negative while delivering current, because ngspice defines
source current as flowing from + to − *inside* the element. Same convention,
opposite outcome — a decent five-minute discussion in its own right.

**Waveforms.** Multi-trace plot with a log frequency axis for AC sweeps,
magnitude in dB or phase, a hover cursor reading every trace at that point, a
clickable legend, and CSV export. Place probes to narrow the plot to the nodes
you care about.

**Measurements.** Traces are drawn with their own dash pattern as well as their
own colour, so they stay distinguishable without relying on colour vision, and
the legend swatches show the same pattern. Under every plot, a table gives min,
max, peak-to-peak, mean, RMS, and frequency for each visible trace — the numbers lab worksheets actually
ask for. Drag across the plot to measure a slice of it instead of the whole
sweep, which is how you get steady-state figures without the startup transient
dragging them off. Click once, or press the Whole sweep button, to go back.

Columns follow the analysis: a DC sweep drops frequency and RMS, and an AC
sweep reports only min, max and peak-to-peak of whatever quantity is displayed.

ngspice picks its own timestep, so transient samples are **not** evenly spaced —
in a 60 Hz test run the interval varied by 100× within a single sweep. Mean and
RMS are therefore integrated over time with the trapezoid rule. Averaging over
samples instead would over-weight whatever region the solver sampled densely:
on that same run it put RMS out by 1.1e-2, where the time-weighted figure is
within 3.6e-8 of Vp/√2.

Statistics more than nine orders of magnitude below a trace's own amplitude are
reported as zero, so the mean of a symmetric waveform reads `0 V` rather than
`60.86p V`.

**Your circuits.** Named circuits saved in the browser, listed in the My
circuits panel. Anything that would replace the sheet — opening a lab, starting
a new sheet, opening a file or a link — checks first whether there are unsaved
changes and asks before discarding them.

**Shareable links.** Copy link puts the whole circuit in a URL. Post one in
Canvas and it opens the exact starting circuit; a student pastes one back as
their submission. No files, no uploads, no version confusion. The payload is
deflated where the browser supports CompressionStream and stored plain where it
does not, so a link made in one browser opens in any of them.

**Editing on the sheet.** Double-click a value or a designator to change it in
place, without the trip to the inspector. Enter commits, Escape abandons.
Parts whose only settings are dropdowns open the inspector instead.

**PNG export.** The schematic and the waveform plot each export as an image for
lab reports. The schematic is exported at the content's own bounds rather than
the current zoom, at roughly 2600 pixels wide whatever the zoom level, with the
dot grid left out.

**Errors in plain language.** ngspice talks to circuit engineers: "Error on
line 2 or its substitute" and "singular matrix" mean nothing to someone three
weeks into a course. Failures are translated into what went wrong and what to
do about it, with the offending netlist line quoted back and the original
message one click away.

**Labs.** Five guided labs — voltage divider, RC low-pass, half-wave rectifier,
transistor bias, inverting amplifier — each with a starter circuit, tasks, and
checks that run a real simulation and report against a tolerance.

## Layout

```
index.html          app shell, with the favicon inlined
src/
  parts.js          part library: symbols, pin geometry, fields, netlist emitters
  netlist.js        union-find connectivity, netlist assembly, validation, units
  store.js          state, snapshot undo/redo, clipboard, autosave, file I/O
  engine.js         ngspice wrapper; normalises results, surfaces engine errors
  canvas.js         SVG rendering and every pointer gesture that edits the sheet
  scope.js          waveform plotting on a 2D canvas
  simulate.js       one path from sheet to results: probes, saved currents,
                    differential traces, parametric sweeps
  labs.js           lab definitions, reference diagrams, check builders and
                    the check runner
  diagram.js        the floating, read-only Reference diagram window
  submission.js     one attempt as a single PNG to hand in
  authoring.js      the sheet as lab-diagram source, for writing new labs
  exampack.js       exams as a file: a check vocabulary and a small
                    expression parser, so a pack carries no code
  digital.js        gates, the 7473, 74151A, 74154, the 555, STIM1 and
                    DigClock from behavioural sources
  main.js           wiring: panels redraw from one refresh()
  styles.css        theme tokens, dark mode, responsive workspace
test/e2e.mjs        end-to-end suite (Playwright)
test/labs101.mjs    ELEC 101 lab suite: builds a correct solution to each exercise
```

### Notes on the error translations

Two of these are worth knowing about if you extend `src/errors.js`.

ngspice reports a **bad value on a passive part as a missing model**, because an
unrecognised third token on the line is read as a model name. Typing
`4.7 kilohms` into a resistor produces `can't find model '4.7'`. The translation
for that case names both causes, or a student with a typo in a resistance gets
sent hunting for a model they never touched.

An **unrecognised** message still produces a title and a suggested next step
rather than falling through to raw SPICE. The raw text is always kept and shown
behind a disclosure, because it matters to anyone who does read it.

### Two things the browser does that shaped this

`render()` rebuilds the whole sheet on every `pointerdown`, which detaches the
node the press landed on. Chrome then has no common ancestor for the press and
the release, so **`click` and `dblclick` never fire on the sheet at all** — the
double-click-to-end-a-wire binding had been dead since it was written.
Double-clicks are timed by hand in the `pointerdown` handler instead.

Opening the inline editor also has to call `preventDefault()` on that
`pointerdown`. Otherwise the compatibility `mousedown` runs its default focus
action, focus lands on the sheet, the editor blurs, and it commits and closes
before a key is pressed.

## Design notes

**The engine is lazy-loaded.** `eecircuit-engine` is a single ~20 MB ES module
with the WASM binary inlined. It is pulled in with a dynamic `import()` on the
first run and split into its own chunk, so the app shell — 56 kB of JS and 12 kB
of CSS — paints immediately. First run costs roughly two seconds including the
download; every run after that is instant.

**Undo is snapshot based.** The schematic is small enough that deep-cloning it
on each committed edit is free, and it avoids the bug class that command-pattern
undo attracts. Drag gestures apply live and commit once, on release.

**Lab checks resolve nodes through part labels, not node numbers.** Node
numbering falls out of the drawing and shifts the moment a student rewires
anything. `ctx.v("R2", 0)` asks for the voltage on pin 0 of R2 and survives a
rewire; asking for node 2 does not.

**Fit and export measure the rendered sheet, not the model.** Annotation text
has no geometric bounds — its extent depends on the font — so both frame the
sheet from `getBBox` on the rendered groups. Computing bounds from the model
instead crops long notes and any label sitting outside its symbol.

**PNG export copies computed styles rather than restating the stylesheet.** The
schematic is SVG styled by an external sheet, so a serialised clone comes out
unstyled. The exporter walks the clone alongside the original and copies each
painting property from `getComputedStyle`, which cannot drift the way a second
copy of the CSS would. Content bounds come from `getBBox` on the rendered
groups, because the geometric bounds cover only the symbols and would crop the
labels sitting outside them.

**Unsaved work is tracked by comparison, not by flag.** `markClean()` stores a
serialised copy of the state at each save or load, and `isDirty()` compares
against it. Circuits are small enough that this costs nothing, and it cannot
drift out of sync the way a boolean set from a dozen call sites does.

**Everything redraws from `refresh()`.** The netlist, parts table, validation
messages, and inspector are all pure functions of the store, so they cannot
disagree with the sheet.

## Adding a part

Add an entry to `PARTS` in `src/parts.js` and its key to `PALETTE`:

```js
ZENER: {
  key: "ZENER", name: "Zener diode", prefix: "D",
  shape: ["M0 0H22", "M38 0H60", "M22 -9L38 0L22 9Z", "M30 -9V9 M38 -9H30 M38 9H46"],
  pins: [[0, 0], [60, 0]],
  pinNames: ["cathode", "anode"],
  box: [-4, -14, 64, 14],
  fields: [{ k: "model", label: "Model", def: "DZ5V1", options: ["DZ5V1"] }],
  emit: (c, n) => [`${c.label} ${n[0]} ${n[1]} ${c.model}`],
  models: (c) => [c.model]
}
```

Pins must sit on multiples of `GRID` so a 90° rotation keeps them on the grid.
Shapes are drawn in local coordinates with the anchor at (0,0); anything in
`FILLED` is filled rather than stroked. `models` names cards from `MODEL_CARDS`,
and only the ones actually used reach the netlist.

## Labs

The lab list is grouped. **Explorations** are the original five guided labs.
The **ELEC 101** groups are the PSpice lab exercises (Labs 4–14), rebuilt as
thirty-nine checked exercises:

| Exercise | Kind | What the student does |
|---|---|---|
| 4A Fix the wiring errors | fix | Delete a stacked source, clear a wire shorting R1, join Q1's collector to its base, give V1 a value, add a ground |
| 4B Fix a poor layout | fix | Take the space out of `1 k`, level V1/R2/R4, match the lead lengths, hang the ground under R2 |
| 5A AC sweep | simulate | Set 10 Hz–100 kHz at 101 points/decade, probe OUT, read the gain and both −3 dB corners |
| 5B Transient | simulate | Set 5 ms / 0.01 ms, probe the R1 current and V(IN), read the peak and the zener's reverse current |
| 5C Bias point | simulate | Add IN and OUT net aliases, run the operating point, show node voltages on the sheet |
| 6A Series circuit | draw | Draw it, name nodes A and B, count the nodes in the netlist |
| 6B Series-parallel | draw | Draw a four-resistor network with IN and OUT |
| 6C Differential pair | draw | Q2N2222 pair with VCC/VEE power symbols and a crossover that must not connect |
| 7A DC sweep | draw | Sweep VS −12 to 12 V and probe B |
| 7B Differential probe | draw | Measure V(A,B) across R1 |
| 7C Parametric sweep | draw | R1 = {RVAL}, a PARAMETERS part, and RVAL stepped 100/200/300 |
| 7D Extended divider | draw | Add R3/R4, move B, keep both sweeps |
| 8A AC sweep of RC | draw | 1 Hz–100 kHz at 201/decade, probe B in dB, set X 1–10k and Y −20–0, read the 159 Hz corner |
| 8B Voltage across R1 | draw | Differential probe A→B, X 10–10k, read the high-pass corner |
| 8C Sweeping C1 | draw | C1 = {CVAL}, CVAL stepped 1u to 3u by 0.5u, read the corners at both ends |
| 8D Transformer | draw | Insert TX1 (10u : 10m, k 0.975), RS and RD, Y 10–30 dB, read the +29.8 dB gain |
| 9A–9D Pulse inputs | draw | RANDOM, SQUARE, TRIANGLE and VRAMP sources into R1–C1, transient runs, probes on IN, OUT and V(IN,OUT), read its maximum and minimum |
| 10A–10E Logic gates | draw | 7432, 7402, 7411, 7410 and 7410→7404 with STIM1 sources from the handout's tables; probes in order; truth tables read from the simulation |
| 11A XOR | draw | 7486 with two DigClocks; truth table |
| 11B RS latch | draw | Two cross-coupled 7400s; set, reset and the forbidden state |
| 11C JK flip-flop | draw | 7473 with three clocks and a Clear stimulus, flip-flops initialized to 0; Q at three times |
| 11D Counter | draw | Four 7473s and two 7408s; the count at two times and its highest value |
| 12A–12B Transistor amplifiers | draw | One- and two-stage Q2N2222 common-emitter amplifiers, 100 Hz–100 MEG; gain and upper corner |
| 12C–12E Op-amp amplifiers | draw | LM324 inverting, non-inverting and two-stage inverting, using the handout's macromodel; gain and upper corner |
| 13A Multiplexer | draw | Two 74151As, a 7404 and a 7402, with sixteen data lines off a bus through bus entries |
| 13B Demultiplexer | draw | A 74154 and sixteen 7404s back onto a bus; every Yk must reach Dk |
| 13C MOD 10 counter | draw | Four 7473s, four 7408s and a 7432; runs, and the count is read at three times |
| 14A Instrumentation amplifier | draw | Three LM324s (U1A mirrored), a bridge with R2 = {RVAL}, a crossing that must not join |
| 14B Discrete op-amp | draw | JFET pair, six Q2N2222s, three diodes, J2 and Q3 mirrored; every connection of Figure 14-2 |

How they behave:

- **Each lab keeps its own sheet.** Switching labs saves the one you leave and
  restores the one you open, so only free-build work triggers the
  "unsaved changes" prompt. *Start over* restores the starting circuit.
- **Carry forward.** 7B and 7C offer to start from the student's 7A circuit,
  7D from 7C, the way the handout copies one project into the next. The
  circuit and analysis come across; probes do not.
- **Checks work on connections, not coordinates.** A draw lab passes however
  the student lays it out, as long as each part joins the right nodes, with
  sources checked for polarity. Layout is only graded in 4B, where layout is
  the point.
- **Simulate labs grade the student's own settings** (`useStudentAnalysis`).
  Other labs run their own analysis for checking.
- **Answer boxes** are marked against the simulation, or against a separate
  reference run (`reference`) when the student's sweep might not cover the
  answer. A wrong answer says so without revealing the right value.
- **A failed simulation does not stop marking.** Structural checks still
  report; checks that need results say what stopped them.
- The sheet title stands in for the Brookdale title block: each exercise
  checks it reads `LAB 04A` and so on.

### Reference diagram

Every lab has a **Reference diagram** button above the sheet. It opens a
floating window, drawn by the same renderer as the sheet but read-only:

- fix labs show the corrected circuit, simulate labs the supplied circuit
  with the handout's markers, draw labs the circuit to draw, and the
  explorations their starting circuit;
- drag the title bar (or focus it and use the arrow keys) to move it, drag
  the corner to resize it, drag inside it to pan, pinch or ⌘-scroll to zoom,
  Esc to close;
- it remembers its position and whether it was open; on a phone it docks
  along the bottom and starts closed;
- *The circuit in words* underneath lists every part, its value and the
  nodes it joins, as the text equivalent of the drawing.

**Zooming the diagram.** It is a viewer, with nothing to scroll, so a plain
scroll or a pinch zooms it; a double-click zooms in on the spot
(shift-double-click zooms out); the title bar has − and + buttons; and with
the window focused, + and − zoom and 0 fits. The viewer lets you in closer
than the editing sheet does.

**Pop out** opens at 85% of the screen, and after that at whatever size and
place the student last left it. The browser may still move a new window back
to the monitor the page is on; the size is always remembered. The popped-out
diagram fills its window however the in-page panel was sized: that panel keeps
its dragged size as inline styles, which the pop-out overrides.

**Pop out** moves the diagram into a browser window of its own, which can be
dragged to a second monitor and maximised there. The diagram itself moves,
not a copy, so it keeps panning, zooming and fitting, and it follows the
student to the next lab. Closing that window, pressing *Put back*, or Escape
brings it home; leaving the lab, or closing the page, closes it. The page's
stylesheets are copied into the new window, so it matches the theme. On a
phone the button is hidden: there is no second monitor, and a pop-out there
is only another tab.

The diagrams are data (`DIAGRAMS` in `src/labs.js`), not images, so they stay
crisp and follow dark mode. `test/labs101.mjs` loads each one onto the sheet
and requires it to pass its own lab. The window uses a store created with
`{ persist: false }`, so it can never autosave over the student's work.

### Adding a lab

Append to `ELEC101` (or a new array) in `src/labs.js` and give it a `group`
from `LAB_GROUPS`. A lab has a starter `circuit`, `tasks`, optional
`questions`, and `checks`. Most checks come from the `K` builders:

```js
K.title("08A"),
K.parts({ VS: { dc: 12, type: "V" }, R1: "1k", Q1: { model: "Q2N2222" } }),
K.wiring([["VS", ["IN", 0], true], ["R1", ["IN", "OUT"]]]),
K.noOpenEnds(),
K.dc("VS", 0, 10, 0.1),   // also K.ac, K.tran, K.op, K.param
K.probe("OUT", "OUT"),
K.sim("OUT reaches 5 V", (ctx) => ({ pass: Math.abs(ctx.vn("OUT") - 5) < 0.01, detail: "" }))
```

A node is written as `0` (ground), `"OUT"` (a net alias), `["R1", 1]` (a pin),
or `{ other: "R1", from: "IN" }` (whichever end of R1 is not on IN), so an
unnamed junction can still be described. Custom checks receive a context with
`vn(spec)`, `nodeTrace(spec, step)`, `trace(name, step)`, `at(trace, x)`,
`joins(label, specs, ordered)`, `span(label)`, `probeOn(spec)`,
`diffProbe(a, b)`, `currentProbe(label)`, `openEnds()`, `analysis`,
`answers`, and the older `v(label, pin)`, `i(label)` and `part(label)`.

Give it a reference diagram in `DIAGRAMS` (a `{ comps, wires, probes }`
circuit; without one the window shows the starting circuit), then add an
entry to `DIAGRAM_RUNS` in `test/labs101.mjs` with the title, analysis and
answers that go with it. The suite then proves the lab can be passed and that
its starting sheet cannot.

## Naming nodes, sweeping parameters

- **Net alias (K)** puts a name on a wire. Every alias with the same name is
  one node, and the name replaces the number in the netlist, so a probe reads
  `v(out)`. An alias called `0` or `GND` is ground.
- **Power symbol (P)** is the same thing drawn as PSpice's VCC_BAR. Rotate it
  180° for a VEE bar.
- **Parameter** defines a name that any value can use as `{NAME}`.
  *Parametric sweep* in the Analysis panel runs the whole analysis once per
  value (linear steps or a list, at most 12) and overlays the results.
  ngspice has no `.step`, so these really are separate runs, merged afterwards.
- **Diff probe (X)**: click the + side, then the − side. The trace is
  computed from the two node voltages, and works in AC too.
- **Current probes** now work on resistors, capacitors and diodes as well.
  Traces are named `i(r1)`. When volts and amps are both plotted they get
  separate panes, like PSpice's Add Plot to Window.
- **Show DC voltages** prints the operating-point voltage at each node, like
  PSpice's V button. The tags disappear as soon as the circuit changes.

- **Pulse source (Pulse)** is PSpice's VPULSE, with V1, V2, TD, TR, TF, PW
  and PER as separate fields.
- **Transformer (Xfmr)** is PSpice's XFORM_LINEAR: L1_VALUE, L2_VALUE and
  COUPLING, emitted as two inductors and a `K` card. Pins 1–2 are the
  primary, 3–4 the secondary; the dots mark pins 1 and 3.
- **Source names.** A source whose name does not start with V (RANDOM,
  SQUARE) is written `V_RANDOM` in the netlist, as PSpice does. A DC sweep
  can name it either way.
- **Axis ranges**, under the plot, are PSpice's User Defined data range: X,
  Y, and a second Y for the lower pane when volts and amps are stacked.
  Traces are clipped to the frame, the measurements cover the visible X
  range, and the ranges and the dB/magnitude/phase choice are saved with the
  circuit so labs can check them.

### Digital parts

This ngspice build has no XSPICE, so there are no event-driven digital
devices: an `A` line is an unknown device, and a `POLY` source makes the
engine exit fatally. Digital parts are therefore built from behavioural
sources (`src/digital.js`), as TTL looks from outside: 0 V is 0, 5 V is 1.

- **Gates** (Gate, Gate3, NOT) are smooth logic functions,
  `½(1 + tanh(4(v − 2.5)))` combined with ordinary algebra, driving the
  output through 1 kΩ into about 10 pF. The smoothness gives Newton a slope
  to follow; the RC is a 10 ns propagation delay. Each gate's capacitor is a
  few percent different, fixed by its name, because perfectly matched gates
  let a latch released from its forbidden state ring forever.
- **7473** is a real master–slave JK flip-flop built from nine of those
  gates, so its output changes as the clock falls and CLR̄ forces it to 0.
  *Initialize flip-flops to* in the Analysis panel is PSpice's option of the
  same name, emitted as `.ic` cards.
- **STIM1** takes PSpice's COMMAND list as `0s 0; 1m 1; 2m 0` and becomes a
  PWL source. **DigClock** takes OFFTIME, ONTIME, DELAY, STARTVAL and OPPVAL
  and becomes a PULSE source. Both switch in 10 ns. Slower edges leave the
  flip-flop's two latches half open together, and it changes on the wrong
  clock edge.
- **$D_HI** connects to a 5 V rail. Every gate input has a 1 MΩ pull-up to
  that rail, as a floating TTL input reads high, which also keeps an
  unconnected input solvable.
- Circuits made only of digital parts need no ground symbol, as in PSpice.
  An unused flip-flop output raises no warning.
- With digital parts on the sheet, a transient plot draws **logic lanes**: a
  0/1 strip per probe, top to bottom in the order the probes were placed.
- The palette has **Analog** and **Digital** tabs; opening a Lab 10 or 11
  exercise switches to Digital. Keyboard shortcuts reach every part either
  way.

### Noise, temperature and Fourier

- **Noise (.noise)** is an analysis type of its own: name the output node and
  the source the noise is referred back to, and the plot shows output and
  input noise against frequency. A 10 kΩ resistor comes out at the 12.8 nV/√Hz
  the textbook says it should.
- **Temperature sweep** runs the whole analysis once at each temperature in
  the list and overlays the results, with `.options temp=` per run. It
  combines with a parametric sweep, which is why the twelve-run cap matters.
- **Fourier** measures the harmonics of each probed trace over the last whole
  cycles of a transient run, and reports magnitude, relative size, phase and
  a THD figure. ngspice's own `.four` writes to its log rather than to
  vectors, so the arithmetic is done here: the waveform is resampled onto an
  even grid and correlated with a sine and cosine at each harmonic.

### More parts

Zener and Schottky diodes with their own symbols, a bridge rectifier (four
diodes in a diamond), a P-channel JFET, a battery, a test point, and signal,
earth and chassis ground symbols — all three of which are node 0, since the
symbol only says what kind of ground is meant.

Two behavioural parts worth describing:

- **Voltage regulator** (7805, 7812, LM317): the output follows its set
  voltage until the input comes within the dropout of it, after which it
  follows the input down. The LM317 holds 1.25 V above its adjust pin, so the
  usual two-resistor divider works as it does in life.
- **Comparator** (LM339) has an **open-collector** output: it pulls low when
  the inverting input is higher and otherwise lets go, so the circuit needs a
  pull-up resistor, exactly as the real part does.

A caution learned the hard way, in `BRIDGE`: SPICE reads a device's first
letter as its type, so the bridge's diodes are named `D…`. A diode called
`BR1_1` is taken for a behavioural source, and the engine exits on it.

### Printing

**Print**, above the sheet, gives two pages: the schematic with its title
block, then the plot with the measurements. Toolbars, panels, the netlist,
the hint bar and the dot grid are working tools and stay off paper. The sheet
is framed to the whole circuit while printing, whatever the student had
zoomed in on, and the view is put back afterwards.

### Copying a sheet as a lab diagram

**Copy as lab diagram**, in the Netlist panel, writes the sheet out as the
data a reference diagram is made of: parts, wires and probes, as JavaScript
ready to paste into `DIAGRAMS` in `src/labs.js`. Identifiers are dropped,
since they are handed out afresh on loading, and the title, analysis and plot
settings are noted in comments above it, because those belong to the lab
definition rather than to the diagram.

Draw the circuit, copy it, paste it. `test/labs101.mjs` checks the round trip:
a sheet copied out and loaded back is the same circuit.

### Typing readings back

Values and answers accept SPICE suffixes, and **µ** as well as **u**. The
plot prints readings as `-400.2µ`, so copying one into an answer box is the
natural move; before, the µ was ignored and the answer came out a millionfold
too large and was marked wrong with no hint why. The Greek mu (U+03BC) that
some keyboards produce works too.

### Plot cursors

Click the plot to place cursor A, shift-click for B. The readout under it
gives each visible trace at A, at B and the difference, with the gap along
the x axis in the heading — which is how the −3 dB points and rise times in
the labs get measured. Arrow keys nudge the cursor last placed, shift-arrow
by ten samples, Escape clears them. A new run clears them too, rather than
leaving them pointing at samples that no longer exist.

### Seven-segment display, shift register and friends

- **7447** decodes BCD to seven active-low segment drivers, for a
  common-anode display. Its outputs drive through 20 Ω rather than a gate's
  1 kΩ, because a display's current would otherwise drag them to mid-rail.
- **Seven-segment display** is an LED and a resistor per segment. Segments
  **light on the sheet** once a run says current is flowing, as does an
  **LED** part. Nothing lights until the run matches the drawing.
- **7474** D flip-flop and **74164** shift register, both built from the same
  behavioural gates. A part with no preset or clear pin passes null, which is
  not the same as a pin wired to ground: that asserts it, as a real one does.
- **Potentiometer** splits its resistance at the wiper (0 to 1) into two
  resistors that always add up to the whole.
- **AC source** is PSpice's VAC and VSIN in one: an AC magnitude for sweeps,
  and an amplitude and frequency for transient runs, drawn as a sine in a
  circle.

### Half-built sheets are refused

A pin with nothing on it has no path for current, and ngspice does not fail
on that: it iterates until something gives up, which freezes the page. A run
that finds a node with a single pin on it stops before starting and names the
pin. Ports, power symbols, net aliases and bus entries all count as
connections; a bus label does not, since a bus carries no current.

### 555 timer and dependent sources

The **555** is one part with eight pins, built the way the chip is: three
5 kΩ resistors dividing the supply, comparators at ⅓ and ⅔ of it, an SR
latch, an output stage and a discharge transistor. The comparators and latch
run at fixed 0/5 V levels internally, so they do not care what supply the
student picks; only the output and discharge stages refer to VCC and GND.
Choose NE555 for a bipolar output, which stops about 1.7 V short of the
supply, or 7555 for a CMOS one.

Two things worth telling students. The latch is given a starting state,
because a cross-coupled pair with no history sits balanced in the middle and
never starts. And an astable needs its timing capacitor to start discharged:
set the capacitor's initial condition, or tick *Start from the initial
conditions (uic)*, or the circuit powers up above the trigger level and sits
there. A 10k/10k/10n astable then runs at about 4.6 kHz against the data
sheet's 4.8 kHz, the difference being comparator delay.

**Dependent source** is one part with four kinds, as PSpice's E, G, H and F:
VCVS, VCCS, CCVS and CCCS. Control terminals on the left, the source in the
branch on the right, and a gain in V/V, siemens, ohms or A/A. The two
current-controlled kinds need a current to watch, so a 0 V sense source is
emitted across their control terminals — which is also why those terminals
are a short. A source named E1 keeps its name; one named AMP becomes E_AMP.

### Title block and submission sheet

**Title block** above the sheet draws a frame in the corner of the drawing
with the organization, the student's name, the course, the date and the
document name (the circuit's own title). It is deliberately generic: fill in
any institution. The details live under the sheet, in *Title block details*.

The block is drawn as part of the sheet, so *Export PNG* carries it with no
extra work. Its position follows the circuit's bounds measured from the
parts, not from what is drawn — measuring the drawing would include the
block and walk it down the page on every render. The student's name and
course stay with them when they open another lab; the toggle does not.

**Save submission sheet**, in the Lab panel, marks the work and then writes
one PNG holding the whole attempt: a header with the student and exercise,
the verdict, the schematic, the plot, every reading entered and every check
with the reason it passed or failed. It is built from the run that was just
marked, not a second one that might disagree, and it will not save without a
name.

Each sheet carries a short **check code** over the student, exercise, date
and score. It is a checksum, not a signature: it catches a sheet edited after
the fact and would not stop a determined forgery.

## Exams

An exam item is a lab with `exam: true`, and three differences.

**It is marked once.** *Check my work* becomes *Submit exam answer*: the
student gets a score and a sheet to hand in, not a list of what to fix. It
will not submit without a name on it.

**No reference diagram.** The question paper is the only picture.

**Its values follow the student.** `vary` maps a value to its choices, and
`variantFor` draws from them using a hash of the exam id and the student's
name: the same student always gets the same paper, and two students rarely
get the same one. A copied reading is the wrong reading. Because the values
differ per student, `tasks`, `circuit`, `questions` and `checks` may each be
written as a function of the variant, so all four can speak about the values
that student got.

**Marks.** Any check or question may carry `points:`; anything without one is
worth a mark. `scoreOf` totals them.

**The result code.** The student can see their own sheet, so the sheet cannot
list which checks failed: it carries the score and a code. Paste that into
*Mark a submitted answer sheet* in the Lab panel (full view) to see the
breakdown with the marks each check was worth. The code has a checksum, so an
edited one is refused rather than misread — that catches casual editing and
would not stop a determined forgery.

Two examples ship in `EXAMS` in `src/labs.js`: a fix-it midterm item and a
draw-it final item. Both are worth copying for new ones.

### What a student hands in

Submitting an exam shows the score, downloads the answer sheet, and puts the
**result code on screen with a copy button**. The code is on the sheet too,
but marking is done from text, not from a picture of text: students paste the
code into the hand-in alongside the PNG, and a class's worth goes into the
instructor panel in one go.

### Which build is this?

The footer carries a build stamp, written into `index.html` by a plugin in
`vite.config.js` and read back from the page. It goes through the HTML rather
than a `define`, because whether a bare identifier is substituted inside a
`typeof` check varies between bundler versions, and a stamp that quietly
reads "dev" is worse than no stamp: this is the one thing that tells a stale
deploy from a fresh one. The suite fails if it ever reads anything but a date.

### Marking a class

*Instructor: exams* in the Lab panel (full view) takes result codes. One code
gives that student's breakdown; a class's worth, one per line, gives a table
of names, exams, marks and dates, with unreadable codes listed rather than
dropped, and a **CSV** for the gradebook. Nothing leaves the machine.

### Exam packs

An exam written in `src/labs.js` needs a rebuild and a deploy. A pack is the
same exam as a JSON file: *Load exam pack* adds its items to the lab list on
that machine, and they survive a reload. `examples/midterm-pack.json` is a
working two-item pack to copy.

The parts of an exam that are already data come across as they are — tasks,
starting circuit, the values to vary, questions, marks. The checks cannot: a
file must not carry code to run. So a pack names checks from a vocabulary
(`CHECKS` in `src/exampack.js`: title, parts, wiring, pins, gate, noOpenEnds,
probe, probeOrder, analysis, nodeVoltage, gain, corner) and each is turned
into the builder that already exists.

Expressions such as `"VS*R2/(R1+R2)"` and `"1/(2*pi*R1*C1)"` are read by a
small parser in that file, never by eval: arithmetic, SPICE suffixes, a few
functions, and this student's own values. `{NAME}` placeholders are filled
anywhere in a pack — in task text, part values, wiring, even nested objects —
and a placeholder that stands alone becomes a number, so `"dc": "{VS}"` means
what `"dc": 12` means.

**An exam link is how a class gets the pack.** Students should not be
loading files while an exam clock runs: *Copy exam link* puts the whole pack
in a URL (the two-item example comes to about 1.5 kB, compressed), and
clicking it loads the exam and opens the first item, with the link cleared
from the address bar afterwards. Post it on the course page. A pack hosted as
a file can be linked as `…/index.html?pack=URL` instead, which keeps the link
short and lets the questions be changed without reissuing it.

`examples/elec101-midterm.json` is the ELEC 101 midterm: five items of 20
marks drawn from Labs 4 to 7 — fix the errors, draw and bias, DC sweep with a
differential probe, parametric sweep, and a transient read with a current
probe. `test/labs101.mjs` sits all five as a student would and requires 20 of
20 on each, which is the check that matters: an exam nobody can answer in
full is the one failure you cannot fix on the day.

A pack is checked when it loads, against a sample student: unknown check
names, formulas that cannot be worked out and missing fields are all listed
together, so a pack with two typos does not take two goes to fix.

### What an exam cannot do

This runs in the student's browser. Nothing here stops someone opening the
practice lab in another tab, loading a classmate's saved circuit, or editing
a PNG. Per-student values are the strongest defence, because they make copied
answers wrong. Anything higher-stakes wants the conditions you would use for
any in-browser exam: a proctored room or a lockdown browser.

### Lab view and full view

The button above the sheet switches between two views of the same tool.

**Lab view** shows the 24 parts the ELEC 101 labs use (`LAB_PARTS` in
`src/parts.js`, worked out from their reference diagrams) and hides the
netlist panel, the parts table, the instructor's *Copy as lab diagram*, and
the analyses the labs never run: noise, temperature sweep and Fourier.
**Full view** shows everything.

It only changes what is on screen. A circuit drawn in one view works in the
other, keyboard shortcuts still reach every part, and a part already on the
sheet stays in the palette whichever view is on, so nothing a student has
drawn can become unreachable.

Opening a lab switches to lab view; free build switches to full. Either can
be overridden with the button, and the choice is remembered until the context
changes again.

Two things stay visible in lab view on purpose. The **warnings** under the
parts table, because Lab 4A has students hunt its errors by them and 14B
expects the one about its missing ground. And the **netlist**, which Lab 6A
asks students to read: its task now tells them to press Full view for it.

### Palette icons

Each part button draws its own symbol, built from the same shape data the
sheet draws, so a new part gets an icon for free and an edited symbol keeps
its button in step. `PART_ICONS` in `src/parts.js` overrides that for the
few parts the rule serves badly: chips whose full symbol (a 74154 is 340
units tall) would shrink to a sliver, and label-like parts whose real symbol
is mostly text. Those are drawn in a 56 × 44 box.

The palette is one row that scrolls sideways rather than wrapping, since it
grows with every part added and a wrapped palette pushes the sheet down the
page. The written name stays under every icon, and the icons are `aria-hidden`:
the label is what names the button. Icons use `currentColor`, so they follow
dark mode and the pressed state. On a phone the palette scrolls sideways
rather than wrapping over the sheet.

### Buses, ports and mirroring (Lab 13 and 14)

- **Bus (Y)** draws a thick line that is not a net, as in PSpice: signals
  join it only by name. A net alias on a bus may be a bus name such as
  `D[0:15]`. A wire ending straight on a bus is flagged.
- **Bus entry** is the short diagonal from a wire to a bus. Its wire end is
  a connection; its other end must touch a bus.
- **Port** is PSpice's PORTLEFT/PORTRIGHT: a named connection drawn as an
  arrow. Ports, power symbols, net aliases and bus entries all count as a
  connection, so a signal that leaves the sheet by name is not "dangling".
- **⇆ and ⇅** mirror the selected parts left–right and top–bottom, before
  their rotation, as PSpice's Mirror Horizontally and Vertically do. Pins,
  text and symbols all follow.
- **74151A** and **74154** are in the Digital tab and simulate: the Lab 13
  multiplexer and demultiplexer recover a selected data line end to end.
- Net names may contain `+` and `-`: `vin+` becomes `vin_p` in the netlist
  and `vin-` becomes `vin_n`, so the two never merge.
- **N-channel JFET** uses the PSpice J2N3819 card, trimmed of the
  parameters this ngspice build exits on. D1N914 is in the diode models.

### PSpice models

`Q2N2222` (the card from the Lab 6 and 12 handouts), `Q2N3904`, `Q2N3906`
and `D1N750` are in the model lists. The LM324 part's *Model* is the Lab 12
handout's PSpice macromodel by default, as a subcircuit, with its two `POLY`
lines rewritten as the same polynomials in behavioural sources; *Behavioral*
is the simpler two-stage model. Lab 5A keeps the simple model. The D1N750 card is trimmed: the library
version's `Nbv`, `Ibvl` and `Nbvl` make this ngspice build exit fatally,
which takes the engine down for the rest of the session.

### The op-amp

The op-amp is emitted as a behavioural source whose output is clamped between
its rails:

```
BU1 3 0 V = max(-15, min(15, 200k*(0 - V(2))))
```

Set the open-loop gain and both rails on the part; use 0 for the negative rail
in a single-supply circuit. Because the rails are real, an overdriven amplifier
flattens against them instead of producing a physically impossible swing, and
the finite open-loop gain shows up where it should — an inverting stage built
from 1 kΩ and 10 kΩ measures 9.9995 rather than exactly 10, matching
10 / (1 + 11/200k).

Two notes for anyone extending this. ngspice's own `limit(x, lo, hi)` looks like
the obvious way to write the clamp, but it is **broken in this build**: it
silently returns the gain constant instead of a clamped value, with no error
raised. `max(lo, min(hi, x))` works and clips exactly. A `tanh` soft clip also
works and converges identically — including in a relaxation oscillator, where
the positive feedback loop landed within 0.13% of 1/(2RC·ln3) — but it
overshoots the rail slightly, so the hard clamp is what ships.

`V(0)` is not a legal node reference, so a grounded input is written as a
literal `0` in the expression.

### One modifier, one meaning

Detaching was briefly bound to Shift, which was a mistake worth recording.
Shift already meant "add to the selection", so shift-dragging a part that was
not yet selected first added it to the selection and then dragged *everything
selected*, wires left behind — two parts moving when the user grabbed one, and
a floating wire run left in the middle of the sheet. It also clashed with Shift
as the larger-step modifier for the arrow keys.

Modifiers now do exactly one thing each: **Shift** extends the selection and
takes bigger steps, **Alt** drags off a copy, **Command or Control** moves
without the wires.

### Alt is duplicate, not pan

Alt-drag used to pan. Now that there is a dedicated hand tool and middle-drag
still pans, Alt-drag is free for the more useful gesture of dragging off a copy.

## Known limits

- The three-pin op-amp has rails as fields rather than supply pins. The
  **LM324** part has real V+ and V− pins, a dominant pole for a 1 MHz
  gain-bandwidth, and an output that stops short of each supply. Neither has
  a slew-rate limit, input offset or output resistance.
- The LM324 is two behavioural stages, not one clamped expression. Clamping
  inside the gain expression leaves the loop gain at zero on ngspice's first
  iteration, when both supplies still read 0 V, and the operating point never
  converges.
- Resistor and capacitor currents come from `.save @r1[i]` in DC and
  transient runs. Asking for them in an AC run hangs this ngspice build, so in
  AC they are calculated from the node voltages instead.
- A parametric sweep is capped at 12 runs. Transient runs with different
  timesteps are resampled onto the first run's time points before overlaying.
- The switch is emitted as a resistor (1 mΩ closed, 1 GΩ open) named `R` +
  its label, so `SW1` appears in the netlist as `RSW1`.
- MOSFET models are Level 1 and are for teaching behaviour, not device accuracy.

## Licence and credits

Simulation by [ngspice](https://ngspice.sourceforge.io/) via
[eecircuit-engine](https://github.com/eelab-dev/EEcircuit-engine) (MIT).
Built for Engineering & Technology, Brookdale Community College.

### An exam with its own picture

An exam item may carry a `diagram`: the finished circuit, in the same form as
a fix-it item's `circuit`. It is shown in the Reference diagram window, drawn
with that student's own values, so the exam needs no question paper.
Placeholders such as `{R1}` are filled in the picture exactly as they are in
the tasks. An item without a `diagram` shows no picture, as before.

A pack placed in `public/exams/` is deployed with the site and opened with a
short link: `…/Q-Circuits/?pack=exams/elec101-final.json`. It does not appear
in the lab list until that link is used.

The tasks, the questions, the picture and any untouched values on a supplied
sheet all follow the student's name as it is typed, so what is on screen is
always what the marking will use.
