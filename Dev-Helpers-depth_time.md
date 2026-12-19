# Developer reference: `_helpers.depth_time`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Depth x time binning: a value's median per (frame, depth bin), and its group median.

Depth is the distance from the chamber's one exit, and a value can vary along it
and, after a medium switch, over time. A depth x time map shows both at once. The binning lives
here, not in a runner, because two stages read it: ``growth_depth_analysis`` draws
the maps, and ``data_quality``'s steady-state detector judges
steadiness on the same depth profile rather than on a chamber-wide mean, which
hides a deep zone reorganising while the mouth holds still.

Bins are anchored at depth 0 like the depth profiles (bin b covers [b*w, (b+1)*w),
a depth on an edge goes to the bin above), so a bin is the same slice of the
chamber in every position and can be pooled. Depth itself comes from the caller,
through the one depth door (``scope._opening_depth_um``).

A bin is drawn only where it rests on data: a position's bin needs
``MIN_CELLS_PER_BIN`` measured cell-frames, and a group's median needs at least
two positions (or the group's only one). The counts are kept in the tables.

The edges summarise a panel per frame by where it changes: the depth
where growth falls to half its mouth-band rate (`growth_edge_depth`), the depth of
a reporter's maximum (`reporter_peak_depth`), and, per split, their median over
the frames a steady-state record calls steady (`steady_state_depth`).

A reporter's brightness is what a cell holds; `promoter_activity` turns it into
what the cell makes, dc/dt + λc along each track, a per-cell-frame
value the maps bin like any other. Its along-track derivative is
`along_track_rate`, which ``single_cell_analysis`` also reads.

### `_helpers.ACTIVITY_NOTE`

```python
ACTIVITY_NOTE = 'activity = dc/dt + growth rate × c along each track'
```

What a promoter-activity map shows, written on each; c is the reading minus the background its colour bar names.

### `_helpers.BLEED_THROUGH_NOTE`

```python
BLEED_THROUGH_NOTE = 'no bleed-through correction'
```

The note every reporter figure carries: a reading in a cell also holds the other fluorophore's leak. Each map shows ONE background, named on its colour bar; that none is established as right is the wiki's (How to interpret), so the note stays a few words.

### `_helpers.EDGE_CENSORED`

```python
EDGE_CENSORED = 'censored_beyond_chamber'
```

### `_helpers.EDGE_FOUND`

```python
EDGE_FOUND = 'edge'
```

``edge_status`` values: an edge found; growth never falls to half within the measured depth (depth NaN, never the chamber length); too few populated bins in the mouth band; a mouth-band rate at or below zero (half of it means nothing); no populated bin in the frame at all.

### `_helpers.EDGE_HALF_FRACTION`

```python
EDGE_HALF_FRACTION = 0.5
```

The growth edge is where the growth rate falls to this fraction of the mouth-band rate.

### `_helpers.EDGE_NO_DATA`

```python
EDGE_NO_DATA = 'no_data'
```

### `_helpers.EDGE_NO_GROWTH`

```python
EDGE_NO_GROWTH = 'no_growth_at_mouth'
```

### `_helpers.EDGE_NO_MOUTH`

```python
EDGE_NO_MOUTH = 'no_mouth_band'
```

### `_helpers.GROWTH_RATE_COLUMN`

```python
GROWTH_RATE_COLUMN = 'growth_rate_sliding_window'
```

The growth column `promoter_activity` reads by default: the per-window rate (ln units, per hour) the maps draw.

### `_helpers.MAP_EXIT_SPEED`

```python
MAP_EXIT_SPEED = 'exit_speed'
```

The speed toward the exit's value name in a depth bin table: `depth_time_bins` names its columns ``exit_speed_median`` and ``exit_speed_n``.

### `_helpers.MAP_GROWTH`

```python
MAP_GROWTH = 'growth'
```

The growth value's name in the depth x time table and figures.

### `_helpers.MATURATION_NOTE`

```python
MATURATION_NOTE = 'no maturation delay modelled'
```

The reporter-onset caveat every promoter-activity map carries, in a few words: the two fluorescent proteins mature at different speeds, and how much depends on the green variant; the published times are on the wiki's How to interpret.

### `_helpers.MIN_CELLS_PER_BIN`

```python
MIN_CELLS_PER_BIN = 3
```

Fewest measured cell-frames for one position's (frame, depth bin) median to be shown. Below it the bin is mostly one or two cells, and the mouth row of a chamber (cells leaving) turns to confetti.

### `_helpers.MOUTH_BAND_UM`

```python
MOUTH_BAND_UM = 8.0
```

How deep (µm) the mouth band reaches past the shallowest populated bin of a frame. The crop leaves the true mouth out, so the band starts at the first bin that holds cells, not at depth 0. Four default 2 µm bins, so the reference rests on several bins rather than the noisy mouth row alone, and still two bins at any bin width up to 7 µm; a sixth of the depth a 60 µm chamber's crop typically images, so the reference stays near the opening.

### `_helpers.MOUTH_MIN_BINS`

```python
MOUTH_MIN_BINS = 2
```

Fewest populated bins in the mouth band for a growth edge to be measured.

### `_helpers.NOT_REPORTER_VALUES`

```python
NOT_REPORTER_VALUES = frozenset({MAP_GROWTH, MAP_EXIT_SPEED})
```

The values measured from the masks and tracks alone, never a reporter reading: a reporter-only exclusion (``reporter_excluded``) leaves a position's reporter values out of a group median, never these. Every other value is a reporter's (`map_reporter_values`, `map_activity_values`).

### `_helpers.PEAK_AT_DEEPEST`

```python
PEAK_AT_DEEPEST = 'at_deepest_bin'
```

### `_helpers.PEAK_FOUND`

```python
PEAK_FOUND = 'peak'
```

``peak_status`` values: a peak inside the measured depth; the maximum is in the deepest populated bin, so the true peak may lie deeper; no populated bin.

### `_helpers.PEAK_NO_DATA`

```python
PEAK_NO_DATA = 'no_data'
```

### `_helpers.STEADY_CENSORED`

```python
STEADY_CENSORED = EDGE_CENSORED
```

### `_helpers.STEADY_FOUND`

```python
STEADY_FOUND = 'steady'
```

``steady_status`` values of a split's steady-state depth: a median over the recorded steady frames; censored (at least half of those frames are); the record has no steady interval in the split; it has steady frames but none with a value; no record for this panel (data_quality not run).

### `_helpers.STEADY_NONE`

```python
STEADY_NONE = 'no_steady_interval'
```

### `_helpers.STEADY_NOT_ASSESSED`

```python
STEADY_NOT_ASSESSED = 'not assessed'
```

### `_helpers.STEADY_NO_VALUE`

```python
STEADY_NO_VALUE = 'no_value'
```

### `_helpers.STORED_SIGNAL_NOTE`

```python
STORED_SIGNAL_NOTE = 'brightness is protein held, not current expression'
```

Where cells stop growing they stop diluting their fluorescent protein, so a reporter map there shows protein made earlier, not what is made now. Written on each reporter map in a few words; the why is the wiki's.

### `_helpers.along_track_rate`

```python
def along_track_rate(df: Any, values: Any, *, hours: Any) -> Any
```

Per row: d(value)/dt along the row's own track, on the rows' own times.

The one along-track differencer: `promoter_activity` takes dc/dt from it,
and ``single_cell_analysis`` the rate of change of each cell's total
fluorescence. Rows sharing a ``trackID`` (and a
``segment_index`` when the table has one, so a jump-gate segment is never
differenced into the next) are taken in frame order and split into runs
wherever the frame number steps by anything but one. A division starts a new
``trackID``, so it is never differenced across. Inside a run the difference
is centred, ``(v[i+1] − v[i−1]) / (t[i+1] − t[i−1])``; at a run's first or
last row it is one-sided (forward, backward). A row is NaN when its run has
one row, when a value or time the difference uses is NaN, when the time step
is not positive, or when ``segment_index`` is negative (a jump-gate fragment
too short to fit, which keeps its source id).

Returns a float numpy array as long as *df*, in *df*'s row order.

**Args:**

- `df`: A lineage per-cell table (a pandas DataFrame) with ``trackID`` and ``frame``; ``segment_index`` is used when present. Not modified.
- `values`: The value per row (array-like, as long as *df*).
- `hours`: Each row's acquisition time in hours (array-like, as long as *df*); differences of it are the time steps, so its origin does not matter.

### `_helpers.depth_bin_centre`

```python
def depth_bin_centre(depth_um: Any, bin_um: float) -> Any
```

The centre (µm) of the anchored bin each depth falls in.

**Args:**

- `depth_um`: Depths in µm from the opening (array-like); NaN stays NaN.
- `bin_um`: The bin width in µm, positive.

### `_helpers.depth_time_bins`

```python
def depth_time_bins(
    depth_um: Any,
    frames: Any,
    values: Mapping[str, Any],
    *,
    bin_um: float,
) -> Any
```

Per (frame, depth bin): each value's median and how many cell-frames gave it.

Returns a pandas DataFrame with ``frame``, ``depth_bin_center_um`` and, for each
name in ``values``, ``<name>_median`` and ``<name>_n`` (finite values in the
bin). A bin with fewer than `MIN_CELLS_PER_BIN` finite values has a NaN median
and keeps its count. Rows without a finite depth or frame are left out.

**Args:**

- `depth_um`: One cell-frame per entry: its depth in µm from the opening.
- `frames`: The absolute frame number of each entry.
- `values`: ``{name: per-entry values}``, each as long as ``depth_um``; NaN is "not measured" and is not counted.
- `bin_um`: The depth bin width in µm, positive.

### `_helpers.depth_time_panels`

```python
def depth_time_panels(
    table: Any,
    value: str,
    groups: Mapping[int, Any],
    *,
    pooled: bool,
    channel: str,
    axis: Any,
    labels: Mapping[int, str] | None = None,
) -> list[tuple[str, str, Any]]
```

``[(key, title, rows)]``: the panels of one (channel, value) depth x time view.

The ONE place a panel is defined, so the maps (``growth_depth_analysis``) and
the steady-state detector (``data_quality``) judge and draw the same thing.
Grouped: one panel per level of the grouping factor (in sorted order), its
rows the group median (`group_depth_time_median`), keyed by the level's
label (`level_text`: ``Cm 12`` only on the Cm axis) and titled with how many
positions it rests on. Pooled: one panel per position in number order, keyed
and titled ``PosNN``. ``rows`` hold ``frame``, ``depth_bin_center_um`` and
``value``.

**Args:**

- `table`: The per-position depth x time table (`depth_time_bins` rows with ``position``, ``channel`` and, optionally, ``left_out`` and ``reporter_excluded``, which a group median honours as `group_depth_time_median` does).
- `value`: The value's name; ``<value>_median`` is read.
- `groups`: ``{position number: level}``.
- `pooled`: The experiment is not grouped: a panel per position.
- `channel`: The channel (or cell group) the view is of.
- `axis`: The bound grouping axis (a `GroupAxis`, or ``None`` when unbound), which names a grouped panel's level. Its key is also where data_quality records the panel's steady intervals, so every reader passes the same axis.
- `labels`: ``{chamber number: shown name}`` (`chamber_labels`): a pooled panel's TITLE names a chamber ``PosNN-kk``; its key stays ``PosNN``, which data_quality's record is keyed by. `None` titles it ``PosNN``.

### `_helpers.group_depth_time_median`

```python
def group_depth_time_median(
    table: Any,
    value: str,
    groups: Mapping[int, Any],
    *,
    channel: str | None = None,
) -> Any
```

Per (group, frame, depth bin): the median over the group's positions.

``table`` is the per-position map (`depth_time_bins` rows tagged with
``position`` and ``channel``); ``value`` names a ``<value>_median`` column.
Each position counts once, whatever its cell count, so one crowded chamber
does not outvote the others. A group bin needs two positions with a median
there, or the group's only position when it has one. Returns a DataFrame with
``group``, ``frame``, ``depth_bin_center_um``, ``value`` and ``n_positions``.

**Args:**

- `table`: The per-position depth x time table (a pandas DataFrame).
- `value`: The value's name; ``<value>_median`` is read.
- `groups`: ``{position number: group}``; a position not in it is not drawn.
- `channel`: Only this channel's rows, when given.

A row whose ``left_out`` column is true (the replicate gate took its
position x channel out of level statistics in that split: sparse, coupled or
declared, ``factors.sparse_row_mask``) is not counted; it stays in ``table``.
Nor, for a reporter value (any not in `NOT_REPORTER_VALUES`), is a row whose
``reporter_excluded`` column is true (``acquisition.reporter_excluded_positions``): its
position's reporter readout is declared out, its growth is not.

### `_helpers.growth_edge_depth`

```python
def growth_edge_depth(rows: Any) -> Any
```

Per frame: the depth where growth falls to half the mouth-band rate.

Read on one panel's rows (one position, or a group median): the populated
bins of each frame in depth order. The *mouth band* is the populated bins
whose centre lies within `MOUTH_BAND_UM` of the shallowest populated one, and
its rate the median of their values. The edge is the first populated bin at
or below `EDGE_HALF_FRACTION` of that rate whose next populated bin is too
(or which is the deepest), so a single noisy bin never makes an edge; its
depth is interpolated linearly between that bin's centre and the populated
bin before it, or is the bin's centre when none is before it. A frame whose
growth never falls that far is `EDGE_CENSORED` with a NaN depth: deeper
than measured, which the deepest populated depth beside it bounds.

Returns a pandas DataFrame, one row per frame: ``frame``, ``edge_depth_um``,
``edge_status`` (`EDGE_FOUND`, `EDGE_CENSORED`, `EDGE_NO_MOUTH`,
`EDGE_NO_GROWTH`, `EDGE_NO_DATA`), ``mouth_band_rate``,
``mouth_band_start_um`` and ``mouth_band_end_um`` (the band's first and last
bin centres), ``n_mouth_bins`` and ``deepest_bin_um``.

**Args:**

- `rows`: One depth x time panel (a pandas DataFrame with ``frame``, ``depth_bin_center_um`` and ``value``, as `depth_time_panels` gives); NaN values are unpopulated bins.

### `_helpers.map_activity_value`

```python
def map_activity_value(reporter: str, background: str) -> str
```

One reporter's promoter-activity value name against one background.

``activity_`` before `map_reporter_value`, so the activity of the reporter
minus the gap background is ``activity_<reporter>_minus_gap``.

**Args:**

- `reporter`: The reporter channel's name, as in the lineage table.
- `background`: One of `REPORTER_BACKGROUNDS`.

### `_helpers.map_activity_values`

```python
def map_activity_values(reporter: str) -> tuple[str, ...]
```

One reporter's promoter-activity value names, one per `REPORTER_BACKGROUNDS`
entry, in that order (`map_activity_value` names each).

**Args:**

- `reporter`: The reporter channel's name, as in the lineage table.

### `_helpers.map_reporter_value`

```python
def map_reporter_value(reporter: str, background: str) -> str
```

One reporter's depth x time value name against one background.

``<reporter>_minus_<background>``, e.g. ``GFP_minus_local``.

**Args:**

- `reporter`: The reporter channel's name, as in the lineage table.
- `background`: One of `REPORTER_BACKGROUNDS`.

### `_helpers.map_reporter_values`

```python
def map_reporter_values(reporter: str) -> tuple[str, ...]
```

One reporter's depth x time value names, one per `REPORTER_BACKGROUNDS` entry.

In that order (`map_reporter_value` names each).

**Args:**

- `reporter`: The reporter channel's name, as in the lineage table.

### `_helpers.panel_position_counts`

```python
def panel_position_counts(
    table: Any,
    value: str,
    groups: Mapping[int, Any],
    *,
    channel: str,
    axis: Any,
) -> dict[str, int]
```

``{level label: positions}``: how many positions a grouped panel of *value*
is the median of, after the gate and, for a reporter value, the reporter-only
exclusions (`_left_out_for`). The one count a panel title states, so a figure
drawing two values (the edges figure: a growth edge and reporter peaks) can
say both when they differ.

**Args:**

- `table`: The per-position depth x time table (as `depth_time_panels` reads).
- `value`: The value's name; a growth panel and a reporter panel can differ.
- `groups`: ``{position number: level}``.
- `channel`: The channel (or cell group) the view is of.
- `axis`: The bound grouping axis, or ``None``: the key is the level's `level_text`, as `depth_time_panels` keys a panel.

### `_helpers.promoter_activity`

```python
def promoter_activity(
    df: Any,
    channel: str,
    *,
    hours: Any,
    growth_column: str = GROWTH_RATE_COLUMN,
) -> Any
```

Per cell-frame: dc/dt + λc, one reporter's promoter activity per unit volume.

A cell's mean brightness ``c`` is a concentration: growth dilutes it at the
growth rate λ, so ``dc/dt = p − λc`` for a production rate ``p`` per unit
volume, and ``p = dc/dt + λc``. ``c`` is the reporter's mean minus each
background (`expression_columns`, each side by side); λ is the row's own
per-window growth rate (``growth_column``, ln units per hour). No
bleed-through correction, and no maturation delay, is applied.

dc/dt is taken along each track (`along_track_rate`): rows sharing a ``trackID`` (and a
``segment_index`` when the table has one, so a jump-gate segment is never
differenced into the next) in frame order, split into runs wherever the
frame number steps by anything but one. A division starts a new ``trackID``,
so it is never differenced across. Inside a run the difference is centred,
``(c[i+1] − c[i−1]) / (t[i+1] − t[i−1])`` on the rows' own times; at a run's
first or last row it is one-sided (forward, backward). A row is NaN when its
run has one row, when its ``c``, its λ or a time is NaN, when a neighbour the
difference uses has a NaN ``c``, or when ``segment_index`` is negative (a
jump-gate fragment too short to fit, which keeps its source id). A
sliding-window rate is blank near each end of a track, so activity is too.

Returns a pandas DataFrame indexed like *df* (its row order kept) with the
columns `map_activity_values` names, one per `REPORTER_BACKGROUNDS` entry
(``activity_<channel>_minus_gap``, ...), in counts per hour.

**Args:**

- `df`: A lineage per-cell table (a pandas DataFrame) with ``trackID``, ``frame``, the growth column and the reporter's columns (`reporter_columns`); ``segment_index`` is used when present. Not modified. A missing column raises `KeyError`.
- `channel`: The reporter channel's name.
- `hours`: Each row's acquisition time in hours (array-like, as long as *df*); differences of it are the time steps, so its origin does not matter.
- `growth_column`: The growth-rate column, in ln units per hour.

### `_helpers.reporter_peak_depth`

```python
def reporter_peak_depth(rows: Any) -> Any
```

Per frame: the depth bin of a reporter's maximum.

Read on one panel's rows (one position, or a group median) of one reporter
value (the reporter minus ONE background; call it once per background). The
peak is the centre of the populated bin holding the largest value; on a tie,
the shallowest. A maximum in the deepest populated bin is `PEAK_AT_DEEPEST`:
the profile may still rise beyond it.

Returns a pandas DataFrame, one row per frame: ``frame``, ``peak_depth_um``,
``peak_value``, ``peak_status`` (`PEAK_FOUND`, `PEAK_AT_DEEPEST`,
`PEAK_NO_DATA`) and ``n_bins`` (the populated bins compared).

**Args:**

- `rows`: One depth x time panel (a pandas DataFrame with ``frame``, ``depth_bin_center_um`` and ``value``, as `depth_time_panels` gives); NaN values are unpopulated bins.

### `_helpers.steady_state_depth`

```python
def steady_state_depth(
    per_frame: Any,
    intervals: Any,
    first_frame: int,
    last_frame: int,
    *,
    depth_column: str,
    status_column: str,
) -> dict[str, Any]
```

One split's steady-state depth: the median over its recorded steady frames.

The steady frames are those of the ``steady`` intervals in *intervals* (the
panel's steady-state record, data_quality's) that fall in
[*first_frame*, *last_frame*]; nothing here judges steadiness. A censored
frame (`EDGE_CENSORED`) counts as deeper than any measured depth, never as
missing, so at least half of the steady frames censored makes the split's
depth censored too; a frame with no value of either kind is not counted.

Returns ``{"steady_status", "steady_depth_um", "n_steady_frames",
"n_steady_intervals", "n_censored", "steady_first_frame",
"steady_last_frame"}`` (the frames counted, and the first and last steady
frame in the split); ``steady_status`` is `STEADY_FOUND`,
`STEADY_CENSORED`, `STEADY_NONE`, `STEADY_NO_VALUE` or `STEADY_NOT_ASSESSED`
(``intervals`` is None), the depth NaN unless found.

**Args:**

- `per_frame`: Per-frame depths (a pandas DataFrame with ``frame``, *depth_column* and *status_column*, as `growth_edge_depth` or `reporter_peak_depth` give).
- `intervals`: The panel's recorded intervals (``[{start_frame, end_frame, kind, ...}]``), or None when there is no record.
- `first_frame`: The split's first frame.
- `last_frame`: The split's last frame.
- `depth_column`: The depth column of *per_frame*.
- `status_column`: The status column of *per_frame*.
