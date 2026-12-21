# OOGUI design outline

Status: proposed, 2026-12-21. An early outline: OOGUI's own design starts once OOGS's G1 and G2 are merged.

## Purpose and scope

OOGUI gives OO-2 desktop applications graphical windows, controls, widgets and themes, and a desktop's event loop.
It is the graphical counterpart of OOUI, the text UI library that ships with OODOS. Like OOGS, it lives in its own
repo, outside OODOS (decided 2026-12-21).

## Where it sits

```mermaid
flowchart TD
    apps["Desktop apps"] --> oogui["OOGUI (repo oogui)<br/>windows, controls, widgets, themes"]
    oogui --> gs["OOGS (repo oogs)<br/>display, surfaces, drawing, input, timing"]
    gs --> os["OODOS 2<br/>ships OOUI, the text UI library"]
```

- **Dependencies only point down.** OOGUI uses OOGS; OOGS never knows OOGUI exists, so games link OOGS alone.
- **OOGUI draws through OOGS.** Display and modes, surfaces, draw lists, fonts and text, the pointer and input all
  come from OOGS (its design: oogs `docs/design.md`). OOGUI adds no hardware code of its own.
- **OOUI's model where it can.** The same event records and control concepts as OOUI, so an app can move from a
  text UI to a graphical one without a rewrite.
- **OODOS keeps mechanism.** Display ownership and cleanup however a program ends stay in OODOS 2.

## What it needs underneath

| From | What | Status |
| --- | --- | --- |
| OOGS G1 | display, surfaces, transfers, input, frame clock | planned |
| OOGS G2 | draw lists, fonts and text | planned |
| Video card | hardware mouse pointer, text cursor | in the spec |
| Video card | 1024×768 mode | tier 2, proposed |
| Video card | RGB565 and ARGB8888 surfaces | tier 2, proposed |
| Video card | windowed aperture, for scattered updates on a large screen | tier 3, proposed |

## Open questions

- [ ] Linking: static, as OOGS (with the same versioned entry point), or loadable?
- [ ] How close to OOUI: the same calls and records, or the same concepts only?
- [ ] The first widget set: which controls ship first?
- [ ] Redraw model: dirty rectangles redrawn by commands, or windows kept as surfaces and composited?
- [ ] Colour depth for the desktop: I8 with a palette, or RGB444 and deeper once the card has it?
- [ ] One app at a time (as OODOS's display is held today), or several windows from several programs?
