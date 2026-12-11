# Filippov Phase Portrait Sketcher – Help

A variant of the [Phase Portrait Sketcher](HELP.md) for **piecewise-smooth planar systems with the Filippov convention**: the plane is split by a discontinuity line Σ into the regions S₁ and S₂. On Σ the flow either crosses from one side to the other, or slides along Σ (attracting or repelling sliding).

Everything in [HELP.md](HELP.md) applies unchanged: trajectories, equilibria, orbits, labels, colours, annotations, fills, export, tablet use. This page describes only the additions.

*Status: stage 1. Σ is a straight line, divided into crossing and sliding segments; see "Not yet available" below.*

## Opening the Filippov tool

* Open **`filippov.html`** (online: `https://jansieber.github.io/phaseplane-sketching/filippov.html`, or the file from the repository; offline from disk works too). It opens `index.html?filippov`; the title bar reads *Filippov Phase Portrait Sketcher*.
* Every drawing made or opened there is marked as a Filippov drawing (`"mode": "filippov"` in the `.phase.json` file). The standard tool, opened on such a file, switches to the Filippov tools by itself; *New* in the standard tool returns to a standard drawing.
* The two tools keep separate automatic backups in the browser, so they do not overwrite each other's last drawing.
* Example: [`examples/example-filippov-sliding-disconnection.phase.json`](examples/example-filippov-sliding-disconnection.phase.json) ([PNG](examples/example-filippov-sliding-disconnection.png), [PDF](examples/example-filippov-sliding-disconnection.pdf)) – the sliding disconnection of a sliding cycle L (before, at and after a double tangency T₀ appears inside its sliding segment; afterwards L dips below Σ between a visible fold T₁ and an invisible fold T₂). The folds are marked by division points and labels until fold symbols exist (stage 2).
* Example: [`examples/filippov-demo.phase.json`](examples/filippov-demo.phase.json) – crossing segment, fold point T, attracting sliding towards a pseudo-node P; open it in the Filippov tool.

## The discontinuity line Σ (tool `D`)

* **Draw:** drag a straight line. It snaps to horizontal, vertical and 45° when within 5° (always with Shift). Three labels are placed with it, *S₁*, *S₂* and *Σ*; they are ordinary labels that can be moved, edited or deleted.
* **Sides:** S₁ is the side on the left when looking along Σ from its start point to its end point; for a line drawn from left to right, S₁ is above. The S₁/S₂ labels placed with Σ show this.
* **Segments:** double-tap (double-click) Σ to add a **division point**, drawn as a short bar across Σ (while Σ is selected it has a ◇ handle); it divides one segment into two with the same settings. Select Σ to see the segment numbers on the drawing, drag ◇ along Σ, or drag the square end handles to change the end points. To remove a division point, select it and press `Delete` or use *Delete division point* in the panel (the two segments merge into the first one's settings). Tapping a segment of a selected Σ highlights its row in the panel.
* **Segment type and direction** (panel, one row per segment):
  * **crossing** – thin line. Direction *S₁ → S₂* or *S₂ → S₁* adds small crossing arrows; *—* leaves it unspecified.
  * **attracting** sliding – thick solid line. Direction *→ / ← sliding* adds arrows for the sliding flow along Σ.
  * **repelling** sliding – thick dashed line, with optional sliding arrows as above.
* Σ is moved, scaled, rotated and mirrored like other elements; mirroring keeps S₁/S₂ and all directions meaningful.
* Colour applies as for other elements (line, arrows and ◇).

## Trajectories and Σ

* With the magnet on, the free end of a trajectory snaps onto Σ and is **attached** to it: it stays on Σ while the trajectory is edited elsewhere, and follows when Σ is moved, stretched or mirrored. The trajectory's panel shows the attachment and the type of the segment, e.g. *End: discontinuity line Σ #1 (attracting sliding segment)*. Drag the end away from Σ to detach it.
* Free ends that already lie exactly on Σ (e.g. in drawings made before attachment existed) are attached automatically.
* A trajectory may cross Σ with a corner – draw it with the pen or add a corner node there – or be drawn as two pieces that meet on Σ.

## Consistency checks for Σ

Errors (red marks, listed under *Consistency*):

* a trajectory or periodic orbit **crosses a sliding segment** (attracting or repelling);
* a trajectory or orbit crosses a **crossing segment against its direction** (when a direction is set);
* a trajectory **ends on a repelling** sliding segment, or **starts on an attracting** one;
* a trajectory ends on a crossing segment from the side the flow crosses into, or starts on it into the side the flow comes from (when a direction is set).

Touching Σ without crossing is allowed. The index check (index sum 1 inside a periodic orbit) is skipped for orbits that meet Σ, since it does not apply across a discontinuity. A periodic orbit that crosses Σ must pass through segments of opposite crossing directions – a single crossing segment crossed both ways is reported.

## Not yet available (planned)

* Glyphs for the special points on Σ: visible/invisible tangency (fold) points, two-folds, pseudo-equilibria (pseudo-node, pseudo-saddle, pseudo-focus) and boundary equilibria. For now, a division point plus a label marks such a point.
* Sliding orbits as their own elements, sliding cycles, and checks involving them (e.g. sliding direction changing only at pseudo-equilibria or folds).
* Several or curved discontinuity lines. Several straight lines can be drawn, but intersections are not treated specially.
