# Developer reference: `_helpers.io`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Atomic on-disk I/O for runner outputs: JSON (re-exported from config.store),
HDF5 (temp-file + os.replace, ESTALE-retried for network filesystems), TIFF and
CSV. One door per artifact kind — a bare `imwrite`/`to_csv` in a runner is a
lint error (a rule in the maintainers' test suite).

### `_helpers.CLOCK_PARAM`

```python
CLOCK_PARAM = 'clock'
```

The key of the clock in a stage's parameter record (`clock_record`).

### `_helpers.FrameIndex`

```python
@dataclass(frozen=True)
class FrameIndex
    # constructor: __init__(frames: np.ndarray | None = None) -> None
```

Fields:

```python
frames: np.ndarray | None = None
```

Absolute-frame ↔ stack-index mapping for one lineage output.

Lineage writes its per-split stacks 0-based positionally, so a cell's recorded
``frame`` is its index in *that split's* stack, not its number in the
timelapse. That has already produced two silent, expensive bugs (the stab
mis-index and the second-split collapse; the absolute-frame-numbering plan). This type is the single place that
knows which convention a given lineage directory uses.

``frames`` holds the absolute (1-based) frame number of each stack index when
the producer recorded it. When it is absent — every output written before the
format change — ``is_absolute`` is False and the mapping is the identity, so a
caller written against this API is correct on old and new data alike.

#### `_helpers.FrameIndex.is_absolute`

```python
@property
is_absolute: bool
```

True when the producer recorded real frame numbers.

#### `_helpers.FrameIndex.to_index`

```python
def to_index(frame: int) -> int
```

Stack index for an absolute frame number (identity on legacy data).

A ``searchsorted``, not ``frame - first``: a frame-range export can have
gaps, where subtraction silently lands on the wrong slice — the very
failure mode this type exists to remove. Returns -1 for a frame the stack
does not contain, so callers fail a bounds check rather than wrap around
to the end via a negative index.

#### `_helpers.FrameIndex.to_frame`

```python
def to_frame(index: int) -> int
```

Absolute frame number for a stack index (identity on legacy data).

### `_helpers.H5Frames`

```python
class H5Frames
    # constructor: __init__(
    path: Path,
    key: str,
    shape: tuple[int, ...],
    dtype: Any = np.float32,
) -> None
```

Frame-indexed view of one HDF5 dataset: ``frames[i]`` reads ONE plane.

Drop-in for the ``np.ndarray`` `load_h5_dataset` returned where a consumer only
samples a few frames: same ``shape``/``ndim``/``len``/``[i]`` surface, same
float32 planes, without materialising the stack (2 x N planes over SMB to use
&lt;= 18 was the data_quality cost).

#### `_helpers.H5Frames.ndim`

```python
@property
ndim: int
```

*No docstring.*

#### `_helpers.H5Frames.read_many`

```python
def read_many(indices: Sequence[int]) -> np.ndarray
```

The planes at *indices* (any order, repeats allowed) in ONE file open.

``frames[i]`` per sampled index is an open per plane — 24 opens per
data_quality job for 12 sampled frames. h5py's fancy index
wants strictly increasing unique indices, so the request is sorted and
de-duplicated here and the result put back in the caller's order. Same
float32 planes as ``[i]``.

### `_helpers.TIME_METRIC_COLUMNS`

```python
TIME_METRIC_COLUMNS: dict[str, str] = ...
```

`growth_time_analysis`'s filename metric token -> the `growth_data` COLUMN a reader names the metric by, so every growth table is keyed on one spelling.

### `_helpers._now_utc`

*Defined in `friendchip.config.store` as `utc_now_iso`.*

```python
def _now_utc() -> str
```

*No docstring.*

### `_helpers.clock_record`

```python
def clock_record(
    source_dir: Path,
    config: Mapping[str, Any],
    positions: Iterable[Any],
) -> dict[str, Any]
```

The clock a stage's timed outputs were read on, by CONTENT, for its record.

What a timed stage reads (`growth_time_clock`, `frame_hours`): each
position's recorded acquisition minutes and its session offset from
``Tiff/_frame_times.json``, else the nominal
``growth_analysis.time_between_images_min``. The record enters as a hash of
the given positions' minutes and offsets, never as the file's mtime:
bio2tiff rewrites the file on every export, so an identical clock must not
read stale. No record, or none timing a given position, hashes as ``None``.
Shared by the stages whose record carries it, so a re-timed export reads
stale in each.

**Args:**

- `source_dir`: The experiment directory (its TIFF root, ``paths.tiff_directory``, holds the record).
- `config`: The experiment config; ``growth_analysis.time_between_images_min`` is the nominal interval (its default when unset).
- `positions`: The position numbers the stage reads; only their timing enters the hash.

**Returns:** ``{"time_between_images_min": float, "frame_times_sha256": str | None}``, recorded under `CLOCK_PARAM`.

### `_helpers.frame_index_inputs`

```python
def frame_index_inputs(h5_path: Path) -> list[Path]
```

Every file :func:`load_frame_index` may read for one ``h5_path``.

The ONE door for "what does the absolute-frame mapping depend on", because
the mapping has TWO sources: the h5's own ``frames`` dataset, and — for a
backfilled output that has none — ``lineage_manifest.json`` beside it. Three
resume fingerprints recorded only the h5 (``data_quality``,
``growth_radius_analysis``, ``growth_movies``), so editing, adding or
removing that sidecar changed WHICH mask plane belongs to a CSV row while
every cache still reported complete.

The sidecar is returned whether or not it exists: `fingerprint_inputs`
records an absent path as ``missing``, so absence → presence moves the
fingerprint, which is exactly the backfill case.

**Args:**

- `h5_path`: The lineage HDF5 stack the mapping is read from (e.g. `tracking_strack.h5` in a channel's `lineage/` directory).

### `_helpers.growth_time_clock`

```python
def growth_time_clock(frame: Any, exp_dir: Path, config: Any) -> Any
```

``frame`` with ``hours`` and ``time_source`` per row.

Hours are the experiment's own clock, since the imaging SESSION's first
frame (``Tiff/_frame_times.json``: each position's minutes through the door
every stage uses, `frame_hours`, plus `session_offset_minutes`), so an
analysed acquisition started after a LAS X restart sits where it was
imaged, not at 0 h. Recorded when the record times EVERY frame of the
position, else ``frame x growth_analysis.time_between_images_min`` with no
offset (``constant``), all or nothing per position so one trace never
mixes the two. The clock spans every split, which is what lets a reader
place the splits side by side.

**Args:**

- `frame`: A table with ``position`` and ``frame`` columns; returned with the two columns added.
- `exp_dir`: The experiment directory (holding its TIFF root, ``paths.tiff_directory``, default ``Tiff/``).
- `config`: The member's config (a mapping); its ``growth_analysis.time_between_images_min`` is the fallback interval. One that is no interval is read only where a position needs it: that position gets no hours, and the log names the experiment.

### `_helpers.growth_time_files`

```python
def growth_time_files(
    analysis_root: Path,
    scope: str,
    config: Any,
) -> tuple[list[tuple[str | None, Path]], list[str]]
```

``(files, stale)``: the ``(split token or None, path)`` of every
``all_positions_*.csv`` `growth_time_analysis` wrote under one scope, ``<scope>/time_analysis/[<split>/]``, that the member's config
still declares, and the folders left out.

The split is the file's own directory, judged by name against the config,
never by walking the tracking tree (a study member may have none): while
``splits.split_ranges`` declares splits, a folder whose split token
(`sanitize_split_label`) no declared split and no
``growth_time_analysis.selected_splits`` entry has is an earlier run's (a
renamed or removed split), and so are the flat files of the unsplit run
from before splits were added (named `STALE_ROOT_FOLDER_LABEL`), even when
the selection names the root, which every stage refuses once splits are
declared. With nothing declared, every folder is read, as
the runner then takes every tracking folder as a split. Two
declared names sharing a folder are not refused here: the folder is read.
The rule is `kept_split_tokens`, which the warehouse reads too.

**Args:**

- `analysis_root`: The member's ``Growth_rates_analysis`` directory.
- `scope`: The scope directory name (``whole_chamber``, ``interface_<R>um``).
- `config`: The member's config (a mapping; ``None`` or ``{}`` when it has none, which declares nothing).

### `_helpers.growth_time_tags`

```python
def growth_time_tags(
    frame: Any,
    path: Path,
    split: str | None,
    scope: str | None,
    channels: set[str],
) -> Any
```

``frame`` (one ``all_positions_*.csv`` of `growth_time_analysis`) tagged
with ``cell_group``, ``channel`` and ``metric`` from its filename, or
``None`` for a name carrying no known metric.

The name is ``all_positions_<group>_<metric>[_<scope>][_<split>]``. The
group is `experiment_cell_group`'s: the channel, or ``&lt;channel>-&lt;cell
type>`` on a plate mixing orientations; the channel is the known channel
the group starts with (``channels``), so a channel holding a ``-`` is never
cut short, and the metric token is stripped from the END, never split on
``_``.

**Args:**

- `frame`: The table read from ``path``; tagged in place and returned.
- `path`: The file it was read from.
- `split`: The split token the file's directory names, or ``None`` unsplit.
- `scope`: The scope the file belongs to, or ``None`` for an unscoped tree.
- `channels`: The member's channel names (from its growth table).

### `_helpers.has_track_rows`

```python
def has_track_rows(csv_path: str | Path) -> bool
```

True if a track table holds at least one data row.

The interface scopes need BOTH strains' tracked cells: a channel whose table is
empty has no partner to be near, so there is no interface to select. Callers ask
this before building an interface scope and, when it is False, skip the scope
(and say so) instead of selecting against a channel that measured nothing.
The whole-chamber rows never depend on it.

Shared by ``growth_analysis`` and ``growth_time_analysis``, which both gate their
interface scopes the same way.

**Args:**

- `csv_path`: A track table (e.g. a channel's `track_output_strack.csv`); a missing or empty file gives False.

### `_helpers.label_stack_ids`

```python
def label_stack_ids(df: Any) -> Any
```

The id each row of a post-gate table carries IN THE LABEL STACK's namespace.

``source_trackID`` where the jump gate renumbered the row, its own ``trackID``
otherwise (``fillna``, never a plain swap: a row whose provenance is blank keeps
the id it has). A frame predating those columns comes back unchanged.

The door for a reader that holds a MASK LABEL and needs the measurement for it —
the movie renderers, and the radius raw table they read. Its two neighbours answer
different questions: :func:`restore_track_identity` is the genealogy restoration and
DROPS post-jump segments by default, which would delete finite rates here; and
:func:`source_track_ids` / :func:`rekey_by_source_track` translate the other way,
re-keying a map measured BEFORE the gate onto the segment ids. Every segment is kept
here — segments partition a track's frames, so one (original id, frame) names exactly
one segment and two segments never colour the same frame.

**Args:**

- `df`: A lineage per-cell table (a pandas DataFrame) with a `trackID` column and, after the jump gate, `source_trackID`.

### `_helpers.load_frame_index`

```python
def load_frame_index(h5_path: Path) -> FrameIndex
```

Read the absolute-frame mapping beside a lineage ``labels`` stack.

Best-effort by design: a missing file, a missing ``frames`` dataset, or an
unreadable one all yield the identity mapping, which is exactly the legacy
behaviour. Never raises — a caller must not have to care which format it got.

**Args:**

- `h5_path`: The lineage HDF5 stack (e.g. `tracking_strack.h5`) whose `frames` dataset is read; when it has none, `lineage_manifest.json` in the same directory is read instead.

### `_helpers.load_h5_dataset`

```python
def load_h5_dataset(path: Path, key: str) -> np.ndarray | None
```

Load one dataset from an HDF5 file as float32, or ``None`` on any failure.

Falls back to the first dataset if ``key`` is absent. Returns ``None`` when the
file is missing (silently) or unreadable (logging a warning) — callers treat
absence as "no data" rather than an error.

**Args:**

- `path`: The HDF5 file; a missing file gives `None` without a warning.
- `key`: Name of the dataset to read; when the file has no such dataset, its first dataset is read instead.

### `_helpers.open_h5_frames`

```python
def open_h5_frames(path: Path, key: str, *, dtype: Any = np.float32) -> H5Frames | None
```

`load_h5_dataset`'s lazy counterpart: same key fallback, same ``None`` on failure.

**Args:**

- `path`: The HDF5 file; a missing file gives `None`.
- `key`: Name of the dataset to view; when absent, the file's first dataset is used.
- `dtype`: What the planes come back as (float32 unless a caller asks for another, e.g. `np.int32` for a label stack).

### `_helpers.read_csv_keeping_text`

```python
def read_csv_keeping_text(
    path: str | Path,
    text_columns: Any = None,
    *,
    exclude: Sequence[str] = (),
) -> Any
```

A CSV read with pandas' defaults, except where they would lose a text level.

The sample sheet keeps a level named ``NA``, ``None`` or ``TRUE`` as text,
but pandas' default read turns the first two into NaN and a column of only
true/false words into bools, so the level is gone (or respelt) by the time a
reader groups by it. Each named column is read again as the text
written whenever the default read lost something: a non-blank cell came back
missing, the column came back bool, or it is not numeric at all. A numeric
column that lost nothing keeps its numbers, so a dose axis keeps its type and
its spelling. A blank cell stays missing.

**Args:**

- `path`: The CSV to read.
- `text_columns`: The column names (matched case-insensitively) that hold a level; None means every column.
- `exclude`: Names (case-insensitive) never re-read as text, such as the position key a level table is joined on.

### `_helpers.read_stack_expression`

```python
def read_stack_expression(
    csv_path: Path,
    channel: str,
    background: str,
    frame_index: FrameIndex | None = None,
) -> dict[tuple[int, int], float]
```

``{(label id, stack index): reporter mean minus background}`` from a lineage table.

The reporter reading lineage took on each tracked cell (`reporter_columns`),
minus one of its backgrounds (`expression_columns`), keyed exactly as
`read_stack_growth_rates` keys a rate, so a renderer holding a mask label of
`tracking_strack.h5` finds its cell's value. A cell-frame whose mean or
background is NaN (a frame the reporter was not taken on) is left out, never
zero. A missing file, or a table without the reporter's columns, gives an
empty map. Never raises: a failure is logged and what was gathered is returned.

**Args:**

- `csv_path`: The lineage per-cell table to read (usually the one `updated_or_raw_csv` picks); a missing file gives an empty map.
- `channel`: The reporter channel whose columns are read (e.g. `GFP`).
- `background`: The background subtracted, one of `REPORTER_BACKGROUNDS`.
- `frame_index`: The stack's frame mapping (`load_frame_index`); `None` uses each row's raw `frame` value as its stack index.

### `_helpers.read_stack_growth_rates`

```python
def read_stack_growth_rates(
    csv_path: Path,
    frame_index: FrameIndex | None = None,
) -> dict[tuple[int, int], float]
```

``{(label id, stack index): growth rate}`` from a lineage per-cell table.

The id is the one the label stack carries (`label_stack_ids`: the original
track id of a jump-gate segment), and the index is the row's position in the
stack — ``frame_index.to_index`` of its absolute frame, the raw ``frame``
value without an index; a frame not in the stack is skipped. Rows with no
rate or no id are dropped, so no NaN enters the map; a later row wins a
duplicate key. A missing file or a table without the rate column gives an
empty map. Never raises: a failure mid-read is logged and what was gathered
so far is returned.

**Args:**

- `csv_path`: The lineage per-cell table to read (usually the one `updated_or_raw_csv` picks); a missing file gives an empty map.
- `frame_index`: The stack's frame mapping (`load_frame_index`); `None` uses each row's raw `frame` value as its stack index.

### `_helpers.read_stack_segment_breaks`

```python
def read_stack_segment_breaks(
    csv_path: Path,
    frame_index: FrameIndex | None = None,
) -> dict[int, tuple[int, ...]]
```

``{label id: stack indices where a new jump-gate segment of it begins}``.

The jump gate splits a track at a real area jump into segments with new
``trackID``s, and `read_stack_growth_rates` keys them all under the ORIGINAL id
(the label stack's), so one label's series runs across the step. This names the
steps: over the same rows that function keeps (a rate and an id, a frame in the
stack), a label's index is a break where the segment (``trackID``) differs from
the previous rated row's. Empty for a table without the gate's columns, an
ungated one, or one where no track jumped. Never raises (a failure is logged).

**Args:**

- `csv_path`: The lineage per-cell table to read (usually the one `updated_or_raw_csv` picks); a missing file gives an empty map.
- `frame_index`: The stack's frame mapping (`load_frame_index`); `None` uses each row's raw `frame` value as its stack index.

### `_helpers.rekey_by_source_track`

```python
def rekey_by_source_track(
    mapping: dict[tuple[int, int], Any],
    csv_path: str | Path,
) -> dict[tuple[int, int], Any]
```

Re-key a ``(original trackID, frame)`` mapping onto the segment ids of *csv_path*.

The one door for "this table was measured before the jump gate renumbered the
tracks". The returned mapping keeps every original key (the gate's new ids start
above the old maximum, so the two namespaces cannot collide) and ADDS the segment
key wherever the source key carried a value — an entry that was never measured
stays absent, so a caller's ``.get(key, default)`` still tells "not proximal" from
"not measured".

It translates for LOOKUP only; the segments keep their distinct ids, because a
window/lifetime statistic must not merge two segments into one cell.

**Args:**

- `mapping`: Values keyed by (original trackID, frame), as measured before the gate (e.g. a proximity verdict per cell-frame); never modified. When no row was renumbered this same object is returned, otherwise an extended copy.
- `csv_path`: The post-gate lineage table whose renumbered rows (see `source_track_ids`) supply the segment keys.

### `_helpers.restore_track_identity`

```python
def restore_track_identity(df: Any, *, pre_jump_only: bool = True) -> Any
```

Re-key an ``_updated.csv`` frame by the original lineage ``trackID``.

The jump gate renumbers ``trackID`` per segment but ``trackID_mother``/``_d1``/``_d2``
keep pre-split ids, so genealogy keys on ``source_trackID`` (a frame predating these
columns is returned unchanged). ``pre_jump_only`` (default) drops post-jump, possibly
merged-mask, segments; a forest builder passes ``False`` and blanks phenotype itself.

**Args:**

- `df`: A lineage per-cell table read from `track_output_strack_updated.csv` (a pandas DataFrame); never modified. A table without `source_trackID` is returned itself, otherwise a re-keyed copy.
- `pre_jump_only`: True (the default) keeps only each track's first segment (`segment_index` 0, a blank counted as 0), dropping the post-jump, possibly merged-mask segments; False keeps every segment. Either way the re-keyed copy has no `source_trackID` or `segment_index`, so a forest builder passes False and blanks the post-jump phenotype BEFORE this call.

### `_helpers.save_csv_atomic`

```python
def save_csv_atomic(path: Path | str, frame: Any, **kwargs: Any) -> None
```

Write a CSV that an interrupted run cannot leave half-written.

`DataFrame.to_csv` streams into the destination, so a killed stage leaves a
TRUNCATED table at the real path. That is worse here than for a TIFF: a
short CSV is indistinguishable from a small one, so nothing downstream can
detect it — every `growth_*` analysis reads the lineage table and would
simply compute on fewer cells, silently.

Three lineage sites made it sharper by rewriting the file IN PLACE
(read_csv -> modify -> to_csv on one path), where a kill destroyed a table
that already existed and cost ~58 min to produce.

Temp file in the SAME directory, because `os.replace` is only atomic within
one filesystem. Its name is `<name>.<random>.partial` (`tempnames.temp_prefix`; never dot-prefixed) and does NOT end in `.csv`, so
neither a concurrent `*.csv` glob nor the resume helper's output count
(`_count_outputs`) can mistake it for output — and `mkstemp` keeps it unique
so two writers targeting one path cannot race on a shared temp name.

NOT for an incremental reassembly, which never holds the whole table: that
goes through `stream_csv_atomic` (one temp for the whole stream, one rename).

A table byte-identical to the one already at ``path`` is NOT replaced, so
its mtime stays. `fingerprint_inputs` stats (name, size, mtime), and a
re-run of `growth_analysis` that rewrote unchanged `_updated.csv` tables
made every downstream resume record call its inputs changed: a figure-only
redraw of the corpus cost ~23 h instead of ~9. The comparison
reads the old file once, which is far cheaper than what it saves.

**Args:**

- `path`: Destination CSV; its parent directory is created if missing, and it is left untouched when the new table is byte-identical to it.
- `frame`: The table to write: anything with a pandas-style `to_csv` method.
- `**kwargs`: Passed unchanged to `frame.to_csv` (for example `index=False`).

### `_helpers.save_h5_atomic`

```python
def save_h5_atomic(
    path: Path,
    datasets: dict[str, np.ndarray],
    *,
    compression: str | None = 'gzip',
) -> None
```

Write an HDF5 file atomically with ESTALE retry for network filesystems.

Single writer for runner HDF5 outputs. Disables HDF5 file locking (safe on
networked/parallel filesystems) and writes through a temp file + os.replace.

``compression`` defaults to gzip level 4, which is right for LABEL stacks
(mostly zeros; `tracking_strack.h5`). Pass ``None`` for float32 fields:
measured on a 120x351x437 optical-flow stack, gzip-4 saved 7 % of the bytes
for a 100x slower write (1 617 vs 16 ms) and a 20x slower read, and lzf
saved nothing at all. Readers are codec-agnostic.

**Args:**

- `path`: Destination HDF5 file; its parent directory is created if missing.
- `datasets`: Dataset name to array; each entry becomes one dataset of the file.
- `compression`: `"gzip"` (the default) writes gzip level 4; any other value, `None` (uncompressed) included, is passed to h5py's `create_dataset` as is.

### `_helpers.save_json_atomic`

*Defined in `friendchip.config.store`.*

```python
def save_json_atomic(
    path: str | Path,
    data: Mapping[str, Any],
    *,
    sort_keys: bool = True,
) -> None
```

*No docstring.*

### `_helpers.save_npy_atomic`

```python
def save_npy_atomic(path: Path | str, array: np.ndarray) -> None
```

`np.save` that an interrupted run cannot leave half-written.

Same shape as `save_csv_atomic`: a `<name>.<random>.partial` temp in the same directory
(not dot-prefixed; not ending in ``.npy``, so no glob or output
count sees it), then
`os.replace`. Written through a file handle, because `np.save` appends
``.npy`` to a PATH that lacks it.

**Args:**

- `path`: Destination file, written under exactly this name (no `.npy` is appended); its parent directory is created if missing.
- `array`: The array `np.save` writes.

### `_helpers.save_parquet_atomic`

```python
def save_parquet_atomic(path: Path | str, frame: Any) -> None
```

Write a parquet table through a same-directory temp file and one rename.

For a table too large to read comfortably as CSV (the per-frame growth time
course of a study, `growth_aggregate`). The temp name follows
`save_csv_atomic`'s (`<name>.<random>.partial`), so no `*.parquet` glob can
see a half-written file.

**Args:**

- `path`: Destination; its parent directory is created if missing.
- `frame`: A pandas DataFrame; written without its index.

### `_helpers.save_text_atomic`

*Defined in `friendchip.config.store`.*

```python
def save_text_atomic(path: str | Path, text: str, *, mode: int | None = None) -> None
```

Write *text* to *path* atomically: a temp file in the same directory, then
``os.replace``; removed on every exit, Ctrl-C included. ``mode`` (e.g.
``0o755`` for a script) is applied after the replace, best-effort.

The one atomic text writer: ``_helpers.io`` re-exports it,
and the two script writers (``run_pipeline.sh`` here, the SLURM scripts in
``slurm.py``) had their own copies. Stdlib-only on purpose: ``slurm.py`` must
import without numpy (the maintainers' test suite pins the CLI's import cost).

**Args:**

- `path`: The destination file (``~`` expanded); its parent directory is created if missing.
- `text`: The full file content, written as UTF-8 with no newline translation.
- `mode`: Permission bits to set after the replace (``0o755`` for a script); ``None`` leaves the default. A failed chmod is ignored.

### `_helpers.save_tiff_atomic`

```python
def save_tiff_atomic(path: Path | str, image: np.ndarray, **kwargs: Any) -> None
```

Write a TIFF that an interrupted run cannot leave half-written.

`tifffile.imwrite` streams into the destination, so a killed export leaves a
TRUNCATED file at the real path — which is worse than a missing one:
bio2tiff's verifier checks for missing and zero-byte outputs only, so a
half-written frame passes verification and reaches segmentation as corrupt
data. Measured 2026-08-07: a Ctrl-C'd export left 80–88 partial frames per
position.

The temp file lives in the SAME directory, because `os.replace` is only
atomic within one filesystem — across a boundary it degrades to a copy, which
reintroduces exactly the torn write this exists to prevent. Its name is
`<name>.partial` (`tempnames.temp_path`): not dot-prefixed (a file created
under a dot name keeps DOS HIDDEN on CIFS) and not ending in
`.tif`, so neither a concurrent `*.tif` glob nor bio2tiff's already-exported
skip check can mistake it for output.

**Args:**

- `path`: Destination `.tif` file; its parent directory is created if missing.
- `image`: The array to write.
- `**kwargs`: Passed unchanged to `tifffile.imwrite` (compression, metadata, and so on).

### `_helpers.source_track_ids`

```python
def source_track_ids(csv_path: str | Path) -> dict[tuple[int, int], int]
```

``(segment trackID, frame) -> original trackID``, for every RENUMBERED row.

The jump gate's split policy hands each kept segment a NEW ``trackID`` and
records the pre-split one in ``source_trackID``. Anything measured BEFORE the
gate is keyed in the ORIGINAL namespace — the proximity/density maps read
``track_output_strack.csv``, which the gate never touched — so looking one up
with a segment id misses every split track silently.

Only rows whose id actually changed are listed, so the map is empty for a
pre-gate table, for the ``truncate`` policy (which renumbers nothing), and for
any split where no track jumped. Use :func:`rekey_by_source_track` to translate
a whole mapping; use this when only a few ids need resolving.

**Args:**

- `csv_path`: The post-gate lineage table (`track_output_strack_updated.csv`); an unreadable file is logged and gives an empty map.

### `_helpers.stream_csv_atomic`

```python
@contextmanager
def stream_csv_atomic(path: Path | str) -> Generator[Path]
```

A temp path to stream a CSV into part by part; it replaces ``path`` once.

For a table too large to hold, written as appended parts
(`growth_radius_analysis`'s multi-GB ``raw.csv``). Every part goes
to ONE temp file beside ``path`` (same naming as `save_csv_atomic`, so no
``*.csv`` glob sees it) and ``os.replace`` runs once after the last part: the
same peak disk as appending in place, and a killed run leaves the previous
table, never a truncated one. The resume manifest written after the stream
no longer has to be the only guard.

Nothing written (an empty temp) leaves ``path`` as it was, as the in-place
stream did when it had no part. A byte-identical result keeps ``path``'s
mtime, as in `save_csv_atomic`.

**Args:**

- `path`: The CSV the finished stream replaces; its parent directory is created if missing. The context yields the temp path the caller appends every part to.

### `_helpers.updated_or_raw_csv`

```python
def updated_or_raw_csv(midap_dir: Path) -> Path
```

The cleaned per-cell table, falling back to the raw one when it is absent
or a fit of an earlier lineage table (`SplitLineage.updated_or_raw`).

**Args:**

- `midap_dir`: A channel's lineage directory (`Tracking/PosNN/<Channel>/[<split>/]lineage/`), which holds `track_output_strack_updated.csv` and/or `track_output_strack.csv`.

### `_helpers.window_stack`

```python
def window_stack(
    files: SplitLineage | Path,
    frame_index: FrameIndex,
) -> tuple[FrameIndex, slice]
```

The planes of a stack a reader of this handle keeps, and their frame index.

On a split cut out of a whole-movie stack, the planes inside
its window: slice the stack with the returned slice, and look frames up in
the returned index. Anything else keeps every plane (``slice(None)``) and the
index as given.

**Args:**

- `files`: The handle (or lineage directory) whose stack is read.
- `frame_index`: The stack's frame index (`load_frame_index`).

**Raises:**

- `ValueError`: a cut whose window is unrecorded, or whose stack records no absolute frames (a whole-movie stack always does).
