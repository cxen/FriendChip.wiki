# Developer reference: `_helpers.divisions`

*Generated from the source (v1.1.0, commit `v1.1.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Division validation: is a recorded division a real one?

Checks each division a lineage table records against the mask stack lineage
writes beside it (``segmentations_strack.h5``) on three criteria (containment,
persistence, no re-merge) and returns one verdict per mother.
:func:`validate_divisions` is the one door. The verdicts are counted by
:func:`division_validation_counts`, pooled into a keep fraction by
:func:`pooled_keep_fraction`, and judged per (channel, level) by
:func:`division_refusal`, the one refusal rule and its thresholds;
what a stage does with a refused level (``single_cell_analysis`` blanks its
division rates, the caveat travels with them) stays the stage's. No
per-division table is persisted (user decision). Depends on
``io`` (frame index, label ids, lazy HDF5 frames), ``factors`` (the level's
axis and label) and ``scope.logger``; scipy is imported only when a division
is checked.

### `_helpers.DIVISION_CHECKS`

```python
DIVISION_CHECKS: tuple[str, ...] = ('checked', 'censored', 'unverifiable', 'unvalidated')
```

`division_check` values carried on each dividing track. checked       — all three criteria evaluated; the fail columns say which failed censored      — the 6-frame re-merge window runs past the analysis window unverifiable  — a daughter is missing, is not born the frame after, or a label's mask does not match the table's area (±1 px) unvalidated   — validation could not run: no readable mask stack beside the lineage table, or a table without `labelID` / bounding boxes

### `_helpers.DIVISION_COUNT_COLUMNS`

```python
DIVISION_COUNT_COLUMNS: tuple[str, ...] = ...
```

Per-position/level count columns of the validation, summed when pooling.

### `_helpers.DIVISION_FAIL_COLUMNS`

```python
DIVISION_FAIL_COLUMNS: tuple[tuple[str, str], ...] = ...
```

The three criteria's per-division fail flags (a verdict's ``division_fail_*``) and the count column each is summed into.

### `_helpers.DIVISION_LINEAGE_COLUMNS`

```python
DIVISION_LINEAGE_COLUMNS: tuple[str, ...] = ...
```

The lineage-table columns validation reads: the mask label and bounding box of each row, and the daughters each dividing track names.

### `_helpers.DIVISION_MASK_FILE`

*Defined in `friendchip.runners._helpers.lineage_outputs` as `MASK_STACK_H5_NAME`.*

```python
DIVISION_MASK_FILE = 'segmentations_strack.h5'
```

The mask stack the lineage table's ``labelID`` indexes (lineage writes it beside `TRACK_STACK_H5_NAME`).

### `_helpers.LARGE_DAUGHTER_MIN_SHARE`

```python
LARGE_DAUGHTER_MIN_SHARE = 0.8
```

### `_helpers.SMALL_DAUGHTER_MAX_SHARE`

```python
SMALL_DAUGHTER_MAX_SHARE = 0.2
```

A recorded division whose smaller daughter is under this share of the mother's area and whose larger daughter is at or above `LARGE_DAUGHTER_MIN_SHARE` of it (areas at each daughter's first frame, the mother's at its last) is REPORTED apart, in counts and shares beside the raw and validated ones. It is a count, not a rule: nothing is removed from a rate, a verdict or a refusal for it. The cuts are the ones the corpus count was taken at (5.2 M recorded divisions). They are in `single_cell_analysis`'s `_job.json`.

### `_helpers._DIV_KEEP_FLOOR`

```python
_DIV_KEEP_FLOOR = 0.5
```

### `_helpers._DIV_KEEP_RELATIVE_MIN`

```python
_DIV_KEEP_RELATIVE_MIN = 0.85
```

Where a division is refused (the chosen design: validate here, never in tracking). Set from the tuning sweep's calibration (where its per-date table is recorded). RELATIVE: a level keeping &lt; 0.85 × the reference level's fraction loses far more to validation than the control does. The cut is set so that the control's own variation from one date to the next does not trip it, while a treated level losing markedly more than its own date's control does. FLOOR: a level keeping &lt; 0.50 is refused whatever the reference — more than half its recorded divisions are artefacts, so the raw rate is over 2× the validated one. A reference below it (a strain that barely grows there, for example) is no clean control.

### `_helpers._DIV_MIN_CHECKED`

```python
_DIV_MIN_CHECKED = 20
```

Fewer checkable divisions than this at a level (or at its reference) and the keep fraction is too noisy to judge: the level is `unassessed`, not refused.

### `_helpers.division_refusal`

```python
def division_refusal(pooled: pd.DataFrame) -> pd.DataFrame
```

Decide, per (channel, level), whether the division metrics may be read.

The chosen design (validate here, never in tracking): refuse them,
with a stated reason, where validation removes
far more recorded divisions than at the reference level of the same channel
(the caller passes one split at a time, so "same split" holds by
construction). Adds ``reference_level``, ``reference_keep_fraction``,
``division_metrics_status`` (``ok`` / ``refused`` / ``unassessed`` /
``unvalidated``) and ``division_status_reason``. Thresholds and their
justification: ``_DIV_KEEP_RELATIVE_MIN`` / ``_DIV_KEEP_FLOOR``.

**The reference.** Level 0 of a NUMERIC axis — the untreated control, as in
the filamentation threshold. An axis with no level 0 (categorical, or numeric
without a zero) names no control, so the level of this channel that keeps the
LARGEST fraction stands in for it: the refusal then asks "does validation
remove far more here than at this channel's cleanest level?". A single level
(an ungrouped run) is judged on the floor alone. The basis is stated in the
reason, never assumed.

**Args:**

- `pooled`: One split's pooled table, one row per (channel, level), with ``channel``, ``level``, ``n_divisions`` (NaN when no division could be observed), ``n_divisions_checked``, ``n_divisions_unvalidated`` and ``division_keep_fraction``. Returned as a copy with the four columns added.

### `_helpers.division_validation_counts`

```python
def division_validation_counts(divided: pd.DataFrame) -> dict[str, float]
```

Validation counts over one group's recorded divisions.

One row per division (a dividing track, or its mother), carrying its
verdict's ``division_check`` and, when ``checked``, the ``division_fail_*``
flags of ``DIVISION_FAIL_COLUMNS``. A frame without ``division_check`` (built
before validation existed, or by a test) counts every division as
``unvalidated``, never as valid. Returns one value per
``DIVISION_COUNT_COLUMNS`` entry; the small-daughter counts are NaN, not 0,
without a ``division_small_daughter`` column.

**Args:**

- `divided`: The group's divisions, one row each: ``division_check`` (one of ``DIVISION_CHECKS``), the fail flags, and optionally ``division_small_daughter``.

### `_helpers.pooled_keep_fraction`

```python
def pooled_keep_fraction(pooled: pd.DataFrame) -> pd.Series
```

The keep fraction of pooled counts: validated ÷ checked, NaN where none was checked.

Computed from the SUMMED counts, never averaged over positions, so a level's
fraction weighs each checked division once.

**Args:**

- `pooled`: One row per pooled group, with the summed ``n_divisions_checked`` and ``n_divisions_validated``.

### `_helpers.small_daughter_divisions`

```python
def small_daughter_divisions(raw: pd.DataFrame) -> set[int]
```

The mothers whose recorded division has the small-daughter shape.

Table geometry only, no mask stack: ``raw`` is the ``_updated.csv`` as read. A
recorded division is the last row of an original track (``label_stack_ids``)
that names two daughters, exactly as in :func:`validate_divisions`, so one
division is one mother. Its daughters are the first rows of the two tracks
named; the smaller daughter's area is under ``SMALL_DAUGHTER_MAX_SHARE`` of the
mother's and the larger's at least ``LARGE_DAUGHTER_MIN_SHARE`` of it. A
division with a daughter missing from the table, or no mother area, is not
counted. Does not touch the verdicts: it is a separate read of the same table.

**Args:**

- `raw`: One lineage table (``track_output_strack_updated.csv``) as read, with every jump-gate segment; needs ``frame``, ``area`` and the ``trackID_d1`` / ``trackID_d2`` daughter columns. Without them, or empty, the answer is an empty set.

### `_helpers.validate_divisions`

```python
def validate_divisions(
    raw: pd.DataFrame,
    lineage_dir: Path | SplitLineage,
) -> dict[int, dict[str, Any]] | None
```

Check every recorded division in one lineage table against its mask stack.

``raw`` is the ``_updated.csv`` as read, BEFORE the pre-jump restriction: a
daughter's persistence counts every one of its segments, as the sweep did.
A recorded division is the last row of an original track (``label_stack_ids``:
``source_trackID``, else ``trackID``) that names two daughters. Returns ``{mother original trackID: verdict}``;
each verdict carries ``division_check`` (one of ``DIVISION_CHECKS``) and, when
``checked``, the three ``division_fail_*`` booleans. ``None`` when validation
cannot run at all (no mask stack, or a table without the label columns): the
caller marks every division ``unvalidated``.

**Args:**

- `raw`: One lineage table (``track_output_strack_updated.csv``) as read, with every jump-gate segment; needs ``frame``, ``area`` and the ``trackID_d1`` / ``trackID_d2`` daughter columns. Also ``labelID`` and the four ``edges_*`` bounding-box columns.
- `lineage_dir`: The table's ``lineage/`` directory, holding ``segmentations_strack.h5`` (the label stack) and the frame index that maps absolute frames to its planes, or its `SplitLineage`.

On a split cut out of a whole-movie stack only the planes up
to the split's last frame are read: a division too close to it is
``censored`` as on a stack tracked for that split alone, so a
split's verdicts depend on its own frames only. A cut whose window is not
recorded is not validated (``None``).
