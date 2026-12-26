# API: Top-level modules

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.absent_channels`](#friendchipabsent_channels)
- [`friendchip.batch`](#friendchipbatch)
- [`friendchip.inspect`](#friendchipinspect)
- [`friendchip.rclone`](#friendchiprclone)
- [`friendchip.roi_template`](#friendchiproi_template)
- [`friendchip.slurm`](#friendchipslurm)
- [`friendchip.study`](#friendchipstudy)
- [`friendchip.update_check`](#friendchipupdate_check)

## `friendchip.absent_channels`

Find the folders of a channel that the sample sheet says holds no strain.

### `absent_channels.OMNIPOSE_DIR_SUFFIX`

```python
OMNIPOSE_DIR_SUFFIX = '_omnipose'
```

### `absent_channels.AbsentChannelReport`

```python
@dataclass
class AbsentChannelReport
    # constructor: __init__(
    applied: bool = False,
    found: list[tuple[Path, int]] = list(),
    skipped: list[tuple[Path, str]] = list(),
    removed: list[tuple[Path, int]] = list(),
    failures: list[tuple[Path, str]] = list(),
) -> None
```

Fields:

```python
applied: bool = False
found: list[tuple[Path, int]] = field(default_factory=list)
skipped: list[tuple[Path, str]] = field(default_factory=list)
removed: list[tuple[Path, int]] = field(default_factory=list)
failures: list[tuple[Path, str]] = field(default_factory=list)
```

What `sweep_absent_channel_masks` found, and once applied what became of it.

``found`` is the candidate list, ``(directory, file count)``: what a dry run
would remove. ``removed`` and ``failures`` are the outcome, confirmed against
disk, the same shape as `MacosJunkReport` and `OrphanTempReport`: a directory
still on disk after its removal is a failure ``(directory, reason)``, never a
warning left out of the count. ``skipped`` is ``(directory,
reason)`` for a directory that would be found but is reached through a
symbolic link: listed as left, never removed.

### `absent_channels.sweep_absent_channel_masks`

```python
def sweep_absent_channel_masks(
    config: Mapping[str, Any],
    *,
    apply: bool = False,
) -> AbsentChannelReport
```

Folders on disk for a channel that the sample sheet says holds no strain.

Covers masks, exported TIFFs (``Tiff/PosNN/<channel>``) and denoised copies. The
stages no longer write them, and this finds the ones an earlier run left.
It reads the same declaration as segmentation's per-position run.

``found`` lists ``(directory, file count)``. It deletes real masks, so it is a dry
run unless ``apply``: read the list first. Once applied, a folder that is still on
disk is in ``failures``, with the error.

A folder reached through a symbolic link is in ``skipped`` with the reason and is
never removed (`reached_through_link`), because a scratch copy may link
into the real experiment. The check starts at the first folder below the experiment,
or at each position folder when the Tiff root is the experiment folder itself. Folders above those are what the config names, and are not checked.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the TIFF root and the sample sheet's per-position channel declaration are read.
- `apply`: When true, delete each directory found and record it in ``removed`` or ``failures``; when false (the default), delete nothing.

## `friendchip.batch`

``friendchip batch``: run one stage, or the pipeline, over many experiments, one at a time.

### `batch.PIPELINE`

```python
PIPELINE = 'pipeline'
```

### `batch.batch_targets`

```python
def batch_targets() -> list[str]
```

Every word `stage_plan` accepts: each stage, each alias, ``pipeline``.

What shell completion offers after ``friendchip batch``.

### `batch.Experiment`

```python
@dataclass(frozen=True)
class Experiment
    # constructor: __init__(label: str, source_dir: Path) -> None
```

Fields:

```python
label: str
source_dir: Path
```

One experiment of a batch: the name a line of its output shows, and its folder.

#### `batch.Experiment.config_path`

```python
@property
config_path: Path
```

*No docstring.*

### `batch.read_experiment_list`

```python
def read_experiment_list(path: str | Path) -> list[Experiment]
```

One experiment per line: ``<path>`` or ``<label>\t<path>`` (last field is the path).

Blank lines and ``#`` comments are ignored. The label defaults to the
directory name. Missing directories are an error here, not at run time —
a list with a typo must fail before the first hour of work, not after it.

**Args:**

- `path`: The experiment-list text file (``~`` is expanded). Raises ``ValueError`` when it names no experiment, or a directory without a ``friendchip_config.json``.

### `batch.stage_plan`

```python
def stage_plan(what: str, *, skip_movies: bool = False) -> list[tuple[str, str]]
```

``[(env, stage), …]`` for one stage, or every stage for ``pipeline``.

``pipeline`` keeps the ``run_pipeline.sh`` order.

**Args:**

- `what`: A registered stage name or one of its aliases (``segment``, ``track``), ``movies``, or ``pipeline`` for every pipeline stage in order; anything else raises ``ValueError``.
- `skip_movies`: With ``pipeline``, leave out the two movie stages (``growth_movies``, ``growth_radius_movies``). Ignored for a single stage.

### `batch.live_process_for`

```python
def live_process_for(config_path: Path) -> int | None
```

Pid of a ``friendchip`` process holding ``--config <config_path>``, else None.

Literal match over ``/proc`` command lines — ``pgrep -f`` takes a regex, and the
``+`` in a folder name such as ``StrainA+StrainB`` is a quantifier there, which is
how a liveness check that "worked" on every test path never matched a real one. A
relative ``--config`` value is resolved against THAT process's cwd
(``/proc/<pid>/cwd``), so a run started as
``cd <experiment>; friendchip … --config friendchip_config.json``
is found from any directory; where the cwd cannot be read (another user's
process) only the literal value is compared. Linux only; elsewhere nothing can
be said and None is returned.

**Args:**

- `config_path`: The experiment's config file, matched as given and by its real path. The calling process, its ancestors, and ``batch``, ``cleanup`` and ``notify`` are never matched.

### `batch.BatchOutcome`

```python
@dataclass
class BatchOutcome
    # constructor: __init__(
    label: str,
    stage: str,
    result: str,
    status: str = '',
    message: str = '',
    minutes: float = 0.0,
    attempts: int = 0,
) -> None
```

Fields:

```python
label: str
stage: str
result: str
status: str = ''
message: str = ''
minutes: float = 0.0
attempts: int = 0
```

What happened, per (experiment, stage) — the record the summary prints from.

### `batch.run_batch`

```python
def run_batch(
    experiments: Sequence[Experiment],
    what: str,
    *,
    manifest: Path | None = None,
    retries: int = 1,
    stop_on_error: bool = True,
    dry_run: bool = False,
    force: bool = False,
    log_path: Path | None = None,
    skip_movies: bool = False,
    study_root: Path | None = None,
    study_instruments: Sequence[str] | None = None,
    runner: Callable[[list[str], Path], int] | None = None,
    is_live: Callable[[Path], int | None] = live_process_for,
    sleep: Callable[[float], None] = time.sleep,
    poll_s: float = 30.0,
) -> tuple[int, list[BatchOutcome]]
```

Run *what* over *experiments* in order; return (exit code, outcomes).

``runner(argv, cwd)`` executes one stage and returns its exit code — the
default is ``subprocess.run``; tests inject one that writes a report.
Exit code 0 when every stage of every experiment ended ``ok``/``partial``
(or was skipped for already being so) and, with ``study_root``, every study
refresh landed; 1 otherwise.

**Args:**

- `experiments`: The experiments to run, in order (see ``read_experiment_list``).
- `what`: A stage name or ``pipeline`` (see ``stage_plan``).
- `manifest`: The ``pixi.toml`` passed to every ``pixi run`` as ``--manifest-path``; None looks up this checkout's manifest (not on a dry run).
- `retries`: How many extra attempts a failed stage gets (``1`` = up to two attempts).
- `stop_on_error`: Stop the whole batch at the first failed stage; when False, skip that experiment's later stages and go on to the next.
- `dry_run`: Log the command each stage would run and run no stage; the reports are still read, so a stage already ``ok`` is still skipped.
- `force`: Re-run a stage whose report is already ``ok``.
- `log_path`: A file every log line is appended to as well as printed; None prints only.
- `skip_movies`: Leave the movie stages out of ``pipeline``.
- `study_root`: A studies root. When set, the registries are synced at the end and outputs that are no longer current are rebuilt (``refresh_studies``). None refreshes nothing.
- `study_instruments`: The instrument roots ``study sync`` scans; None reads them from the registries under ``study_root``.
- `runner`: ``runner(argv, cwd)`` runs one command and returns its exit code; None uses ``subprocess.run``.
- `is_live`: Returns the pid of a run holding a config, else None. The batch waits for it, then skips a stage that reads ok or partial.
- `sleep`: Called with ``poll_s`` while waiting on a live run.
- `poll_s`: Seconds between liveness checks while waiting.

### `batch.refresh_studies`

```python
def refresh_studies(
    studies_root: Path,
    experiments: Sequence[Experiment],
    *,
    instruments: Sequence[str] | None,
    manifest: Path | None,
    dry_run: bool,
    runner: Callable[[list[str], Path], int],
    log: Callable[[str], None],
    outcomes: list[BatchOutcome],
) -> bool
```

Sync the registries under *studies_root*, then rebuild what went stale.

A study is refreshed when one of *experiments* is a member of it, and an
output only when ``study status`` does not call it current — so the answer
comes from the manifest and the files on disk, never from what this batch
remembers doing. The root's own registry is the corpus study, which is
database-only (its members bind different factors by design); any study
whose members disagree is database-only for the same reason, and says so.
A rebuild counts only when its manifest entry was rewritten by this attempt.
Returns False when any refresh failed.

**Args:**

- `studies_root`: The directory holding the study registries (its own registry, when present, is the corpus study).
- `experiments`: The experiments whose every stage ended ok or partial; only studies with one of them as a member are rebuilt.
- `instruments`: The instrument roots ``study sync`` scans; None (or empty) reads them from the existing registries' includes.
- `manifest`: The ``pixi.toml`` passed to each rebuild's ``pixi run``, or None for none.
- `dry_run`: Sync without writing and log the rebuild commands instead of running them.
- `runner`: ``runner(argv, cwd)`` runs one rebuild and returns its exit code.
- `log`: Called with each log line.
- `outcomes`: The batch's outcome list; one entry per sync failure, skip and rebuild is appended (mutated in place).

### `batch.array_task_refusal`

```python
def array_task_refusal() -> str | None
```

Why a batch cannot start in this process, or None when it can.

Inside a SLURM array task every stage the batch launches inherits the task id
and writes its report as that task's shard, never as the whole-stage report:
the batch takes a row of shards alone as done only when it reads ``ok`` over
a known selection, so a stage that succeeded can read as a
failure. The test is the one the report writer applies
(``current_run_scope``).

## `friendchip.inspect`

Microscopy metadata inspection for LIF and ND2 files.

### `inspect.inspect_file`

```python
def inspect_file(
    path: str | Path,
    *,
    position: int | None = None,
    full_xml: bool = False,
    engine: str = 'auto',
    nd2_search_window: int = 100,
    nd2_retries: int = 2,
    tail_bytes: int = 4096,
) -> dict[str, object]
```

Inspect a ``.lif`` or ``.nd2`` microscopy file and return a metadata dict.

**Args:**

- `path`: Absolute path to the microscopy file.
- `position`: 1-based scene/position index for a deep metadata dump. When ``None`` only the summary (all scenes) is returned.
- `full_xml`: Include the full OME-XML string rather than a 2 000-character preview.
- `engine`: ``"auto"`` reads ND2 files with the nd2 library and bioio, other files with bioio. ``"bioio"`` or ``"nd2"`` forces one; ``"nd2"`` cannot deep-inspect positions.
- `nd2_search_window`: Initial ``search_window`` for ``nd2.ND2File``.
- `nd2_retries`: How often to retry with a wider ``search_window`` (x10, then x100). At most 2 take effect; 0 still makes one attempt.
- `tail_bytes`: Bytes read from the end of file for ND2 footer diagnostics.

**Returns:** JSON-serialisable metadata dict.  Never raises — errors are returned inside the dict under the ``"error"`` key.

### `inspect.read_physical_pixel_sizes_per_channel`

```python
def read_physical_pixel_sizes_per_channel(path: str | Path) -> dict[str, object]
```

Return per-channel physical pixel sizes in µm/px.

For ND2 files each channel's ``volume.axesCalibration`` is read directly,
so channels acquired at different binning settings report different values.
For LIF and other formats a single calibration from bioio is replicated
across all channels (the LIF XML stores one calibration per series).

Returns::

    {
        "channels": {channel_name: {"x_um": float, "y_um": float}, ...},
        "error": str | None,
    }

Never raises.

**Args:**

- `path`: The raw image file (``.nd2``, ``.lif`` or any format bioio reads; ``~`` is expanded). A missing file comes back as an ``error``.

### `inspect.detected_pixel_size_um`

```python
def detected_pixel_size_um(
    result: Mapping[str, object],
) -> tuple[float | None, str | None]
```

ONE µm/px from :func:`read_physical_pixel_sizes_per_channel`'s reading.

The config holds one calibration for every channel (schema 12).
The first channel's x (else y) is it; a note names any channel that
disagrees, so a binned channel is never dropped silently. ``(None, None)``
when the file reports none.

**Args:**

- `result`: The dict ``read_physical_pixel_sizes_per_channel`` returned; only its ``channels`` map is read, and a non-positive size is ignored.

### `inspect.lif_frame_times`

```python
def lif_frame_times(image: Any) -> list[Any]
```

One acquisition time per frame of a ``liffile`` image (``datetime64[ms]``,
UTC), ``[]`` when it recorded none.

``LifImage.timestamps`` holds one entry per plane, T × C, so every C-th entry
is a frame's. Each image carries its own list, which is what keeps
``001_Rich/Position002`` and ``002_Poor/Position002`` apart: keyed by the
leaf name, the earlier group once took the later group's times.

**Args:**

- `image`: One ``liffile`` image (a ``LifImage``); its ``timestamps`` and ``sizes`` (``T``, ``C``) are read.

### `inspect.read_frame_timestamps`

```python
def read_frame_timestamps(path: str | Path) -> dict[str, Any]
```

Per-position acquisition times recorded in a `.lif` / `.nd2` file.

Returns ``{"positions": [{"index", "scene", "n_frames", "times": [ISO, …]}],
"error": str | None}``. Never raises; a file the readers cannot time comes
back with empty ``times`` and the reason in ``error``. A file whose times
are valid but whose absolute date is not (an ND2 with a bogus Julian day)
adds ``"undated": <reason>``: its ``times`` count from the acquisition's
start, laid on a placeholder day.

**Args:**

- `path`: The raw ``.lif`` or ``.nd2`` file (``~`` is expanded); any other suffix comes back with an ``error``.

### `inspect.frame_interval_summary`

```python
def frame_interval_summary(
    timestamps: dict[str, Any],
    *,
    gap_factor: float = 2.0,
) -> dict[str, Any]
```

Reduce :func:`read_frame_timestamps` to one interval and the gaps in it.

``interval_min`` is the median over positions of each position's median
frame-to-frame interval — robust to a single paused position and to the
gaps themselves. A gap is an interval more than ``gap_factor`` × that
position's median, reported as ``(position index, frame AFTER the gap,
minutes)``. ``None`` when no position carries two timestamps.

**Args:**

- `timestamps`: The dict ``read_frame_timestamps`` returned (its ``positions``, each with ISO ``times`` and optional ``frame_numbers``).
- `gap_factor`: How many times a position's median interval an interval must exceed to count as a gap (also passed to the interval-change check).

## `friendchip.rclone`

Thin rclone wrapper for the "Work locally" staging flow.

### `rclone.RcloneResult`

```python
@dataclass
class RcloneResult
    # constructor: __init__(
    ok: bool,
    returncode: int,
    bytes_transferred: int = 0,
    files_transferred: int = 0,
    errors: list[str] = list(),
    message: str = '',
) -> None
```

Fields:

```python
ok: bool
returncode: int
bytes_transferred: int = 0
files_transferred: int = 0
errors: list[str] = field(default_factory=list)
message: str = ''
```

How one rclone transfer ended: whether it succeeded, what it moved, and its
errors.

### `rclone.available`

```python
def available() -> bool
```

True when an rclone binary is on PATH.

### `rclone.version`

```python
def version() -> str
```

The first line of ``rclone version``, or an empty text when rclone is absent or
does not answer.

### `rclone.free_bytes`

```python
def free_bytes(path: Path) -> int
```

Free bytes on the filesystem holding ``path`` (walking up to the first
existing ancestor, so an as-yet-uncreated working directory can be checked).

**Args:**

- `path`: Any path, existing or not. 0 is returned when the filesystem cannot be queried.

### `rclone.copy_tree`

```python
def copy_tree(
    src: Path,
    dst: Path,
    *,
    include: Sequence[str] | None = None,
    progress_cb: ProgressCallback | None = None,
    dry_run: bool = False,
) -> RcloneResult
```

Copy ``src`` into ``dst`` (additive; never deletes at the destination).

**Args:**

- `src`: The directory to copy; a missing one returns a failed result.
- `dst`: The destination directory; a file already there and newer, or unchanged, is skipped (``--update``), so a re-run copies only what is missing or changed.
- `include`: rclone ``--include`` filter patterns, relative to ``src``; None or empty transfers the whole tree.
- `progress_cb`: Called as ``(bytes_done, bytes_total, message)`` on each rclone stats line; ``bytes_total`` is 0 while rclone is still scanning, meaning unknown. None reports nothing.
- `dry_run`: Pass ``--dry-run``: rclone reports what it would transfer and changes nothing.

### `rclone.move_tree`

```python
def move_tree(
    src: Path,
    dst: Path,
    *,
    include: Sequence[str] | None = None,
    progress_cb: ProgressCallback | None = None,
    dry_run: bool = False,
) -> RcloneResult
```

Copy ``src`` into ``dst``, then remove it from ``src``.

Additive at the destination exactly like :func:`copy_tree` — the deletion is
on the source side, and rclone performs it per file only after that file has
copied and been checked at the destination.

``--delete-empty-src-dirs`` is where the versions differ, so do not read
either behaviour as the contract: on **1.60.1** it removes the empty
directories *under* ``src`` but NOT ``src`` itself — which is why the first
version of this reported "still present after move" for every tree it had in
fact emptied — while on **1.75.0** the root goes too (measured 2026-08-18,
both). :func:`_remove_empty_tree` covers both: it treats an already-absent
root as removed, and it deletes the husk only when the tree holds no files,
because a leftover file means something did not transfer and that is a state
to report rather than delete.

**Args:**

- `src`: The directory to move. Each file is removed once it is at the destination, or was skipped there as newer, and then the empty tree.
- `dst`: The destination directory. A file there that is newer, or has the same size and mtime, is kept; its ``src`` copy is still removed.
- `include`: rclone ``--include`` filter patterns, relative to ``src``; None or empty transfers the whole tree.
- `progress_cb`: Called as ``(bytes_done, bytes_total, message)`` on each rclone stats line; ``bytes_total`` is 0 while rclone is still scanning, meaning unknown. None reports nothing.
- `dry_run`: Pass ``--dry-run``: rclone reports what it would transfer and changes nothing. Nothing is removed from ``src``.

## `friendchip.roi_template`

Seed a position's stabilisation ROI from a template of hand-picked ones.

### `roi_template.CANONICAL_ROWS`

```python
CANONICAL_ROWS = 1024
```

### `roi_template.MIN_LABELLED_POSITIONS`

```python
MIN_LABELLED_POSITIONS = 3
```

### `roi_template.ENTRANCE_MASK_TOL_ROWS`

```python
ENTRANCE_MASK_TOL_ROWS = 60
```

### `roi_template.RoiTemplate`

```python
@dataclass(frozen=True)
class RoiTemplate
    # constructor: __init__(profile: np.ndarray, n_samples: int) -> None
```

Fields:

```python
profile: np.ndarray
n_samples: int
```

An averaged chip cross-section, in canonical orientation and length.

#### `roi_template.RoiTemplate.rows`

```python
@property
rows: int
```

*No docstring.*

### `roi_template.row_profile`

```python
def row_profile(frame: np.ndarray) -> np.ndarray
```

z-scored row-mean intensity — the chip's cross-section, illumination removed.

**Args:**

- `frame`: One raw frame, rows × columns. Of colour channels (a last axis of 4 or less) the first is used; other extra axes are squeezed.

### `roi_template.build_template`

```python
def build_template(
    samples: list[tuple[np.ndarray, float, int]],
    *,
    rows: int = CANONICAL_ROWS,
) -> RoiTemplate | None
```

Average ``(profile, band_centre_px, frame_height)`` triples into a template.

``None`` when there are too few to be worth it — the caller must say so rather
than seed from a template it knows is thin.

**Args:**

- `samples`: One ``(profile, band_centre_px, frame_height)`` per hand-labelled position. A sample with a non-positive height or a profile under two rows is dropped.
- `rows`: The canonical length every profile is resampled to.

### `roi_template.locate_band`

```python
def locate_band(
    template: RoiTemplate,
    profile: np.ndarray,
    height: int,
) -> tuple[float, bool]
```

Return ``(band_centre_px, flipped)`` for one position's profile.

Circular cross-correlation against the template and its mirror; the better
score decides the orientation, so "which way up is this chip?" is measured
from the whole cross-section rather than guessed from which end is brighter.

Alignments that put the template's entrance below the bottom of the frame are
masked out before the argmax, per orientation. Without that, the mirrored
orientation can wrap the entrance round to within ~50 rows of the real one and
win on noise — the right centre with the wrong ``flipped`` verdict, which is
the field the crop side is keyed on.

**Args:**

- `template`: The template ``build_template`` returned.
- `profile`: The position's ``row_profile``.
- `height`: The position's frame height in px; the centre is returned in these rows.

### `roi_template.band_to_crop_offsets`

```python
def band_to_crop_offsets(
    labelled: list[tuple[list[int], list[int], int]],
) -> tuple[float, float, float, float, float] | None
```

Learn where the crop box sits relative to the label band, on this chip.

Returns the medians of
``(band_height, crop_offset_from_band, crop_height, crop_x0, crop_x1)``, or ``None``
when there is nothing to learn from. A positive offset means that the crop is below
the band, as on a chip whose band is in the upper half of the frame.

On a chip, the band and the chambers keep their distances, so the crop follows from
the band. With medians, one badly drawn rectangle does not change the result.

Each offset is turned to the band-high orientation before the median, by the rule
`_canonicalise` uses (``centre > rows / 2``). On one chip the two orientations have
offsets of opposite sign. A median over both would be wrong for both, and
`propose_rects` would put every crop on the wrong side of its band.

**Args:**

- `labelled`: One ``(stab_rect, crop_rect, frame_height)`` per hand-labelled position, rects ``[x0, y0, x1, y1]`` in px. An unusable triple is skipped.

### `roi_template.propose_rects`

```python
def propose_rects(
    centre: float,
    flipped: bool,
    offsets: tuple[float, float, float, float, float],
    *,
    width: int,
    height: int,
) -> tuple[list[int], list[int]]
```

Build ``(stab_rect, crop_rect)`` around a located band.

The stabilisation strip spans the whole width. ECC only shifts the image, and a wide
strip over the band registers better than a small box on one label.

For a flipped position the crop offset is mirrored, or its crop would be on the
wrong side of the band. This needs ``offsets`` in the band-high orientation that
`band_to_crop_offsets` gives.

Both rectangles are clamped to the frame. A proposal on the wrong side of the band
therefore comes back as a thin strip at an edge and not as an error. The caller must
reject a crop shorter than the ``crop_height`` it asked for, as
`webapp.blueprints.crop` does.

**Args:**

- `centre`: The band's centre row in px, from ``locate_band``.
- `flipped`: Whether the position is upside down relative to the template (from ``locate_band``); the crop offset is mirrored when True.
- `offsets`: The ``band_to_crop_offsets`` medians, in the canonical orientation.
- `width`: The frame width in px; the stab strip spans all of it.
- `height`: The frame height in px; both rects are clamped to it.

## `friendchip.slurm`

SLURM job file generation for FriendChip pipelines.

### `slurm.ARRAY_SUBMIT_NAME`

```python
ARRAY_SUBMIT_NAME = 'submit_slurm_array.sh'
```

### `slurm.STAGE_SCRIPT_NAME`

```python
STAGE_SCRIPT_NAME = 'slurm_stage.sh'
```

### `slurm.GENERATOR_REVISION`

```python
GENERATOR_REVISION = 12
```

Bumped only when REGENERATION IS REQUIRED for correctness: the scripts live in the experiment dir, nothing upgrades them, and every miss is silent (the run works like the version that generated it). 1: per-stage LD_LIBRARY_PATH; 2: mail split + reporters + denoising skip; 3: `final` list from GROWTH_ANALYSIS_STAGE_ORDER; 4: POSITIONS_PER_TASK; 5: growth_model joins the `final` list — it was a CLI-private adapter, so it was in no generated script and the 39-experiment rerun produced no growth_model output at all. A script generated at revision 4 runs one stage fewer, which is exactly the silent miss this stamp exists to surface. 6: one position manifest per submission — a revision-5 script rewrites the shared positions.txt, so resubmitting reassigns queued tasks. 7: `data_quality` moves after `growth_analysis` — it reads the `track_output_strack_updated.csv` that stage WRITES, so a revision-6 script produces a QC verdict describing the previous generation of the table (or, on a first pass, raw STRACK, which over-reports faults). The stage list is the run, so this is exactly the silent miss the stamp exists to surface. 8: array time limits derive from the RUNTIME slice. A revision-7 script bakes the limits in at generation time while letting `POSITIONS_PER_TASK` be overridden at submission, so submitting one with `POSITIONS_PER_TASK=5` gives each task five positions and the single-position four/eight-hour limits — a silent TIMEOUT mid-array that cancels the dependency chain, while the script's own banner claims the limits were scaled. What a run REQUESTS changed, so the stamp moves. 9: `proximity` joins the `final` list, first — the per-cell-frame partner/own fractions the scoped growth analyses select cells by. A revision-8 script never measures them, so the analyses that read them would run against a table from another generation, or none. 10: `CUDA_MODULE` is loaded only in the GPU stages. A revision-9 script loads it in EVERY job, unguarded under `set -e`, and runs `nvidia-smi` as a command that can fail, so a set value ends setup, denoising, `final` and the reporter jobs at their start on a CPU node (no GPU) or a node with no `module` command. What a run does changed, so the stamp moves. 11: a `module load "$CUDA_MODULE"` that fails on a GPU stage warns on stderr and the stage runs. A revision-10 script ends the job there, which costs the queued GPU slot and cancels the `afterok` chain behind it, for a module the pixi envs rarely need (they carry their own CUDA runtime). What a run does changed, so the stamp moves. 12: the optical-flow stages (accessory_masks, optical_flow, growth_of) join the end of `final`, each returning at once unless the config turns it on. A revision-11 script lists them commented, so enabling optical flow in the config runs nothing on the cluster.

### `slurm.read_generator_revision`

```python
def read_generator_revision(script_path: Path) -> int | None
```

The revision a generated script was written by, or None if unstamped.

None means "generated before stamping existed", which is strictly older than
revision 1 — every such script predates both fixes above. It is deliberately
NOT reported as 0: absence of a stamp and a stamp saying zero are different
facts, and only one of them can be asserted.

**Args:**

- `script_path`: A generated script; only its first 40 lines are searched for the stamp. An unreadable file reads as unstamped (None).

### `slurm.stale_slurm_scripts`

```python
def stale_slurm_scripts(source_dir: Path) -> list[tuple[str, int | None]]
```

Generated scripts in *source_dir* that predate ``GENERATOR_REVISION``.

Returns ``[(filename, revision_or_None), ...]``, empty when everything is
current or when no scripts exist. A directory with no scripts is not stale —
it simply is not using SLURM.

**Args:**

- `source_dir`: The experiment's source directory, where the two generated scripts live.

### `slurm.default_slurm_settings`

```python
def default_slurm_settings() -> dict[str, Any]
```

The ``slurm`` section's defaults: ``default_config``'s, the one source.

A second copy here once held keys the store did not, so the
webapp wrote config keys that ``describe`` and the help join could not name.

### `slurm.resolve_hpc_experiment_path`

```python
def resolve_hpc_experiment_path(
    config: dict[str, Any],
    slurm_cfg: dict[str, Any],
) -> tuple[str, str]
```

Return ``(path_on_the_cluster, how_it_was_decided)``.

Three sources, in order:

1. an explicit ``hpc_experiment_path``;
2. the experiment's path on the share, with ``share_root_local`` replaced by
   ``share_root_hpc``;
3. none: ``""``, and the caller refuses.

Replacing the start of the path is enough. One share mounted on two machines differs
only in where it is mounted, so ``~/share -> /cluster/storage`` converts every
experiment.

Source 2 tries ``paths.origin_directory``, then ``paths.source_directory``, and uses
the first under ``share_root_local``. An experiment staged with "Work locally" has
the local copy as its source directory, which the cluster cannot see. Its origin
directory names the share.

**Args:**

- `config`: The experiment config; only ``paths.origin_directory`` and ``paths.source_directory`` are read.
- `slurm_cfg`: The ``slurm`` settings (with any command-line overrides applied): ``hpc_experiment_path``, ``share_root_local`` and ``share_root_hpc`` are read; it is not modified.

### `slurm.hpc_repo_dir_warning`

```python
def hpc_repo_dir_warning(repo_dir: str) -> str | None
```

Say so when ``hpc_repo_dir`` names the checkout instead of its parent.

The generated scripts build ``$HPC_REPO_DIR/FriendChip/pixi.toml``, so a repo
directory ending in ``/FriendChip`` points one level too deep. It is the single
most likely way to get the setting wrong, and it fails only later, inside a
queued job, as a missing manifest. The command and the webapp both warn
through this function, so they say the same thing.

**Args:**

- `repo_dir`: The ``slurm.hpc_repo_dir`` value; a trailing slash is ignored.

**Returns:** The warning text, or None when the directory does not end in ``/FriendChip``.

### `slurm.generate_array_submit_script`

```python
def generate_array_submit_script(
    config: dict[str, Any],
    slurm_cfg: dict[str, Any],
) -> str
```

The text of the script that submits the whole pipeline to SLURM, one array task
per group of positions.

**Args:**

- `config`: The experiment config.
- `slurm_cfg`: The ``slurm`` settings, with the cluster paths filled in.

### `slurm.generate_stage_script`

```python
def generate_stage_script(config: dict[str, Any], slurm_cfg: dict[str, Any]) -> str
```

The text of the script each SLURM job runs, which starts the stage it is given.

**Args:**

- `config`: The experiment config.
- `slurm_cfg`: The ``slurm`` settings, with the cluster paths filled in.

### `slurm.write_slurm_scripts`

```python
def write_slurm_scripts(
    source_dir: Path,
    config: dict[str, Any],
    slurm_cfg: dict[str, Any],
) -> dict[str, Path]
```

Write both SLURM scripts to &lt;source_dir>/.
Returns {script_name: path}.

**Args:**

- `source_dir`: The experiment's source directory (created if absent); both scripts are written there atomically, executable, replacing any older ones.
- `config`: The experiment config the scripts are generated from.
- `slurm_cfg`: The ``slurm`` settings to generate with, the cluster experiment path already resolved (see ``resolve_hpc_experiment_path``).

### `slurm.ArrayTaskOutcome`

```python
@dataclass(frozen=True)
class ArrayTaskOutcome
    # constructor: __init__(task_id: str, state: str, elapsed: str = '', exit_code: str = '') -> None
```

Fields:

```python
task_id: str
state: str
elapsed: str = ''
exit_code: str = ''
```

One array task as SLURM accounts for it.

#### `slurm.ArrayTaskOutcome.ok`

```python
@property
ok: bool
```

*No docstring.*

### `slurm.ArraySummary`

```python
@dataclass(frozen=True)
class ArraySummary
    # constructor: __init__(
    stage: str,
    job_id: str,
    tasks: list[ArrayTaskOutcome] = list(),
    error: str = '',
) -> None
```

Fields:

```python
stage: str
job_id: str
tasks: list[ArrayTaskOutcome] = dataclass_field(default_factory=list)
error: str = ''
```

What became of one array stage. ``error`` set means nothing was measured.

#### `slurm.ArraySummary.n_total`

```python
@property
n_total: int
```

*No docstring.*

#### `slurm.ArraySummary.n_ok`

```python
@property
n_ok: int
```

*No docstring.*

#### `slurm.ArraySummary.failures`

```python
@property
failures: list[ArrayTaskOutcome]
```

*No docstring.*

#### `slurm.ArraySummary.states`

```python
def states() -> dict[str, int]
```

*No docstring.*

### `slurm.summarise_array_job`

```python
def summarise_array_job(stage: str, job_id: str, *, timeout: int = 60) -> ArraySummary
```

Ask ``sacct`` how array *job_id* ended. Never raises.

A failure to *measure* is reported as ``error`` rather than as an empty
success — "0 tasks, all fine" is the shape of status record this repo keeps
banning, and on a cluster with no accounting daemon it would be the normal
output.

**Args:**

- `stage`: The stage the array job ran, recorded in the summary.
- `job_id`: The SLURM array job id passed to ``sacct -j``.
- `timeout`: Seconds to wait for ``sacct`` before reporting a timeout error.

## `friendchip.study`

A *study*: the experiments that belong together across microscopes.

### `study.STUDY_FILENAME`

```python
STUDY_FILENAME = 'friendchip_study.json'
```

### `study.STUDY_MANIFEST_FILENAME`

```python
STUDY_MANIFEST_FILENAME = '_study_manifest.json'
```

### `study.STUDY_SCHEMA`

```python
STUDY_SCHEMA = 1
```

### `study.RAW_SUFFIXES`

```python
RAW_SUFFIXES = MICROSCOPY_EXTENSIONS
```

### `study.AGGREGATE_INPUTS`

```python
AGGREGATE_INPUTS = ...
```

`aggregate` reads `whole_chamber/growth_data.csv`. A pre-scope tree's root `growth_data.csv` is never read, so it is no input: listed, a re-analysed tree that kept it read stale whenever it moved. `unified_explore.py` carries a parity copy (`StudyManifestParityTests`).

### `study.Study`

```python
@dataclass
class Study
    # constructor: __init__(
    name: str,
    include: list[str] = list(),
    exclude: dict[str, str] = dict(),
    notes: str = '',
    created: str = '',
    last_synced: str = '',
    members_at_last_sync: list[str] = list(),
) -> None
```

Fields:

```python
name: str
include: list[str] = field(default_factory=list)
exclude: dict[str, str] = field(default_factory=dict)
notes: str = ''
created: str = ''
last_synced: str = ''
members_at_last_sync: list[str] = field(default_factory=list)
```

A study's registry: which folders belong to it, which are left out and why.

#### `study.Study.to_json`

```python
def to_json() -> dict[str, Any]
```

*No docstring.*

### `study.study_path`

```python
def study_path(study_dir: str | Path) -> Path
```

Where a study's registry lies.

**Args:**

- `study_dir`: The study folder.

### `study.load_study`

```python
def load_study(study_dir: str | Path) -> Study
```

Read a study's registry.

**Args:**

- `study_dir`: The study folder.

**Raises:**

- `FileNotFoundError`: The folder holds no registry.
- `ValueError`: The registry is not a JSON object.

### `study.save_study`

```python
def save_study(study_dir: str | Path, study: Study) -> Path
```

Write a study's registry and return its path.

**Args:**

- `study_dir`: The study folder, created if needed.
- `study`: The registry to write.

### `study.Member`

```python
@dataclass
class Member
    # constructor: __init__(
    experiment_dir: str,
    date: str,
    strain_condition: str,
    microscope: str,
    analysis_root: str | None,
    axis: str,
    excluded_reason: str | None = None,
) -> None
```

Fields:

```python
experiment_dir: str
date: str
strain_condition: str
microscope: str
analysis_root: str | None
axis: str
excluded_reason: str | None = None
```

One experiment of a study: its folder, date, strains and microscope, and whether
it is analysed or left out, with the reason.

### `study.raw_files`

```python
def raw_files(exp_dir: Path) -> list[Path]
```

The raw recordings directly inside an experiment folder, sorted; empty when it
cannot be read.

**Args:**

- `exp_dir`: The experiment folder.

### `study.has_archive_name`

```python
def has_archive_name(path: Path) -> bool
```

Whether a directory's own name marks it as archive or scratch.

The one name rule of a study: ``study sync``, ``study status`` and the study
builds all leave such a directory out.

**Args:**

- `path`: The directory. Only its last component is read: a name starting with ``.`` or ``_``.

### `study.SKIPPED_BY_NAME`

```python
SKIPPED_BY_NAME = 'by name'
```

Why a study build skipped a directory its include globs reached: the two halves of `is_experiment_dir`, the rule ``study status`` asks.

### `study.SKIPPED_NO_EXPERIMENT`

```python
SKIPPED_NO_EXPERIMENT = 'no experiment'
```

### `study.study_build_dirs`

```python
def study_build_dirs(
    dirs: Iterable[Path],
    given: Iterable[Path] = (),
) -> tuple[list[Path], dict[str, str]]
```

Split a study build's directories into the ones read and the ones skipped.

A study build reads the directories ``study status`` can call members: each
one `is_experiment_dir` accepts. A directory with an archive name
(`has_archive_name`) or with a growth table but no config, sample
sheet or raw file is skipped. One the caller named outside the
study (``--roots``, a registry file) is kept whatever it holds: the user
asked for it.

**Args:**

- `dirs`: The resolved directories, in build order.
- `given`: Directories resolved from the sources other than the study's include globs; never skipped. Compared by physical path.

### `study.study_skip_notes`

```python
def study_skip_notes(skipped: Mapping[str, str]) -> list[str]
```

The lines a study build logs for the directories it skipped, one per reason.

**Args:**

- `skipped`: ``{directory: reason}``, as `study_build_dirs` returns it.

### `study.is_experiment_dir`

```python
def is_experiment_dir(path: Path) -> bool
```

A directory that holds an experiment: a config, a sample sheet, or raw data.

**Args:**

- `path`: The candidate directory. One whose name starts with ``.`` or ``_`` (archive or scratch) never counts.

### `study.holds_experiment`

```python
def holds_experiment(path: Path) -> bool
```

Whether a directory holds a config, a sample sheet or raw data, whatever its name.

The content half of `is_experiment_dir`, for a caller that has already
settled the name half: ``aggregate`` names an unanalysed member by it.

**Args:**

- `path`: The candidate directory.

### `study.microscope_of`

```python
def microscope_of(exp_dir: str | Path, config: Mapping[str, Any] | None = None) -> str
```

The instrument an experiment was imaged on, from the most explicit source.

1. ``experiment.microscope`` in the config (a user can always state it);
2. a ``Microscope <name>`` segment in the path — the share's own layout;
3. the raw file's vendor (``.lif`` → Leica, ``.nd2`` → Nikon);
4. ``""`` — unknown, and left blank rather than guessed.

**Args:**

- `exp_dir`: The experiment directory; its resolved path and its raw files are read.
- `config`: The experiment's loaded config, for ``experiment.microscope``; None skips that source (the config is not loaded here).

### `study.bound_axis`

```python
def bound_axis(exp_dir: Path, config: Mapping[str, Any] | None = None) -> str
```

The factor this experiment groups by: its run's record first, else its config.

**Args:**

- `exp_dir`: The experiment directory; ``Growth_rates_analysis/factors.json`` under it is read first.
- `config`: The experiment's loaded config, read for ``analysis.factors.group_by`` when the record names none; None loads it from ``exp_dir``.

### `study.describe_member`

```python
def describe_member(exp_dir: Path, *, excluded_reason: str | None = None) -> Member
```

What a study records of one experiment folder, read from its path and its config.

**Args:**

- `exp_dir`: The experiment folder.
- `excluded_reason`: Why the study leaves it out; ``None`` keeps it in.

### `study.study_members`

```python
def study_members(study: Study, *, with_excluded: bool = False) -> list[Member]
```

Every experiment directory the registry currently resolves to.

Excluded members are dropped unless ``with_excluded`` — then they are listed
with their reason, so a status listing can show WHY a date is absent.

**Args:**

- `study`: The loaded study registry; its ``include`` globs and ``exclude`` patterns are expanded on disk.
- `with_excluded`: Also list the excluded experiments, each carrying its exclusion reason.

### `study.axis_disagreement`

```python
def axis_disagreement(members: Iterable[Member]) -> dict[str, list[str]]
```

{axis: [experiment dirs]} when the members bind more than one axis, else {}.

Two experiments that varied DIFFERENT factors cannot share one aggregate
(`aggregate` refuses them); saying so at sync time is cheaper than at
aggregate time.

**Args:**

- `members`: The study's members; excluded ones and those with no bound axis are ignored.

### `study.SyncReport`

```python
@dataclass
class SyncReport
    # constructor: __init__(
    studies_root: str,
    created: list[str] = list(),
    updated: list[str] = list(),
    unchanged: list[str] = list(),
    includes_added: dict[str, list[str]] = dict(),
    members_added: dict[str, list[str]] = dict(),
    members_removed: dict[str, list[str]] = dict(),
    members_excluded: dict[str, dict[str, str]] = dict(),
    axis_disagreements: dict[str, dict[str, list[str]]] = dict(),
    unreadable_roots: list[str] = list(),
    reconciled_only: list[str] = list(),
    corpus_includes_added: list[str] = list(),
    applied: bool = False,
) -> None
```

Fields:

```python
studies_root: str
created: list[str] = field(default_factory=list)
updated: list[str] = field(default_factory=list)
unchanged: list[str] = field(default_factory=list)
includes_added: dict[str, list[str]] = field(default_factory=dict)
members_added: dict[str, list[str]] = field(default_factory=dict)
members_removed: dict[str, list[str]] = field(default_factory=dict)
members_excluded: dict[str, dict[str, str]] = field(default_factory=dict)  # {pair: {dir: reason}} — members that left the snapshot because the registry now EXCLUDES them. Kept apart from ``members_removed``: a directory still on the share that the person just excluded is not one that vanished, and "vanished" sends the reader hunting for lost data.
axis_disagreements: dict[str, dict[str, list[str]]] = field(default_factory=dict)
unreadable_roots: list[str] = field(default_factory=list)  # Instrument roots that could not be listed at all. A registry whose experiments are all missing means something very different depending on this: with every root readable it is a CONFIRMED absence, and with one unreadable it may be an unmounted share. Reported either way, never conflated.
reconciled_only: list[str] = field(default_factory=list)  # Studies reconciled from their own registry because discovery returned no pair directory for them — the case the pair loop structurally cannot see.
corpus_includes_added: list[str] = field(default_factory=list)  # Globs added to the corpus study (the root's own registry), for pairs with an experiment it did not reach.
applied: bool = False
```

What `friendchip study sync` created, changed and could not read, study by study.

#### `study.SyncReport.sources_incomplete`

```python
@property
sources_incomplete: bool
```

True when an absence cannot be confirmed, because a root did not read.

### `study.sync_studies`

```python
def sync_studies(
    studies_root: str | Path,
    instrument_globs: Iterable[str],
    *,
    apply: bool = False,
) -> SyncReport
```

Create or refresh one study per pair found under the instrument roots.

An existing registry keeps its exclusions and notes. Only ``include`` grows, and the
snapshot of the members is updated. Nothing is removed: a member that is gone from
the share is reported, for a person to decide.

It covers the pairs found now and the registries already under the root.
Otherwise a pair whose last experiment disappeared would not be reported. A registry
reached only this way keeps its ``include``, so one that was narrowed by hand stays
narrow.

When an instrument root cannot be listed, its experiments are reported as not
verifiable, not as gone, because the share may not be mounted. Nothing is then
written, also with ``apply=True``.

Returns the report, the same for a dry run.

**Args:**

- `studies_root`: The directory holding one study directory per pair (``~`` is expanded).
- `instrument_globs`: Glob patterns (``~`` allowed) for the instrument data roots to discover pairs under; a root that cannot be listed is skipped and reported as unreadable.
- `apply`: Write the registries (none while a source could not be listed); False (the default) is a dry run returning the same report.

### `study.aggregate_fingerprint`

```python
def aggregate_fingerprint(member: Member, *, as_built: bool = False) -> dict[str, str]
```

The two hashes `aggregate` depends on for one member.

**Args:**

- `member`: The study member; its analysis root (else ``<experiment>/Growth_rates_analysis``) is hashed for the content, its config for the parameters.
- `as_built`: Hash what a build reads now, see ``aggregate_input_files``.

### `study.aggregate_input_files`

```python
def aggregate_input_files(root: Path, *, as_built: bool = False) -> list[Path]
```

Every file ``aggregate`` reads for one member: ``AGGREGATE_INPUTS``, the
scope record and each interface scope's table — the
aggregate carries those rows under ``scope``, so a rerun that changes only an
interface table must not leave the study 'current'.

Also the data_quality verdict, which the aggregate copies into
``dq_trustworthy``: unhashed, a re-judged experiment left the CSV CURRENT
with its old verdict. The warehouse carries the same fix.

**Args:**

- `root`: The member's ``Growth_rates_analysis`` directory. Listed files need not exist.
- `as_built`: Leave out the time courses that a build leaves out (``current_time_files``). Set for the build's record; a status check then reads stale.

### `study.database_fingerprint`

```python
def database_fingerprint(member: Member, *, as_built: bool = False) -> dict[str, str]
```

The three hashes `growth-database` depends on for one member.

The third, ``ingest_params_sha256``, covers the config values the ingest
reads that are no part of an experiment's identity (the dose splits), so
``params_sha256`` and with it ``experiment_id`` stay as they were.

**Args:**

- `member`: The study member; every file the warehouse ingests from its analysis root (else ``<experiment>/Growth_rates_analysis``) is hashed for the content, its config for the parameters.
- `as_built`: As for ``aggregate_input_files``.

### `study.manifest_path`

```python
def manifest_path(study_dir: str | Path) -> Path
```

Where the record of what a study's outputs were built from lies.

**Args:**

- `study_dir`: The study folder.

### `study.load_manifest`

```python
def load_manifest(study_dir: str | Path) -> dict[str, Any]
```

The record of what a study's outputs were built from; empty when there is none or
it cannot be read.

**Args:**

- `study_dir`: The study folder.

### `study.output_kind`

```python
def output_kind(output_name: str) -> str
```

Which fingerprint an output's name implies: ``database`` or ``aggregate``.

The KIND decides which files a member is hashed over, and it used to be
carried only by the two default basenames. ``--out S/custom.duckdb`` then
fell through to the aggregate fingerprint — the wrong inputs entirely — so
the suffix is consulted before giving up.

**Args:**

- `output_name`: The output's file name as in the manifest. A ``.duckdb`` suffix means ``database``, anything else ``aggregate``.

### `study.record_output`

```python
def record_output(
    study_dir: str | Path,
    output_name: str,
    members: Iterable[Member],
    *,
    fingerprints: Mapping[str, Mapping[str, str]] | None = None,
    output_path: str | Path | None = None,
) -> Path
```

Write (or update) the study manifest entry for one output.

``fingerprints`` passes hashes the builder already has. Otherwise they are computed
here with the output's own function. Only members with an analysis are recorded;
`study_status` reports the others as "not analysed" from the registry.

``output_path`` is where the output was written. A build with ``--out``
can have the study's own file name in another directory. By name alone, the older
file in the study would then read as current. The path is stored relative to the
study directory when it is inside it, so that a study can be copied. `study_status`
reads an entry without a path by name only.

**Args:**

- `study_dir`: The study directory whose ``_study_manifest.json`` is updated.
- `output_name`: The output's name, the key of its manifest entry; it also picks the fingerprint kind (see ``output_kind``).
- `members`: The members the output was built from; excluded and unanalysed ones are not recorded.
- `fingerprints`: Hashes already computed, keyed by experiment directory; a member missing from it (or None) is fingerprinted here.
- `output_path`: Where the output was actually written; None records no path (legacy name-only reading).

### `study.OutputStatus`

```python
@dataclass
class OutputStatus
    # constructor: __init__(
    output: str,
    exists: bool,
    recorded: bool,
    written: str = '',
    current: list[str] = list(),
    stale_content: list[str] = list(),
    stale_params: list[str] = list(),
    stale_ingest: list[str] = list(),
    missing: list[str] = list(),
    new: list[str] = list(),
    recorded_elsewhere: str = '',
) -> None
```

Fields:

```python
output: str
exists: bool
recorded: bool
written: str = ''
current: list[str] = field(default_factory=list)
stale_content: list[str] = field(default_factory=list)
stale_params: list[str] = field(default_factory=list)
stale_ingest: list[str] = field(default_factory=list)  # A warehouse member whose ingest-only settings (the dose splits) differ from the build, or whose record predates that digest and cannot say.
missing: list[str] = field(default_factory=list)
new: list[str] = field(default_factory=list)
recorded_elsewhere: str = ''  # Where the recorded build was written, when the entry says AND it is not the file in the study directory — i.e. when the record cannot speak for what is there. Empty in the ordinary case.
```

Whether one pooled output of a study still matches the experiments it was built
from, member by member.

#### `study.OutputStatus.verdict`

```python
@property
verdict: str
```

*No docstring.*

### `study.StudyStatus`

```python
@dataclass
class StudyStatus
    # constructor: __init__(
    study_dir: str,
    name: str,
    members: list[Member],
    outputs: list[OutputStatus],
    axis_disagreement: dict[str, list[str]],
    analyses: list[AnalysisStatus] = list(),
) -> None
```

Fields:

```python
study_dir: str
name: str
members: list[Member]
outputs: list[OutputStatus]
axis_disagreement: dict[str, list[str]]
analyses: list[AnalysisStatus] = field(default_factory=list)  # What was made from the aggregate (`growth-significance-multi`), when there.
```

A study's members, its pooled outputs and the analyses made from them, as
`friendchip study status` prints them.

#### `study.StudyStatus.not_analysed`

```python
@property
not_analysed: list[Member]
```

*No docstring.*

### `study.SIGNIFICANCE_MULTI`

```python
SIGNIFICANCE_MULTI = 'growth_significance_multi'
```

The directory, under each scope's, that `growth-significance-multi` writes.

### `study.GROWTH_MODEL`

```python
GROWTH_MODEL = 'growth_model'
```

The directory, under each scope's, that `growth-model --base-dir <study>` writes.

### `study.ANALYSIS_COMMANDS`

```python
ANALYSIS_COMMANDS: dict[str, str] = ...
```

Each analysis made from the aggregate, and the command that remakes it.

### `study.MANIFEST_ANALYSES_KEY`

```python
MANIFEST_ANALYSES_KEY = 'analyses'
```

The manifest key of what was made FROM an output of the study rather than from its members: ``{analysis: {metric: {written, table, table_sha256}}}``. Per metric, as a run of one metric leaves the other's files as they were.

### `study.table_fingerprint`

```python
def table_fingerprint(table: Path) -> str
```

The content hash `record_analysis` and `study_status` compare a table by;
empty when it is not there.

**Args:**

- `table`: The CSV an analysis of the study reads.

### `study.record_analysis`

```python
def record_analysis(
    study_dir: str | Path,
    analysis: str,
    metrics: Iterable[str],
    table: Path,
    table_sha256: str,
) -> Path
```

Record in the study manifest which table an analysis of it was made from.

**Args:**

- `study_dir`: The study directory whose ``_study_manifest.json`` is updated.
- `analysis`: The analysis' directory name under each scope.
- `metrics`: The growth-rate columns this run analysed; another's entry stays.
- `table`: The table read, inside the study directory.
- `table_sha256`: Its `table_fingerprint`, taken before it was read.

### `study.AnalysisStatus`

```python
@dataclass
class AnalysisStatus
    # constructor: __init__(
    analysis: str,
    recorded: bool,
    current: list[str] = list(),
    stale: list[str] = list(),
    unrecorded: list[str] = list(),
) -> None
```

Fields:

```python
analysis: str
recorded: bool
current: list[str] = field(default_factory=list)  # Growth-rate columns with files on disk: analysed from the table now there, from another one, and by a run no record names.
stale: list[str] = field(default_factory=list)
unrecorded: list[str] = field(default_factory=list)
```

Whether an analysis of the aggregate was made from the one on disk.

#### `study.AnalysisStatus.verdict`

```python
@property
verdict: str
```

*No docstring.*

#### `study.AnalysisStatus.command`

```python
@property
command: str
```

The `friendchip` command that remakes it from the aggregate.

### `study.study_status`

```python
def study_status(study_dir: str | Path) -> StudyStatus
```

Re-derive every member's fingerprint and compare with the manifest.

Reads the files each output depends on, so on the share it costs a few
seconds per member; that is the price of an answer that cannot be stale.

A member re-tracked since its growth tables were pooled has unchanged growth
files, but a rebuild would now leave it out (`pooled_table_refusal`), so a
recorded one counts as changed content in the aggregate and the database; so
does one whose time course is of another tracking (`current_time_files`). The
reason and its cure are logged as a warning.

**Args:**

- `study_dir`: The study directory (its registry and ``_study_manifest.json`` are read; nothing is written).

## `friendchip.update_check`

Say when a newer FriendChip release exists.

### `update_check.RELEASES_REPO`

```python
RELEASES_REPO = 'cxen/FriendChip'
```

The repository whose releases are checked.

### `update_check.LATEST_RELEASE_API`

```python
LATEST_RELEASE_API = f'https://api.github.com/repos/{RELEASES_REPO}/releases/latest'
```

The one request this module makes.

### `update_check.UPDATE_GUIDE_URL`

```python
UPDATE_GUIDE_URL = f'https://github.com/{RELEASES_REPO}/wiki/Getting-Started#updating'
```

Where "How to update" points: the wiki's Updating section.

### `update_check.UPDATE_COMMAND`

```python
UPDATE_COMMAND = 'friendchip self-update'
```

The command that updates a git install; the notice names it.

### `update_check.USER_AGENT`

```python
USER_AGENT = f'FriendChip/{__version__}'
```

The only header sent.

### `update_check.CHECK_TIMEOUT_S`

```python
CHECK_TIMEOUT_S = 2.0
```

Seconds the request may take before the check gives up, silently.

### `update_check.CACHE_TTL_S`

```python
CACHE_TTL_S = 86400
```

Seconds a recorded answer (or a failed attempt) is reused before asking again.

### `update_check.MAX_RESPONSE_BYTES`

```python
MAX_RESPONSE_BYTES = 2000000
```

The most of a response read; a larger one is not a release and is ignored.

### `update_check.MAX_HIGHLIGHTS`

```python
MAX_HIGHLIGHTS = 8
```

The most Highlights bullets a notice shows.

### `update_check.MAX_HIGHLIGHTS_CHARS`

```python
MAX_HIGHLIGHTS_CHARS = 2000
```

The most characters of Highlights a notice shows, all bullets together.

### `update_check.FALLBACK_LINES`

```python
FALLBACK_LINES = 3
```

Lines of the release body shown when it has no Highlights block.

### `update_check.OPT_OUT_ENV`

```python
OPT_OUT_ENV = 'FRIENDCHIP_NO_UPDATE_CHECK'
```

Set to ``1`` to turn the check off for this install.

### `update_check.DO_NOT_TRACK_ENV`

```python
DO_NOT_TRACK_ENV = 'DO_NOT_TRACK'
```

The cross-tool convention, honoured the same way.

### `update_check.ReleaseInfo`

```python
@dataclass(frozen=True)
class ReleaseInfo
    # constructor: __init__(
    version: str,
    url: str,
    published_at: str,
    highlights: tuple[str, ...],
) -> None
```

Fields:

```python
version: str
url: str
published_at: str
highlights: tuple[str, ...]
```

One published release, as the notice shows it.

``url`` is the release's page, built from :data:`RELEASES_REPO` and the
version, never read from the response.

#### `update_check.ReleaseInfo.changelog_url`

```python
@property
changelog_url: str
```

The whole CHANGELOG at this release's tag.

### `update_check.disabled_reason`

```python
def disabled_reason() -> str | None
```

Why the check is off here, or ``None`` when it may run.

Off under ``FRIENDCHIP_NO_UPDATE_CHECK`` or ``DO_NOT_TRACK`` set to anything
but empty, ``0``, ``false``, ``no`` or ``off``, and inside a SLURM
allocation. The one gate: nothing reads or writes the cache, starts a thread
or makes a request while it says no.

### `update_check.cache_path`

```python
def cache_path() -> Path
```

The per-user cache: ``~/.cache/friendchip/update_check.json``.

It reads ``HOME`` and nothing else, as the webapp's busy markers do, so every
shell a user opens finds the same file.

### `update_check.is_newer`

```python
def is_newer(latest: str, installed: str) -> bool
```

Whether ``latest`` is a later version than ``installed``.

A version either side cannot be read as (or ``packaging`` cannot be
imported) is never newer: the notice stays silent rather than guess.

**Args:**

- `latest`: The release's version, e.g. ``0.21.0``.
- `installed`: The running FriendChip's version.

### `update_check.parse_highlights`

```python
def parse_highlights(body: str) -> tuple[str, ...]
```

The short what's-new of a release body, as plain-text lines.

The body's ``### Highlights`` block up to the next heading, one entry per
bullet (a wrapped bullet's continuation lines joined to it). A body without
that block gives its first :data:`FALLBACK_LINES` lines of text instead; the
notice always links the full changelog beside them. At most
:data:`MAX_HIGHLIGHTS` entries and :data:`MAX_HIGHLIGHTS_CHARS` characters.

**Args:**

- `body`: The release's Markdown body, as GitHub returns it.

### `update_check.latest_release`

```python
def latest_release() -> ReleaseInfo | None
```

The latest published release, from the cache, or asked of GitHub when
the cache is older than :data:`CACHE_TTL_S`.

A kept answer older than this install and not given to it is asked again
within the day (`_outdated`); the same answer given again adds this install
to the ones it was given to. A failed request keeps the release the
cache already held, for every install it still holds for, and records the
attempt, so it is not repeated within the day. ``None`` while the check is
off (:func:`disabled_reason`) or when no release is known. Never raises.

### `update_check.latest_release_waiting`

```python
def latest_release_waiting(wait_s: float = CHECK_TIMEOUT_S) -> ReleaseInfo | None
```

:func:`latest_release`, waited on for at most ``wait_s`` seconds.

For a command whose user asked (``friendchip --version``): the request runs
in a daemon thread, so a name lookup that hangs past the request's own
timeout still costs no more than ``wait_s``; past it, the cache's answer.

**Args:**

- `wait_s`: The most seconds to wait for a fresh answer.

### `update_check.notice_line`

```python
def notice_line(release: ReleaseInfo) -> str
```

The one line a command prints when ``release`` is newer than this install.

**Args:**

- `release`: The newer release (:func:`available_update`).

### `update_check.start_background_check`

```python
def start_background_check() -> threading.Thread | None
```

Refresh the cache from a daemon thread, so nothing waits for it.

Returns the thread, or ``None`` when the check is off or one is already
running.

### `update_check.available_update`

```python
def available_update() -> ReleaseInfo | None
```

The cached release when it is newer than the installed FriendChip.

Reads the cache only; ``None`` while the check is off, when nothing is
cached, or when the installed version is as new.

### `update_check.dismiss`

```python
def dismiss(version: str) -> bool
```

Hide the notice for ``version``; a later release shows it again.

Stored in the same per-user cache. Returns whether it was recorded: never
while the check is off, nor for a string that is not a version.

**Args:**

- `version`: The release version the user dismissed, e.g. ``0.21.0``.

### `update_check.notice_payload`

```python
def notice_payload() -> dict[str, Any]
```

What the webapp's update notice reads (``GET /api/update``).

``enabled`` (false while :func:`disabled_reason` says no, then nothing else
is filled in), ``installed``, ``checking`` (a background check is still
running, so ask again shortly), ``dismissed`` (the user hid this version) and
``update``: ``None``, or the newer release's ``version``, ``published_at``,
``highlights``, ``changelog_url``, ``release_url`` and ``guide_url``.
