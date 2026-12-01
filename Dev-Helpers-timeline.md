# Developer reference: `_helpers.timeline`

*Generated from the source (v1.0.4, commit `v1.0.4`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Where a timelapse's medium switched, and where each stretch of it is steady.

Two advisory measurements ``data_quality`` makes over the whole movie, for an
experiment whose switch frames are unknown or whose user does not know the system
fluctuates. Neither writes the config: they report, and
the user declares.

**Medium switches** leave two traces. A *disturbance* is a frame where most
positions jump at once in a signal that should change smoothly: median cell area
(a focus or pressure jump when a syringe is swapped) or a background level (the
new medium). A *growth change* is a step in the chamber's elongation rate, the
cells' answer. A disturbance followed within ``SWITCH_RESPONSE_H`` by a growth
change is the strongest candidate; each is also reported alone.

**Steady state** is judged on the DEPTH PROFILE, never on a chamber-wide mean: a
deep zone can reorganise while the chamber mean holds still, and a slow drift of
the mean can hide a profile that has settled (both seen on a real experiment). A stretch of frames is steady when the smoothed profile of (nearly)
every frame in it lies within the tolerance of the stretch's own median profile
(root mean square over the depth bins; the 90th percentile of the frames must
pass), and it lasts at least ``STEADY_MIN_H``. Comparing each frame with the
whole stretch, not with the frame an hour later, is what catches a slow drift:
a profile moving a little every hour passes an hour-by-hour test for the whole
movie. Stretches are grown greedily from the start of each segment. What lies
between them is named: *settling* after a switch, *transition* between two
steady stretches, *drifting* up to the end, a *disturbance* when a short break
holds one.

Every threshold is a constant here and is written into the verdict beside the
result, so a reader can judge the rule; none is a config key.

### `_helpers.draw_switch_figure`

```python
def draw_switch_figure(
    signals: Any,
    hours: Mapping[int, float],
    block: Mapping[str, Any],
    out_path: Any,
) -> bool
```

``data_quality_medium_switch``: the traces the switch detector read.

Cell size (median ln area) and elongation rate per position (thin) and over
positions (black), and each background level minus its own median when the
tables carry any; a line at each declared switch (black, dashed), shared
disturbance (orange) and growth change (purple). Returns False when there is
nothing to draw.

**Args:**

- `signals`: The per-position, per-frame signals (`per_frame_signals` rows).
- `hours`: Absolute frame -> hours.
- `block`: The verdict's ``medium_switch`` block.
- `out_path`: Where the PNG goes (a Path).

### `_helpers.measure_timeline`

```python
def measure_timeline(
    config: Mapping[str, Any],
    source_dir: Any,
    positions: Sequence[tuple[int, Any]],
    split_order: Sequence[str],
) -> dict[str, Any]
```

The whole-movie switch and steady-state measurement over *positions*.

Returns ``{"medium_switch": block, "steady_state": block, "signals": table,
"hours": {frame: h}}``: the two verdict blocks (advisory; ``evaluated``
false with a ``reason`` when there was nothing to read) and what the
switch figure draws.

**Args:**

- `config`: The experiment config.
- `source_dir`: The experiment's source directory (a Path).
- `positions`: ``(position number, Tracking/PosNN dir)`` for every position to read: all selected positions, not a QC sample, so the panels are the maps' panels.
- `split_order`: The split tokens tracking wrote, in order.

### `_helpers.switch_summary`

```python
def switch_summary(block: Mapping[str, Any]) -> str
```

One line on the medium switch, for the stage message and ``status``.

**Args:**

- `block`: The verdict's ``medium_switch`` block.

### `_helpers.window_summaries`

```python
def window_summaries(block: Mapping[str, Any]) -> list[str]
```

One line per declared analysis window against the steady intervals.

**Args:**

- `block`: The verdict's ``steady_state`` block.
