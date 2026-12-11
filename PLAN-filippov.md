# Filippov Phase Portrait Sketcher – plan and implementation notes

Companion to [PLAN.md](PLAN.md); the Filippov variant shares all code with the standard tool. User guide: [HELP-filippov.md](HELP-filippov.md).

## Requests

### F1 – feasibility (Round 27 of PLAN.md)
> Is it feasible to create a version of this tool that also accommodates piecewise smooth planar ODEs that follow the Filippov convention, with discontinuity surfaces, attracting/repelling sliding, crossing etc to help create portraits such as those in https://www.math.uu.nl/publications/preprints/1227.pdf
> This should be a separate tool as the new items are not necessary for the standard case.
> So, this would also need a separate HELP.md and PLAN.md. I am not sure this should be a separate repo. What is most practical?

The reference is Yu.A. Kuznetsov, S. Rinaldi, A. Gragnani, *One-parameter bifurcations in planar Filippov systems* (Utrecht preprint 1227, 2002). Its figures use: the discontinuity boundary Σ splitting S₁/S₂; crossing and (stable/unstable) sliding sets; visible/invisible tangent points, two-folds; pseudo-equilibria (pseudo-saddle/node/focus); boundary equilibria; sliding and crossing cycles; sliding orbits.

Answer: feasible, as a mode of the same code in the same repository (not a separate repo, which would duplicate the engine, and not split into several script files, which would break the single-file offline use):
* `filippov.html` opens `index.html?filippov`; drawings carry `doc.mode = 'filippov'`; the extra tools appear only for such drawings.
* Separate `HELP-filippov.md` and `PLAN-filippov.md`.
* Stages: (1) mode + straight Σ with segment types, first checks; (2) point glyphs on Σ and snapping/attachment; (3) sliding/crossing cycles and further checks; (4) refinements (curved or several Σ).

### F2 – stage 1
> The drawing convention in the paper is not particularly good. Your suggestion feels better (not sure until it is seen). Many cases have only a straight discontinuity lines. So, do this first.

Convention: crossing = thin line (optional crossing arrows); attracting sliding = thick solid; repelling sliding = thick dashed; arrows on sliding segments show the sliding flow.

### F3 – first feedback
> I have tried the test file in claude outputs. Two things:
> * good to use another symbol for the boundary between the different Sigma segments;
> * when selecting a trajectory that should have an end on a sliding segment, it's end is free (consequently moves away when one adjusts the trajectory elsewhere).
> The main folder can be changed to add the new file(s).

* Division points are drawn as a short bar across Σ (`sgTick`: ±7 units along n, width 1.8; TikZ the same), instead of an open circle that looked like an equilibrium. The ◇ editing handle is unchanged.
* Trajectory ends can be attached to Σ:
  * binding `{el: Σ.id, t}` with t ∈ [0,1] along the whole line, so adding or removing division points does not disturb it;
  * `findSnap` returns it, `resolveTraj` places the end at `sgPt(Σ,t)`, and `compat` accepts it (the Σ checks judge the segment type);
  * a reflection of Σ maps attached `t → 1−t`;
  * the panel names the segment type;
  * `settleSigma()` (start of `resolveAll`) attaches free ends lying within 0.5 units of a Σ, which also upgrades older drawings such as the demo file.

### F4 – demo example (Round 29 of PLAN.md)
> Create two non-trivial demo examples: one for Filippov, e,g, a sequence that is qualitatively like the sliding disconnection (fig15 from the preprint) …

The paper's description of Fig. 15: before the bifurcation a sliding cycle L has one sliding segment. At α = 0 a double tangency T₀ appears inside it, and afterwards two tangent points T₁, T₂ interrupt the sliding, so L has two sliding segments. The local model is f⁽¹⁾ = (1, ±(α + x₁²)), f⁽²⁾ = (0, −1), H = x₂. Only the figure's labels could be extracted, not the drawing.

`example-filippov-sliding-disconnection.phase.json`, three panels:
* Σ horizontal, S₁ above with f⁽²⁾-like flow onto Σ, S₂ below with f⁽¹⁾ = (1, x₁² − α) (the sign chosen so that α < 0 gives one sliding segment).
* L slides to the right and leaves Σ at a visible fold F, returning from above. An unstable focus inside spirals out onto the sliding segment.
* α < 0: attracting sliding segment up to F.
* α = 0: double tangency T₀ (a division point) with the tangent f⁽¹⁾ orbit arriving from below.
* α > 0: visible fold T₁ (from below), a crossing segment S₁ → S₂, an invisible fold T₂.
  * L leaves Σ at T₁, dips below Σ and lands on the second sliding segment at 2|x_T|, as from the cubic x₂ = (x₁³ − x_T³)/3 − α(x₁ − x_T).
  * The local model makes T₂ invisible; the tool's text extraction called both points visible, which could not be checked against the drawing.
* No consistency problems or warnings.

## Stage 1 implementation

**Mode.**
* `FPAGE = /[?&]filippov\b/.test(location.search)`; `newDoc()` adds `mode:'filippov'` on that page; `loadDoc` merges into `newDoc()`, so files opened there become Filippov drawings.
* `fmode() = doc.mode === 'filippov'`. `refresh()` calls `applyModeUI()` when the mode differs from `st.uiMode`: rebuilds the tool bar (tools flagged `'f'` in `TOOLS` only in Filippov mode), toggles `body.fmode` (CSS hides `.fonly` help rows otherwise), and sets the title (`appName()`).
* Autosave key `phaseplane-filippov-autosave:` on the Filippov page (the legacy single-slot key is read only by the standard page).

**Element `sigma`.**
* `{id, type:'sigma', x0,y0,x1,y1, cuts:[t…], segs:[{kind:'cross'|'attr'|'rep', dir}]}` with `segs.length = cuts.length + 1`, cuts strictly increasing in (0,1).
* `u` = unit vector from start to end; `n = (u.y, −u.x)` points into **S₁** (for a left-to-right line on screen, S₁ is above). `sgSide(p) = (p−a)·n` (> 0 in S₁).
* Crossing segment: `dir = 1` S₁→S₂, `−1` S₂→S₁, `0` unspecified. Sliding segment: `dir = ±1` sliding flow along ±u, 0 unspecified.
* Drawing (`renderElement`, shared by SVG/PNG/PDF): per segment a line of width 1.3 (crossing) or 4 (sliding) × base scale; repelling dashed 9/6. `sgMarks` gives crossing marks (spacing 70, short transversal line + arrowhead pointing into the target side) and sliding arrowheads (one per 150 units, 13×10). Division points: short bars across Σ (F3; originally open circles).
* TikZ: the same lines/marks (arrowheads as filled polygons), division points as short bars.
* `ORDER.sigma = 0.5` (above boundaries, below orbits and trajectories). `elBBox`, `affine` (a reflection reverses the line: endpoints swapped, cuts `t → 1−t` reversed, segments reversed, sliding `dir` negated, crossing `dir` kept – this keeps S₁ on the image of the S₁ side). Fill barriers include Σ.

**Editing.**
* Tool `sigma` (key `D`): drag; `sgSnapEnd` snaps the direction to multiples of 45° within 5° (always with Shift). On release, Σ plus three labels (`$S_1$`, `$S_2$` on the ±n sides near the end point, `$\Sigma$` beyond the end) are added, and the tool switches to Select.
* Overlay of a selected Σ: square end handles `sgE:i` (drag with the same angle snap), diamond division-point handles `sgC:i` (drag along Σ, clamped 0.01 from the neighbours), segment numbers on the −n side when there are several segments, highlight of `st.selSeg`. Larger invisible targets on tablets.
* Double-tap on Σ: `sgAddCut` (refused within 10 px of an end or another division point; the new segment copies the split one). Delete: `sgDelCut` via `Delete`/`Backspace` with `st.selCut`, or the panel button.
* A tap (move drag without movement) on a single selected Σ sets `st.selSeg`.
* Panel: one row per segment with a type select (`data-sgkind`) and a direction select (`data-sgdir`; options depend on the type, sliding arrows use the on-screen direction of ±u, `sgArrowChar`). Changing between crossing and sliding resets `dir` to 0.
* `findSnap` offers the projection onto Σ for trajectory ends (`sigma:true`, no binding); `applySnap` moves the end node there and clears its binding.

**Checks (`validate`).** For each Σ and each trajectory/cycle polyline (`flatten`; flow direction = node order, times `dir` for cycles):
* Points within 0.5 units of the line count as "on Σ" and are skipped; a crossing is a change of the last non-zero side. The crossing point (linear interpolation) must project into the segment range. Crossing a sliding segment → error `sgslide`. Crossing a crossing segment with `dir ≠ 0` from the wrong side → error `sgdir`.
* Trajectory ends within 1.5 units of Σ: end on a repelling or start on an attracting segment → `sgend`. On a crossing segment with a direction, the side of the nearest off-Σ point decides: arriving from the target side, or leaving into the source side → `sgend`.
* The index warning is skipped for orbits/closed boundaries that meet a Σ (`meetsSigma`: points on both sides within the segment range, or a point on Σ).

**Tests (stage 1).**
* The standard page shows no Σ tool, and all sample files export byte-identical SVG and TikZ to the previous commit.
* On the Filippov page:
  * Σ drawn slightly tilted snaps to horizontal; labels are placed with it.
  * Two double-clicks give three segments; set to crossing (S₁→S₂), attracting (→), repelling (←).
  * Six trajectories were drawn: correct crossing, crossing against the direction (error), crossing attracting sliding (error), ending on attracting (OK, snapped), ending on repelling (error, snapped), starting on repelling (OK).
  * An orbit across Σ gets no index warning.
  * Division-point drag and delete work; mirroring keeps the semantics.
  * TikZ compiles; the direct PDF passes qpdf.
* The standard page opening a Filippov file switches to the Filippov tools; New switches back. Autosaves are separate.

## Next stages (not done)

1. Point glyphs on Σ with their own semantics, placed at division points: fold (visible/invisible, from S₁/S₂), two-fold, pseudo-node/saddle/focus (stable/unstable), boundary equilibrium. Attachment of trajectory ends to Σ (binding with parameter t, so ends follow when Σ moves), and to these points.
2. Checks: sliding direction changes only at pseudo-equilibria, folds or ends; folds separate crossing and sliding segments; visible folds have a trajectory tangent from the correct side.
3. Sliding orbits and sliding cycles (trajectory pieces along Σ), crossing cycles across several segments.
4. Curved Σ (Bézier, using the existing path code) and several lines with intersections.
