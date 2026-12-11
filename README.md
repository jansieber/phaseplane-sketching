# Phase Portrait Sketcher

A browser tool for sketching qualitative phase portraits of planar flows, as used in a dynamical systems course. The tool checks that the picture is topologically consistent, for example that trajectories do not cross and that every attachment respects the direction of the flow.

**▶ [Open the app](https://jansieber.github.io/phaseplane-sketching/)** – runs in any modern browser, including iPad and Android tablets.

**▶ [Open the Filippov variant](https://jansieber.github.io/phaseplane-sketching/filippov.html)** – for piecewise-smooth systems (Filippov convention): a discontinuity line Σ with crossing, attracting-sliding and repelling-sliding segments, with its own checks. Work in progress; see [HELP-filippov.md](HELP-filippov.md).

<img src="examples/fish_phase.png" alt="Example phase portrait" width="50%"/>

## Features

* Trajectories as editable Bézier curves, drawn freehand or with a pen. Their ends snap to equilibria, separatrices, periodic orbits and boundaries; trajectories can be joined and split.
* Sinks, sources, foci and saddles with four separatrix terminals; stable, unstable and semi-stable periodic orbits; inflow and outflow boundaries for trapping regions.
* Consistency checks: crossings, flow direction, and the index sum inside orbits. Inconsistent edits can optionally be refused.
* A structural-stability switch. When it is off, codimension-one elements are allowed: saddle-nodes, semi-stable orbits and saddle connections.
* Per-element colours and line widths, and background fills that colour basins of attraction with one tap.
* Export to PDF cropped for LaTeX, TikZ, SVG and PNG, plus printing.
* Copy and paste of sketches between drawings, and copying images to the clipboard for note-taking apps.
* A single self-contained `index.html` with no dependencies. It also works offline: download it and open it from disk.

## Documentation

* [HELP.md](HELP.md) – user guide: tools, keyboard shortcuts, consistency checks, files and export.
* [PLAN.md](PLAN.md) – requirements, design decisions and implementation notes.
* [HELP-filippov.md](HELP-filippov.md), [PLAN-filippov.md](PLAN-filippov.md) – the same for the Filippov variant (`filippov.html`, which opens `index.html?filippov`).
* [examples/phaseplane-examples.json](examples/phaseplane-examples.json) – example drawings; load them via *Library… → Import…*.
* [examples/example-bogdanov-takens.phase.json](examples/example-bogdanov-takens.phase.json) – the unfolding of a Bogdanov–Takens point: qualitative bifurcation diagram with the eight phase portraits of its regions and curves ([PNG preview](examples/example-bogdanov-takens.png), [PDF](examples/example-bogdanov-takens.pdf)). Open it with *Open…*.
* [examples/example-filippov-sliding-disconnection.phase.json](examples/example-filippov-sliding-disconnection.phase.json) – Filippov example: sliding disconnection of a sliding cycle, before / at / after ([PNG preview](examples/example-filippov-sliding-disconnection.png), [PDF](examples/example-filippov-sliding-disconnection.pdf)). Opens in the Filippov tool.
