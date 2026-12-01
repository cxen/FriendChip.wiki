# Developer reference: `_helpers.divisions`

*Generated from the source (v1.0.4, commit `v1.0.4`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Division validation: is a recorded division a real one?

Checks each division a lineage table records against the mask stack lineage
writes beside it (``segmentations_strack.h5``) on three criteria (containment,
persistence, no re-merge) and returns one verdict per mother.
:func:`validate_divisions` is the one door; ``single_cell_analysis`` is its only
caller today and owns what is done with the verdicts (validated rates, the
refusal policy, the caveat). No per-division table is persisted (
user decision). Depends on ``io`` (frame index, label ids, lazy HDF5 frames) and
``scope.logger``; scipy is imported only when a division is checked.

### `_helpers.DIVISION_CHECKS`

```python
DIVISION_CHECKS: tuple[str, ...] = ('checked', 'censored', 'unverifiable', 'unvalidated')
```

`division_check` values carried on each dividing track. checked       — all three criteria evaluated; the fail columns say which failed censored      — the 6-frame re-merge window runs past the analysis window unverifiable  — a daughter is missing, is not born the frame after, or a label's mask does not match the table's area (±1 px) unvalidated   — validation could not run: no readable mask stack beside the lineage table, or a table without `labelID` / bounding boxes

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
