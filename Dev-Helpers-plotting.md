# Developer reference: `_helpers.plotting`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Matplotlib plotting helpers: headless backend selection, the canonical
FriendChip plot style + DPI, atomic figure save, and the cross-position 95% CI.

### `_helpers.CM_AXIS_LABEL`

```python
CM_AXIS_LABEL = f'Chloramphenicol concentration ({CM_CONCENTRATION_UNIT})'
```

### `_helpers.CM_CONCENTRATION_UNIT`

```python
CM_CONCENTRATION_UNIT = 'µM'
```

### `_helpers.GROWTH_RATE_UNIT`

```python
GROWTH_RATE_UNIT = 'h⁻¹'
```

### `_helpers.PLOT_DPI`

```python
PLOT_DPI = 300
```

### `_helpers._apply_plot_style`

```python
def _apply_plot_style(
    ax: Any,
    *,
    xlabel: str | None = None,
    ylabel: str | None = None,
    title: str | None = None,
    y_from_zero: bool | None = None,
) -> None
```

Standard FriendChip plot aesthetics: clean spines, no grid, consistent fonts.

``y_from_zero`` anchors the y-axis at 0 so growth-rate-magnitude plots are
scale-comparable across figures: 0 is always in view, with a margin PAST it
rather than flush on the spine — the bound that would otherwise sit on the
wrong side of zero is opened to a 5% margin, and a bound that already spans
zero keeps the margin its own data earned. That applies to the TOP as well as
the bottom, because an all-negative signed rate is an ordinary trajectory
here and its autoscaled top is below zero. Every case therefore looks alike,
which is the point: they are the same quantity. Must be applied after the
data is plotted — like the rest of the styling here — so the auto-scaled
bounds are preserved. Anchoring only widens the window; it never excludes an
observation.

**DEFAULTED FROM THE Y-LABEL, not off.** It began as an opt-in flag, and the
opt-in was the defect: three figures the user found on 2026-08-19 —
`greulich_model_fit`, `greulich_growth_rates_bw`, `normalized_growth_rates` —
simply never passed it, so a normalised growth rate falling 1.00 → 0.30 filled
the whole canvas from a floor of 0.25 and read as near-total inhibition. A
growth rate has a true zero; an axis that starts at the smallest datum
exaggerates every difference on it, and nothing on the figure says so. Keying
the default off the y-label makes the rule follow the QUANTITY rather than a
per-call-site memory, which is the same reason `axis_label` owns the axis text.

Pass ``False`` to override — and correlation coefficients, z-scores and effect
sizes need no override: their labels do not name a growth rate, so they never
trip the default. Log scales are skipped outright, 0 not being on them.

### `_helpers._ci95_across_positions`

```python
def _ci95_across_positions(std: Any, n: Any) -> np.ndarray
```

95% CI half-width per point using positions as replicates.

``std`` is the sample SD (ddof=1) of the per-position values and ``n`` the
number of contributing positions at each point.  Returns NaN where n &lt; 2
(a single position carries no spread, so no error bar is drawn).  Used by
the growth_radius_analysis correlation plots.

### `_helpers._ensure_mpl_agg`

```python
def _ensure_mpl_agg() -> None
```

Select matplotlib's headless ``Agg`` backend (idempotent).

Centralises the ``import matplotlib; matplotlib.use("Agg")`` incantation so
runners that build plots inside functions don't each repeat it. At module
level the canonical ``matplotlib.use("Agg")`` idiom is kept inline instead —
a helper call there would break ruff's E402 import-grouping (only the
literal ``matplotlib.use`` is whitelisted before module-level imports).

### `_helpers._fit_title`

```python
def _fit_title(ax: Any, title: str) -> str
```

Wrap ``title`` so it fits the figure it is drawn on.

A title is set in points and a figure in inches, so a long title on a
narrow figure runs off BOTH edges — and nothing else on the canvas says
so. Measured 2026-09-20 on a one-level (pooled) box plot, 6 in wide:
"Growth rate distribution (positive-growth windows) by All positions"
lost its last word on both sides; the same class ran a title off the
canvas on 2026-08-03. Wrapping at the figure's width keeps every word.
A title that already carries newlines is wrapped line by line, so a
caller's own second line stays where it put it.

The title is centred on the AXES, not the figure, so the room it has is
twice the distance from the axes' centre to the nearer canvas edge. A
colourbar pulls the axes left: wrapped at the full figure width, the
paired-strain scatter's title ran off the left edge.

### `_helpers._save_figure_atomic`

```python
def _save_figure_atomic(
    fig: Any,
    path: Path | str,
    *,
    uninformative: str | None = None,
    **savefig_kwargs: Any,
) -> None
```

Write a matplotlib figure to *path* atomically (temp file + os.replace).

Mirrors the temp-swap pattern used for JSON config writes so a mid-write
crash never leaves a partial file at the final path.

``uninformative=<reason>`` stamps `FIGURE_META_KEY` into a PNG so the
notification skips it (see `figure_is_uninformative`); other formats carry
no marker (matplotlib's PDF/SVG writers reject unknown keys).

### `_helpers.active_exclusions`

```python
@contextlib.contextmanager
def active_exclusions(declared: Any, left_out: Any = ())
```

Declare the positions the figures saved inside the block leave out by
the user's declaration: each such figure carries a foot
caption naming them, with the reason where the line has room (every reason
is in ``details``) — a level mean drawn without Pos02 reads exactly like
one drawn with it. Wrap the PER-LEVEL draws only: a
per-position figure of the excluded chamber is the proof of the reason,
and does not leave it out. ``declared``: the stage's ``ReplicateGate``,
or a ``{position: reason}`` map; empty is a no-op.

``left_out``: the chambers THIS split's sparse / coupled
verdict took out of the same level statistics, as ``(label, reason)`` pairs
(``factors.left_out_items(verdict, gate)``) — the gate only knows the
declaration, the verdict knows the data. Pass the verdict of the split the
block draws, never another's; nothing left means no new text.

**Args:**

- `declared`: The stage's `ReplicateGate`, or a `{position: reason}` map (position number or `"PosNN"` label); empty is a no-op.
- `left_out`: `(label, reason)` pairs for the chambers this split's sparse / coupled verdict took out, as `factors.left_out_items(verdict, gate)` returns them; empty adds no line.

### `_helpers.active_footnote`

```python
@contextlib.contextmanager
def active_footnote(
    text: str | None,
    *,
    left_out: Iterable[tuple[str, str | None, Sequence[str]]] = (),
)
```

Add *text* to the foot caption of every figure saved inside the block,
beside the scope and declared-exclusion lines (one door, so the lines never
overprint). Wrap the figures the note is true of; empty/None is a no-op.
Blocks nest: a figure's own note inside a run-wide one adds a line below it,
never replaces it. The caption is not wrapped for you: break a long
note into lines that fit the figure's width (`wrap_footnote`). The notes and
the scope line together are held to `FIGURE_NOTE_MAX_WORDS` where the figure
is stamped: what was computed, what the marks mean, what was left out; the
why belongs on the analysis's wiki page.

**Args:**

- `text`: The note to add; leading and trailing whitespace is stripped, and empty or `None` adds nothing. The previous note is restored on exit.
- `left_out`: What the stage's own rules leave out of the figures (levels a validation refused, say), as ``(phrase, reason, labels)`` entries: ``("left out (refused by division validation)", None, ["GFP at 5"])``. They join the ONE left-out line, after the declared, gate and reporter kinds, fitted by its rule, and are not prose, so the names never count against the budget. A label is shown as given, never folded into a range. Nested blocks add theirs after the outer block's; the previous entries are restored on exit.

### `_helpers.active_reporter_exclusions`

```python
@contextlib.contextmanager
def active_reporter_exclusions(excluded: Any, labels: Any = None)
```

Declare the positions whose REPORTER readout the figures saved inside the
block leave out (``acquisition.reporter_excluded_positions``): each
such figure names them on its left-out line, with the reason where the line
has room, after the declared exclusions. Wrap only the per-level REPORTER draws (expression,
promoter activity, reporter peaks): a growth figure keeps those positions and
must not say otherwise. Empty is a no-op; the previous value is restored on
exit.

**Args:**

- `excluded`: ``{position number: reason}`` (`reporter_exclusions`) or a ``{"PosNN": reason}`` details map.
- `labels`: ``{chamber number: shown name}`` (`chamber_labels`), so a chamber is named ``PosNN-kk``; `None` names every position plain.

### `_helpers.active_scope`

```python
@contextlib.contextmanager
def active_scope(
    scope: str | None,
    *,
    whole: str | None = None,
    record_dir: Path | None = None,
    legend: Callable[[str], str] | None = None,
)
```

Declare the analysis scope for the figures saved inside the block.

**Args:**

- `scope`: The analysis scope name (`whole_chamber`, `interface_<R>um`, `interface_both_<R>um`); `None` or the whole chamber adds no caption. The previous scope is restored on exit.
- `whole`: The label the figures give the channel an ``interface_<R>um`` scope keeps over the whole chamber (its legend's name for it), so the caption names it; `None` says "partner", unless *record_dir* names it.
- `record_dir`: With *whole* `None`, the ``Growth_rates_analysis/`` directory whose ``growth_scopes.json`` names the channel every position keeps whole (`io.scopes.unselected_channel`); a plate keeping different channels, or no record, leaves "partner" (a caption never fails a stage).
- `legend`: How the figures name a channel (`channel_legend` over their palette, say), applied to the channel *record_dir* names; `None` shows the channel name.

### `_helpers.category_figsize`

```python
def category_figsize(
    labels: Sequence[Any],
    base: tuple[float, float] = (8.0, 5.0),
) -> tuple[float, float]
```

Widen a figure so N categorical levels each get room for their label.

**Args:**

- `labels`: The category labels the x axis will show; each gets 1 in of width, or 1.5 in when any is longer than 12 characters, plus 2 in.
- `base`: The (width, height) in inches to start from; the width is only ever widened and the height is returned unchanged.

### `_helpers.clear_active_axis`

```python
def clear_active_axis() -> None
```

Forget the axis. Called between stages so one cannot leak into the next.

### `_helpers.deterministic_jitter`

```python
@contextlib.contextmanager
def deterministic_jitter(seed: int = 0) -> Any
```

Draw a jittered plot reproducibly, then give numpy its state back.

``seaborn.stripplot``/``swarmplot`` offset their points with the LEGACY
global ``np.random`` state and expose no seed, so two identical runs of
``growth_significance`` produced visibly different box-and-strip figures
while every CSV beside them was byte-identical — measured 2026-09-20 on one
experiment: 24 of 512 outputs differed, all of
them PNGs, after the job-ordering half of this defect was fixed. That defeats an [INV-23] ``--baseline`` diff exactly where it
is meant to work: a figure that changes for no reason is indistinguishable
from one that changed because the analysis did.

The state is SAVED and RESTORED rather than seeded once at import, because
seeding the global generator for the process would silently make every other
consumer of ``np.random`` — present or future — correlated with the figure
that happened to be drawn first.

**Args:**

- `seed`: The seed the legacy global `np.random` generator is set to for the duration of the block.

### `_helpers.exclusion_caption`

```python
def exclusion_caption(items: Any, width_in: float = 6.4, left_out: Any = ()) -> str
```

The foot line for declared exclusions, then the chambers the data's own
gate left out, ``left_out`` ("Pos02 left out of the level statistics: below
20 cells per frame"): ONE line cut to ``width_in``, ending "and
N more" past what fits (`_left_out_line`); ``""`` when there
are none.

**Args:**

- `items`: The declared exclusions: a tuple of `(label, reason)` pairs, used as is, or anything else the declared-exclusion reader accepts (a `ReplicateGate`, a `{position number: reason}` or `{"PosNN": reason}` map).
- `width_in`: Figure width in inches the line is cut to (15 characters per inch, never under 40).
- `left_out`: `(label, reason)` pairs the split's own gate left out.

### `_helpers.figure_is_uninformative`

```python
def figure_is_uninformative(path: Path | str) -> str | None
```

The reason a figure was stamped uninformative, or ``None`` (incl. unreadable).

**Args:**

- `path`: A saved figure file; only a PNG can carry the stamp, so any other format (or an unreadable file) gives `None`.

### `_helpers.fit_category_ticks`

```python
def fit_category_ticks(ax: Any, labels: Sequence[Any]) -> None
```

Keep long categorical tick labels legible instead of overlapping.

Measured on one experiment grouped by medium: one long medium name ran
straight through its neighbour on the box plot, because the axis was built for
numeric dose ticks that are never more than a few characters wide.
Short/numeric labels are left exactly as they were, so a dose experiment's
figures do not change.

**Args:**

- `ax`: The matplotlib axes whose x tick labels are rewritten (in place).
- `labels`: The category labels in tick order, one per x position from 0; when the longest is at most 12 characters nothing changes, above 16 they are also rotated.

### `_helpers.frame_on_values`

```python
def frame_on_values(
    ax: Any,
    framing: Any,
    shown: Any = (),
    *,
    axis: str = 'y',
    pad_frac: float = 0.15,
    noun: str = 'point(s)',
    note_top: bool = False,
) -> int
```

Frame ``ax`` on the values that are measurements, and say what falls
outside.

One refused fit railed at its bound (ℓ_s = 100 µm beside real 4-10 µm)
sets an autoscaled axis and squashes every real value against the floor.
``framing``: the values that own the scale (gated fits); ``shown``: every
value drawn, of which those beyond the limits are COUNTED and stated on the
axes, never dropped silently. A log axis is framed in log space. No finite
``framing`` value leaves the autoscale alone (the figure is all refused
points: the caller says so). Returns the number off scale.

**Args:**

- `ax`: The matplotlib axes whose limits are set (in place); the off-scale note is drawn on it.
- `framing`: The values that own the scale (the gated fits); non-finite values, and non-positive ones on a log axis, are ignored.
- `shown`: Every value drawn; those beyond the new limits are counted and stated on the axes.
- `axis`: `"y"` (the default) or `"x"`: which axis is framed.
- `pad_frac`: Margin beyond the framed range, as a fraction of its span (in log10 units on a log axis, at least 0.05 decade; on a linear axis at least 10% of the largest value).
- `noun`: What the values are called in the "N &lt;noun> off scale" note.
- `note_top`: Put the note in the top-right corner instead of the bottom-right.

### `_helpers.level_colours`

```python
def level_colours(levels: Sequence[Any]) -> dict[Any, Any]
```

One RGBA per level, by RANK along viridis (never by value: a colour ramp is
not a dose axis, and a level may be text). Stops at 0.9 of the map so the
top level is not the near-white yellow end.

**Args:**

- `levels`: The grouping-factor levels in display order (numeric or text); each gets a colour by its position in this sequence.

### `_helpers.metric_is_normalised`

```python
def metric_is_normalised(metric: str) -> bool
```

Is this metric a baseline-normalised RATIO rather than a rate?

The one door, so a caller cannot forget: a normalised mean of 1 labelled
``h⁻¹`` asserts a measured rate of one doubling-equivalent per hour, which is
both wrong and correct-looking.

**Args:**

- `metric`: A metric column name, e.g. `growth_rate_all_windows` or `growth_rate_all_windows_normalised`.

### `_helpers.metric_label`

```python
def metric_label(metric: str, *, units: bool = True, lower: bool = False) -> str
```

Human-readable display label for a growth-trajectory metric column.

``growth_rate`` -> "Growth rate, positive windows only (h⁻¹)";
``growth_rate_all_windows`` -> "Growth rate, all windows (h⁻¹)". Unknown columns fall back to a sentence-case
de-underscored form. ``units=False`` drops the unit (for title fragments);
``lower=True`` lower-cases the first letter (for mid-sentence fragments such as
``f"GFP {metric_label(m, lower=True)}"``).

A ``<metric>_normalised`` column is the same quantity divided by its channel's
own zero-level mean, so it is DIMENSIONLESS: it reads "Growth rate, normalised
(relative to baseline)", never ``h⁻¹``. Use :func:`metric_unit` wherever a unit
is appended by hand; a literal ``GROWTH_RATE_UNIT`` in a label is how the
normalised family came to publish ratios as rates.

**Args:**

- `metric`: A metric column name (a growth-trajectory column, optionally with the `_normalised` suffix).
- `units`: Append the unit in parentheses (the default); False for a title fragment.
- `lower`: Lower-case the first letter, for a mid-sentence fragment.

### `_helpers.metric_unit`

```python
def metric_unit(metric: str) -> str
```

The unit string for a metric — dimensionless for a normalised one.

**Args:**

- `metric`: A metric column name; one ending in `_normalised` gets "relative to baseline", any other the growth-rate unit `h⁻¹`.

### `_helpers.plot_growth_rate_boxplot`

```python
def plot_growth_rate_boxplot(
    df: Any,
    out_path: Path | str,
    *,
    x_col: str,
    y_col: str,
    hue_col: str,
    palette: dict[str, str],
    order: list[Any] | None = None,
    hue_order: list[Any] | None = None,
    figsize: tuple[float, float] = (8.0, 5.0),
    title: str | None = None,
    xlabel: str | None = None,
    axis: Any = None,
    ylabel: str = 'Growth rate (h⁻¹)',
    zero_line: bool = False,
    legend_title: str | None = None,
    bbox_inches: str | None = None,
) -> bool
```

Box-and-whisker of growth rate by Cm × channel — the single source for the
dose-response BW plot produced by both ``growth_model`` and ``growth_movies``.

These were two near-identical seaborn boxplots in separate runners that could
drift and both wrote ``growth_rates_bw.png``; routing them through one helper
keeps the figure identical. Callers still do their own column prep + channel
label/palette mapping and pass the final ``out_path`` (the filename stays each
runner's explicit choice). Uses the OO ``Figure`` API (no pyplot global state),
so it is safe from any caller. Returns ``False`` (nothing written) when seaborn
is unavailable.

Parameters mirror the two former implementations so output is byte-equivalent:
``legend_title`` ``None`` keeps seaborn's default hue legend (the old
``_plot_bw`` look); a string replaces it with that title (the old movies look).
``zero_line`` draws the dashed y=0 reference (movies only). ``bbox_inches`` is
forwarded to ``savefig`` only when set (``"tight"`` for growth_model).

**Args:**

- `df`: The long-format table to plot (a pandas DataFrame), already prepared by the caller.
- `out_path`: Where the figure is saved (atomically); the filename is the caller's choice.
- `x_col`: Column holding the grouping level, drawn along the x axis.
- `y_col`: Column holding the growth-rate value.
- `hue_col`: Column holding the channel (or other hue) label.
- `palette`: Hue label to colour, passed to seaborn.
- `order`: The x levels in the order to draw them; `None` lets seaborn choose. Also the labels `fit_category_ticks` wraps (nothing is wrapped when `None`).
- `hue_order`: Legend and box order of the hue levels; `None` is the order of appearance.
- `figsize`: Figure size in inches.
- `title`: Figure title; `None` draws none.
- `xlabel`: X-axis label; `None` uses `axis_label(axis)`, which gives the default dose label when `axis` is `None` too.
- `axis`: The bound grouping axis (a `GroupAxis`), used only to default `xlabel`.
- `ylabel`: Y-axis label; one naming a growth rate also anchors the y axis at zero (`_apply_plot_style`).
- `zero_line`: Draw a dashed reference line at y = 0.
- `legend_title`: `None` keeps seaborn's default hue legend; a string redraws the legend with that title.
- `bbox_inches`: Forwarded to `savefig` only when set (e.g. `"tight"`).

### `_helpers.reporter_exclusion_caption`

```python
def reporter_exclusion_caption(items: Any, width_in: float = 6.4) -> str
```

The foot line for reporter-only exclusions ("Pos10, Pos11 reporter readout
left out (declared): &lt;reason>"), positions sharing a reason named together,
on one line cut to ``width_in`` (`_left_out_line`); ``""`` when there are
none.

**Args:**

- `items`: ``(label, reason)`` pairs, or anything `active_reporter_exclusions` accepts.
- `width_in`: Figure width in inches the line is cut to.

### `_helpers.scope_caption`

```python
def scope_caption(scope: str | None, whole: str | None = None) -> str
```

``""`` for the whole chamber; in a few words, the cells an interface scope
shows — per family, since the default ``interface_<R>um`` keeps one channel
whole and a caption saying only "cells within R" would
misdescribe it. Why an interface scope is not a distance result is the
wiki's How to interpret, not the figure's.

**Args:**

- `scope`: The analysis scope name; `None`, empty or a non-interface scope gives `""`.
- `whole`: The figure's label for the channel ``interface_<R>um`` keeps over the whole chamber; `None` calls it "partner". Unused for ``interface_both_<R>um``, which keeps no channel whole.

### `_helpers.set_active_axis`

```python
def set_active_axis(axis: Any) -> None
```

Declare the grouping axis for figures drawn from here on (this thread).

**Args:**

- `axis`: The stage's bound grouping axis (a `GroupAxis`, as `group_axis` returns it); `None` declares none, which turns the check off.

### `_helpers.wrap_footnote`

```python
def wrap_footnote(fig: Any, text: str | None) -> str | None
```

*text* broken into lines that fit *fig*'s width at the foot caption's size,
ready for `active_footnote` (the caption does not wrap a note itself).

**Args:**

- `fig`: The figure the note will be saved on; its width sets the line length.
- `text`: The note; each of its own lines is kept and wrapped on its own. Empty or `None` gives `None`.

### `_helpers.wrap_level`

```python
def wrap_level(text: str, width: int = _TICK_WRAP_CHARS) -> str
```

Wrap a factor level, breaking at ``+`` component boundaries.

A medium name is a recipe (``ICH-M9+2XGlu+2XTE+2XVit``), so a plain
fixed-width wrap splits a component in half (``…+2XT`` / ``E+2XVit``) and the
label stops being readable as chemistry. Components are packed greedily
instead, and only a single over-long component falls back to a hard break.

**Args:**

- `text`: One level's label, e.g. a medium recipe whose components are joined by `+`.
- `width`: Target line length in characters (default 12); a line a `+` broke may overhang it by one, and an unbreakable token is allowed to overflow.
