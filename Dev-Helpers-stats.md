# Developer reference: `_helpers.stats`

*Generated from the source (v1.3.0, commit `v1.3.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Shared statistical fits whose SOLVER is part of the contract.

``_check_monotonic`` (the Greulich fit's monotonicity guard, also the radius
sweep's shape gate) lives here so neither runner imports the other. ``_fit_random_intercept`` lives here because a ``lbfgs``-pinned
mixed-effects fit
reports a between-group variance of exactly 0 on data that has one, and the same
defect shipped from two runners; ``partner_effect_adjusted``
is shared by ``growth_analysis`` and ``growth_time_analysis``. Import from the
package ``__init__``. Depends on numpy and ``scope.logger`` at import: the caller
builds the statsmodels model, so this module imports without statsmodels, and
``partner_effect_adjusted`` imports scipy's t quantile only when it runs.
``dunnett_against_level_zero`` is shared by ``growth_significance`` and
``growth_significance_multi`` and imports scipy when it runs.

### `_helpers.DUNNETT_COLUMNS`

```python
DUNNETT_COLUMNS: tuple[str, ...] = ...
```

The columns of a Dunnett table, one row per dosed level.

### `_helpers._MONO_REBOUND_FRAC`

```python
_MONO_REBOUND_FRAC = 0.15
```

### `_helpers._VIF_UNRELIABLE`

```python
_VIF_UNRELIABLE = 10.0
```

At or above this VIF, the partner and own terms are close to redundant and only the SIGN of b_partner (and how it moves across splits) should be quoted. The one threshold: growth_radius_analysis's `vif_unreliable` flag reads it.

### `_helpers._check_monotonic`

```python
def _check_monotonic(x: Any, y: Any) -> tuple[bool, str]
```

Is the (x-sorted) dose-response monotone non-increasing within noise?

Scans left→right tracking the running minimum; the largest *rebound* (a value
rising above a prior trough) is the non-monotonicity signal — it catches both
an intermediate peak and a high-dose recovery. Returns (is_monotone, reason).
``y`` is normalised growth (Cm=0 baseline ≈ 1), so the tolerance is a fraction
of that baseline.

### `_helpers._fit_random_intercept`

```python
def _fit_random_intercept(model: Any) -> tuple[Any, str]
```

Fit a random-intercept model without taking one optimiser's word for it.

Two failure shapes, both reported as ``converged=True``: a fit pinned to
``lbfgs`` rails the random-effect variance to 0 on data that has one,
and on a large table (millions of window rows) the gradient optimisers never
leave the starting point, so the variance equals the residual scale and the
ICC reads exactly 0.5. This uses statsmodels' own optimiser sequence
and retries on either shape. Returns ``(result, optimiser)``: ``"default"``,
the retry that recovered a variance, ``"start"`` if every one stayed at the
starting point (the variance is not an estimate), or ``"boundary"`` if every
one returned zero.

### `_helpers._random_intercept_variance`

```python
def _random_intercept_variance(result: Any) -> float
```

The fitted between-group variance, or NaN if it cannot be read.

### `_helpers.dunnett_against_level_zero`

```python
def dunnett_against_level_zero(samples: Any, levels: Any, *, alpha: float) -> Any
```

Dunnett's test of every dosed level against level 0.

``samples`` maps a level label to its values, ``levels`` the same label to
its level (the numeric dose). The reference is the level equal to 0. Each
dosed level is compared with it, two-sided, the family-wise error held over
the dosed levels — the many-to-one test the drug-free control asks for,
where Tukey HSD pays for every pair. ``p_adj`` is already adjusted; ``ci_low``
/ ``ci_high`` bound ``mean - mean_reference`` at ``1 - alpha``.

Returns a DataFrame of :data:`DUNNETT_COLUMNS`, one row per dosed level in
dose order, or a
string saying why there is none: no level 0, no dosed level, or a group
with no value. A level-0 group with no spread is a REFERENCE (a normalised
view's ratios are exactly 1), not a sample, and the caller must not send one.

**Args:**

- `samples`: ``{level label: values}``; non-finite values are dropped.
- `levels`: ``{level label: numeric dose}`` for the same labels; the first label whose dose is 0 is the reference, and the dosed rows are sorted by dose.
- `alpha`: The family-wise significance level; ``reject`` is ``p_adj < alpha`` and the intervals are at ``1 - alpha``.

### `_helpers.has_positive_baseline`

```python
def has_positive_baseline(baseline: Any) -> Any
```

True where a level-0 mean can normalise a rate: finite AND strictly positive.

The one comparison every ratio-to-level-0 view shares. A NEGATIVE baseline is
not a noisy denominator: the signed rate (``growth_rate_all_windows``) can be
negative in a shrinking population, and dividing by it reverses the order
(baseline -1 and dosed -0.5 become 1 and 0.5, a rise filed as a reduction). Takes a scalar or an array/Series and answers in
kind; NaN is not positive.

**Args:**

- `baseline`: The level-0 mean(s) a rate would be divided by: a scalar gives a ``bool``, an array or Series a boolean array of the same shape.

### `_helpers.partner_effect_adjusted`

```python
def partner_effect_adjusted(
    growth: Any,
    partner_density: Any,
    own_density: Any,
    depth_um: Any,
    *,
    position: Any = None,
    track: Any = None,
) -> dict[str, Any]
```

``growth ~ chamber + b_partner·partner + b_own·own + b_depth·depth``.

Returns each coefficient with its standard error, plus a 95% CI for the
partner term, ``r_squared``, ``n`` and ``vif`` (the partner column's
variance-inflation factor). Plain numpy — no new dependency.

**All three terms are results, not only adjustments.** ``partner`` is the
amount of the other strain nearby, ``own`` the amount of the cell's own
strain, ``depth`` its distance from the chamber opening. Report them; do not
describe this as "controlling for" density and depth, which invites deleting
the terms whose values are the finding.

**Joint regression, not residualisation.** Regressing growth on own density
and then regressing the residual on partner is unbiased only if *both* sides
are residualised (Frisch–Waugh–Lovell). Joint is simpler and correct, and it
is what makes the standard errors comparable across terms.

**Within the chamber, clustered by track**. The rows are
overlapping sliding windows, ~20 to a track, thousands of tracks to a chamber
and a few chambers to a level, so they are not independent: on one experiment the
iid SE was 1.2-4.7x too small against track clustering and up to 20x against
chamber clustering, and on planted windows the iid interval held a planted
b_partner 5-62% of the time. With ``position`` given, each chamber gets its
own intercept (fixed effects, fitted as the within-chamber transform), so
``b_partner`` is the WITHIN-chamber association: a chamber whose growth and
partner density are both high for another reason (its place on the chip, its
loading) cannot make it. With ``track`` given, the SEs are cluster-robust
(CR1) by track and the interval uses t(n_tracks - 1). Planted, that held
0.93-0.97 on every scenario scored, chamber confounding and chamber-wide
frame shocks included; clustering by chamber instead held 0.91-0.97 at 3-10x
the width and 0.68 under the confound (planted-data validation).
One chamber is the same model:
its intercept is the only one. Without ``track`` the SEs are iid (the old,
too-narrow interval) and ``se_method`` says so; the runner always passes both.
Not covered: a window rate is a 5-frame mean regressed on its middle frame's
partner, an errors-in-variables attenuation (~5% where partner wanders within
a window; real partner is 0.83-0.98 within-track ICC), and mother/daughter
tracks of one lineage are treated as independent clusters.

**Call this PER SPLIT.** Splits are sequential media switches, not time
slices, so a pooled fit mixes conditions and estimates a "partner effect"
that belongs to none of them.

Scaling: ``b_partner``/``b_own`` are per **0.1** density unit and ``b_depth``
per **10 µm**, so the reported numbers sit inside the observed range rather
than extrapolating across it.

Rows with a non-finite value in any column are dropped — ``own_density`` and
``partner_density`` are NaN where the proximity table could not measure them
(never 0.0, which would be a real measurement), so this is the intended
reading of "unmeasurable" and not a convenience.

``intercept`` is the average chamber's: mean growth minus the slopes times the
mean covariates (with one chamber, its own intercept). ``r_squared`` is the
WITHIN-chamber R², the share of the variance around each chamber's mean that
partner, own and depth explain (with one chamber, the ordinary R²).

Returns a dict whose numeric entries are NaN when the fit is not identified
(fewer rows than parameters, or a degenerate column). It never raises: a
group that cannot be fitted is a row in the output table saying so, not a
dead stage.

**Args:**

- `growth`: The growth rate per row (one sliding window), in the caller's unit (h⁻¹).
- `partner_density`: The partner fraction within the distance (0-1) per row; NaN = unmeasured. Reported per 0.1.
- `own_density`: The own-strain fraction within the distance (0-1), focal cell excluded; NaN = unmeasured. Reported per 0.1.
- `depth_um`: Distance from the chamber opening in µm per row. Reported per 10 µm.
- `position`: Each row's chamber (position) id for the fixed effects; ``None`` treats every row as one chamber.
- `track`: Each row's track id for the cluster-robust SEs; ``None`` (or fewer than two tracks) gives iid SEs and a 1.96 interval. Every given column must have the same length, else no fit.

### `_helpers.track_clustered_slope_p`

```python
def track_clustered_slope_p(
    x: Any,
    y: Any,
    track: Any,
    *,
    rank: bool = False,
    min_tracks: int = 3,
) -> tuple[float, int]
```

``(two-sided p, n_tracks)`` of the slope of ``y`` on ``x``, SEs clustered by track.

OLS of ``y`` on ``x`` with an intercept (both replaced by their ranks when
``rank`` is set: the rank regression whose slope has the sign of Spearman's
rho), CR1 sandwich by ``track`` (``_cluster_robust_cov``, the small-sample
factor G/(G-1)(n-1)/(n-2)) and p from t(n_tracks - 1). The rows of a lineage
table are overlapping sliding windows, many to a track, so a p over the rows
(scipy's correlation test) treats them as independent and is far too small
(the same fix as ``partner_effect_adjusted``). The
statistic is the caller's; this is the p only.

NaN p when fewer than ``min_tracks`` tracks, a constant ``x`` or ``y``, or a
singular fit; the track count is returned either way. Non-finite rows are
dropped first. A NaN track id counts as one track (``numpy.unique``).

**Args:**

- `x`: The regressor per row (e.g. depth in µm), flattened.
- `y`: The response per row (e.g. a window's growth rate), same length.
- `track`: Each row's track id, the cluster; same length.
- `rank`: Regress the ranks of ``y`` on the ranks of ``x`` instead of the raw values.
- `min_tracks`: The fewest distinct tracks (after dropping non-finite rows) that give a p; below it the p is NaN.
