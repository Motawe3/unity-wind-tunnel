# Next steps: known issues and suggested fixes

Written 2026-12-22 from a review of `Lbm.compute` and `Voxelize.compute` at `7842afa`.

**How far to trust this.** Issues 1 and 2 were reproduced on a small CPU port of the shader
maths (laminar flow, LES off, double or single precision, no FP16 packing). Nothing here has been run
in Unity yet, and none of the fixes are implemented. Issues 3 to 5 come from reading the code
and docs.

| # | Issue | Affects | Status |
|---|---|---|---|
| 1 | Interpolated walls do not know where the wall is | `interpolatedWalls` on | Reproduced on CPU port |
| 2 | Moving-wall term is scaled down when `q < 0.5` | `interpolatedWalls` + soft voxels + rotating wheels | Reproduced on CPU port |
| 3 | Rolling road has not been re-verified | `MovingBelt`, rotating wheels | Open, already listed as Stage 5a |
| 4 | Fixed iteration caps in the flood fills | Long winding passages | From reading, not reproduced |
| 5 | Docs disagree with the code and each other | Readers | Confirmed by reading |

`interpolatedWalls` is off by default, so issues 1 and 2 do not affect default runs.

---

## 1. Interpolated walls do not know where the wall is

**Where:** `ComputeCoverage` in `Voxelize.compute` (`subCell`), and the `q` calculation in the
bounce-back branch of `LbmStep` in `Lbm.compute`.

**Problem.** `_SurfaceFraction` is meant to be the solid fraction of a cell. It is computed
from `_SubMask`, which marks the sub-boxes the surface *touches*, not the ones *inside* the
body. A flat wall normally touches one layer of sub-boxes, giving 9/27 wherever it sits in the
cell. With soft voxels off, the fluid side is 0, so `q = 0.5 / 0.333 = 1.5`, which is clamped
to 0.98.

Flat, axis-aligned wall:

| True wall distance (cells) | 0.60 | 0.75 | 0.90 | 1.05 | 1.20 | 1.40 |
|---|---|---|---|---|---|---|
| Shader `q` | 0.98 | 0.98 | 0.98 | 0.98 | 0.98 | 0.98 |

On a sphere of radius 10.6 cells, 75 % of links were at the clamp.

There is a second half to this. Every cell the surface touches is marked solid, so the true
distance is often more than one cell (81 % of links on that sphere). Correcting the fraction
alone cannot represent those walls, because `q` cannot exceed 1.

**What it puts in doubt.** The Stage 1 results in `IMPROVEMENT-PLAN.md` compared half-way
walls with walls at a nearly constant 0.98, not with true sub-cell placement:

- The sphere's 8.1 % improvement may largely be the body shrinking by about half a cell per
  side. At 46.9 mm cells that removes about 9 % of its frontal area, while Cd is still divided
  by the original area. The cube's smaller change does not settle it either way.
- The unmoved Ahmed result does not rule out geometry representation. That conclusion, and
  the reasoning built on it in section 5 of the plan, needs re-testing. The separate
  effective-Reynolds-number measurements do not depend on `q` in the runs without
  interpolated walls.

**Suggested fix.** Compute the wall distance from the triangles during voxelization:

1. For each lattice link near the surface, intersect the segment between the two cell centres
   with the triangles and store the nearest hit as `q`.
2. Treat a link as blocked when it is cut, instead of when the neighbour is a surface cell.
   Only enclosed cells need to be solid.
3. Store `q` for near-surface cells only, through an index buffer. A dense per-link buffer
   would cost too much memory.
4. Keep half-way bounce-back as the fallback where the next cell away from the wall is also
   blocked.

**Evidence for it.** On the CPU port, at 10 cells per body length and Re 30, drag changed by
0.8 to 1.5 % when a sphere and a tilted cube were shifted by fractions of a cell.

**Limit to expect.** Thin plates still varied by 2 to 17 %, depending on size and angle,
because a link is either cut or not and the plate's edge snaps to whole cells. Averaging runs
at several sub-cell offsets reduced this to about 2.5 % of the fine-grid value.

**Check it with:**
- A flat wall at several offsets inside one cell: `q` must follow the true distance.
- A sphere shifted by fractions of a cell: drag should stay nearly constant.
- `AeroDemoTest.Run` with the toggle off: still bit-identical.
- Then re-run `AeroInterpolatedWallsTest.Run` and the Ahmed sweep, and update Stage 1.

## 2. Moving-wall term is scaled down when `q < 0.5`

**Where:** the Bouzidi branch in `LbmStep`, `Lbm.compute`.

**Problem.** The wall-velocity term is added to `fi` before interpolation, so in the
`q < 0.5` branch it is multiplied by `2q`. The fluid then feels a wall moving at only `2q` of
its set speed. The `q >= 0.5` branch is correct: its `1/(2q)` factor belongs there. This
answers the open question in Stage 5a.

Couette flow, wall speed felt by the fluid divided by the set speed:

| `q` | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.7 | 0.9 |
|---|---|---|---|---|---|---|---|
| Current | 0.20 | 0.40 | 0.60 | 0.80 | 1.00 | 1.00 | 1.00 |
| Fixed | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |

**When it matters today.** With soft voxels off, issue 1 keeps `q` at 0.5 or above, which
hides this. Soft voxels can produce `q < 0.5` next to a rotating wheel. The belt itself always
uses `q = 0.5`. **Fixing issue 1 will expose this one, so fix them together.**

**Suggested fix.** In the `q < 0.5` branch, interpolate first and add the wall term after:

```hlsl
float wallTerm = 6.0 * W[i] * dot(float3(C[i]), uw);
// q < 0.5, next cell is fluid:
fi = 2.0 * q * fOut + (1.0 - 2.0 * q) * ReadF(o, farIdx) + wallTerm;
// q >= 0.5 (unchanged):
fi = (fOut + wallTerm) / (2.0 * q) + (1.0 - 1.0 / (2.0 * q)) * ReadF(i, idx);
```

**Evidence for it.** With true wall distances and this change, torque on a cylinder rotating
inside a fixed ring came within 0.3 % of the exact answer at three grid offsets. With true
distances but the current term it was up to 30 % low.

**Check it with:** Couette flow at several `q` values, and the rotating-cylinder torque.

## 3. Rolling road has not been re-verified

`MovingBelt` with rotating wheels diverged under the old BGK solver and has not been re-tested
under TRT + WALE. The README lists this under Known limitations, but its "Trust trends" list
still includes fixed floor vs rolling road.

**Suggested next step.** Fix issue 2, then run `AeroValidate.Run -aeroGround MovingBelt`.
Until that passes, remove rolling road from the README's trusted trends.

## 4. Fixed iteration caps in the flood fills

`FloodStep` runs `Nx + Ny + Nz` times and `PorousSpread` runs 32 times. A passage whose path
is longer than the cap may not be fully reached, and the unreached part becomes solid. Ordinary
vehicles are unlikely to hit the first cap. Long, thin soft-voxel gaps are more likely to hit
the second.

**Suggested fix.** Repeat until a pass changes nothing, using a small counter buffer read back
every few dozen passes, and log a warning if a safety limit is reached.

## 5. Docs disagree with the code and each other

- `README.md` and `docs/DESIGN.md` still quote about 190 bytes per cell. The code uses 118
  (`TunnelAutoFit.BytesPerCell`).
- `docs/DESIGN.md` still says `MaxCells = 20M`. The code uses 80M.
- `docs/DESIGN.md` still describes 32-bit lattice storage and lists FP16 as planned. It has
  shipped.

---

## Suggested order

1. Fix issues 1 and 2 together, behind the existing `interpolatedWalls` toggle.
2. Re-run the Stage 1 comparisons and correct the conclusions in the plan.
3. Verify the rolling road (issue 3).
4. Decide the fork in section 5.1 of the plan only after step 2.
5. Tidy the docs (issue 5) and the flood-fill caps (issue 4) whenever convenient.
