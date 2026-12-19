# Developer reference: `_helpers.lineage_outputs`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

The one door to a split's lineage outputs: (position, channel, split) -> its files.

A channel's lineage stage leaves, per split, a lineage table (the raw one lineage
writes and the `_updated` one growth_analysis adds its rates to), two label
stacks (`segmentations_strack.h5`, the mask stack the table's ``labelID``
indexes, and `tracking_strack.h5`, relabelled to track ids) and, once the
proximity stage has run, `proximity_strack.csv`. Today each split has a folder
of its own (``Tracking/PosNN/<Channel>/[<split>/]lineage/``) and this module
resolves it; the file names are defined here.

On a channel tracked once over the declared split span (the whole-movie layout) a split's two tables are cut out of the movie's table by
growth_analysis, with rule P (`cut_split_rows`), into the split's own folder
inside the root ``lineage/`` (``lineage/splits/<split>/``); its handle points the
tables there and the stacks and proximity table at the root, and carries the
window the tables were cut to. A cut is bound to the movie table it
was cut from: its record holds that table's fingerprint (size and modification
time), and a cut whose movie table fingerprints otherwise now (lineage re-ran, or
the tree was copied without its timestamps) has no window, so the door hands it to
no reader until growth_analysis cuts it again. Whether its window is still the one
the config declares needs the config, so that half is the driver's
(`stale_cut_reason`, through the runners' stale-cut refusal).

`split_lineage` resolves a (position, channel, split) to a `SplitLineage`;
`channel_lineages` lists every split's for one (position, channel), and
`position_lineages` every channel's for one position;
`lineage_files` wraps a lineage directory a caller already holds. Both give the
same handle, whose paths are meant to be the only spelling of the five files. Which
layout a channel's tree has (per split, or one tree over the whole movie) is
`io.splits.tracked_layout`'s answer, carried on the handle. A
codebase rule (`ASplitsLineageOutputsAreReadThroughTheDoorTests`) lists every site
that still locates one by hand. `lineage_files` carries no split: it serves readers
whose callers hand them a directory today.

Stdlib-only at import, below `scope`, so every other submodule can use it.

### `_helpers.MASK_STACK_H5_NAME`

```python
MASK_STACK_H5_NAME = 'segmentations_strack.h5'
```

The mask stack the lineage table's ``labelID`` indexes (lineage writes it beside `TRACK_STACK_H5_NAME`).

### `_helpers.POOLED_LINEAGE_KEY`

```python
POOLED_LINEAGE_KEY = 'lineage_tables'
```

``growth_scopes.json``'s key naming lineage's own tables the run's ``growth_data.csv`` tables were pooled from, each with its fingerprint, so that a reader of a pooled table refuses it once one is rebuilt.

### `_helpers.PROXIMITY_FINGERPRINTED`

```python
PROXIMITY_FINGERPRINTED = 'proximity_fingerprinted'
```

Set in an interface scope's split record once its inputs also fingerprint each channel's proximity table, which the interface cell-frame selection reads (`split_input_files` with ``proximity``). A record without it fingerprints the lineage tables alone and is read against them, so a processed experiment does not turn stale on the upgrade. The whole chamber reads no proximity table and never carries it. Both runners that record an interface scope write this one spelling, growth_time_analysis and growth_depth_analysis; only growth_depth_analysis reads it, to decide which inputs an older record is held to. growth_time_analysis resumes on its own split decision and no longer reads it.

### `_helpers.RETRACK_ADVICE`

```python
RETRACK_ADVICE = 're-run tracking and lineage'
```

The advice for a split declared outside the frames a whole-movie tree was tracked over: no cut can supply frames the movie lacks, so growth_analysis refuses to cut it, and only a re-tracked movie holds them.

### `_helpers.SPLIT_CUT_RECORD_NAME`

```python
SPLIT_CUT_RECORD_NAME = '_split_cut.json'
```

Written last into a split's cut folder: the window its tables were cut to and the rule that cut them. A folder without it holds no complete cut.

### `_helpers.SPLIT_CUT_RULE`

```python
SPLIT_CUT_RULE = 'P2'
```

The cut rule's name in that record: rule P, a split's statistics from its own frames only. Bump the suffix when the rule changes what it writes. P2: a division after the window leaves no daughter id on any row (P1 blanked only the division row's).

### `_helpers.SplitLineage`

```python
@dataclass(frozen=True)
class SplitLineage
    # constructor: __init__(
    lineage_dir: Path,
    channel: str | None = None,
    split: str | None = None,
    layout: TrackedLayout = PER_SPLIT,
    stacks_dir: Path | None = None,
    window: tuple[int, int] | None = None,
    stale: str | None = None,
) -> None
```

Fields:

```python
lineage_dir: Path
channel: str | None = None
split: str | None = None
layout: TrackedLayout = PER_SPLIT
stacks_dir: Path | None = None
window: tuple[int, int] | None = None
stale: str | None = None
```

One (position, channel, split)'s lineage outputs.

Attributes:
    lineage_dir: The ``lineage/`` directory that holds them today.
    channel: The channel it was resolved for; ``None`` when wrapped from a
        directory.
    split: The split folder's name as found on disk (tracking keeps the typed
        label), ``None`` for the unsplit ``lineage/`` or when wrapped from a
        directory.
    layout: The channel's `TrackedLayout`: on a whole-movie tree the files
        hold every split's rows, ``layout.span`` the frames they cover; `PER_SPLIT` when wrapped from a directory.
    stacks_dir: On a split cut out of a whole-movie table, the root
        ``lineage/`` that holds the two stacks, the proximity table and the
        movie's own table; ``None`` when they sit in ``lineage_dir``.
    window: On such a cut, the ``(first, last)`` frames its tables were cut
        to, from its record (`SPLIT_CUT_RECORD_NAME`); ``None`` before the cut
        is complete, or once the movie table it was cut from has changed. A
        reader that walks the stacks' planes keeps to it (`window_planes`).
    stale: On a cut folder that exists but holds no readable cut, why
        (unfinished, or the movie table is not the one it was cut from);
        ``None`` otherwise.

#### `_helpers.SplitLineage.is_cut`

```python
@property
is_cut: bool
```

Whether this split's tables are cut out of a whole-movie table.

#### `_helpers.SplitLineage.movie_csv`

```python
@property
movie_csv: Path
```

The table the lineage stage wrote over the stacks' every frame.

A cut split's source (the whole movie's table at the root); the split's
own `raw_csv` otherwise.

#### `_helpers.SplitLineage.updated_csv`

```python
@property
updated_csv: Path
```

The lineage table with growth_analysis's rates (`LINEAGE_CSV_NAME`).

#### `_helpers.SplitLineage.raw_csv`

```python
@property
raw_csv: Path
```

The lineage table the lineage stage wrote (`RAW_LINEAGE_CSV_NAME`).

#### `_helpers.SplitLineage.masks_h5`

```python
@property
masks_h5: Path
```

The mask stack the table's ``labelID`` indexes (`MASK_STACK_H5_NAME`).

#### `_helpers.SplitLineage.tracks_h5`

```python
@property
tracks_h5: Path
```

The track-id label stack and its frame mapping (`TRACK_STACK_H5_NAME`).

#### `_helpers.SplitLineage.proximity_csv`

```python
@property
proximity_csv: Path
```

The proximity stage's per-cell-frame table (`PROXIMITY_CSV_NAME`).

On a cut split, the movie's table at the root: keyed by the lineage
stage's ``trackID``, which the cut keeps (``source_trackID`` after the
jump gate), so a split's rows look themselves up in it.

#### `_helpers.SplitLineage.stale_fit_reason`

```python
def stale_fit_reason() -> str | None
```

Why the fitted table is not a fit of the lineage table beside it, or None.

Only growth_analysis rewrites the fitted table, so after a re-track and
lineage it is the earlier tracking's: its ids name other cells of the
label stack. growth_analysis's own record of the fit decides, by the
fingerprints it compares before it reuses a fit (name, size and
modification time, so nothing is read but the record):

- the lineage table is the recorded one: current;
- it is not, and the fitted table is: lineage rebuilt it after the fit;
- neither is: the tree was copied without its timestamps and the record
  says nothing of it, so the fit is kept;
- no record: the fit may be older than the record is, as on every tree
  fitted before it existed, so it is kept.

A root tracked over the whole movie is stricter: that layout is younger
than the record, and growth_analysis writes each split's cut there, not
the root, so a fit the record does not vouch for is a leftover of the
unsplit run. A cut is judged by its own record (`stale`), and a fit with
no lineage table beside it has nothing to be compared with.

#### `_helpers.SplitLineage.updated_or_raw`

```python
def updated_or_raw() -> Path
```

The table with rates when it is current, else the one lineage wrote.

A fitted table lineage has since rebuilt the source of
(`stale_fit_reason`) is ignored, said once per table, never deleted.

### `_helpers.TRACK_STACK_H5_NAME`

```python
TRACK_STACK_H5_NAME = 'tracking_strack.h5'
```

The label stack whose ``labels`` are relabelled to track ids, carrying the absolute-frame mapping as its ``frames`` dataset.

### `_helpers.blank_absent_links`

```python
def blank_absent_links(table: Any) -> Any
```

A lineage table whose links name only tracks it still has rows of, in place.

The ONE rule for a table some rows were taken out of (a split's cut, rows
outside the chamber): a track whose mother has no row
is a founder (``trackID_mother`` blanked); a division none of whose
daughters has a row is no division (``split`` 0, both daughter ids blanked).
Returns ``table``.

**Args:**

- `table`: A lineage table as a pandas DataFrame with ``trackID``, ``trackID_mother``, ``trackID_d1``, ``trackID_d2`` and ``split``.

### `_helpers.channel_lineages`

```python
def channel_lineages(
    pos_dir: Path,
    channel: str,
    *,
    cuts: bool = False,
    unfinished: bool = False,
    declared: Iterable[str] = (),
) -> list[SplitLineage]
```

Every split's lineage outputs for one (position, channel), as handles.

The unsplit ``lineage/`` first when there is one, then each split folder's
``lineage/`` in name order; a folder in the split door's exclude set
(`CHANNEL_SPLIT_EXCLUDES`), a hidden one or one without ``lineage/`` is not a
split. Each handle carries its channel and its split as the folder is named on
disk (``None`` for the unsplit run). For a reader that walks every split of a
channel, where `split_lineage` answers one named split.

All of them, not one: a reader that stitches them must stitch them all
(taking ``[0]`` renders whichever split sorts first and drops the rest).
A channel tracked over the whole movie gives its root ``lineage/`` alone: the
split folders a per-split run left beside it are superseded.
With ``cuts`` it gives instead each split growth_analysis cut out of it, in
name order, as `split_lineage` resolves it: a reader of a split's rates
(a growth movie) reads the cut, never the uncut whole movie. A
cut folder with no window (unfinished, or cut from a movie table since
rebuilt) is left out unless ``unfinished``; with ``unfinished``, each of
``declared`` that has no cut folder yet is listed too, for a stale-cut
refusal to name it (`NOT_CUT_YET`).

**Args:**

- `pos_dir`: One position's tracking directory, `Tracking/PosNN/`.
- `channel`: The channel directory name to look under; a missing one gives an empty list, silently.
- `cuts`: On a whole-movie channel, the split cuts rather than the root.
- `unfinished`: With ``cuts``, also the cuts with no window, for their writer and for a stale-cut refusal (`stale_cut_reason`).
- `declared`: With ``cuts`` and ``unfinished``, the declared splits' names: one with no cut folder is listed as its handle, folder absent.

### `_helpers.cut_split_rows`

```python
def cut_split_rows(table: Any, window: tuple[int, int]) -> Any
```

A whole-movie lineage table cut to one split's window, by rule P.

A split's statistics come from its own frames only: its rows are the frames
``a``-``b``; a cell alive before ``a`` is a founder (``trackID_mother``
blanked, ``first_frame`` = ``a``); a track whose mother has no row in the
window is a founder; ``last_frame`` is clipped to ``b``; a division none of
whose daughters has a row in the window is no division (``split`` 0, both
daughter ids blanked). Every other column, ``trackID`` among them, is kept as
the lineage stage wrote it: the label stacks and the proximity table are keyed
by it. Measured against per-split tracking on four positions in three
splits: tracks, divisions, cycles, lags and selection strength equal to within
the few links that differ in a split's first frames.

**Args:**

- `table`: The movie's lineage table (`RAW_LINEAGE_CSV_NAME`) as a pandas DataFrame, ``globalID`` as a column.
- `window`: The split's ``(first, last)`` frames, inclusive.

### `_helpers.lineage_files`

```python
def lineage_files(where: SplitLineage | Path | str) -> SplitLineage
```

The handle for a lineage directory a caller already holds.

For a helper whose callers pass a directory today; a `SplitLineage` comes back
unchanged, so the helper can take either.

**Args:**

- `where`: A channel's (and split's) ``lineage/`` directory, or a handle.

### `_helpers.pooled_lineage_record`

```python
def pooled_lineage_record(source_dir: Path, tables: Iterable[Path]) -> dict[str, str]
```

``{path under source_dir: fingerprint}`` of the lineage tables a run pooled,
for ``growth_scopes.json``'s `POOLED_LINEAGE_KEY`.

**Args:**

- `source_dir`: The experiment's source directory, the paths' root.
- `tables`: Lineage's own tables the run read (`SplitLineage.movie_csv`); a missing one is left out.

### `_helpers.pooled_table_refusal`

```python
def pooled_table_refusal(analysis_dir: Path, source_dir: Path) -> str | None
```

Why a scope's ``growth_data.csv`` may not be read: a lineage table it was
pooled from was rebuilt since (a re-track, growth_analysis not run again), so
its rows are another tracking's; ``None`` otherwise.

Read from the run's ``growth_scopes.json`` (`POOLED_LINEAGE_KEY`). A record
without that key (a tree analysed before it existed), an unreadable one, and
a table no longer on disk (a study member or a copy without its
``Tracking/`` tree) say nothing: the table is read as before.

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory, where the run's record is.
- `source_dir`: The experiment's source directory, the record's paths' root.

### `_helpers.position_lineages`

```python
def position_lineages(pos_dir: Path, *, cuts: bool = False) -> list[SplitLineage]
```

Every channel's `channel_lineages` for one position, channel by channel.

Each channel folder in name order, a hidden one or a file skipped; within a
channel, `channel_lineages`'s order. A reader that keys on a position's every
lineage output (a resume record's inputs) reads them here, never by walking
the position's tree, which also finds a lineage ``--test`` run's
``Verifications/lineage/``.

**Args:**

- `pos_dir`: One position's tracking directory, `Tracking/PosNN/`; a missing one gives an empty list, silently.
- `cuts`: As `channel_lineages`: a whole-movie channel's split cuts rather than its root.

### `_helpers.split_cut_record`

```python
def split_cut_record(
    window: tuple[int, int],
    split: str,
    source_fingerprint: str,
) -> dict[str, Any]
```

The record a split's cut folder gets, last (`SPLIT_CUT_RECORD_NAME`).

**Args:**

- `window`: The ``(first, last)`` frames the tables were cut to.
- `split`: The split's name as declared.
- `source_fingerprint`: The movie table's `fingerprint_inputs`, taken before it was read for the cut: a table rewritten meanwhile reads stale.

### `_helpers.split_input_files`

```python
def split_input_files(
    entries: Iterable[tuple[int, Path]],
    channels: Sequence[str],
    split_token: str,
    *,
    masks: bool = False,
    proximity: bool = False,
) -> list[Path]
```

The lineage files one split reads, for its job record: run and verify alike.

For each position, then each channel, whose rate table (`updated_csv`)
exists: that table, then, with ``masks``, the mask stack beside it, then,
with ``proximity``, the proximity table beside it (absent is fingerprinted as
absent, so one written later reads stale). A (position,
channel) without the table reads nothing and adds nothing. The one
enumerator the analyses that fingerprint their lineage tables share; five runners kept near-copies.

**Args:**

- `entries`: ``(position number, Tracking/PosNN/ directory)`` pairs, in order.
- `channels`: The channel directory names to look under, in order.
- `split_token`: The split to resolve, as `split_lineage` takes it.
- `masks`: Also list each table's mask stack (`masks_h5`), which the division validation reads.
- `proximity`: Also list each table's proximity table (`proximity_csv`), which an interface scope's cell-frame selection reads.

### `_helpers.split_lineage`

```python
def split_lineage(
    pos_dir: Path,
    channel: str,
    split_token: str,
    *,
    log: logging.Logger | None = None,
    unfinished: bool = False,
) -> SplitLineage | None
```

The lineage outputs of one (position, channel, split), or ``None``.

``None`` when the channel has no directory under ``pos_dir`` (silently) or the
split resolver finds no lineage directory for the split (it warns). Whether
each file exists is the caller's question. On a channel tracked over the whole
movie only `ROOT_SPLIT_TOKEN` resolves, to the whole movie's files; a named
split resolves to its cut folder inside the root ``lineage/``
(``lineage/splits/<split>/``, a folder already there matched as above, else
spelt as tracking names a split's folder), whether or not growth_analysis has
cut it yet: the tables there, the stacks and the proximity table at the root,
and the window from the cut's record. A cut with no window (none
yet, unfinished, or cut from a movie table since rebuilt) is ``None`` to a
reader, said in `stale_cut_reason`'s words (`NOT_CUT_YET` for one never
cut), so no reader takes an earlier lineage's rows for the current one;
``unfinished`` returns it for its writer and for the driver-side refusal
that names it.

**Args:**

- `pos_dir`: One position's tracking directory, `Tracking/PosNN/`.
- `channel`: The channel directory name to look under.
- `split_token`: The split to resolve (`ROOT_SPLIT_TOKEN` for the unsplit ``lineage/``), matched with separators and case ignored, so the analyses' sanitised token finds the folder tracking named by the typed label.
- `log`: The logger the split resolver warns through; `None` uses the runners' logger.
- `unfinished`: Also return a cut split's handle when it has no window (growth_analysis, which cuts it; a stale-cut refusal).

**Raises:**

- `ValueError`: ``split_token`` is blank. The unsplit run is `ROOT_SPLIT_TOKEN`, never ``""``; the resolver would drop a blank entry and answer ``None`` without a word.

### `_helpers.window_outside_span`

```python
def window_outside_span(window: tuple[int, int], span: tuple[int, int] | None) -> bool
```

Whether a split's window lies outside a whole-movie tree's tracked span.

An empty window (first after last), an unrecorded span, or a window
reaching past either end of the span: the movie lacks frames the split asks
for, so a cut of it would silently lack them. The rule
growth_analysis refuses a cut by.

**Args:**

- `window`: The split's declared ``(first, last)`` frames.
- `span`: The ``(first, last)`` frames the movie was tracked over.

### `_helpers.window_planes`

```python
def window_planes(files: SplitLineage, frames: Sequence[int]) -> list[int]
```

The stack planes a reader that walks every plane may use for this handle.

``frames`` is the stack's absolute frame per plane (its frame index). On a
split cut out of a whole-movie stack, only the planes inside its window;
every plane otherwise. A cut with no recorded window is refused: walking the
whole movie's planes for one split would pool the splits.

**Args:**

- `files`: The handle whose stacks are read.
- `frames`: The absolute frame of each plane, in plane order.

**Raises:**

- `ValueError`: ``files`` is a cut with no recorded window.
