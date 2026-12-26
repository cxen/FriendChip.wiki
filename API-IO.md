# API: IO

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.io.discovery`](#friendchipiodiscovery)
- [`friendchip.io.frame_times`](#friendchipioframe_times)
- [`friendchip.io.install`](#friendchipioinstall)
- [`friendchip.io.model_store`](#friendchipiomodel_store)
- [`friendchip.io.montage_review`](#friendchipiomontage_review)
- [`friendchip.io.names`](#friendchipionames)
- [`friendchip.io.scopes`](#friendchipioscopes)
- [`friendchip.io.splits`](#friendchipiosplits)
- [`friendchip.io.tempnames`](#friendchipiotempnames)
- [`friendchip.io.tiff_set`](#friendchipiotiff_set)
- [`friendchip.io.user_dirs`](#friendchipiouser_dirs)

## `friendchip.io.discovery`

### `io.discovery.TIFF_SET_SUFFIX`

```python
TIFF_SET_SUFFIX = '.tiffset'
```

What `friendchip import-tiffs` writes: a JSON list of which TIFF is which position, channel and frame, read as a raw recording (`io.tiff_set.open_raw_image`).

### `io.discovery.MICROSCOPY_EXTENSIONS`

```python
MICROSCOPY_EXTENSIONS = ('.lif', '.nd2', TIFF_SET_SUFFIX)
```

### `io.discovery.no_raw_files_message`

```python
def no_raw_files_message(image_dir: object) -> str
```

What every reader of the raw files says when there is none.

**Args:**

- `image_dir`: The folder that was searched.

### `io.discovery.is_real_data_file`

```python
def is_real_data_file(path: Path) -> bool
```

Whether this is a real data file, not a sidecar, a temp or a directory.

Every search for images goes through here. macOS and SMB put ``._<name>`` files
beside real ones. They have the same extension, cannot be read as images and sort
first, so a stage could open one in place of the recording, or report it as corrupt. Every name that starts with a dot is rejected, since no search here
wants a hidden file.

An atomic writer's temp (``frame.tif.<random>.partial``, `tempnames.is_temp_name`)
is rejected too. It has no leading dot, and a glob such as ``*.tif*``
would otherwise find a file that is half written.

**Args:**

- `path`: The candidate path. It must exist as a regular file.

### `io.discovery.iter_microscopy_files`

```python
def iter_microscopy_files(image_dir: str | Path) -> Iterator[Path]
```

Yield supported microscopy container files from a directory, sorted.

The parameter is `image_dir`, not `source_dir`: under "Work locally" staging
the raw acquisition stays at the origin while `source_directory` moves to a
local working directory, and a parameter named `source_dir` is an invitation
to pass the wrong one — which is exactly what four call sites did. Resolve
the argument with `config.adapters.image_source_directory`.

**Args:**

- `image_dir`: The directory with the raw recordings (``~`` expanded), top level only. Extensions must be all lower or all upper case: ``.Lif`` is not found.

### `io.discovery.list_microscopy_input_files`

```python
def list_microscopy_input_files(image_dir: str | Path) -> list[dict[str, Any]]
```

As `iter_microscopy_files`, with sizes — same `image_dir` contract.

**Args:**

- `image_dir`: The raw-acquisition directory, as for `iter_microscopy_files`. Each entry is ``{"name", "path", "sizeBytes"}``; ``sizeBytes`` is ``None`` when the file cannot be stat-ed.

## `friendchip.io.frame_times`

The time of every frame, recorded beside the TIFF export.

### `io.frame_times.FRAME_TIMES_NAME`

```python
FRAME_TIMES_NAME = '_frame_times.json'
```

### `io.frame_times.FRAME_TIMES_SCHEMA`

```python
FRAME_TIMES_SCHEMA = 1
```

Bumped when the record's meaning changes; a reader refuses any other value.

### `io.frame_times.IRREGULAR_INTERVAL_FRACTION`

```python
IRREGULAR_INTERVAL_FRACTION = 0.25
```

The guard's threshold: an interval more than this fraction off the nominal one. Every in-window interval of the 39-experiment corpus is within 8% (+/-25 s at 5 min) except the catch-up and delayed cycles, which are 48-100% off, so 25% separates the two with room on both sides.

### `io.frame_times.build_frame_times`

```python
def build_frame_times(
    microscopy_files: Iterable[Path],
    *,
    timestamps: TimestampReader | None = None,
) -> dict[str, Any]
```

The frame-times record for ``microscopy_files`` (nothing is written).

A position is recorded only when exactly ONE source file times it: the
export names a frame by its index inside its own file, so two files writing
the same ``PosNN`` would give one frame number two times. Such a position
is listed under ``ambiguous`` and left out, and so is a position whose
timestamps are not strictly increasing (a reader or acquisition fault that
no fit should divide by). A file the reader calls ``undated`` (valid times,
no valid absolute date) keeps its positions' minutes without a ``start``,
and is listed under ``undated`` with the reader's reason.

**Args:**

- `microscopy_files`: The raw ``.lif`` / ``.nd2`` files to time, each opened once. A position with fewer than two timestamps is skipped.
- `timestamps`: The per-file reader, returning ``{"positions": [...], "error": ...}``; ``None`` uses `friendchip.inspect.read_frame_timestamps`. Tests pass a stub.

### `io.frame_times.write_frame_times`

```python
def write_frame_times(
    tiff_root: Path,
    microscopy_files: Iterable[Path],
    *,
    timestamps: TimestampReader | None = None,
) -> Path | None
```

Build the record and write it to ``<tiff_root>/_frame_times.json``.

Best-effort by contract: a source that cannot be timed must never fail an
export or an analysis, so every failure is logged and ``None`` returned.
Nothing is written when no position could be timed.

**Args:**

- `tiff_root`: The experiment's ``Tiff/`` directory (created if absent). An existing record there keeps the positions this run does not time, except any it finds ambiguous.
- `microscopy_files`: The raw files to time, as for `build_frame_times`.
- `timestamps`: The per-file reader; ``None`` uses the real one.

### `io.frame_times.read_frame_times`

```python
def read_frame_times(tiff_root: Path) -> dict[str, Any] | None
```

The record at ``<tiff_root>/_frame_times.json``, or ``None``.

**Args:**

- `tiff_root`: The experiment's ``Tiff/`` directory. A missing, unreadable or other-schema record gives ``None`` (the last two with a warning).

### `io.frame_times.frame_minutes_by_position`

```python
def frame_minutes_by_position(
    record: Mapping[str, Any] | None,
    aliases: Mapping[int, int] | None = None,
) -> dict[int, dict[int, float]]
```

``{position number: {absolute frame: minutes}}`` from a record.

**Args:**

- `record`: A record from `read_frame_times`; ``None`` or empty gives ``{}``. A malformed position entry is left out.
- `aliases`: ``{position number: acquired number}``: a chamber cut from an acquired position's image keeps that position's clock.

### `io.frame_times.session_offset_minutes`

```python
def session_offset_minutes(
    record: Mapping[str, Any] | None,
    aliases: Mapping[int, int] | None = None,
) -> dict[int, float]
```

``{position number: minutes}`` from the imaging SESSION's first frame to
each position's own first frame.

A record's minutes count from each position's first frame, so an experiment
whose analysed positions are a SECOND acquisition in the same file (a LAS X
restart: the first acquisition's positions are recorded too, and left
unanalysed) put that acquisition's frame 1 at 0 h, on top of another date's
first split. The session is every position the record times, so the offset
puts each position on one clock for the whole experiment. A position
without a readable ``start`` is left out (its caller adds nothing).

**Args:**

- `record`: A frame-times record as `read_frame_times` returns it; ``None`` or empty gives ``{}``.
- `aliases`: ``{position number: acquired number}``, as in `frame_minutes_by_position`.

### `io.frame_times.load_frame_minutes`

```python
def load_frame_minutes(
    tiff_root: Path,
    aliases: Mapping[int, int] | None = None,
) -> dict[int, dict[int, float]]
```

``{position number: {absolute frame: minutes}}`` read from ``tiff_root``.

The read-only door for a stage downstream of ``growth_analysis`` (which
backfills the record): no record, or an unreadable one, is ``{}`` and every
position falls back to the constant interval.

**Args:**

- `tiff_root`: The experiment's ``Tiff/`` directory, where the record lives.
- `aliases`: ``{position number: acquired number}``, as in `frame_minutes_by_position`.

### `io.frame_times.frame_hours`

```python
def frame_hours(
    frames: Iterable[int],
    frame_minutes: Mapping[int, float] | None,
    nominal_min: float,
) -> tuple[list[float], str]
```

``(hours, source)`` for ``frames``, in the order given.

The recorded acquisition time when ``frame_minutes`` times EVERY frame, else
``frame x nominal_min`` — all or nothing, like ``growth_analysis``' window
axis, so one fit never mixes recorded and assumed time. ``source`` is
``"acquisition"`` or ``"constant"``. Only differences between the hours are
meaningful: recorded times count from the position's first recorded frame,
the constant from frame 0.

**Args:**

- `frames`: Absolute frame numbers, in the order the hours are wanted.
- `frame_minutes`: One position's ``{absolute frame: minutes}`` (from `load_frame_minutes`); ``None`` or empty means the constant interval.
- `nominal_min`: The configured interval between frames, in minutes (``growth_analysis.time_between_images_min``).

### `io.frame_times.ensure_frame_times`

```python
def ensure_frame_times(
    tiff_root: Path,
    image_dir: Path,
    *,
    timestamps: TimestampReader | None = None,
) -> dict[str, Any] | None
```

Read the record, backfilling it from the raw files when it is absent.

The backfill is what lets an experiment exported before this record existed
get real frame times on a re-analysis, without re-exporting its TIFFs.

**Args:**

- `tiff_root`: The experiment's ``Tiff/`` directory, where the record is read and, on a backfill, written.
- `image_dir`: The directory holding the raw acquisition files (the origin under "Work locally" staging). Missing or empty means no backfill and ``None``.
- `timestamps`: The per-file reader; ``None`` uses the real one.

### `io.frame_times.irregular_interval_warnings`

```python
def irregular_interval_warnings(
    record: Mapping[str, Any] | None,
    windows: Mapping[str, tuple[int, int]],
    nominal_min: float,
    *,
    fraction: float = IRREGULAR_INTERVAL_FRACTION,
) -> list[str]
```

One line per analysis window holding an interval off ``nominal_min``.

``windows`` is ``{split label: (first frame, last frame)}``. An interval is
"inside" a window when both its frames are. Positions that share the same
irregular frames are reported together, so a catch-up cycle visible at all
twenty positions is one line, not twenty.

No windows (an experiment without ``splits.split_ranges``) means one window,
the whole run: such an experiment is fitted over every frame, so the guard
reads every frame too. It was silent there.

**Args:**

- `record`: The frame-times record; ``None`` or empty gives no lines.
- `windows`: ``{split label: (first frame, last frame)}``, absolute and inclusive; empty means the whole run.
- `nominal_min`: The configured interval, in minutes; ``<= 0`` gives no lines.
- `fraction`: How far off ``nominal_min`` (as a fraction of it) a per-frame interval must be to be reported; default `IRREGULAR_INTERVAL_FRACTION` (0.25).

### `io.frame_times.frame_time_axis`

```python
def frame_time_axis(
    frames: Any,
    frame_minutes: Mapping[int, float] | None,
    nominal_min: float,
) -> tuple[Any, dict[str, Any]]
```

``(to_x, record)``: the fit/gate abscissa for a table's frames.

The ONE door for it: ``growth_analysis`` fits and gates on it, and
``data_quality``'s growth recompute must use the same axis or it flags every
window that spans an irregular interval. Moved from
``growth_analysis``.

``to_x`` maps absolute frame numbers to the acquisition time in units of the
nominal interval when ``frame_minutes`` times EVERY frame in the table, and
is the identity otherwise — one table never mixes the two, so a window can
not straddle recorded and assumed time. ``record`` says which was used.

**Args:**

- `frames`: The table's absolute frame numbers (array-like, repeats allowed).
- `frame_minutes`: One position's ``{absolute frame: minutes}``; ``None`` or empty gives the identity axis.
- `nominal_min`: The configured interval, in minutes; recorded times are divided by it, so ``to_x`` stays in frame units.

## `friendchip.io.install`

Where this FriendChip is installed, and the one way to spell a ``pixi run`` on it.

### `io.install.AS_IS_FLAGS`

```python
AS_IS_FLAGS = ('--as-is', '-x')
```

What ``pixi run`` needs on an install this account cannot write.

### `io.install.checkout_root`

```python
def checkout_root() -> Path
```

The repository the running FriendChip was imported from.

### `io.install.is_read_only`

```python
def is_read_only(root: Path) -> bool
```

Whether this account cannot write the environments of the install at ``root``.

A ``root`` that does not exist is not read-only: nothing is known about it.

**Args:**

- `root`: The checkout, the directory holding ``pixi.toml``.

### `io.install.owner_name`

```python
def owner_name(path: Path) -> str
```

The account that owns ``path``, by name, else its numeric id, else "its owner".

**Args:**

- `path`: A file or directory.

### `io.install.shared_prefix`

```python
def shared_prefix(root: Path) -> Path | None
```

The directory ``install.sh --shared`` was given, when ``root`` is its checkout.

That install holds its own pixi and launcher beside the checkout
(``<prefix>/bin/pixi``, ``<prefix>/bin/friendchip``); ``None`` for any other.

**Args:**

- `root`: The checkout.

### `io.install.pixi_run_flags`

```python
def pixi_run_flags(manifest: Path | None) -> tuple[str, ...]
```

:data:`AS_IS_FLAGS` when ``manifest``'s install is read-only here, else nothing.

**Args:**

- `manifest`: The install's ``pixi.toml``; ``None`` when pixi is to find it.

### `io.install.pixi_run_argv`

```python
def pixi_run_argv(
    manifest: Path | None,
    env: str,
    *command: str,
    as_is: bool = False,
) -> list[str]
```

The ``pixi run`` command line that runs ``command`` in ``env``.

**Args:**

- `manifest`: The install's ``pixi.toml``; ``None`` leaves pixi to find it.
- `env`: The pixi environment.
- `*command`: The program and its arguments.
- `as_is`: Run in the environment as it is installed, never solving or installing first, on an install this account can write too.

## `friendchip.io.model_store`

Segmentation models that are downloaded from Zenodo, always in their latest version.

### `io.model_store.ZENODO_TIMEOUT_S`

```python
ZENODO_TIMEOUT_S = 30
```

Seconds to wait for Zenodo to answer, and to send a file.

### `io.model_store.ZenodoModel`

```python
@dataclass(frozen=True)
class ZenodoModel
    # constructor: __init__(record: int, what: str, licence: str, cite: str) -> None
```

Fields:

```python
record: int
what: str
licence: str
cite: str
```

A model on Zenodo: any version's record, what it is, and its terms.

### `io.model_store.ZENODO_MODELS`

```python
ZENODO_MODELS: dict[str, ZenodoModel] = ...
```

The models offered by name, beside Omnipose's own. The brightfield model is a one-channel network without a boundary output (Lo et al. 2024).

### `io.model_store.ModelUnavailable`

```python
class ModelUnavailable(RuntimeError)
```

Why a model is not on this computer, in words for the log and the page.

### `io.model_store.models_dir`

```python
def models_dir() -> Path
```

The folder Omnipose keeps its networks in, where these are kept too.

### `io.model_store.cached_model`

```python
def cached_model(name: str) -> Path | None
```

The file of ``name`` on this computer, or None when it was never fetched.

**Args:**

- `name`: One of ``ZENODO_MODELS``.

### `io.model_store.fetch_latest`

```python
def fetch_latest(name: str) -> tuple[Path, str]
```

The file of ``name`` in its record's latest version, and what was done.

Asks Zenodo for the latest version and downloads it when the file here is another
one or none. Without an answer the file here is used as it is. Raises
`ModelUnavailable` when there is neither an answer nor a file.

**Args:**

- `name`: One of ``ZENODO_MODELS``.

**Returns:** The file's path, and a sentence: which version it is, and whether it was downloaded, already here, or could not be checked.

## `friendchip.io.montage_review`

The record that someone looked at an experiment's data_quality montage ([INV-26]).

### `io.montage_review.MONTAGE_REVIEW_RULE`

```python
MONTAGE_REVIEW_RULE = 'INV-26'
```

The tag ``data_quality`` writes into each montage-index row (column ``REVIEW_RULE_COLUMN``) to say "this index needs a recorded look".

### `io.montage_review.REVIEW_RULE_COLUMN`

```python
REVIEW_RULE_COLUMN = 'review_rule'
```

### `io.montage_review.MONTAGE_INDEX_GLOB`

```python
MONTAGE_INDEX_GLOB = 'data_quality_montage_index*.csv'
```

The montage indexes ``data_quality`` writes, one per split directory (or one at the root of an unsplit experiment).

### `io.montage_review.REVIEW_RECORD_NAME`

```python
REVIEW_RECORD_NAME = '_montage_review.json'
```

### `io.montage_review.REVIEW_SHEET_NAME`

```python
REVIEW_SHEET_NAME = 'montage_review.csv'
```

### `io.montage_review.REVIEW_SCHEMA`

```python
REVIEW_SCHEMA = 1
```

### `io.montage_review.VERDICTS`

```python
VERDICTS = ('artefact', 'real', 'unsure')
```

### `io.montage_review.REVIEW_GUIDE`

```python
REVIEW_GUIDE = ...
```

What a reviewer does, in the words the command prints (listing and --help) and the wiki page repeats; the maintainers' test suite holds the page to it.

### `io.montage_review.VERDICT_MEANINGS`

```python
VERDICT_MEANINGS = ...
```

One line per verdict: when to write it.

### `io.montage_review.strip_hint`

```python
def strip_hint(strip: Mapping[str, Any], fastest: bool) -> str
```

What to look for in one strip, from why it was drawn.

The montage draws the fastest and slowest growth, divided tracks, flagged
ones, and segments after an area jump; each fails in its own way.

**Args:**

- `strip`: One strip (`montage_strips` row: ``growth``, ``segment_index``, ``divided``, ``flagged``).
- `fastest`: Whether its growth is in the upper half of its index's strips.

### `io.montage_review.with_hints`

```python
def with_hints(strips: list[dict[str, str]]) -> list[dict[str, str]]
```

*strips* with a ``look_for`` hint each (`strip_hint`), ranked within its index.

**Args:**

- `strips`: `montage_strips` rows.

### `io.montage_review.STATE_NO_MONTAGE`

```python
STATE_NO_MONTAGE = 'no_montage'
```

``review_state(...)["state"]`` values.

### `io.montage_review.STATE_CHECKED`

```python
STATE_CHECKED = 'checked'
```

### `io.montage_review.STATE_NOT_REVIEWED`

```python
STATE_NOT_REVIEWED = 'not_reviewed'
```

### `io.montage_review.STATE_STALE`

```python
STATE_STALE = 'stale'
```

### `io.montage_review.STATE_REVIEWED`

```python
STATE_REVIEWED = 'reviewed'
```

### `io.montage_review.NEEDS_LOOK`

```python
NEEDS_LOOK = (STATE_NOT_REVIEWED, STATE_STALE)
```

The states ``friendchip status`` warns about.

### `io.montage_review.ANALYSIS_DIR_NAME`

```python
ANALYSIS_DIR_NAME = 'Growth_rates_analysis'
```

``runners._helpers.ANALYSIS_DIR_NAME``, spelled here because that package imports numpy and ``status`` must not (held equal by ``MontageReviewTests``).

### `io.montage_review.data_quality_dir`

```python
def data_quality_dir(source_dir: Path) -> Path
```

``<experiment>/Growth_rates_analysis/whole_chamber/data_quality/``.

**Args:**

- `source_dir`: The experiment's source directory (``paths.source_directory``).

### `io.montage_review.montage_indexes`

```python
def montage_indexes(dq_dir: Path) -> dict[str, Path]
```

``{path relative to dq_dir: path}`` of every montage index, root and
split directories (one level, as ``split_output_dir`` writes them).

**Args:**

- `dq_dir`: The whole-chamber ``data_quality/`` directory (`data_quality_dir`).

### `io.montage_review.montage_strips`

```python
def montage_strips(dq_dir: Path) -> list[dict[str, str]]
```

Every drawn strip of every index that carries the review rule.

``file`` is relative to ``dq_dir`` (the index's own ``file`` is relative to
its split directory). A row with an empty ``file`` names a channel that got
no strip and is not something to look at.

**Args:**

- `dq_dir`: The whole-chamber ``data_quality/`` directory. An index without the ``review_rule`` column contributes no strips.

### `io.montage_review.read_review`

```python
def read_review(dq_dir: Path) -> dict[str, Any] | None
```

The recorded montage review of a data-quality folder, or ``None`` when there is
none or it cannot be read.

**Args:**

- `dq_dir`: The ``data_quality`` output folder.

### `io.montage_review.review_state`

```python
def review_state(source_dir: Path) -> dict[str, Any]
```

Whether this experiment's montage has a current recorded look.

``{"state", "n_strips", "reviewer", "reviewed_at", "counts", "changed",
"record", "sheet"}``; ``changed`` names the indexes that differ from the
ones the review covered (added, removed or rewritten).

**Args:**

- `source_dir`: The experiment's source directory; its ``data_quality/`` indexes and ``_montage_review.json`` are read, nothing is written.

### `io.montage_review.write_sheet`

```python
def write_sheet(source_dir: Path, *, overwrite: bool = False) -> tuple[Path, int]
```

Write ``montage_review.csv``: one row per current strip, verdict blank.

Refuses to overwrite a sheet that already holds a verdict unless ``overwrite``
(it is someone's half-done look). Returns ``(path, n_strips)``.

**Args:**

- `source_dir`: The experiment's source directory; the sheet is written into its whole-chamber ``data_quality/``.
- `overwrite`: Replace a sheet even when it already holds a verdict. A sheet without any verdict is replaced either way.

### `io.montage_review.record_review`

```python
def record_review(
    source_dir: Path,
    *,
    reviewer: str,
    sheet: Path | None = None,
) -> dict[str, Any]
```

Validate the sheet against the CURRENT strips and write the record.

Every strip needs one of ``VERDICTS``; a sheet row naming a file that is not
a current strip is an error too (it was filled in against another draw).
Raises ``ValueError`` listing every problem; returns the record written.

**Args:**

- `source_dir`: The experiment's source directory; the record goes to its whole-chamber ``data_quality/_montage_review.json``.
- `reviewer`: Who looked, stored in the record; blank is refused.
- `sheet`: The filled-in sheet; ``None`` reads ``montage_review.csv`` in the same ``data_quality/`` directory.

## `friendchip.io.names`

The one filter for a configured list of names (positions, channels, splits).

### `io.names.name_list`

```python
def name_list(raw: object) -> list[str]
```

A configured list of names — positions, channels — as clean strings.

The ONE filter for "which names did the user select". A list or tuple, each
item stripped; ``None`` and blank items dropped; anything that is not a list
is no selection at all. The webapp used ``if str(x)``, which lets ``None``
through as the name ``"None"``, while the runners used ``if x``, which drops
it — so the webapp could validate a selection by a different rule than the
runner then read it by — the shape of an earlier colour-validator bug.

**Args:**

- `raw`: The configured value, e.g. ``positions.selected``. A list or tuple is read item by item; any other value gives an empty list.

### `io.names.parse_position_index`

```python
def parse_position_index(pos_name: object) -> int | None
```

The number of a position name: ``'Pos03'`` → 3, ``'Pos04-02'`` → 10402.

The only parser for a position name. It reads the digits at the end
of the name, and ``None`` when there are none.

A chamber's name (``PosNN-kk``) gives its own number, `chamber_number`,
never that of its image or of another position. A ``-`` ending that no chamber has
(``Pos100-02``) is ``None``.

A column of position numbers with one blank cell is read as floats, so ``"2.0"`` is
position 2. A fraction such as ``"1.5"`` is ``None``. ``Pos02.2`` is
not a bare number, and its last digits give 2.

`_helpers.scope.position_numbers` reads a whole column in the same way.

**Args:**

- `pos_name`: A position name such as ``"Pos03"``; any value is read through ``str`` and stripped, so an int, a float and its text also parse.

### `io.names.CHAMBER_NUMBER_BASE`

```python
CHAMBER_NUMBER_BASE = 100
```

Several chambers on one image. Chamber k (1 to 99) of acquired position NN (1 to 99) is named ``PosNN-kk`` (``Pos04-02``) in its folders, file names, config keys and every figure, and numbered CHAMBER_NUMBER_OFFSET + NN x CHAMBER_NUMBER_BASE + k (10402) in every integer column and the sample sheet. A dash, not ``_``, which separates the sections of a file name (``Pos04-02_track_3.png``); k padded, so ``ls``, a plain sort and a file browser's natural sort all list a chamber right after its image. The offset puts every chamber's number above any acquisition's (bio2tiff refuses one with that many positions), so the name and the number convert by arithmetic alone, with no config: a door that needed one would spell a chamber wrong, silently, wherever none was at hand.

### `io.names.CHAMBER_NUMBER_OFFSET`

```python
CHAMBER_NUMBER_OFFSET = 10000
```

### `io.names.MAX_CHAMBERS_PER_IMAGE`

```python
MAX_CHAMBERS_PER_IMAGE = CHAMBER_NUMBER_BASE - 1
```

The most chambers one image can be cut into: k runs 1 to this.

### `io.names.MAX_CHAMBERED_IMAGE`

```python
MAX_CHAMBERED_IMAGE = CHAMBER_NUMBER_BASE - 1
```

The highest acquired position number an image with chambers can have.

### `io.names.chamber_number`

```python
def chamber_number(image: int, k: int) -> int | None
```

The position number of chamber ``k`` of image ``image``, or ``None``.

``chamber_number(4, 2)`` is 10402. ``None`` when either is out of range (an
image 1 to `MAX_CHAMBERED_IMAGE`, a chamber 1 to `MAX_CHAMBERS_PER_IMAGE`), so
a malformed name is no number rather than another position's.

**Args:**

- `image`: The acquired position's number.
- `k`: The chamber's number on that image.

### `io.names.chamber_parts`

```python
def chamber_parts(number: Any) -> tuple[int, int] | None
```

``(image, k)`` for a chamber's position number (10402 → ``(4, 2)``), else ``None``.

**Args:**

- `number`: A position number (anything ``int`` accepts); a non-number is ``None``.

### `io.names.position_name`

```python
def position_name(number: Any) -> str
```

THE name of position ``number``: ``PosNN``, or ``PosNN-kk`` for a chamber.

``3`` → ``"Pos03"``, ``150`` → ``"Pos150"``, ``10402`` → ``"Pos04-02"``. The
inverse of `parse_position_index`; every name spelt from a number goes
through here.

**Args:**

- `number`: A position number (anything ``int`` accepts).

## `friendchip.io.scopes`

Analysis scopes: which cells a growth analysis describes.

### `io.scopes.WHOLE_CHAMBER`

```python
WHOLE_CHAMBER = 'whole_chamber'
```

### `io.scopes.FAMILY_WHOLE`

```python
FAMILY_WHOLE = 'whole_chamber'
```

The scope families. ``FAMILY_INTERFACE`` is the default interface view (auxotroph selected, prototroph whole chamber); ``FAMILY_INTERFACE_BOTH`` selects both strains.

### `io.scopes.FAMILY_INTERFACE`

```python
FAMILY_INTERFACE = 'interface'
```

### `io.scopes.FAMILY_INTERFACE_BOTH`

```python
FAMILY_INTERFACE_BOTH = 'interface_both'
```

### `io.scopes.GROWTH_DATA_NAME`

```python
GROWTH_DATA_NAME = 'growth_data.csv'
```

### `io.scopes.GROWTH_DATA_SPLIT_GLOB`

```python
GROWTH_DATA_SPLIT_GLOB = 'growth_data_*.csv'
```

Per-split tables beside ``growth_data.csv`` (``growth_data_<split>.csv``).

### `io.scopes.distance_token`

```python
def distance_token(radius_um: float) -> str
```

``5um``, ``7p5um`` — the token for a distance in µm, in a column or a path.

Whole micrometres print without a decimal; anything finer keeps it with the
point spelled ``p`` so the token is a safe path and column component. The
``proximity`` columns and the interface scope names share it.

**Args:**

- `radius_um`: The distance in µm, finite and positive (else ``ValueError``). At most 6 significant digits are spelled (7.123456 gives ``7p12346um``).

### `io.scopes.interface_scope`

```python
def interface_scope(radius_um: float, *, both: bool = False) -> str
```

The interface scope at ``radius_um``: ``interface_5um`` (the default view:
auxotroph at the interface, prototroph whole chamber) or, with ``both``,
``interface_both_5um`` (both strains at the interface).

**Args:**

- `radius_um`: The interface distance in µm, spelled by `distance_token`.
- `both`: ``True`` for the both-strains family (``interface_both_<R>um``), ``False`` (default) for the default view (``interface_<R>um``).

### `io.scopes.RADIUS_BUNDLE_COLLISION_FIX`

```python
RADIUS_BUNDLE_COLLISION_FIX = 'Give each distance its own whole micron, or drop the duplicate.'
```

What to do about distances that share a bundle name; said after `radius_bundle_collision_note` by `friendchip status` and the webapp's save.

### `io.scopes.radius_bundle_name`

```python
def radius_bundle_name(radius_um: float) -> str
```

``manual_15um``: a distance's radius bundle, named by its WHOLE micron.

Unlike `distance_token`, the name rounds, so 15.08 µm names the same bundle
as 15 µm (`radius_bundle_collisions`).

**Args:**

- `radius_um`: The distance in µm; finite.

### `io.scopes.radius_bundle_collisions`

```python
def radius_bundle_collisions(distances_microns: object) -> dict[str, list[float]]
```

Bundle names more than one configured distance rounds to.

``{name: [the distance that gets the bundle, the ones that get none]}``, in
the order listed; the same distance listed twice is one distance. Empty when
every distance names its own bundle. Read the way the radius stage resolves
``growth_radius_analysis.distances_microns``: a value that is not a list
means the defaults, which never share a name, and an entry that is not a
finite number above 0 is skipped. Never raises.

**Args:**

- `distances_microns`: The configured distances (µm), as the config holds them (``None`` when the key is absent).

### `io.scopes.radius_bundle_collision_note`

```python
def radius_bundle_collision_note(collisions: Mapping[str, Sequence[float]]) -> str
```

The one wording for `radius_bundle_collisions`' result; ``""`` for none.

The radius stage logs it and puts it in its message; `friendchip status` and
the webapp's save add `RADIUS_BUNDLE_COLLISION_FIX` after it.

**Args:**

- `collisions`: `radius_bundle_collisions`' result.

### `io.scopes.ScopeName`

```python
class ScopeName(NamedTuple)
```

Fields:

```python
family: str
distance_um: float | None
```

A parsed scope name: its family and, for an interface scope, the distance.

### `io.scopes.parse_scope`

```python
def parse_scope(name: str) -> ScopeName | None
```

The ONE reading of a scope name; every predicate below derives from it.

``None`` for anything that is not a scope. A stage that treats the two
interface families differently branches on ``family`` — never on a prefix,
since ``interface_both_5um`` also starts with ``interface_``.

**Args:**

- `name`: A candidate scope name, e.g. a ``Growth_rates_analysis/`` child's name; read through ``str``.

### `io.scopes.is_scope`

```python
def is_scope(name: str) -> bool
```

Does a ``Growth_rates_analysis/`` child name a scope directory?

**Args:**

- `name`: The directory (or candidate scope) name, as for `parse_scope`.

### `io.scopes.is_interface_scope`

```python
def is_interface_scope(scope: str) -> bool
```

Either interface family (``interface_<R>um`` or ``interface_both_<R>um``).

**Args:**

- `scope`: A scope name; ``whole_chamber`` and non-scopes give ``False``.

### `io.scopes.selects_both_channels`

```python
def selects_both_channels(scope: str) -> bool
```

Does the scope select BOTH strains' cell-frames (``interface_both_<R>um``)?

**Args:**

- `scope`: A scope name; any other family or a non-scope gives ``False``.

### `io.scopes.scope_output_dir`

```python
def scope_output_dir(analysis_dir: Path, scope: str) -> Path
```

``<analysis_dir>/<scope>/`` — where a scope's analyses write.

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory (or a test run's verification root beneath it).
- `scope`: A scope name; anything `is_scope` rejects raises ``ValueError``.

### `io.scopes.scope_file_suffix`

```python
def scope_file_suffix(scope: str) -> str
```

``_<scope>`` — the filename token, placed before the split token.

**Args:**

- `scope`: A scope name; anything `is_scope` rejects raises ``ValueError``.

### `io.scopes.growth_data_csv`

```python
def growth_data_csv(analysis_dir: Path, scope: str = WHOLE_CHAMBER) -> Path
```

The ``growth_data.csv`` of ``scope`` under ``analysis_dir``.

``analysis_dir`` is ``Growth_rates_analysis/`` (or a test run's verification
root beneath it). Always the scoped path, present or not, so a "not found"
names where the table belongs. A root ``growth_data.csv`` (a tree analysed
before the scope layout) is never read: it was a fallback until the corpus
rerun, then only a hazard — a missing scoped table read a stale root copy.

**Args:**

- `analysis_dir`: The ``Growth_rates_analysis/`` directory, as above.
- `scope`: The scope whose table is wanted; default ``whole_chamber``.

### `io.scopes.growth_data_split_csvs`

```python
def growth_data_split_csvs(analysis_dir: Path, scope: str = WHOLE_CHAMBER) -> list[Path]
```

The per-split ``growth_data_<split>.csv`` beside the scope's table.

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory (or a test run's verification root beneath it).
- `scope`: The scope directory searched; default ``whole_chamber``. The list is sorted and empty when none exist.

### `io.scopes.table_home`

```python
def table_home(csv_path: Path) -> Path
```

The analysis root a growth table belongs to, whichever layout it is in.

``…/Growth_rates_analysis/whole_chamber/growth_data.csv`` answers
``…/Growth_rates_analysis`` — where the experiment-level tables live. A table
outside any scope directory answers its own directory.

**Args:**

- `csv_path`: The path of a growth table (any name); only its parent directories are inspected, the file need not exist.

### `io.scopes.table_scope`

```python
def table_scope(csv_path: Path) -> str | None
```

The scope a growth table's directory names, or ``None`` outside one.

``…/Growth_rates_analysis/interface_10um/growth_data.csv`` answers
``interface_10um``. An experiment's own scope table carries no ``scope``
column, so its directory is the only place its scope is stated.

**Args:**

- `csv_path`: The path of a growth table (any name); only its parent directory's name is read, the file need not exist.

### `io.scopes.SCOPE_RECORD_NAME`

```python
SCOPE_RECORD_NAME = 'growth_scopes.json'
```

Written by ``growth_analysis`` at the analysis root: which scopes it wrote.

### `io.scopes.INTERFACE_PROTOTROPH_KEY`

```python
INTERFACE_PROTOTROPH_KEY = 'interface_prototroph'
```

``growth_scopes.json`` key: the channel an ``interface_<R>um`` scope leaves unselected (the prototroph), or null when no ``interface_<R>um`` was written.

### `io.scopes.INTERFACE_PROTOTROPH_BY_POSITION_KEY`

```python
INTERFACE_PROTOTROPH_BY_POSITION_KEY = 'interface_prototroph_by_position'
```

``growth_scopes.json`` key: ``{position: channel | null}`` — each position's prototroph for ``interface_<R>um`` from its own sample-sheet row; null = the position has no prototroph/auxotroph pair and no default-scope rows. Absent in a record written before it: every position then takes ``interface_prototroph``.

### `io.scopes.POSITIONS_NARROWED_TO_KEY`

```python
POSITIONS_NARROWED_TO_KEY = 'positions_narrowed_to'
```

``growth_scopes.json`` key: the position numbers ``--positions`` narrowed the run to; absent after a run over every position the config selects. The scope tables then hold those positions alone.

### `io.scopes.NOT_IN_SCOPE`

```python
NOT_IN_SCOPE = '<position not in scope>'
```

What :func:`unselected_channel` answers for a position the default interface scope does not cover: the caller writes no rows for it there.

### `io.scopes.interface_distance`

```python
def interface_distance(scope: str) -> float
```

The distance (µm) an interface scope of either family selects at —
``distance_token`` read back (``7p5um`` → 7.5).

**Args:**

- `scope`: An ``interface_<R>um`` or ``interface_both_<R>um`` name; anything else raises ``ValueError``.

### `io.scopes.unselected_channel`

```python
def unselected_channel(
    analysis_dir: Path,
    scope: str,
    position: int | None = None,
) -> str | None
```

The channel ``scope`` keeps over the whole chamber, from the run record.

The prototroph for an ``interface_<R>um`` scope; ``None`` for
``interface_both_<R>um`` and the whole chamber, where no channel is treated
differently. A downstream stage asks here instead of re-resolving roles, so it
selects exactly the cells ``growth_analysis`` did ([INV-21]).

With ``position``: THAT position's prototroph, or
:data:`NOT_IN_SCOPE` when the position has no pair. Without it: the channel
every paired position shares, raising when they differ — a caller that keeps
one channel for the whole run cannot be right on a mixed plate.

**Args:**

- `analysis_dir`: The ``Growth_rates_analysis/`` directory holding ``growth_scopes.json``. For an ``interface_<R>um`` scope a missing or unreadable record names no prototroph, so it raises ``ValueError``.
- `scope`: The scope asked about; only the ``interface_<R>um`` family has an unselected channel.
- `position`: A position number; ``None`` asks for the shared channel. One missing from the per-position map gives `NOT_IN_SCOPE`; a record without that map ignores it.

### `io.scopes.unselected_by_position`

```python
def unselected_by_position(
    analysis_dir: Path,
    scope: str,
) -> str | dict[int, str] | None
```

The whole run's answer for a position-parallel stage: None (not a default
interface scope), ``{position: channel or NOT_IN_SCOPE}`` from the record's
per-position map, or — for a record written before that map — the one shared
channel. Resolve per position with
:func:`resolve_unselected`.

**Args:**

- `analysis_dir`: The ``Growth_rates_analysis/`` directory with ``growth_scopes.json``. For an ``interface_<R>um`` scope, a missing or unreadable record raises ``ValueError``.
- `scope`: The scope asked about; only the ``interface_<R>um`` family gives an answer other than ``None``.

### `io.scopes.resolve_unselected`

```python
def resolve_unselected(
    value: str | Mapping[int, str] | None,
    position: int,
) -> str | None
```

One position's channel from :func:`unselected_by_position`'s answer.

**Args:**

- `value`: That answer: ``None``, one shared channel name, or ``{position: channel}``; a position missing from the map is `NOT_IN_SCOPE`.
- `position`: The position number to resolve.

### `io.scopes.positions_not_recorded`

```python
def positions_not_recorded(analysis_dir: Path, positions: Iterable[int]) -> list[int]
```

The positions ``growth_scopes.json`` does not know, sorted.

Such a position is left out of every ``interface_<R>um`` scope, like one
recorded without a prototroph/auxotroph pair, but for another reason:
``growth_analysis`` never looked at it (it was selected since, or that run was
narrowed by a version that recorded only the positions it ran). Empty when no
``interface_<R>um`` scope was written, and for a record without the
per-position map, whose one channel stands for every position.

**Args:**

- `analysis_dir`: The ``Growth_rates_analysis/`` directory holding ``growth_scopes.json``; a missing or unreadable record reads as empty.
- `positions`: The position numbers the caller reads.

### `io.scopes.scopes_a_narrowed_run_left_out`

```python
def scopes_a_narrowed_run_left_out(analysis_dir: Path) -> tuple[list[int], list[str]]
```

``(positions, scopes)`` of a last ``growth_analysis`` run ``--positions``
narrowed: what it ran over, and the scopes the experiment has that it wrote no
rows for. Both empty after a run over every selected position.

**Args:**

- `analysis_dir`: The ``Growth_rates_analysis/`` directory holding ``growth_scopes.json``; a missing or unreadable record reads as empty.

### `io.scopes.unselected_channel_record`

```python
def unselected_channel_record(
    analysis_dir: Path,
    scope: str,
    positions: Iterable[int] = (),
) -> str | dict | None
```

What a resume record states about ``scope``'s unselected channel: the
shared channel as a string, the form an older record holds, so an unchanged
experiment's records stay current, when EVERY position keeps it, else the
per-position map. A position without a pair makes it a map too: it changes
which rows the scope holds, so a record that kept the string would certify
tables that still carry that position. So does one of ``positions`` the record
does not know: the scope's tables lack it until the record names it.

**Args:**

- `analysis_dir`: The ``Growth_rates_analysis/`` directory with ``growth_scopes.json``. For an ``interface_<R>um`` scope, a missing or unreadable record raises ``ValueError``.
- `scope`: The scope asked about; any family other than ``interface_<R>um`` gives ``None``.
- `positions`: The position numbers the caller's tables are built from.

### `io.scopes.scopes_available`

```python
def scopes_available(analysis_dir: Path) -> list[str]
```

The scopes ``growth_analysis`` wrote under ``analysis_dir``, whole chamber first.

Read from its run record, never from config: an interface scope is absent
legitimately (a monoculture, no proximity table), and a downstream stage must
not invent an empty one. No readable record (a pre-scope run) is
``[whole_chamber]``.

**Args:**

- `analysis_dir`: The ``Growth_rates_analysis/`` directory holding ``growth_scopes.json``; a missing or unreadable record reads as empty.

### `io.scopes.analysis_output_dir`

```python
def analysis_output_dir(analysis_dir: Path, scope: str, name: str) -> Path
```

``<analysis_dir>/<scope>/<name>/`` — where a scoped analysis writes
(``significance``, ``growth_model``, ``plots``…). The writer half of the pair
``find_analysis_dir`` reads through.

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory (or a test run's verification root beneath it).
- `scope`: A scope name; anything `is_scope` rejects raises ``ValueError``.
- `name`: The analysis directory's name, e.g. ``"significance"``.

### `io.scopes.find_analysis_dir`

```python
def find_analysis_dir(analysis_dir: Path, name: str, scope: str = WHOLE_CHAMBER) -> Path
```

The ``<name>/`` analysis directory of ``scope`` — the reader half.

The scoped path, present or not; a root ``<analysis_dir>/<name>/`` (a
pre-scope tree) is never read.

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory (or a test run's verification root beneath it).
- `name`: The analysis directory's name, e.g. ``"growth_model"``.
- `scope`: The scope it belongs to; default ``whole_chamber``.

### `io.scopes.scoped_glob`

```python
def scoped_glob(
    analysis_dir: Path,
    pattern: str,
    scope: str = WHOLE_CHAMBER,
) -> tuple[Path, list[Path]]
```

``(base, matches)`` of a glob anchored at an analysis directory's name
(``significance/**/*.csv``), read through the scope.

Matches under ``<analysis_dir>/<scope>/`` only; ``base`` is that directory,
so a caller reading tags off the relative path sees the same components for
every scope. A pre-scope root copy is never read: it once resurrected a
retired table.

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory (or a test run's verification root beneath it).
- `pattern`: A ``Path.glob`` pattern relative to the scope directory, e.g. ``"significance/**/*.csv"``.
- `scope`: The scope searched; default ``whole_chamber``.

### `io.scopes.DATA_QUALITY_VERDICT_NAME`

```python
DATA_QUALITY_VERDICT_NAME = 'data_quality_verdict.json'
```

The experiment's QC verdict, written by ``data_quality`` (whole chamber only).

### `io.scopes.data_quality_verdict`

```python
def data_quality_verdict(analysis_dir: Path) -> Path
```

The ``data_quality_verdict.json`` an experiment's readers trust.

``whole_chamber/data_quality/``. The one door for every reader:
``experiments.dq_trustworthy`` filters every warehouse view, so a reader
left on the old path silently admits an experiment the QC has refused.

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory (or a test run's verification root beneath it). The file need not exist.

### `io.scopes.SCOPE_COLUMN`

```python
SCOPE_COLUMN = 'scope'
```

The column a cross-experiment table (``unified_growth_data.csv``) names a row's scope in. Absent from a table aggregated before the scope layout, whose rows are all the whole chamber's.

### `io.scopes.frames_by_scope`

```python
def frames_by_scope(df)
```

``[(scope, rows)]`` of a combined table, whole chamber first — the one way a
cross-experiment reader splits a table it must never pool across scopes.

A table without the column (an aggregate from before the scope layout) is
one whole-chamber frame.

**Args:**

- `df`: A pandas DataFrame, typically the cross-experiment aggregate, with a ``scope`` column. Rows whose scope is missing are in no frame.

## `friendchip.io.splits`

Utilities for split-label discovery and path management.

### `io.splits.ROOT_SPLIT_TOKEN`

```python
ROOT_SPLIT_TOKEN = '__root__'
```

### `io.splits.ROOT_SPLIT_LABEL`

```python
ROOT_SPLIT_LABEL = 'Root (no splits)'
```

### `io.splits.LINEAGE_DIR_NAME`

```python
LINEAGE_DIR_NAME = 'lineage'
```

### `io.splits.TRACKING_OUTPUT_DIR`

```python
TRACKING_OUTPUT_DIR = 'tracking_output'
```

Tracking's own output directory under a channel dir (spelled once; scope re-exports).

### `io.splits.TRACKING_MANIFEST_NAME`

```python
TRACKING_MANIFEST_NAME = 'tracking_manifest.json'
```

The record tracking writes beside a split's `TRACKING_OUTPUT_DIR` (its split label, files and fingerprints).

### `io.splits.LINEAGE_MANIFEST_NAME`

```python
LINEAGE_MANIFEST_NAME = 'lineage_manifest.json'
```

The record lineage writes inside each `LINEAGE_DIR_NAME` (frame numbering, counts and, on a tree tracked over the whole movie, the layout marker).

### `io.splits.LAYOUT_KEY`

```python
LAYOUT_KEY = 'layout'
```

The layout marker's keys, in `TRACKING_MANIFEST_NAME` and `LINEAGE_MANIFEST_NAME`: the ``layout`` key holds `WHOLE_MOVIE_LAYOUT` or `PER_SPLIT_LAYOUT`, and ``span`` the ``[first, last]`` absolute frames a whole-movie tree covers.

### `io.splits.SPAN_KEY`

```python
SPAN_KEY = 'span'
```

### `io.splits.WHOLE_MOVIE_LAYOUT`

```python
WHOLE_MOVIE_LAYOUT = 'whole_movie'
```

One tree per channel, tracked once over the declared split hull, at the channel root (``Tracking/PosNN/<Channel>/{tracking_output,lineage}/``).

### `io.splits.PER_SPLIT_LAYOUT`

```python
PER_SPLIT_LAYOUT = 'per_split'
```

One tree per split (``Tracking/PosNN/<Channel>/<split>/...``), or the unsplit run at the channel root: every tree without the marker.

### `io.splits.VERIFICATIONS_DIR_NAME`

```python
VERIFICATIONS_DIR_NAME = 'Verifications'
```

Where a ``--test`` run writes ([INV-24]). Under a tracking channel dir it is ``lineage --test``'s tree on an unsplit experiment (``Tracking/PosNN/<Channel>/Verifications/lineage/``), which sits exactly where a split would; the split walkers took it for a split named "Verifications" until it joined `CHANNEL_SPLIT_EXCLUDES`.

### `io.splits.CHANNEL_SPLIT_EXCLUDES`

```python
CHANNEL_SPLIT_EXCLUDES = ...
```

Subdirectories under a channel dir that are NOT split directories — the ONE set every split walker uses (`_discover_midap_dirs` had its own, which disagreed on tracking_output_backup, masks and meta).

### `io.splits.RESERVED_SPLIT_DIR_NAMES`

```python
RESERVED_SPLIT_DIR_NAMES = CHANNEL_SPLIT_EXCLUDES | {'meta'}
```

Folder names a split may not have: every name a split walker skips under a channel dir — `CHANNEL_SPLIT_EXCLUDES` plus ``meta``, which lineage's tracking-table walker also skips. A split tracking wrote into one of them would be read by no later stage, so `split_name_collisions` refuses it.

### `io.splits.TRACKING_POSITION_EXCLUDES`

```python
TRACKING_POSITION_EXCLUDES = frozenset({LINEAGE_DIR_NAME, TRACKING_OUTPUT_DIR, 'meta'})
```

Subdirectories under a POSITION dir of the tracking tree that are not channels.

### `io.splits.TrackedLayout`

```python
@dataclass(frozen=True)
class TrackedLayout
    # constructor: __init__(
    layout: str = PER_SPLIT_LAYOUT,
    span: tuple[int, int] | None = None,
) -> None
```

Fields:

```python
layout: str = PER_SPLIT_LAYOUT
span: tuple[int, int] | None = None
```

Which layout one channel's tracked tree has (`tracked_layout`).

Attributes:
    layout: `WHOLE_MOVIE_LAYOUT` or `PER_SPLIT_LAYOUT`.
    span: The ``(first, last)`` absolute frames a whole-movie tree covers;
        ``None`` per split.

#### `io.splits.TrackedLayout.whole_movie`

```python
@property
whole_movie: bool
```

Whether the channel root holds one tree over the whole movie.

### `io.splits.PER_SPLIT`

```python
PER_SPLIT = TrackedLayout()
```

Every tree without the marker: today's layout.

### `io.splits.tracked_layout`

```python
def tracked_layout(channel_dir: Path, *, of: str = LINEAGE_DIR_NAME) -> TrackedLayout
```

Which layout this channel dir's tracked tree has: the one answer.

The marker (`LAYOUT_KEY` = `WHOLE_MOVIE_LAYOUT`, `SPAN_KEY` = ``[first,
last]``) sits in the record of the tree at the channel root. For a reader of
``lineage/`` (the default) that is `LINEAGE_MANIFEST_NAME` inside
``<channel_dir>/lineage/``, the record of the files it reads ([INV-21]); a
root `TRACKING_MANIFEST_NAME` alone does not make it whole-movie, since
lineage may not have run over the re-tracked movie yet. A record without the
marker, or none, is `PER_SPLIT`, today's layout; a malformed marker (another
layout, a span that is not two absolute frames in order) is `PER_SPLIT` too,
and said, so the root stays unread rather than read as every split.

**Args:**

- `channel_dir`: One channel's tracking directory, ``Tracking/PosNN/<Channel>/``.
- `of`: Whose record answers: ``"lineage"`` for readers of the lineage outputs, or ``"tracking"`` (the root `TRACKING_MANIFEST_NAME`) for lineage reading what tracking wrote.

**Raises:**

- `ValueError`: ``of`` is neither.

### `io.splits.tracked_span`

```python
def tracked_span(
    split_ranges: Sequence[tuple[str, int, int]],
    frame_range: tuple[int, int] | None,
) -> tuple[int, int] | None
```

The frames tracking and lineage run over at one position.

The declared split hull, from the first split's start to the last split's
end (frames between splits included, so every medium switch is tracked),
within the position's export range, and from frame 1 at the earliest (frames
are numbered from 1). It is what a whole-movie tree's `SPAN_KEY` records, so
a reader can tell a tree tracked over another span. ``None`` when no split
is declared: the unsplit run takes the export range. A span with nothing
inside comes back with its first frame after its last.

**Args:**

- `split_ranges`: ``(name, first, last)`` per declared split, as the runners' split-range resolver returns them.
- `frame_range`: The position's inclusive export range, or ``None`` when no range is recorded.

### `io.splits.WholeMovieSplitNotCut`

```python
class WholeMovieSplitNotCut(RuntimeError)
```

A split's lineage was asked of a channel tracked over the whole movie.

That tree holds every split's rows in one table, and cutting a split's rows
out of it is not built yet; handing the whole movie out as the
split's table would pool the splits, so the door refuses.

### `io.splits.tracking_channel_names`

```python
def tracking_channel_names(pos_tracking_dir: Path) -> list[str]
```

The channel directories under ``Tracking/PosNN/``, sorted — one answer.

lineage, growth_movies (twice) and growth_radius_movies each spelled this walk
with the same literal exclude set (found by one-split-dir-walker).

**Args:**

- `pos_tracking_dir`: One position's tracking directory, ``Tracking/PosNN/``. A missing directory gives ``[]``; ``lineage``, ``tracking_output`` and ``meta`` are never channels.

### `io.splits.tracking_split_dir_name`

```python
def tracking_split_dir_name(name: str) -> str
```

The folder a split's tracking tree has: ``Tracking/PosNN/<Channel>/<this>/``.

A per-split tracking wrote each split here; a tracking over the declared
split span writes none, but the folders already on disk are
still read by this name, and the analyses' output folders share it.

Keeps case, letters, digits and ``._+-``; any other run becomes ``_``, then
``.`` and ``_`` are stripped from the ends (``treatment A`` is
``treatment_A``, ``+CA`` is ``+CA``). An empty result is ``split``. The
folder reads back as the configured name under `sanitize_split_label` and the
matcher, which every analysis relies on: it takes its split names from these
folders. A ``+`` used to become ``_`` and be stripped, so ``+CA`` was written
to ``CA/`` and analysed as ``ca``. Lives here, not in the
tracking runner, so `split_name_collisions` can check the folder a name will
really get.

**Args:**

- `name`: The split name as configured in ``splits.split_ranges``.

### `io.splits.split_folders_spelt_without_sign`

```python
def split_folders_spelt_without_sign(
    channel_dir: Path,
    names: Sequence[str],
) -> list[tuple[str, str]]
```

Folders an older tracking wrote a configured split into, ``[(old, new)]``.

Tracking dropped a ``+`` from the folder name until it was kept, so
split ``+CA`` sits in ``CA/``. Re-tracked, it goes to ``+CA/``, and the old folder
left beside it is named and left unread by lineage and every analysis, never read
as a second split. A folder is reported
when it is a split's old spelling, differs from the new one, and either its
``tracking_manifest.json`` records that split, or it has no readable manifest and no
configured split owns it (``+CA`` and ``CA`` are two legal splits; compared without
case, as the experiment shares are).

**Args:**

- `channel_dir`: One channel's tracking directory, ``Tracking/PosNN/<Channel>/``.
- `names`: Every configured split name (``splits.split_ranges``), so a folder belonging to another split is not reported.

### `io.splits.unsigned_split_folders`

```python
def unsigned_split_folders(
    tracking_root: Path,
    names: Sequence[str],
    positions: Iterable[str],
    channels: Iterable[str] | None = None,
) -> list[tuple[str, str, str]]
```

`split_folders_spelt_without_sign` over a tracking tree: ``[(where, old, new)]``.

``where`` is ``PosNN/<Channel>``. The one walk ``friendchip status`` reports; tracking refused beside one until it stopped writing split folders. Nothing is read
when no configured split holds a ``+``, the only sign an older tracking dropped.
A channel tracked over the whole movie (`tracked_layout`, by its lineage or
its tracking record) is skipped: every split folder beside it is superseded,
to delete, not to rename, as the split door names it.

**Args:**

- `tracking_root`: The tracking tree, ``Tracking/`` (or a ``--test`` run's ``Tracking/Verifications/``).
- `names`: Every configured split name (``splits.split_ranges``).
- `positions`: The positions to look under (``PosNN``).
- `channels`: The channels to look under; ``None`` means every channel folder on disk under each position (`tracking_channel_names`).

### `io.splits.RETRACK_ADVICE`

```python
RETRACK_ADVICE = 're-track to get the whole-movie layout'
```

How a channel still tracked per split moves to the whole-movie layout: the next tracking run tracks the declared split span once and resumes no per-split tree. The one wording, in ``friendchip status``, tracking's verify and ``friendchip plan``.

### `io.splits.PER_SPLIT_TRACKING_NOTE`

```python
PER_SPLIT_TRACKING_NOTE = f'tracked per split (the older layout): {RETRACK_ADVICE}'
```

What those say of such a channel while splits are declared.

### `io.splits.tracked_per_split`

```python
def tracked_per_split(channel_dir: Path) -> bool
```

Whether a channel dir holds per-split tracking and no whole-movie tree.

A split folder (any child but a hidden one or `CHANNEL_SPLIT_EXCLUDES`)
holding a ``tracking_output/`` or a ``lineage/``, beside a root neither of
whose records (`tracked_layout`, by lineage or by tracking) marks the whole
movie. A folder beside a whole-movie tree is superseded, to delete, so such a
channel is not per split.

**Args:**

- `channel_dir`: ``Tracking/PosNN/<Channel>/``.

### `io.splits.superseded_split_folders`

```python
def superseded_split_folders(channel_dir: Path) -> list[Path]
```

The per-split tracking folders a whole-movie tracking replaced, sorted.

Every per-split tree (a split folder holding a ``tracking_output/`` or a
``lineage/``) beside a channel root whose tracking record marks the whole
movie (`tracked_layout` with ``of="tracking"``): the folders lineage names
superseded and builds none of, the one definition ``friendchip
cleanup`` and ``friendchip status`` read too. Whether the root's
lineage is built yet, which decides whether the analyses still read them, is
the caller's question. A symbolic link to a directory is listed as it
stands; the caller decides whether to follow it.

**Args:**

- `channel_dir`: One channel's tracking directory, ``Tracking/PosNN/<Channel>/``.

### `io.splits.tracking_layouts`

```python
def tracking_layouts(
    tracking_root: Path,
    positions: Iterable[str] | None = None,
) -> dict[str, list[str]]
```

Each tracked channel's layout: ``{WHOLE_MOVIE_LAYOUT: [...], PER_SPLIT_LAYOUT: [...]}``.

Each entry is ``PosNN/<Channel>``; a channel with neither (nothing tracked
yet, or the unsplit run) is in neither list. What ``friendchip status`` names
while splits are declared.

**Args:**

- `tracking_root`: The experiment's ``Tracking/`` directory.
- `positions`: The positions to look under (``PosNN``); ``None`` or empty means every numbered position folder on disk.

### `io.splits.tracked_channel_dirs`

```python
def tracked_channel_dirs(
    tracking_root: Path,
    positions: Iterable[str] | None = None,
) -> list[tuple[str, str, Path]]
```

Every channel dir of the tracking tree: ``[(PosNN, channel, dir)]``, in order.

The one walk over positions and channels that `tracking_layouts` and the
superseded-folder sweep share.

**Args:**

- `tracking_root`: The experiment's ``Tracking/`` directory; a missing one has none.
- `positions`: The positions to look under (``PosNN``); ``None`` or empty means every numbered position folder on disk, sorted.

### `io.splits.sanitize_split_label`

```python
def sanitize_split_label(label: str | None) -> str | None
```

The split token every analysis writes: ``<analysis>/<token>/…_<token>.ext``.

Lower-cased; runs of separators collapse to one ``-`` and are dropped at
the ends; ``+`` and ``-`` that the user typed are kept where they were, so
``-CA`` is ``-ca`` and ``+CA`` is ``+ca``. A name with no letter or digit has
nothing to name a folder with and is ``None``.

**Args:**

- `label`: The split label as the user typed it (``splits.split_ranges`` key or a tracking directory name); ``None`` or empty gives ``None``.

### `io.splits.in_declared_order`

```python
def in_declared_order(tokens: Iterable[str], declared: Sequence[str]) -> list[str]
```

``tokens`` (split tokens or labels) in the order ``splits.split_ranges``
declares them, compared as `sanitize_split_label` tokens; a token no declared
split matches keeps its place after them. A figure with a panel per split
reads in the order the media came, not alphabetically.

**Args:**

- `tokens`: The splits to order, as a stage holds them.
- `declared`: The declared split names, in declaration order.

### `io.splits.build_split_suffix`

```python
def build_split_suffix(split_labels: Mapping[str, str | None]) -> tuple[str, str | None]
```

The file-name suffix for the split each channel is read from, and the same without
its underscore.

One shared split gives ``_<split>``. Different ones name each channel, such as
``_gfp-early_mcherry-late``. No split gives an empty suffix and ``None``.

**Args:**

- `split_labels`: The split of each channel; ``None`` where it has none.

### `io.splits.apply_suffix_to_path`

```python
def apply_suffix_to_path(path: Path, suffix: str) -> Path
```

``path`` with ``suffix`` added to its name, before the extension.

**Args:**

- `path`: The file or folder path.
- `suffix`: What to add; empty leaves the path as it is.

### `io.splits.require_path_component`

```python
def require_path_component(value: object, *, what: str = 'split label') -> str
```

``value`` as ONE relative path component, or ``ValueError``.

Split labels, variants and condition names are read from CSVs and then
joined onto an output root — and one caller deletes what the join names.
``"../archive"`` or an absolute label would point that join outside the
root, so a data-derived component is validated at the read
boundary rather than trusted.

**Args:**

- `value`: The candidate component, read through ``str`` and stripped. Empty, ``.``/``..``, anything with a path separator or NUL, or an absolute path is refused.
- `what`: What the value is, named in the error message.

### `io.splits.require_within`

```python
def require_within(path: Path, root: Path) -> Path
```

``path`` if it resolves inside ``root``; ``ValueError`` otherwise.

**Args:**

- `path`: The path to check; returned unchanged (not resolved) when it passes.
- `root`: The directory it must stay inside, after both are resolved (symlinks followed).

### `io.splits.split_name_collisions`

```python
def split_name_collisions(names: Iterable[str]) -> list[str]
```

Problems that would make two configured splits share an output path.

Split names are changed in three ways on their way to disk:

* tracking keeps case and ``._+-`` (`tracking_split_dir_name`);
* the analyses lower-case and hyphenate (`sanitize_split_label`);
* a selected split is matched to its folder without separators (`_normalize_token`).

Each can merge names the others keep apart, so a pair is checked under all three,
and the tracking folder without case, because network shares can ignore it.
``starved_drug`` and ``starved-drug`` collide, for example, and the later split
would overwrite the earlier one's tables. ``-CA``, ``+CA`` and ``CA``
are distinct everywhere.

A name whose tracking folder is one of `RESERVED_SPLIT_DIR_NAMES` is a problem too,
because everything that lists splits skips that folder.

An empty list means no problem.

**Args:**

- `names`: The configured split names, in order; each is stripped. A name with no letter or digit is itself a problem.

### `io.splits.split_output_dir`

```python
def split_output_dir(base: Path, split_token: str | None) -> Path
```

``base/<split>/`` for a real split; ``base/`` for the root (unsplit) run.

**Args:**

- `base`: The analysis output directory the split subdirectory goes under.
- `split_token`: A split label or token as the runners carry it; ``None``, empty or `ROOT_SPLIT_TOKEN` means the unsplit run. The subdirectory is its `sanitize_split_label` token.

### `io.splits.split_label_or_none`

```python
def split_label_or_none(split_token: str | None) -> str | None
```

The sanitised split label, or ``None`` for the unsplit root token.

**Args:**

- `split_token`: A split label or token; `ROOT_SPLIT_TOKEN`, ``None`` and a label with no letter or digit give ``None``.

### `io.splits.refuse_pooled_splits`

```python
def refuse_pooled_splits(table: Any) -> None
```

Raise when a growth table handed in as one split's rows carries several.

The check of the direct Python entry points that take one split at a time
(`growth_model.run_growth_model`, `growth_significance_multi.run_significance_multi`):
splits are sequential media switches (medium, drug and time window all
change), so one fit or one test over two of them compares media, not levels.
Rows with no ``split_label``, or a blank one, name no split, and a table
without the column is an unsplit run's.

**Args:**

- `table`: The growth table (a pandas DataFrame) the caller was given.

**Raises:**

- `ValueError`: ``split_label`` names more than one split.

### `io.splits.split_file_suffix`

```python
def split_file_suffix(split_token: str | None) -> str
```

``"_<split>"`` for a real split; ``""`` for the root (unsplit) run.

**Args:**

- `split_token`: A split label or token as the runners carry it; ``None``, empty or `ROOT_SPLIT_TOKEN` means the unsplit run.

### `io.splits.SELECTED_SPLITS_KEYS`

```python
SELECTED_SPLITS_KEYS: tuple[str, ...] = ...
```

### `io.splits.is_split_selection`

```python
def is_split_selection(value: object) -> bool
```

Whether a config value is a split selection a run reads without a warning.

A list (or tuple) of names is one; ``None`` and a blank string are the unset
selection. Anything else (a comma-separated string, a number, an object) is
not: `normalize_selected_splits` reads it as every split and says so, and the
webapp's raw-JSON save refuses it.

**Args:**

- `value`: The selection as the config holds it.

### `io.splits.non_list_split_selections`

```python
def non_list_split_selections(config: Mapping[str, object]) -> list[tuple[str, object]]
```

Each `SELECTED_SPLITS_KEYS` entry whose value is not a split selection.

**Args:**

- `config`: A whole config; a missing section or key, and a section that is not an object, hold no selection and are skipped.

**Returns:** ``(dotted key, value)`` pairs in `SELECTED_SPLITS_KEYS` order, empty when every selection is a list, ``null`` or blank (`is_split_selection`).

### `io.splits.normalize_selected_splits`

```python
def normalize_selected_splits(value: object, *, key: str | None = None) -> list[str]
```

A config's split selection as a list of names; empty means every split.

A list (or tuple) gives its non-blank names. ``None`` and a blank string are
the unset selection. Any other value, a comma-separated string included, is
also read as every split, and is said once per process when ``key`` names
where it was read: a hand-edited ``"a,b"`` would otherwise analyse every
split in silence.

**Args:**

- `value`: The selection as the config holds it.
- `key`: The dotted config key the value was read from (for example ``growth_analysis.selected_splits``), named in the warning; ``None`` (a value a caller already resolved) never warns.

### `io.splits.describe_split_token`

```python
def describe_split_token(token: str | None) -> str
```

How a message names a split: its cleaned name, or the word for an unsplit
experiment.

**Args:**

- `token`: The split's name; ``None`` or the unsplit token for no split.

### `io.splits.split_title_part`

```python
def split_title_part(token: str | None) -> str
```

The split's name for a title or log line, ``""`` for the root (unsplit) run.

``describe_split_token`` returns ``ROOT_SPLIT_LABEL`` for the root; that is an
internal key, not something to show next to an unsplit experiment.

**Args:**

- `token`: A split label or token; ``None``, empty or `ROOT_SPLIT_TOKEN` gives ``""``. A real split is shown as its sanitised token.

### `io.splits.split_log_phrase`

```python
def split_log_phrase(token: str | None, *, capital: bool = False) -> str
```

``"split 'poor'"`` for a real split, ``"the unsplit run"`` for the root.

The one wording for a log line that names its split:
``describe_split_token``'s "Root (no splits)" is a dict key, and
"split 'Root (no splits)'" read as if the user had named a split that.
``capital`` upper-cases only the phrase's first letter, never the split's name,
which is its sanitised (lower-case) token: ``"Split 'starveddrug'"``.

**Args:**

- `token`: A split label or token; ``None``, empty or `ROOT_SPLIT_TOKEN` is the unsplit run.
- `capital`: Upper-case the phrase's first letter, for the start of a sentence.

### `io.splits.split_title_suffix`

```python
def split_title_suffix(token: str | None) -> str
```

``" (<split>)"`` for a real split, ``""`` for the root run.

**Args:**

- `token`: A split label or token, as for `split_title_part`.

### `io.splits.resolve_midap_like_dir`

```python
def resolve_midap_like_dir(
    channel_dir: Path,
    *,
    channel_label: str | None = None,
    excludes: Iterable[str] | None = None,
    logger: logging.Logger | None = None,
    selected_splits: Iterable[str] | None = None,
) -> tuple[Path, str | None] | None
```

Return (midap_path, split_name) for *channel_dir*, or None if not found.

A split label matches its folder ignoring case and every separator except ``+`` and
``-`` (``starved_drug`` finds ``starvedDrug``; ``starved-drug`` does not).
`ROOT_SPLIT_TOKEN` asks for the unsplit ``lineage/``.

A folder whose ``tracking_manifest.json`` records another split than its name is
never returned, and a warning names it. On a channel tracked over the whole movie
(`tracked_layout`) no split folder is returned: the root ``lineage/`` answers for
`ROOT_SPLIT_TOKEN` and for no selection.

**Args:**

- `channel_dir`: One channel's tracking directory, ``Tracking/PosNN/<Channel>/``; its own ``lineage/`` is the unsplit run, each child's ``lineage/`` a split.
- `channel_label`: The channel's name in warnings; ``None`` uses the directory name.
- `excludes`: Child directory names that are never splits (callers pass `CHANNEL_SPLIT_EXCLUDES`); hidden directories are always skipped.
- `logger`: Where the warnings go; ``None`` uses ``friendchip.splits``.
- `selected_splits`: Split labels in preference order; the first that exists wins, else ``None`` and a warning. Empty prefers the unsplit ``lineage/``, then the first alphabetically.

**Raises:**

- `WholeMovieSplitNotCut`: A named split comes first among ``selected_splits`` on a whole-movie channel: its rows would have to be cut out of the whole movie's table, which nothing does yet.

### `io.splits.discover_split_directories`

```python
def discover_split_directories(
    tracking_root: Path | None,
    *,
    positions: Sequence[int] | None = None,
    channels: Sequence[str],
    excludes: Iterable[str],
) -> tuple[list[str], bool]
```

The split folders found under a tracking tree, and whether its unsplit output is
there too.

**Args:**

- `tracking_root`: The ``Tracking/`` folder; ``None`` finds nothing.
- `positions`: Position numbers to look under; ``None`` looks under all.
- `channels`: The channel folders to look in.
- `excludes`: Folder names that are never a split, such as ``lineage``.

### `io.splits.determine_split_run_order`

```python
def determine_split_run_order(
    tracking_root: Path | None,
    *,
    selected_splits: Sequence[str] | None = None,
    positions: Sequence[int] | None = None,
    channels: Sequence[str],
    excludes: Iterable[str],
) -> list[str]
```

Return an ordered list of split tokens to process.

When *selected_splits* is provided, those tokens are returned directly.
Otherwise, all discovered split names are returned, with ROOT_SPLIT_TOKEN
prepended when an unsplit lineage/ directory exists.

**Args:**

- `tracking_root`: The experiment's ``Tracking/`` directory; ``None`` or missing discovers nothing, so the answer is the root token alone.
- `selected_splits`: The configured split selection; blank items dropped, `ROOT_SPLIT_LABEL` read as `ROOT_SPLIT_TOKEN`, order kept, repeats removed. Non-empty means no discovery.
- `positions`: Position numbers to search; ``None`` or empty searches every ``PosNN`` directory with a number.
- `channels`: The channel directories to search under each position.
- `excludes`: Child directory names that are never splits (callers pass `CHANNEL_SPLIT_EXCLUDES`).

### `io.splits.STALE_ROOT_FOLDER_LABEL`

```python
STALE_ROOT_FOLDER_LABEL = '(root)'
```

How a stale folder of the channel root (the unsplit run) is named in a stage's message and its ``stale_split_folders`` detail.

### `io.splits.warn_split_folder_without_sign`

```python
def warn_split_folder_without_sign(
    folder: str,
    signed: str,
    *,
    where: str | None = None,
) -> None
```

Log that a tracking folder is a ``+`` split's old spelling, with its rename.

The one wording, on the ``friendchip.splits`` logger, for the discovery
door and lineage.

**Args:**

- `folder`: The folder's name under ``Tracking/PosNN/<Channel>/``.
- `signed`: The split it holds, as configured (``+CA``).
- `where`: ``PosNN/<Channel>`` when one folder is meant; ``None`` when the name is meant wherever it sits.

### `io.splits.split_spelt_without_sign`

```python
def split_spelt_without_sign(folder: str | None, declared: Sequence[str]) -> str | None
```

The declared ``+`` split a tracking folder is the unsigned spelling of, or None.

An older tracking dropped a ``+`` from a split's folder (``CA/`` for
``+CA``). The rule of `split_folders_spelt_without_sign`, by
name alone, as split discovery sees a folder: its name is a declared split's
old spelling and no declared split owns it (``+CA`` and ``CA`` are two legal
splits, so with both declared ``CA/`` is the split ``CA``, unless its
tracking manifest records ``+CA``, which `declared_split_run_order` and
lineage read through `split_folders_spelt_without_sign`).

**Args:**

- `folder`: The folder's name under ``Tracking/PosNN/<Channel>/``; ``None`` or `ROOT_SPLIT_TOKEN` (the channel root) is never one.
- `declared`: Every configured split name (``splits.split_ranges``).

### `io.splits.undeclared_split_folder`

```python
def undeclared_split_folder(folder: str | None, declared: Sequence[str]) -> bool
```

Whether a tracking folder holds a split the config no longer declares.

A per-split tracking wrote one folder per ``splits.split_ranges`` entry
(`tracking_split_dir_name`) and nothing at the channel root. While splits are
declared, these are therefore an earlier run's:

* a folder that no declared split matches, case and separators ignored and signs
  kept;
* the channel root, which is the unsplit run;
* a folder that holds a declared ``+`` split under a name without its sign (``CA/``
  for ``+CA``, `split_spelt_without_sign`). Renamed with the sign, it is that
  split's folder.

With no split declared, no folder is stale.

Only the name is judged. Whether the root was tracked over the whole movie is a
question for `tracked_layout`, which `declared_split_run_order` asks.

**Args:**

- `folder`: The folder's name under ``Tracking/PosNN/<Channel>/``; ``None`` or `ROOT_SPLIT_TOKEN` is the channel root (the unsplit run).
- `declared`: Every configured split name (``splits.split_ranges``); empty means no split is declared.

### `io.splits.declared_split_run_order`

```python
def declared_split_run_order(
    tracking_root: Path | None,
    *,
    declared: Sequence[str],
    positions: Sequence[int] | None = None,
    channels: Sequence[str],
    excludes: Iterable[str],
) -> tuple[list[str], list[str]]
```

The splits to process from disk, without the folders of undeclared splits.

Returns ``(order, stale)``. With no split declared, ``order`` is the discovery of
`determine_split_run_order`, less the split folders beside an unsplit
run's ``lineage/``, which are ``stale``.

With splits declared, ``order`` keeps the folders a declared split matches, in
discovery order and spelt as on disk. ``stale`` names the rest
(`undeclared_split_folder`), the root as `STALE_ROOT_FOLDER_LABEL`. A folder whose
every record names the ``+`` split an older tracking wrote into it is stale too. ``order`` can be empty: the root is no fallback.

A channel tracked over the whole movie (`tracked_layout`) holds every declared split
in its root ``lineage/``. Each joins ``order`` (`tracking_split_dir_name`), and the
split folders beside it go to ``stale`` as ``PosNN/<Channel>/<folder>``. A name
leaves ``order`` only where no per-split channel still holds it, so a partly
re-tracked tree keeps the rest.

**Args:**

- `tracking_root`: The experiment's ``Tracking/`` directory; ``None`` or missing discovers nothing.
- `declared`: Every configured split name (``splits.split_ranges``).
- `positions`: Position numbers to search; ``None`` or empty searches every ``PosNN`` directory with a number.
- `channels`: The channel directories to search under each position.
- `excludes`: Child directory names that are never splits (callers pass `CHANNEL_SPLIT_EXCLUDES`).

### `io.splits.tracked_unsplit`

```python
def tracked_unsplit(
    tracking_root: Path | None,
    *,
    channels: Sequence[str],
    excludes: Iterable[str],
) -> bool
```

Whether every tracked channel is read as one unsplit run, no split declared.

True once tracking and lineage have run without splits; False while any channel
still holds split folders alone, which are then its splits, and for an empty tree.

**Args:**

- `tracking_root`: The experiment's ``Tracking/`` directory.
- `channels`: The channel directories to search under each position.
- `excludes`: Child directory names that are never splits.

### `io.splits.analysis_split_run_order`

```python
def analysis_split_run_order(
    tracking_root: Path | None,
    *,
    declared: Sequence[str],
    selected_splits: Sequence[str] | None = None,
    positions: Sequence[int] | None = None,
    channels: Sequence[str],
    excludes: Iterable[str] = CHANNEL_SPLIT_EXCLUDES,
) -> tuple[list[str], list[str]]
```

The splits an analysis processes, and the stale tracking folders it leaves
unread.

Every stage that discovers splits asks here. Returns ``(order, stale)``.

A split selection is used as given, with nothing stale. Without one, the splits come
from the tracking tree (`declared_split_run_order`). While ``declared`` names
splits, the folder of an undeclared split and the channel root are ``stale``, and
``order`` can be empty, because the root is no fallback. With nothing
declared, ``order`` is the discovery and never empty.

Raises ``ValueError`` when the selection lists the unsplit run while ``declared``
names splits: one growth rate across media switches is not a result.
The caller refuses the run with it.

**Args:**

- `tracking_root`: The experiment's ``Tracking/`` directory; ``None`` or missing discovers nothing.
- `declared`: Every configured split name (``splits.split_ranges``); empty means no split is declared.
- `selected_splits`: The stage's split selection; blank or ``None`` means discover.
- `positions`: Position numbers to search; ``None`` or empty searches every ``PosNN`` directory with a number.
- `channels`: The channel directories to search under each position.
- `excludes`: Child directory names that are never splits.

### `io.splits.stale_split_output_dirs`

```python
def stale_split_output_dirs(
    base: Path,
    order: Sequence[str],
    stale: Sequence[str],
) -> set[Path]
```

The output directories under ``base`` that only stale split folders feed.

A verifier that walks its output tree instead of a split list leaves these
out: an earlier run wrote them for a split the config no longer declares
(or, for ``base`` itself, the unsplit run from before splits were added),
and this run neither rewrote nor read them. A directory one of
``order``'s splits also writes to is never left out.

**Args:**

- `base`: The analysis output directory the split subdirectories sit under.
- `order`: The splits the run processed, as `analysis_split_run_order` returned them.
- `stale`: The stale folders it returned beside them.

### `io.splits.stale_split_note`

```python
def stale_split_note(stale: Sequence[str], *, verb: str = 'Not analysed') -> str
```

A stage message's sentence naming the stale split folders; ``""`` for none.

It starts with a space, to be appended to a message, and names each folder
as `analysis_split_run_order` returned it (the root as
`STALE_ROOT_FOLDER_LABEL`), a folder a whole-movie tree
superseded (``PosNN/<Channel>/<folder>``) in a sentence of its own.

**Args:**

- `stale`: The stale folders, as `analysis_split_run_order` returns them.
- `verb`: What the stage did not do with them (``"Not fitted"``, ``"Not measured"``, ...).

### `io.splits.selected_split_dirs`

```python
def selected_split_dirs(base: Path, selected_splits: object) -> set[Path] | None
```

The split directories under ``base`` that a split selection restricts a stage to.

``None`` when nothing is selected: the stage takes every split it finds. A
non-empty selection goes through `determine_split_run_order`, the resolver
every split-aware ``run`` asks, so a verifier or a downstream reader that
filters by this set covers exactly the splits that run swept. Paths,
never names: a selected label is as typed, its directory the sanitised token,
and the root (unsplit) label is ``base`` itself.

**Args:**

- `base`: The analysis output directory the split subdirectories sit under.
- `selected_splits`: The configured selection as read from the config (a list of split names); anything `normalize_selected_splits` reads as empty means no restriction.

## `friendchip.io.tempnames`

The one spelling of an atomic writer's temporary name.

### `io.tempnames.TEMP_SUFFIX`

```python
TEMP_SUFFIX = '.partial'
```

The suffix of every ``save_*_atomic`` / ``stream_csv_atomic`` temp.

### `io.tempnames.temp_prefix`

```python
def temp_prefix(path: Path | str) -> str
```

``mkstemp(prefix=…, suffix=TEMP_SUFFIX)`` argument for a temp beside ``path``.

**Args:**

- `path`: The destination file; only its name is used (``<name>.``).

### `io.tempnames.temp_path`

```python
def temp_path(path: Path | str) -> Path
```

The fixed-name temp beside ``path``: ``<name>.partial``.

**Args:**

- `path`: The destination file; the temp sits in the same directory.

### `io.tempnames.is_temp_name`

```python
def is_temp_name(name: str) -> bool
```

Whether ``name`` is an atomic writer's temp (never an output).

**Args:**

- `name`: A bare file name (not a path); case-sensitive suffix test.

### `io.tempnames.LEGACY_TEMP_SUFFIXES`

```python
LEGACY_TEMP_SUFFIXES = ('.tmp', '.tmp.mp4')
```

The other temp shapes still written by name: ``tempfile.mkstemp( suffix=".tmp")`` for a manifest or a config (``tmpXXXX.tmp``, ``tmpXXXX.duckdb.tmp``), and the streamed movie ``<stem>.tmp.mp4`` (``_helpers/video.py``: ffmpeg/cv2 pick the container from the name, so it must end in ``.mp4``).

### `io.tempnames.MKSTEMP_PREFIX`

```python
MKSTEMP_PREFIX = 'tmp'
```

``mkstemp``'s default prefix. Every ``mkstemp(suffix=".tmp")`` writer in ``src/`` and ``scripts/`` leaves it at the default, so a ``.tmp`` file that does not start with it (a user's ``notes.tmp``, an instrument's scratch file) is not ours.

### `io.tempnames.RAW_NAME_PARTS`

```python
RAW_NAME_PARTS = frozenset({'lif', 'nd2'})
```

A name carrying one of these as a dot-separated part may be someone's RAW acquisition (``run.lif.a1b2.partial`` is what rclone leaves of an interrupted copy). Never swept. ``tif`` is NOT here: our own TIFF temp is ``frame.tif.<random>.partial``.

### `io.tempnames.is_writer_temp_name`

```python
def is_writer_temp_name(name: str) -> bool
```

Whether ``name`` MAY be a half-written file, so never counts as an output.

As broad as the readers need: ``.partial``, any ``.tmp``, ``.tmp.mp4``. A reader
that errs here errs towards not counting a file, which is harmless; a deleter must
use :func:`is_sweepable_temp_name`.

**Args:**

- `name`: A bare file name, compared case-insensitively. A name that is only a suffix (``".partial"``) is not a temp.

### `io.tempnames.is_sweepable_temp_name`

```python
def is_sweepable_temp_name(name: str) -> bool
```

Whether ``name`` is a temp FriendChip's own writers produce and ``cleanup`` may
delete: a strict subset of :func:`is_writer_temp_name` (pinned by a test).

``<name>[.<random>].partial``, ``tmp*.tmp`` (the ``mkstemp`` default prefix; a bare
``notes.tmp`` is someone else's) and ``<stem>.tmp.mp4`` (a killed encode). A name
with a ``lif`` or ``nd2`` part is refused. No raw or output suffix needs its own
test: a name has to END in a temp suffix, which none of ``.lif`` ``.nd2``
``.tif`` ``.tiff`` is.

**Args:**

- `name`: A bare file name, compared case-insensitively.

### `io.tempnames.PID_MARKER`

```python
PID_MARKER = '_fcpid'
```

The owner marker `_helpers.cleanup.friendchip_tempdir` puts in a scratch directory's name, ``<kind>_fcpid<pid>_<random>``: one spelling, here, because the staging-directory predicate below reads it too.

### `io.tempnames.staging_dir_owner`

```python
def staging_dir_owner(name: str) -> int | None
```

The creating PID of a run's staging directory, or None when ``name`` is not one.

A name qualifies only if :func:`is_sweepable_temp_name` accepts it (so a ``lif``
or ``nd2`` part is refused here too) AND it has the whole
``<kind>_fcpid<pid>_<random>.partial`` shape. The PID is in the name so that a
sweep can ask whether the run that made the directory still exists.

**Args:**

- `name`: A bare directory name (not a path), compared case-sensitively.

## `friendchip.io.tiff_set`

A folder of TIFFs read as one raw recording, beside ``.lif`` and ``.nd2``.

### `io.tiff_set.TIFF_SET_SCHEMA`

```python
TIFF_SET_SCHEMA = 1
```

### `io.tiff_set.PATTERN_FIELDS`

```python
PATTERN_FIELDS = ...
```

What a name pattern may hold between braces, and what each part matches.

### `io.tiff_set.KNOWN_PATTERNS`

```python
KNOWN_PATTERNS = ...
```

Patterns tried when none is given, the more specific first. Only one that gives every file its own place is suggested.

### `io.tiff_set.compile_name_pattern`

```python
def compile_name_pattern(pattern: str) -> re.Pattern[str]
```

The regular expression a name pattern stands for, over a path without its
extension.

Raises ``ValueError`` on an unknown part, an unmatched brace, two parts with nothing
between them (unless one is ``{any}``), or no ``{pos}``, ``{channel}`` or
``{frame}``. A part used twice must hold the same text both times.

**Args:**

- `pattern`: One TIFF's path relative to its folder, with ``{pos}``, ``{channel}``, ``{frame}``, ``{z}`` and ``{any}``, such as ``{pos}/{channel}/t{frame}.tif``. A trailing ``.tif`` is optional.

### `io.tiff_set.list_tiffs`

```python
def list_tiffs(folder: Path) -> list[str]
```

Every TIFF under a folder, as sorted paths relative to it (``/`` between parts).

**Args:**

- `folder`: The folder to search, subfolders included. Hidden files and folders and half-written files are left out.

### `io.tiff_set.suggest_patterns`

```python
def suggest_patterns(names: Sequence[str], *, stacked: bool = False) -> list[str]
```

The known patterns that give every one of these files a place of its own.

**Args:**

- `names`: The TIFFs' paths relative to their folder (`list_tiffs`).
- `stacked`: Whether each file holds several images, so its name says no frame.

### `io.tiff_set.TiffLayout`

```python
@dataclass(frozen=True)
class TiffLayout
    # constructor: __init__(
    height: int,
    width: int,
    dtype: str,
    leading: tuple[tuple[str, int], ...],
    channel_names: tuple[str, ...] = (),
    pixel_size_um: float | None = None,
    interval_min: float | None = None,
    times: tuple[str, ...] = (),
) -> None
```

Fields:

```python
height: int
width: int
dtype: str
leading: tuple[tuple[str, int], ...]  # ``(letter, length)`` of every axis longer than 1 but Y and X, in file order.
channel_names: tuple[str, ...] = ()
pixel_size_um: float | None = None
interval_min: float | None = None
times: tuple[str, ...] = ()  # The ISO acquisition time of each frame, when every one is recorded.
```

One TIFF's planes: how many frames and channels, and what it says of itself.

### `io.tiff_set.read_tiff_layout`

```python
def read_tiff_layout(path: Path) -> TiffLayout
```

What one TIFF holds, from its headers (no pixel is read).

**Args:**

- `path`: The TIFF. Raises ``ValueError`` naming it when it is a colour image, a z-stack, or not 8- or 16-bit whole numbers.

### `io.tiff_set.read_tiff_planes`

```python
def read_tiff_planes(path: Path, planes: Sequence[Mapping[str, int]]) -> np.ndarray
```

Some 2D planes of one TIFF, stacked in the order asked.

**Args:**

- `path`: The TIFF.
- `planes`: For each plane, its index along every axis longer than 1 except Y and X (``{"T": 4, "C": 0}``); ``{}`` for a one-image file.

### `io.tiff_set.PlannedPosition`

```python
@dataclass
class PlannedPosition
    # constructor: __init__(
    number: int,
    token: str,
    height: int = 0,
    width: int = 0,
    dtype: str = 'uint16',
    last_frame: int = 0,
    files: dict[str, list[list[Any]]] = dict(),
    times: list[str] = list(),
) -> None
```

Fields:

```python
number: int
token: str
height: int = 0
width: int = 0
dtype: str = 'uint16'
last_frame: int = 0
files: dict[str, list[list[Any]]] = field(default_factory=dict)  # ``{raw channel: [[first frame, frames, file, channel index or None, axis], …]}``
times: list[str] = field(default_factory=list)
```

One position of a TIFF set: where each channel's frames are.

#### `io.tiff_set.PlannedPosition.frames`

```python
def frames(channel: str) -> set[int]
```

The frames one channel has an image for, as exported frame numbers.

**Args:**

- `channel`: The channel as the file names spell it.

### `io.tiff_set.TiffSetPlan`

```python
@dataclass
class TiffSetPlan
    # constructor: __init__(
    folder: Path,
    pattern: str,
    n_files: int = 0,
    positions: list[PlannedPosition] = list(),
    channels: dict[str, str | None] = dict(),
    pixel_size_um: float | None = None,
    interval_min: float | None = None,
    frame_note: str = '',
    notes: list[str] = list(),
    problems: list[str] = list(),
    content: str = '',
) -> None
```

Fields:

```python
folder: Path
pattern: str
n_files: int = 0
positions: list[PlannedPosition] = field(default_factory=list)
channels: dict[str, str | None] = field(default_factory=dict)  # Raw channel -> the name it is exported under, or None (nobody named it).
pixel_size_um: float | None = None
interval_min: float | None = None
frame_note: str = ''
notes: list[str] = field(default_factory=list)
problems: list[str] = field(default_factory=list)  # Why nothing may be written; empty when the import can go ahead.
content: str = ''  # Names, and the size and time of every file opened: a changed source re-exports.
```

What a folder and a pattern come to, before anything is written.

#### `io.tiff_set.TiffSetPlan.first_frame`

```python
@property
first_frame: int
```

*No docstring.*

#### `io.tiff_set.TiffSetPlan.last_frame`

```python
@property
last_frame: int
```

*No docstring.*

### `io.tiff_set.plan_tiff_set`

```python
def plan_tiff_set(
    folder: Path,
    pattern: str,
    *,
    naming: NamingInputs | None = None,
    leave_out: Sequence[str] = (),
) -> TiffSetPlan
```

Map a folder of TIFFs to positions, channels and frames. Nothing is written.

Headers are read (one file at each end of a channel, every file when each is a
whole timelapse), pixels are not.

**Args:**

- `folder`: The folder holding the TIFFs.
- `pattern`: How a file's path inside the folder is spelled (`compile_name_pattern`); a malformed one raises ``ValueError``.
- `naming`: How a channel in the names becomes the name it is exported under; ``None`` names only a phase-contrast channel.
- `leave_out`: Positions (``Pos03`` or as the names spell them) and channels (as the names spell them) to leave out of the import.

### `io.tiff_set.tiff_set_record`

```python
def tiff_set_record(plan: TiffSetPlan, home: Path) -> dict[str, Any]
```

The ``.tiffset`` file's content for a plan.

**Args:**

- `plan`: A plan with no problem left, its pixel size and interval settled.
- `home`: The folder the file is written in. A TIFF folder inside it is named relative to it, so both can be moved together.

### `io.tiff_set.read_tiff_set`

```python
def read_tiff_set(path: str | Path) -> dict[str, Any]
```

The content of a ``.tiffset`` file (shared between readers: do not change it).

**Args:**

- `path`: The ``.tiffset`` file. Raises ``ValueError`` when it is not one.

### `io.tiff_set.tiff_set_bytes`

```python
def tiff_set_bytes(path: str | Path) -> int
```

How many bytes of pixels a ``.tiffset`` stands for (nothing but it is read).

**Args:**

- `path`: The ``.tiffset`` file.

### `io.tiff_set.TiffSetImage`

```python
class TiffSetImage
    # constructor: __init__(path: str | Path) -> None
```

A ``.tiffset`` opened like a ``.lif`` / ``.nd2`` (the parts of bioio's image
object the pipeline uses). Scene ``n - 1`` is position ``n``; a number no file
has is an empty scene, so positions keep the numbers in their names.

#### `io.tiff_set.TiffSetImage.set_scene`

```python
def set_scene(scene: int | str) -> None
```

Choose the position the next reads are from.

**Args:**

- `scene`: The scene's index, or its name (``Pos03``).

#### `io.tiff_set.TiffSetImage.missing_frames`

```python
def missing_frames(channel: int) -> frozenset[int]
```

The frame numbers of this position the channel has no image for: not
acquired (a channel taken every few frames, a range from before the first
file), so nothing is exported for them.

**Args:**

- `channel`: The channel's index in ``channel_names``.

#### `io.tiff_set.TiffSetImage.get_image_dask_data`

```python
def get_image_dask_data(_order: str, *, T: Sequence[int], C: int) -> _Deferred
```

Frames of one channel, read when ``compute`` is called.

**Args:**

- `_order`: Always ``"TYX"``.
- `T`: The 0-based frame indices.
- `C`: The channel's index.

#### `io.tiff_set.TiffSetImage.get_image_data`

```python
def get_image_data(_order: str, *, C: int, T: int = 0) -> np.ndarray
```

One frame of one channel, for a preview. A frame the channel lacks shows the
one before it, as a raw file that skips frames stores it.

**Args:**

- `_order`: Always ``"YX"``.
- `C`: The channel's index.
- `T`: The 0-based frame index.

### `io.tiff_set.open_raw_image`

```python
def open_raw_image(path: str | Path) -> Any
```

Open one raw recording: a ``.tiffset`` here, any other file through bioio.

The one door (``RawImagesOpenThroughOneDoorTests``): a second reader would know
``.lif`` and ``.nd2`` only.

**Args:**

- `path`: The raw file.

## `friendchip.io.user_dirs`

FriendChip's per-user directory, and what the installer records in it.

### `io.user_dirs.INSTALLED_TOOLS_NAME`

```python
INSTALLED_TOOLS_NAME = 'installed_tools.txt'
```

The record of the tools ``install.sh`` installed, in :func:`user_config_dir`.

### `io.user_dirs.user_config_dir`

```python
def user_config_dir() -> Path
```

FriendChip's per-user directory: ``$XDG_CONFIG_HOME/friendchip``, else
``~/.config/friendchip`` (an empty or blank ``XDG_CONFIG_HOME`` counts as unset).

### `io.user_dirs.installed_tools`

```python
def installed_tools() -> set[str]
```

The tools the installer recorded as installed by it; empty when there is no
record (an install made before the record existed, or none at all).
