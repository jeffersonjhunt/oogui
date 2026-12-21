OOGUI, the One Off graphical UI library
=======================================

OOGUI gives OO-2 desktop applications graphical windows, controls, widgets and themes, and a desktop's event loop.
It is the graphical counterpart of OOUI, the text UI library that ships with OODOS, and follows OOUI's event records
and control concepts where it can, so an app can move from a text UI to a graphical one without a rewrite.

**Where it sits.** Desktop apps link OOGUI; OOGUI draws through OOGS (repository `oogs`: display, surfaces, drawing,
fonts, input and timing), which calls OODOS 2. OOGUI adds no hardware code of its own, and OOGS never depends on it,
so a game links OOGS alone. OOGUI lives outside OODOS.

OOGUI is part of the One Off Computer System (OOCS): the repository `oocs` holds what crosses the repositories.

**Status:** design; no code yet. The early outline is the oocs wiki page "OOGUI design", tracked by this repository's
issue 1 (oogui#1). OOGUI's own design starts once OOGS's first two steps (G1 and G2) are merged; the work is on the
OOCS project board on Gitea.

Licence and trademarks
----------------------

MIT ([LICENSE](LICENSE)); [THIRD-PARTY.md](THIRD-PARTY.md) lists what was taken from others (nothing yet). The One Off
names and logos (OOGUI and the rest) are trademarks of One Off Endeavors, LLC, not under the licence:
[TRADEMARKS.md](TRADEMARKS.md).
