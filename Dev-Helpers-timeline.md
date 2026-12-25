# Developer reference: `_helpers.timeline`

*Generated from the source (v1.6.0, commit `v1.6.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Where a timelapse's medium switched, and where each stretch of it is steady.

``data_quality`` measures both over the whole movie. Advisory:
they never write the config, and the verdict records the thresholds below.

**Medium switches.** A *disturbance* is a frame where most positions jump at once in
cell area or background. A *growth change* is a step in the elongation rate. The first
followed by the second within ``SWITCH_RESPONSE_H`` is the strongest candidate.

**Steady state** is judged on the depth profile, because a chamber mean can hold still
while a deep zone changes. A stretch is steady when nearly every frame's smoothed
profile lies within the tolerance of the stretch's median profile, for at least
``STEADY_MIN_H``.

**At each declared switch**, `switch_cohort` follows its cells and
`_switch_evidence` sets what happened beside the usual.

`find_shared_disturbances` also labels the growth windows that hold a disturbance.

### `_helpers.NOT_ASSESSED`

```python
NOT_ASSESSED = 'not assessed'
```

The column's value on a window of a movie no disturbance could be looked for in: never a blank, which says the search ran and found none.

### `_helpers.SHARED_DISTURBANCE_COLUMN`

```python
SHARED_DISTURBANCE_COLUMN = 'shared_disturbance_frames'
```

The column of the fitted lineage table naming the shared disturbances a row's fit window holds (``40`` or ``40;41``). Blank: none. `NOT_ASSESSED`: nobody could look. See `SHARED_DISTURBANCE_NOTE` for what a blank does not say.

### `_helpers.SHARED_DISTURBANCE_NOTE`

```python
SHARED_DISTURBANCE_NOTE = ...
```

What a shared disturbance is and is not, in the one wording the figures, the verdict and ``friendchip status`` carry.

### `_helpers.SHARED_DISTURBANCE_RECORD_NAME`

```python
SHARED_DISTURBANCE_RECORD_NAME = 'shared_disturbances.json'
```

growth_analysis's record of the shared disturbances it labelled the windows with, at the root of its output directory.

### `_helpers.current_shared_disturbances`

```python
def current_shared_disturbances(
    config: Mapping[str, Any],
    tracking_root: Any,
    analysis_dir: Any,
) -> dict[str, Any] | None
```

The record in *analysis_dir* when it still answers for the tables there now:
the same positions, reporters and rule, every table unchanged ([INV-21]).

**Args:**

- `config`: The experiment config.
- `tracking_root`: The experiment's ``Tracking/`` directory (a Path).
- `analysis_dir`: As `shared_disturbance_record_path` takes it.

### `_helpers.disturbance_rule`

```python
def disturbance_rule() -> dict[str, Any]
```

The constants `shared_disturbances` decides by: part of the key a growth fit
and the record are current under, so a changed rule labels again.

### `_helpers.disturbances_held`

```python
def disturbances_held(
    track_frames: Sequence[int],
    window_len: int,
    disturbed: Iterable[int],
) -> list[list[int]]
```

For each run of *window_len* consecutive rows of one track, the disturbed
frames it holds.

A disturbance at frame f is the change from f-1 to f, so a window holds it only
when the track has a row on both, inside the window: one that starts at f, or
ends at f-1, holds the settled cell on one side of the jump only. The frames are
the track's own, so a gap is not filled in: a window with f-1 but no row on f is
not labelled.

**Args:**

- `track_frames`: The track's frames, ascending.
- `window_len`: Rows in one fit window.
- `disturbed`: The disturbed frames.

### `_helpers.disturbed_window_summaries`

```python
def disturbed_window_summaries(block: Mapping[str, Any]) -> list[str]
```

How many growth windows hold a shared disturbance, for the stage message and
``status``: one line saying what is counted, one per split that has any.

**Args:**

- `block`: The verdict's ``shared_disturbance_windows`` block.

### `_helpers.draw_switch_evidence_figure`

```python
def draw_switch_evidence_figure(
    signals: Any,
    hours: Mapping[int, float],
    block: Mapping[str, Any],
    switch: int,
    out_path: Any,
    *,
    step_h: float,
    palette: Mapping[str, str],
) -> bool
```

``data_quality_switch_<frame>``: what ``switch_evidence`` is read from, over
`SWITCH_VIEW_H` on either side of one declared switch.

One line per channel (per cell type of a channel that holds two): the median over
positions, with the middle half of the positions shaded. From the top: elongation
rate, with the followed cells' mean before and after as thick bars; median ln cell
area; each background minus its own median, when the tables carry any; and the
tracking events, pooled over positions. The switch is dashed, each shared
disturbance orange. Returns False when no channel has evidence.

**Args:**

- `signals`: The per-position, per-frame signals `measure_timeline` returns.
- `hours`: Absolute frame -> hours.
- `block`: The verdict's ``medium_switch`` block.
- `switch`: The declared switch, a frame of ``switch_evidence``.
- `out_path`: Where the PNG goes (a Path).
- `step_h`: Hours between frames, as `measure_timeline` returns it.
- `palette`: Channel -> colour (`channel_color_map`).

### `_helpers.draw_switch_figure`

```python
def draw_switch_figure(
    signals: Any,
    hours: Mapping[int, float],
    block: Mapping[str, Any],
    out_path: Any,
    *,
    step_h: float,
) -> bool
```

``data_quality_medium_switch``: the traces the switch detector read.

Cell size (median ln area) and elongation rate per position (thin) and over
positions (black), and each background level minus its own median when the
tables carry any; a line at each declared switch (black, dashed), shared
disturbance (orange) and growth change (purple). Time runs in hours, with the
frames the foot names counted along the top. Returns False when there is nothing
to draw.

**Args:**

- `signals`: The per-position, per-frame signals (`per_frame_signals` rows).
- `hours`: Absolute frame -> hours.
- `block`: The verdict's ``medium_switch`` block.
- `out_path`: Where the PNG goes (a Path).
- `step_h`: Hours between frames, as `measure_timeline` returns it.

### `_helpers.find_shared_disturbances`

```python
def find_shared_disturbances(
    config: Mapping[str, Any],
    tracking_root: Any,
) -> dict[str, Any]
```

Look for the movie's shared disturbances in the tables lineage wrote: the
record growth_analysis labels its windows by.

The search is `data_quality`'s, `shared_disturbances` over the same tables, so
the two name the same frames. ``evaluated`` is false, with a ``reason``, when
nothing could be looked for: no readable table, a table that could not be read
(the search would ask other positions), or too few consecutive frames
in every position. With one or two positions the search runs, and a frame counts
when every one of them jumps: with one, that is a single chamber's own jump.

**Args:**

- `config`: The experiment config.
- `tracking_root`: The experiment's ``Tracking/`` directory (a Path).

### `_helpers.frames_inside`

```python
def frames_inside(frames: Iterable[int], window: tuple[int, int]) -> list[int]
```

The disturbed frames a growth window inside *window* could hold: the jump at
frame f is the step from f-1 to f, so both must lie in it.

**Args:**

- `frames`: Disturbed frames.
- `window`: The first and last frame of a table.

### `_helpers.frames_text`

```python
def frames_text(frames: Iterable[int]) -> str
```

``frame 40`` or ``frames 40, 41``, as the figures and ``status`` name them.

**Args:**

- `frames`: Disturbed frames.

### `_helpers.label_state`

```python
def label_state(labels: Any) -> tuple[Any, Any]
```

``(assessed, holds one)`` per row of `SHARED_DISTURBANCE_COLUMN`, as two
boolean Series: the one reading of the column. A column of single frames comes
back from a CSV as numbers unless read as text, and both are read here.

**Args:**

- `labels`: The column as a pandas Series.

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

Returns ``{"medium_switch": block, "steady_state": block,
"shared_disturbance_windows": block, "signals": table, "hours": {frame: h},
"step_h": hours between frames}``: the three verdict blocks (advisory;
``evaluated`` false with a ``reason`` when there was nothing to read) and what
the switch figure draws. The switch and steady-state blocks name each lineage
table that could not be read in ``tables_not_read`` (position, channel, split
or None for the whole movie's table, reason); they are judged over the rest.

**Args:**

- `config`: The experiment config.
- `source_dir`: The experiment's source directory (a Path).
- `positions`: ``(position number, Tracking/PosNN dir)`` for every position to read: all selected positions, not a QC sample, so the panels are the maps' panels.
- `split_order`: The split tokens tracking wrote, in order. On a whole-movie channel each is a cut, for the depth bins only.

### `_helpers.movie_split_order`

```python
def movie_split_order(
    config: Mapping[str, Any],
    tracking_root: Any,
) -> tuple[list[str], list[str]]
```

``(the splits read, the stale tracking folders left alone)`` of every split
the movie holds, whatever a stage's ``selected_splits`` leaves out: one answer
for `data_quality` and the search for shared disturbances. Raises ``ValueError``
on a split declaration two folders would share.

**Args:**

- `config`: The experiment config.
- `tracking_root`: The experiment's ``Tracking/`` directory (a Path).

### `_helpers.read_shared_disturbances`

```python
def read_shared_disturbances(analysis_dir: Any) -> dict[str, Any] | None
```

growth_analysis's record of the shared disturbances, or None when there is
none to read (a tree analysed before it existed).

**Args:**

- `analysis_dir`: As `shared_disturbance_record_path` takes it.

### `_helpers.recorded_disturbed_frames`

```python
def recorded_disturbed_frames(analysis_dir: Any) -> list[int]
```

The shared disturbances' frames a figure may shade: the recorded ones, and
none without a record or when nobody could look.

**Args:**

- `analysis_dir`: As `shared_disturbance_record_path` takes it.

### `_helpers.shared_disturbance_record_path`

```python
def shared_disturbance_record_path(analysis_dir: Any) -> Any
```

Where growth_analysis records the shared disturbances it labelled by: the one
locator its readers use.

**Args:**

- `analysis_dir`: ``Growth_rates_analysis/`` (a Path), or the ``Verifications/`` directory a ``--test`` run writes in its place.

### `_helpers.switch_cohort_summaries`

```python
def switch_cohort_summaries(block: Mapping[str, Any]) -> list[str]
```

One line per declared switch with both rates of at least one channel.

**Args:**

- `block`: The verdict's ``medium_switch`` block.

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
