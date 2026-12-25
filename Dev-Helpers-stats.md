# Developer reference: `_helpers.stats`

*Generated from the source (v1.6.0, commit `v1.6.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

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
- `levels`: ``{level label: numeric dose}`` for the same labels. The first label with dose 0 is the reference, and the rows are sorted by dose.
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

Call it per split. Returns a dict: each coefficient with its standard error, a 95%
CI for the partner term, ``r_squared``, ``n`` and ``vif`` (the partner column's
variance inflation factor). Entries are NaN when the fit is not identified; it never
raises. Rows with a non-finite value are dropped.

All three terms are results: the other strain nearby, the own strain nearby and the
depth.

**Standard errors**. The rows are overlapping windows and not
independent. ``position`` gives each chamber its own intercept, so ``b_partner`` is
the association within chambers. ``track`` clusters the errors by track (CR1), with
t(n_tracks - 1). Without it they are iid and too narrow, and ``se_method`` says so.
Mother and daughter tracks count as independent.

``b_partner`` and ``b_own`` are per 0.1 density, ``b_depth`` per 10 µm.
``intercept`` is the average chamber's, and ``r_squared`` the within-chamber R².

**Args:**

- `growth`: The growth rate per row (one sliding window), in the caller's unit (h⁻¹).
- `partner_density`: The partner fraction within the distance (0-1) per row; NaN = unmeasured. Reported per 0.1.
- `own_density`: The own-strain fraction within the distance (0-1), focal cell excluded; NaN = unmeasured. Reported per 0.1.
- `depth_um`: Distance from the chamber opening in µm per row. Reported per 10 µm.
- `position`: Each row's chamber (position) id for the fixed effects; ``None`` treats every row as one chamber.
- `track`: Each row's track id for the cluster-robust errors. ``None``, or fewer than two tracks, gives iid errors and a 1.96 interval.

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
