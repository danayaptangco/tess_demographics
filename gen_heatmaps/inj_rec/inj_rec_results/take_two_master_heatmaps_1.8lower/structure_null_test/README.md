# Testing for structure in a flux-limited sample

A self-contained version of the null test from Yaptangco et al., *TESS Reveals the
Scaling Between Planet Size and Stellar Mass at the Extremes of the Main Sequence*. It
answers one question:

> My sample looks like it has a break or a bend in it. How often would a survey with no
> such feature produce something that looks this structured?

It is built for samples where **the chance of detecting an object depends on the quantity
you are measuring**. If big planets are easier to find than small ones, any test that
reshuffles radii without re-asking "would this object have been detected?" is comparing
your data against a universe that could not exist.

As shipped, the notebook runs on the 673 TESS mini-Neptunes from the paper and
reproduces its published result, `D = -28.0404332136`.

## Running it

```
pip install -r requirements.txt
jupyter lab structure_null_test.ipynb
```

Then run all cells. The calibration cell simulates 1000 surveys from each of four
generating truths and refits the full model ladder to every one, which takes about half
an hour. Set `n_simulations = 200` in the first cell for a quick pass; the figures look
the same and only the third decimal of the p-value moves.

## What is in the folder

```
structure_null_test.ipynb   the analysis, in five steps
data/
  master_heatmap_*_K_*.csv  injection-recovery completeness, one file per Teff slice
  TOI_*.csv                 the detected planets, one row each
requirements.txt            the versions the published run used
```

## Putting your own data in

Everything outside the block marked `REPLACE THIS` in the first cell is generic. If your
pipeline is the same one, you only replace the files in `data/` and the two filenames at
the top of that block.

**The completeness files.** One CSV per slice of the independent variable, named
`master_heatmap_<lo>_<hi>_K_*.csv` so the slice can be read back out of the filename.
Required columns:

| Column | Meaning |
|---|---|
| `radius_bin_center` | centre of the grid cell in the measured quantity |
| `period_bin_center` | centre of the grid cell in the third covariate |
| `trials` | injections attempted in that cell |
| `detections` | injections recovered |
| `detection_rate` | `detections / trials`; a zero is floored at `1 / trials` |
| `transit_prob` | geometric probability, or whatever else multiplies into completeness |

**The object file.** One row per detected object, with `st_teff`, `pl_rade`, `pl_orbper`,
`st_tmag`, and optionally `tfopwg_disp` (rows marked `FP` are dropped). The cuts applied
— radius 1.8 to 4.0, period 0.6028 to 25.1 days, Tmag < 13 — are in the same block and
are yours to change.

**If your variables are not temperature and radius.** The notebook calls them `x` and
`y` throughout and never assumes what they mean. Set them to your own arrays at the end
of the `REPLACE THIS` block, give `completeness_weight(slots, y_values)` a lookup that
returns the weight an object in slot `slots[k]` would carry at value `y_values[k]`, and
set `raw_weights` to the weight each observed object actually has.

Note that `completeness_weight` is indexed by **slot**, not by `(x, y)`. That is
deliberate. Real selection functions depend on more than the two variables you are
plotting — here the weight is keyed by (temperature slice, radius cell, **period cell**),
and two planets in the same temperature slice and the same radius cell differ in weight
by up to 55 times because their periods differ. A `completeness_weight(x, y)` interface
cannot see that and would hand those planets the same correction.

**Adding your own model shapes.** One entry in the `models` dict and no other edits — it
is fitted, it joins its family in the `D` statistic, and it becomes a generating truth in
the calibration on its own. The last cell of the notebook has a worked example.

## Two things worth knowing before you trust the output

**There is no chi-squared table for this statistic.** The working likelihood is not a
real one, the completeness weights break the information matrix equality, and a
breakpoint is unidentified under the null. In the paper a nominal 5 per cent test
rejected 45.5 per cent of simulated nulls, and where the simulation gave `p = 0.007` a
chi-squared table would have claimed `p = 8e-07`. The notebook prints the same comparison
for your own sample. This is why the whole calibration step exists.

**Report the power alongside the p-value.** The simulation gives both. A p-value says the
null is unlikely; the power says whether your survey could have found the effect at all.
In the paper the power was 17.7 per cent against one break and 28.8 per cent against two.

## Reproducibility

Every generator is seeded with `np.random.default_rng(11)`, and rerunning gives the same
numbers survey for survey rather than only distribution for distribution. The notebook's
last cell lists the five things that have to hold for that, each of which was found by
having it not hold. The one piece outside the notebook is SciPy's Powell implementation:
the check loss is piecewise linear and nearly flat near its minimum, so a different
version can move a fitted breakpoint by a few K and with it every simulated survey. Pin
it from `requirements.txt` if the exact numbers matter.

## References

- Koenker & Bassett 1978, *Econometrica* **46**, 33 — quantile regression
- Wilks 1938, *Ann. Math. Stat.* **9**, 60 — the likelihood ratio statistic and the factor of 2
- Davies 1977, *Biometrika* **64**, 247; 1987, *Biometrika* **74**, 33 — a nuisance parameter unidentified under the null
- Protassov et al. 2002, *ApJ* **571**, 545 — calibrating a likelihood ratio by simulation
- Kish 1965, *Survey Sampling* — effective sample size under weighting
