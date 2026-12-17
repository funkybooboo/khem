# The khem-view GUI story

A graphical viewer for khem runs. Status: NOT STARTED and
unscheduled (roadmap horizon, not queue) - this file records
intent and the questions that must be answered before any code,
not the answers. Opened 2026-12-18 at the owner's request:
"khem gets a GUI eventually, built with a Rust UI framework;
web vs desktop is undecided; lots of mocks before committing to
anything."

The whole story rests on decisions already made:

- Viewers are separate pipe consumers (identity guardrail;
  [ADR-0004](../../docs/build/adr/0004-ndjson-event-stream-public-contract.md),
  [ADR-0008](../../docs/build/adr/0008-workspace-crate-layout.md)).
  The GUI NEVER links the engine; it reads the NDJSON stream
  (and, once phase 3 lands save/load, the save files). The
  runtime keeps no graphics - that guardrail does not move.
- The Rust UI framework is an owner requirement, not a
  conclusion. The Rust part is decided; everything else about
  it is open.
- Zero registry dependencies is the kernel's rule, and a GUI
  framework is a large dependency tree (winit/wgpu/eframe and
  friends easily pull 100+ transitive crates). This is the
  story's central tension and needs its own ADR before any
  dependency is added: the likely shape is an exception scoped
  to the viewer crate(s) only - simulation crates stay
  dependency-free, instant CI and determinism untouched - but
  that is a decision for this story's research phase, made by
  the owner, recorded as an ADR. Until then nothing is assumed.

## Why a GUI at all

The NDJSON stream is the contract, and "anything that reads the
stream is a valid viewer, including jq" - but a long-running
evolution experiment is a thing a human wants to SEE: the pond
congealing, molecules forming, the census moving. The gates are
measured by the harness, never by eyeballing a viewer
(plans/README.md), so the GUI is an instrument for intuition and
presentation, not evidence. That bounds how much correctness it
owes: a wrong frame count is a viewer bug; a wrong physics claim
is not the GUI's to make.

## The data-supply gap (the one engine-side decision)

The current stream (spec 3.3) carries summaries and bond
coordinates - no per-atom position frames. A live 3D view needs
geometry. Candidate answers, to be researched when this story
activates:

- a new additive event type (per 3.4, within v:2 the contract
  only grows additively) - e.g. a "frame" or "snapshot" event
  with per-atom positions, gated by an output knob and a
  frame_interval, so the default stream stays lean and the
  determinism/golden-hash story is unaffected (the observer's
  output path, not the tick loop)
- reading phase-3 save files for recorded-run viewing, with no
  stream changes at all
- both: live tail via frames, scrubbing via saves

Whatever is chosen must keep the stream cheap by default
(fidelity philosophy: cheapness is first-class) and must be
specified in the runtime spec in the same commit as any code.

## Desktop vs web (undecided, deliberately)

The story's biggest fork. Candidate Rust options on each side,
named only to scope the research - none endorsed:

- Desktop: egui/eframe (immediate mode, weak native widgets),
  iced (retained, Elm-ish), slint (declarative, dual desktop/
  embedded), vizia.
- Web: compile the viewer core to WASM (dioxus, leptos, yew)
  rendering in a browser, engine streaming NDJSON over a pipe or
  websocket; or tauri (desktop shell, web-tech inside) as a
  hybrid.

What the research must weigh, khem-specifically:

- 3D rendering is load-bearing. The core of this GUI is a 3D
  atom/bond scene with orbit/zoom and periodic-boundary display.
  That favors frameworks with a real 3D story (wgpu-based, or
  the browser's WebGL/WebGPU via three.js-style rendering) and
  counts against pure-2D widget sets.
- The stream is the product: whichever shell, the heart is a
  NDJSON consumer with backpressure sense (a 10k-atom frame
  event at 60 Hz is a lot of JSON; a desktop app can also read
  save files directly, a browser mostly cannot).
- Laptop-runnable, no server requirement for the default path
  (matches the no-GPU/no-infrastructure guardrails in spirit).
- Maintenance weight: a browser toolchain (wasm-bindgen, node
  build steps) is a permanent tax on a repo that today has
  instant CI and zero dependencies; a desktop framework pulls
  its own large tree. Both routes hit the dependency ADR.

## What the UI roughly looks like (to be mocked, not committed)

First sketches only - the real designs come from the mock phase,
and the mocks come before the framework choice:

- a 3D viewport: atoms as element-colored spheres, bonds as
  sticks, the periodic box drawn honestly (wrapped bonds and
  seam-crossing molecules displayed, not hidden), camera
  orbit/zoom/pan, maybe a slice/clipping control for the slab
  world
- playback: either live-tail a running stream (khem | khem-view
  ... style, or a socket later) or open a recorded run and
  scrub/play it like a timeline
- a side panel of observables the stream already carries:
  census (free atoms by element), molecule size distribution,
  temperature/pressure, ticks-per-second - charts, not just
  numbers
- an event feed: bond_formed/bond_broken/notable lines,
  clickable to jump the viewport to the event's coordinates
  (the bond events already carry x/y/z)
- OUT OF SCOPE (probably - flag if this changes): anything that
  writes back to the engine. Run configuration is phase-4 .kem
  file territory; the GUI is eyes, not hands. If a controller
  surface is ever wanted, that is a separate decision with its
  own ADR, not a quiet feature creep here.

## The order of work when the story activates

1. Mocks, many and cheap: wireframes and throwaway prototypes
   (paper, drawing tools, or screenshot-grade HTML - the medium
   does not matter, the iterations do). Mock the viewport, the
   panel, the playback model, the desktop and the web shell.
   No framework is chosen during the mock phase; mocks exist to
   make the choice with evidence.
2. The research memo: desktop vs web, framework candidates,
   the 3D-rendering question, the dependency-tree audit for the
   finalists, the data-supply decision. Goes in
   docs/build/research/ with the other memos.
3. The decision ADRs, owner-signed: the framework, the
   dependency exception scope, the stream/saves data supply.
   Only after these does a crate exist.
4. The build: a khem-view crate in the workspace's tool-family
   slot (ADR-0008's future-bins tier), consuming the stream
   only, CI-staged like any other crate.

Until step 2 starts, nothing here is a commitment - not the
framework, not the shape, not desktop-vs-web, not even the
data-supply route. This file's job is to keep the questions
from being forgotten.
