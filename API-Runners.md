# API: Runners

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.runners.accessory_masks`](#friendchiprunnersaccessory_masks)
- [`friendchip.runners.bio2tiff`](#friendchiprunnersbio2tiff)
- [`friendchip.runners.data_quality`](#friendchiprunnersdata_quality)
- [`friendchip.runners.denoising`](#friendchiprunnersdenoising)
- [`friendchip.runners.growth_aggregate`](#friendchiprunnersgrowth_aggregate)
- [`friendchip.runners.growth_analysis`](#friendchiprunnersgrowth_analysis)
- [`friendchip.runners.growth_database`](#friendchiprunnersgrowth_database)
- [`friendchip.runners.growth_depth_analysis`](#friendchiprunnersgrowth_depth_analysis)
- [`friendchip.runners.growth_model`](#friendchiprunnersgrowth_model)
- [`friendchip.runners.growth_movies`](#friendchiprunnersgrowth_movies)
- [`friendchip.runners.growth_of`](#friendchiprunnersgrowth_of)
- [`friendchip.runners.growth_radius_analysis`](#friendchiprunnersgrowth_radius_analysis)
- [`friendchip.runners.growth_radius_movies`](#friendchiprunnersgrowth_radius_movies)
- [`friendchip.runners.growth_significance`](#friendchiprunnersgrowth_significance)
- [`friendchip.runners.growth_significance_multi`](#friendchiprunnersgrowth_significance_multi)
- [`friendchip.runners.growth_time_analysis`](#friendchiprunnersgrowth_time_analysis)
- [`friendchip.runners.interaction_model`](#friendchiprunnersinteraction_model)
- [`friendchip.runners.lineage`](#friendchiprunnerslineage)
- [`friendchip.runners.lineage_selection`](#friendchiprunnerslineage_selection)
- [`friendchip.runners.movies`](#friendchiprunnersmovies)
- [`friendchip.runners.optical_flow`](#friendchiprunnersoptical_flow)
- [`friendchip.runners.proximity`](#friendchiprunnersproximity)
- [`friendchip.runners.segmentation`](#friendchiprunnerssegmentation)
- [`friendchip.runners.single_cell_analysis`](#friendchiprunnerssingle_cell_analysis)
- [`friendchip.runners.single_track_movie`](#friendchiprunnerssingle_track_movie)
- [`friendchip.runners.tracking`](#friendchiprunnerstracking)

## `friendchip.runners.accessory_masks`

### `runners.accessory_masks.ACCESSORY_MANIFEST_NAME`

```python
ACCESSORY_MANIFEST_NAME = '_accessory_masks_job.json'
```

### `runners.accessory_masks.INPUTS_SCOPE`

```python
INPUTS_SCOPE = 'masks+outlines'
```

### `runners.accessory_masks.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Generate binary and shadow accessory masks from segmentation _cp_masks.tif files.

Reads positions and channels from config. For each mask file, writes:
  &lt;stem>_binary.tif — binary (0/255) from cellpose label mask
  &lt;stem>_shadow.tif — binary minus cellpose outlines (only when outline file exists)

Outputs are written alongside the input mask files inside Segmentation_masks/.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position and channel selections and each position's frame range are read.
- `test`: Test mode (`--test`): only the highest-numbered position, and only the first mask of each channel directory there, whatever the frame range. The masks are still written in place beside segmentation's (this stage's output contract, the one exception to writing under `Verifications/`), and no `_accessory_masks_job.json` is written, so the full run's record stays.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.accessory_masks.verify_accessory_masks_outputs`

```python
def verify_accessory_masks_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check that expected binary mask files exist alongside each input mask.

Existence alone would get strictly MORE permissive with time: nothing here
clears a previous run's binary/shadow masks, so last week's outputs answer
this week's verifier — including after the masks they were derived from were
re-segmented, which is the one staleness that matters for a stage whose
output is fully determined by its input. So each output directory also
carries this run's own record (`_accessory_masks_job.json`, deliberately NOT
`segmentation`'s `_job.json` in the same directory) and it is checked against
what is on disk plus a fingerprint of the masks it was built from ([INV-21]).
A directory with no record predates it and is not reported — an absent
manifest is not a contradiction.

[INV-11] Shares ``run``'s scope via ``_resolve_jobs`` — same positions
(with the same test-mode reduction) and per-position ``frame_range`` — so it cannot drift and flag a successful run as ``ok=False``
with spurious missing files (the result is embedded in
``StageResult.details["verification"]`` and surfaced by the CLI/webapp verify
buttons).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory` and the position, channel and frame-range selections are read.
- `test`: Check what a `test=True` run writes (the highest-numbered position, the first mask of each channel) instead of the full run's outputs, and compare no record, since a test run writes none; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.bio2tiff`

### `runners.bio2tiff.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Each frame already exported under the same transform and source is reused; `preview_resume` counts it for `friendchip plan`.

### `runners.bio2tiff.PREVIEW_IS_EXPENSIVE`

```python
PREVIEW_IS_EXPENSIVE = True
```

The count has to open each raw file's header for its scenes, channels and frame counts — over the share, a data read rather than a directory walk.

### `runners.bio2tiff.PREVIEW_COST`

```python
PREVIEW_COST = ...
```

### `runners.bio2tiff.ProcessingGroup`

```python
@dataclass(frozen=True)
class ProcessingGroup
    # constructor: __init__(
    group_id: str,
    positions: tuple[int, ...],
    start_frame: int,
    end_frame: int,
) -> None
```

Fields:

```python
group_id: str
positions: tuple[int, ...]
start_frame: int
end_frame: int
```

*No docstring.*

### `runners.bio2tiff.DetectedPositionGroup`

```python
@dataclass(frozen=True)
class DetectedPositionGroup
    # constructor: __init__(
    group_id: str,
    positions: tuple[int, ...],
    frame_count: int,
    first_frame: int = 1,
) -> None
```

Fields:

```python
group_id: str
positions: tuple[int, ...]
frame_count: int
first_frame: int = 1  # Later than 1 only for imported TIFFs numbered from later on.
```

*No docstring.*

### `runners.bio2tiff.Bio2TiffInspection`

```python
@dataclass(frozen=True)
class Bio2TiffInspection
    # constructor: __init__(
    reference_file: Path,
    scene_count: int,
    frame_count: int,
    channels: tuple[str, ...],
    scene_names: tuple[str, ...],
    position_groups: tuple[DetectedPositionGroup, ...],
    warnings: tuple[str, ...] = (),
    raw_channels: tuple[str, ...] = (),
    naming_notes: tuple[str, ...] = (),
    unnamed_raw_channels: tuple[str, ...] = (),
    naming_warnings: tuple[str, ...] = (),
) -> None
```

Fields:

```python
reference_file: Path
scene_count: int
frame_count: int
channels: tuple[str, ...]
scene_names: tuple[str, ...]
position_groups: tuple[DetectedPositionGroup, ...]
warnings: tuple[str, ...] = ()
raw_channels: tuple[str, ...] = ()  # The file's own channel names, in order (the webapp's naming table needs them), and how each was named.
naming_notes: tuple[str, ...] = ()
unnamed_raw_channels: tuple[str, ...] = ()  # The raw channels nobody named, so not offered for selection.
naming_warnings: tuple[str, ...] = ()
```

*No docstring.*

### `runners.bio2tiff.detect_position_groups_from_scene_names`

```python
def detect_position_groups_from_scene_names(
    scene_names: Iterable[str],
    *,
    fallback_group_id: str,
) -> tuple[tuple[str, tuple[int, ...]], ...]
```

*No docstring.*

### `runners.bio2tiff.build_processing_groups`

```python
def build_processing_groups(
    config: Mapping[str, Any],
    *,
    scene_count: int | None = None,
    test: bool = False,
) -> list[ProcessingGroup]
```

Resolve config position/frame selections into concrete work units.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `positions.mark_and_find_groups_selection` (each group's `position_range` and `frame_range`; required) and `positions.mark_and_find_groups_detected` (each group's detected position numbers) are read.
- `scene_count`: The number of scenes (positions) in the raw file; a selected position outside `1..scene_count` is dropped. `None` keeps every selected position.
- `test`: Test mode: keep only the first group's first position and the first frame of its range.

### `runners.bio2tiff.PLANE_BLANK`

```python
PLANE_BLANK = 'blank'
```

### `runners.bio2tiff.PLANE_REPEATED`

```python
PLANE_REPEATED = 'repeated'
```

### `runners.bio2tiff.plane_refusal_message`

```python
def plane_refusal_message(refusal: Mapping[str, Any]) -> str
```

The one wording of a refused position, for the run's failure line and for
``friendchip verify bio2tiff`` (both read the same `refused_positions` entry).

**Args:**

- `refusal`: One `refused_positions` entry of the export record: ``file``, ``position``, ``frame_range``, ``last_frame`` (the range's end clamped to the frames the file holds) and ``planes`` (channel -> defect kind -> frame runs).

### `runners.bio2tiff.NOT_ACQUIRED_PLANES_KEY`

```python
NOT_ACQUIRED_PLANES_KEY = 'not_acquired_planes'
```

The stage-details key listing the not-acquired frames per position x channel; the record entry's key is `NOT_ACQUIRED_KEY`, read back by `not_acquired_frames` (the mixed-cadence export).

### `runners.bio2tiff.not_acquired_message`

```python
def not_acquired_message(summary: Mapping[str, Any]) -> str
```

The one wording of a channel's not-acquired slots (`_not_acquired_summary`).

**Args:**

- `summary`: One `_not_acquired_summary` entry: ``file``, ``position``, ``channel``, ``frames`` (runs), ``acquired``, ``of`` and ``every``.

### `runners.bio2tiff.inspect_bio2tiff_reference`

```python
def inspect_bio2tiff_reference(
    microscopy_path: str | Path,
    *,
    image_factory: ImageFactory | None = None,
    naming: NamingInputs | None = None,
) -> Bio2TiffInspection
```

*No docstring.*

### `runners.bio2tiff.bio2tiff_config_patch_from_inspection`

```python
def bio2tiff_config_patch_from_inspection(
    inspection: Bio2TiffInspection,
) -> dict[str, Any]
```

*No docstring.*

### `runners.bio2tiff.discover_bio2tiff_inputs`

```python
def discover_bio2tiff_inputs(
    config: Mapping[str, Any],
    *,
    files: Iterable[Path] | None = None,
    image_factory: ImageFactory | None = None,
) -> dict[str, Any]
```

*No docstring.*

### `runners.bio2tiff.verify_expected_outputs`

```python
def verify_expected_outputs(expected_outputs: Iterable[Path]) -> dict[str, Any]
```

Verify expected TIFF outputs exist and are non-empty.

**Args:**

- `expected_outputs`: The TIFF paths the export planned to write; each must exist and be non-empty.

### `runners.bio2tiff.EXPORT_RECORD_NAME`

```python
EXPORT_RECORD_NAME = '_bio2tiff_export.json'
```

### `runners.bio2tiff.REFUSED_POSITIONS_KEY`

```python
REFUSED_POSITIONS_KEY = 'refused_positions'
```

The export record's list of positions refused for planes that are not acquisitions; absent when none is.

### `runners.bio2tiff.write_export_record`

```python
def write_export_record(
    output_root: Path,
    expected: Iterable[Path],
    *,
    params: Mapping[str, Any] | None = None,
    sources: Mapping[str, Mapping[str, Any]] | None = None,
    refused: Sequence[Mapping[str, Any]] = (),
    not_acquired: Iterable[Path] = (),
) -> Path | None
```

Record what this export EXPECTED to write, beside the TIFFs it wrote.

[INV-21]: the record is co-located, so deleting the tree deletes it too, and
``friendchip verify bio2tiff`` can ask the one question a directory listing
cannot — *which* channels and *which* frames were meant to be here. Existing
entries for directories this run did not touch are KEPT: a re-export of two
positions must not make the other twenty invisible to verification. An entry
this run SUPERSEDES — same directory and `_export_family`, another frame range,
whose TIFFs `_remove_stale_bio2tiff_files` has just deleted — goes.

``params`` (`_export_params`) and ``sources`` (source stem -> `_source_identity`)
stamp each entry this run wrote, which is what the next run's reuse is checked
against (`_invalidate_changed_entries`); an entry written without them is the
legacy, presence-only kind.

**Args:**

- `output_root`: The TIFF root the export wrote into (`Tiff/`, or `Tiff/Verifications/` for a test export); the record is written there as `_bio2tiff_export.json`.
- `expected`: The TIFF paths this export planned to write, folded into one entry per directory.
- `params`: The export parameters to stamp on each entry this run wrote (`_export_params`); `None` writes entries without them (the presence-only kind).
- `sources`: Source file stem -> its identity (`_source_identity`), stamped on each entry whose source is named; `None` or empty stamps none.
- `refused`: The positions this run refused for planes that are not acquisitions, one ``{source, file, position, frame_range, planes}`` each. Recorded under ``refused_positions``, keyed by (source stem, position): a refused position's earlier file entries go (its TIFFs were deleted), an earlier refusal goes once the position exports cleanly, and one this run did not touch is kept. The key is written only when it holds something, so a clean export's record is unchanged.
- `not_acquired`: The TIFF paths this export did NOT write because the plane was a repeat of the previous one, a slot the microscope did not acquire. Folded like ``expected`` and recorded on the matching entry as ``not_acquired`` runs (an entry with no acquired frame gets empty ``frames``); absent on an entry that has none.

### `runners.bio2tiff.read_export_record`

```python
def read_export_record(output_root: Path) -> dict[str, Any] | None
```

The co-located export record, or ``None`` when there is none to read.

An ABSENT record is deliberately not a finding: every tree exported before
this stage recorded one has none, and failing those would be a reporting
regression rather than a discovery.

**Args:**

- `output_root`: The TIFF root to read `_bio2tiff_export.json` from (`Tiff/`).

### `runners.bio2tiff.verify_bio2tiff_outputs`

```python
def verify_bio2tiff_outputs(config: Mapping[str, Any]) -> dict[str, Any]
```

Verify the configured positions' TIFFs are present, non-empty and readable.

Called by ``friendchip verify bio2tiff``.  [INV-11]: the expected set comes
from the export's own co-located record (``_bio2tiff_export.json``), which is
the only thing that knows which channels and which FRAMES this export was
for — a directory listing does not, so requiring "at least one .tif under
each selected position" passed a tree holding Phase frame 1 when the config
selected Phase+mCherry frames 1-3, and failed on an unrelated corrupt TIFF in
a channel nobody selected. The record is filtered to ``positions.selected``,
so verification is still scoped to what a re-run would produce.

Without a record — every tree exported before the stage wrote one — it falls
back to the previous discovery scan, which can only answer the weaker
question. That is stated in the result (``expected_from``) rather than
silently passing for a different reason than the caller thinks.

Either way each file must be non-empty and readable (``PIL Image.verify``
catches truncated/corrupt files that silently propagate to segmentation), and
``Verifications/`` test output is always excluded.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, `paths.tiff_directory` (default `Tiff`) and `positions.selected` are read. The channel selection is not: every channel the export record holds for a position (without a record, every TIFF under it) is checked.

### `runners.bio2tiff.run_bio2tiff_export`

```python
def run_bio2tiff_export(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    files: Iterable[Path] | None = None,
    image_factory: ImageFactory | None = None,
    write_image: ImageWriter | None = None,
    verify_outputs: bool = True,
    progress_callback: ProgressCallback | None = None,
    frame_timestamps: Callable[[Path], Mapping[str, Any]] | None = None,
) -> StageResult
```

Run the native non-interactive microscopy container to TIFF export.

``frame_timestamps`` is the acquisition-time reader behind
``Tiff/_frame_times.json`` (default :func:`friendchip.inspect.read_frame_timestamps`);
injectable so a test with a fake image factory need not fake a raw file.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`): the source and image directories, the position groups, channel selection and names, export settings and `--force`. A channel the sample sheet newly names is selected through the stage's config patch.
- `test`: Test mode (`--test`): only the first raw file, and in it only the first group's first position and the first frame of its range; writes under `<Tiff root>/Verifications/` instead of the real tree, and proposes no config patch.
- `files`: The raw `.lif` / `.nd2` files to export; `None` lists the image directory.
- `image_factory`: Opens one raw file as an image object (default `bioio.BioImage`); injectable for tests.
- `write_image`: Writes one frame array to a path (default an atomic TIFF write); injectable for tests.
- `verify_outputs`: When true (the default), check every planned TIFF exists and is non-empty after the export; when false, report the expected count with none verified.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.
- `frame_timestamps`: Reads one raw file's per-frame acquisition times for `Tiff/_frame_times.json`; `None` uses `friendchip.inspect.read_frame_timestamps`.

### `runners.bio2tiff.preview_resume`

```python
def preview_resume(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    files: Iterable[Path] | None = None,
    image_factory: ImageFactory | None = None,
) -> ResumePreview
```

What a re-run would reuse, per position × channel.

Asks the run's own questions: the same files, groups, channel selection and
output names, each record entry judged by `_changed_entries` (on a copy, so
nothing is written) and each frame by `_frame_is_reusable`. A pair is
*skip* when every frame would be reused, *redo* when any would be exported.
A file or position it cannot read (or whose channels the run would refuse)
is *unknown*, with the reason. Opening each raw header is why this preview
is gated behind ``--count-all`` (`PREVIEW_IS_EXPENSIVE`).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`), read exactly as `run_bio2tiff_export` reads it, except that a channel the sheet newly names is not added to the selection.
- `test`: Preview the test-mode run (the first raw file, its first group's first position and first frame, under `<Tiff root>/Verifications/`) instead of the full one.
- `files`: The raw files to preview; `None` lists the image directory, as the run does.
- `image_factory`: Opens one raw file as an image object (default `bioio.BioImage`); injectable for tests.

### `runners.bio2tiff.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Export the raw `.lif` / `.nd2` timelapses to `Tiff/PosNN/<Channel>/` ([INV-04]).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the raw-file location, the position and channel selections, the frame ranges, the channel names and the export settings are read.
- `test`: Test mode (`--test`): only the first raw file, the first position of its first group and that group's first frame; reads the raw file and writes under the TIFF root's `Verifications/` (`Tiff/Verifications/`) instead of the TIFF root, and proposes no config patch.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

## `friendchip.runners.data_quality`

Ground-truth data-quality QC runner.

### `runners.data_quality.DATA_QUALITY_DIR_NAME`

```python
DATA_QUALITY_DIR_NAME = 'data_quality'
```

### `runners.data_quality.SELECTED_POSITIONS_DIR_NAME`

```python
SELECTED_POSITIONS_DIR_NAME = 'data_quality_selected_positions'
```

Where a run ``--positions`` narrowed writes its whole tree, verdict, tables, montage and ``_jobs/`` records alike, beside ``data_quality/``: the experiment-wide tree, whose verdict the study readers trust, stays as the last experiment run left it.

### `runners.data_quality.MONTAGE_DIR_NAME`

```python
MONTAGE_DIR_NAME = 'data_quality_montage'
```

### `runners.data_quality.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``. Declared, not inferred by symbol grep — that mis-classified ``tracking`` and ``data_quality``. Kept honest by a rule in the maintainers' test suite.

### `runners.data_quality.CROP_WALL_MIN_UM`

```python
CROP_WALL_MIN_UM = 5.0
```

A crop holding two chambers: a band of columns no cell covers on any frame of any channel, at least this wide, between two stretches that cells do cover, each at least `CROP_CHAMBER_MIN_UM` wide. A PDMS wall holds no cells, so over a whole movie it is the one interior band that stays empty. Measured on a reporter experiment, 2026-11-27: the three crops spanning two chambers showed bands of 20-28 um; the seven single-chamber crops none over 0.3 um.

### `runners.data_quality.CROP_CHAMBER_MIN_UM`

```python
CROP_CHAMBER_MIN_UM = 5.0
```

The narrowest occupied stretch on either side of a band `CROP_WALL_MIN_UM` counts; a few cells caught in the medium channel beside a chamber do not.

### `runners.data_quality.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many QC jobs a re-run would SKIP, and how many it would redo.

Read by ``friendchip plan``. Jobs come from the shared ``_jobs_by_split``
([INV-11]) and the verdict from the same ``item_is_complete`` call the
worker makes. Test mode has no record by design; reported as a note. Costly: two
directory listings per job, serialised on the driver, hence ``plan --no-count``.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the same settings `run` reads, so the jobs and resume fingerprints are the run's own.
- `test`: Preview a `test=True` run instead; it keeps no resume record, so the preview only returns a note saying it never resumes.

### `runners.data_quality.MONTAGE_GROWTH_SLIDING_WINDOW`

```python
MONTAGE_GROWTH_SLIDING_WINDOW = 'sliding_window'
```

### `runners.data_quality.MONTAGE_GROWTH_LN_AREA_PROXY`

```python
MONTAGE_GROWTH_LN_AREA_PROXY = 'ln_area_proxy'
```

### `runners.data_quality.PopulationChannels`

```python
class PopulationChannels(NamedTuple)
```

Fields:

```python
phase: str
target: str | None
source: str | None
```

The channel names the L1c rows carry for the identity record's three counts
(``phase`` / ``gfp`` / ``mcherry`` — the record's role keys, never names). The
target's directory holds the record. A role with no channel is None.

### `runners.data_quality.NO_RESULT_REASON`

```python
NO_RESULT_REASON = ...
```

Why a verdict written by a run that QC'd nothing reads false.

### `runners.data_quality.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Validate the basic per-cell columns against masks/images + self-consistency.

Split-aware: each timelapse split is QC'd separately into its own subfolder
(``data_quality/<split>/``), flat for an unsplit experiment. An aggregate verdict
over every split is also written at the base so ``growth_database`` + verify keep
one top-level ``data_quality_verdict.json``; with no split declared, a channel
root's tree beside named split folders is the ``root`` split of that aggregate,
its own verdict kept under ``root_verdict``. While
`splits.split_ranges` declares splits, a tracking folder of a split it does
not declare (a renamed split) and the unsplit root (from before splits were
added) are named in the message and `details["stale_split_folders"]`, not
checked. A run `--positions` narrowed to other positions than the
config file selects writes its whole tree, verdict included, to
`whole_chamber/data_quality_selected_positions/` and leaves the experiment-wide
`data_quality/` tree and its verdict as they were.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); reads the source directory, the selected positions (`positions.selected`, which `--positions` sets; empty means every tracked position), the `data_quality` section, the selected channels, the pixel size and, from `growth_analysis`, the frame interval, `min_image_number` and the declared position exclusions.
- `test`: Test mode (`--test`): only the first `_TEST_MAX_POSITIONS` tracked positions of the selection (instead of the `data_quality.qc_positions` sample drawn from it), with the L2 parity layers that read `tracking_strack.h5` and the source TIFFs skipped and no resume record kept; writes under `Growth_rates_analysis/Verifications/whole_chamber/data_quality/` instead of the real tree.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.data_quality.crop_wall_gaps`

```python
def crop_wall_gaps(
    min_cols: Any,
    max_cols: Any,
    pixel_size_um: float,
) -> list[dict[str, float]]
```

The empty bands between occupied stretches of a crop's columns, in µm.

The columns any cell's bounding box covers (``[min, max)``, every cell-frame
given) are occupied; a run of unoccupied columns with an occupied stretch on
each side is a band, and stretches split by a band narrower than
`CROP_WALL_MIN_UM` count as one. Returned: each band at least `CROP_WALL_MIN_UM` wide
whose two neighbouring stretches are each at least `CROP_CHAMBER_MIN_UM`
wide, as ``{"from_um", "to_um", "width_um"}`` from the crop's left edge. An
empty list for a crop that holds one chamber.

**Args:**

- `min_cols`: Each cell-frame's bounding-box first column (array-like, pixels).
- `max_cols`: Each cell-frame's bounding-box end column, exclusive (array-like, as long as *min_cols*).
- `pixel_size_um`: The image's µm per pixel, positive.

### `runners.data_quality.verify_data_quality_outputs`

```python
def verify_data_quality_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    jobs_by_split: Mapping[str, list[tuple[int, str, Path]]] | None = None,
) -> dict[str, Any]
```

Check the verdict and the per-job summaries cover every job.

[INV-11] The verifier resolves the exact same jobs ``run`` produced (via the
shared ``_resolve_jobs``) and confirms the invariants summary carries a row per
(pos, channel). Out of test mode the parity summary must carry one too: every
job that reaches a result records an L2a coverage row, evaluated or not, so a missing row means the file is not this run's. Test mode
skips L2a and writes no parity summary, so it is not required there. Each split's own verdict must be on disk, and a split whose
verdict says no job reached a result fails: its summaries are then a previous
run's, since a failed run never wipes them. The montage / flags /
L2b are best-effort and not verified. A config `--positions` narrowed is
checked in the side tree its run wrote (`_dq_base_out`).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Check what a `test=True` run writes (the first `_TEST_MAX_POSITIONS` tracked positions of the selection, under `Growth_rates_analysis/Verifications/whole_chamber/data_quality/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).
- `jobs_by_split`: The jobs `run` resolved for each split, which it passes when it checks its own outputs so they are not resolved again; `None` resolves them here, through the same door.

## `friendchip.runners.denoising`

### `runners.denoising.config_refusal`

```python
def config_refusal(config: Mapping[str, Any]) -> str | None
```

Why the stage would refuse this config's parameters, or ``None``.

Read by `verify_denoising_outputs` and by ``friendchip plan``, so both refuse
the value `run` refuses. ``None`` with no channel to denoise
too: the run then skips before it looks at a parameter.

**Args:**

- `config`: The experiment config; only the ``denoising`` section is read.

### `runners.denoising.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Denoise TIFF images, applying crop/stabilisation from sidecar JSON.

Reads positions from config["positions"]["selected"] and channels from
config["channels"]["selected"]. Denoising method and parameters come from
config["denoising"]. Crop ROI and per-frame stabilisation shifts are read
from the sidecar JSON files in ``Tiff/PosNN/meta/`` (crop/stab is applied on
the fly) — no intermediate image stacks are written.

Output: Denoised_images/&lt;method>_&lt;params>/PosNN/&lt;Channel>/ (the method and every
one of its parameters, e.g. ``wavelet_strength_5_wavelet_mode_hard``)

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the TIFF root, the position and channel selections, each position's frame range, the `denoising` section and the crop/stab rectangles are read.
- `test`: Test mode (`--test`): only the highest-numbered position and the first 3 frames of each channel there, whatever the frame range; writes under `Denoised_images/<method>_<params>/Verifications/PosNN/<Channel>/` instead of the real tree.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.denoising.verify_denoising_outputs`

```python
def verify_denoising_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check the denoised TIFFs exist, are non-empty, and are THIS run's.

Existence is derived from the current SOURCE frames, which a previous run's
output satisfies exactly as well — and the denoising METHOD is part of the
output path while its parameters are not, so images produced with a different
wavelet level or TV weight sit at the very same paths. Each channel's
`_job.json` ([INV-21]) carries that parameter fingerprint, so it is the only
thing here that can tell the two apart. A channel with no manifest predates
the record and is not reported.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the same keys `run` reads.
- `test`: Check what a `test=True` run writes (the highest-numbered position, 3 frames per channel, under `Denoised_images/<method>_<params>/Verifications/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

**Raises:**

- `ConfigRefusedError`: (a ValueError) a parameter `run` refuses, named (`config_refusal`): the folder it names says nothing of this config.

## `friendchip.runners.growth_aggregate`

Cross-experiment growth-data aggregation.

### `runners.growth_aggregate.OUTPUT_FILENAME`

```python
OUTPUT_FILENAME = 'unified_growth_data.csv'
```

### `runners.growth_aggregate.TIME_OUTPUT_FILENAME`

```python
TIME_OUTPUT_FILENAME = 'unified_growth_time.parquet'
```

The whole chamber's growth time course, beside OUTPUT_FILENAME. Parquet: one row per position x frame x metric is ~50k rows per member.

### `runners.growth_aggregate.INTERFACE_OUTPUT_FILENAME`

```python
INTERFACE_OUTPUT_FILENAME = 'unified_interface_growth_data.csv'
```

The interface-restricted aggregate that used to sit beside the main one. Retired: the interface scopes' rows are in OUTPUT_FILENAME under SCOPE_COLUMN. Named only so an old copy is removed.

### `runners.growth_aggregate.SCOPE_COLUMN`

```python
SCOPE_COLUMN = _SCOPE_COLUMN
```

Which analysis scope a row describes (`whole_chamber`, `interface_<R>um`); owned by io.scopes, where `frames_by_scope` splits a table back apart.

### `runners.growth_aggregate.aggregate`

```python
def aggregate(
    base_dir: Path | None = None,
    output_path: Path | None = None,
    progress_callback: ProgressCallback | None = None,
    *,
    roots: list[str] | None = None,
    registry: Path | None = None,
    study_dir: Path | None = None,
) -> dict[str, Any]
```

Stack every member's growth tables into one cross-experiment CSV.

One row set per (member, scope), tagged with the member's identity, axis and
quality verdict. A member's rows of a split its config no longer declares
are left out and named (`undeclared_split_rows`); every other split is
kept for the members that have it, and a split some members lack is named
with its member count. Returns the counts and lists the CLI reports.

**Args:**

- `base_dir`: A pair folder whose child directories are the experiments (`<base_dir>/*/`); the output defaults into it, and, when neither `roots` nor `study_dir` is given, its name becomes every row's pair (with `study_dir` the study's name is used, otherwise each member's own pair). `None` when the members come only from `roots` or `study_dir`.
- `output_path`: Where to write the CSV. `None` puts `unified_growth_data.csv` in `base_dir`, else beside the study registry; with neither (only `roots`), it is required.
- `progress_callback`: Called with each progress message (one string); `None` sends them to the log at INFO instead.
- `roots`: Experiment directories or globs (`~` expanded, `**` allowed), added to whatever `base_dir` and `study_dir` contribute; `None` adds none.
- `registry`: A file listing more roots (a JSON array of paths, or one path per line with `#` comments); `None` for none.
- `study_dir`: A study directory holding `friendchip_study.json`: its include globs join the roots, its exclusions are dropped, the output defaults beside it, its name becomes every row's pair, and `_study_manifest.json` is written there. `None` for no study.

## `friendchip.runners.growth_analysis`

Growth rate analysis runner.

### `runners.growth_analysis.METADATA_FILENAME`

```python
METADATA_FILENAME = 'Metadata.txt'
```

### `runners.growth_analysis.CM_TABLE_FILENAME`

```python
CM_TABLE_FILENAME = 'cm_concentrations.csv'
```

### `runners.growth_analysis.MIN_IMAGE_NUMBER`

```python
MIN_IMAGE_NUMBER = 5
```

### `runners.growth_analysis.MIN_IMAGE_NUMBER_FLOOR`

```python
MIN_IMAGE_NUMBER_FLOOR = 2
```

The shortest window the fit accepts: a configured ``min_image_number`` below this is raised to it (a slope needs two points).

### `runners.growth_analysis.WINDOW_RATE_DECIMALS`

```python
WINDOW_RATE_DECIMALS = 2
```

A window's rate, and a track's median rate, are stored rounded to this many decimals (0.01 h^-1), as the reference implementation does.

### `runners.growth_analysis.R_SQUARED_DECIMALS`

```python
R_SQUARED_DECIMALS = 4
```

A window's R² is stored rounded to this many decimals.

### `runners.growth_analysis.PIXEL_SIZE_UM`

```python
PIXEL_SIZE_UM = DEFAULT_PIXEL_SIZE_UM
```

### `runners.growth_analysis.TIME_BETWEEN_IMAGES_MIN`

```python
TIME_BETWEEN_IMAGES_MIN = DEFAULT_TIME_BETWEEN_IMAGES_MIN
```

### `runners.growth_analysis.MAX_STEP_GROWTH_RATE_PER_HOUR`

```python
MAX_STEP_GROWTH_RATE_PER_HOUR = DEFAULT_MAX_STEP_GROWTH_RATE_PER_HOUR
```

### `runners.growth_analysis.GATE_RECORD_SUFFIX`

```python
GATE_RECORD_SUFFIX = '_jump_gate.json'
```

### `runners.growth_analysis.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``. Only the window fits, and only with ``growth_analysis.calculate_growth`` off: a table whose fit record matches is reused. The tables and figures under ``Growth_rates_analysis/`` are always rebuilt. Kept honest by a rule in the maintainers' test suite.

### `runners.growth_analysis.FIT_RECORD_NAME`

```python
FIT_RECORD_NAME = '_growth_fit_job.json'
```

The window fit's own record, beside the table it vouches for ([INV-21]). The lineage directory is shared: `lineage` keeps its ``_job.json`` there and `proximity` its own record, so this one has its own name and is read with ``owns_dir=False``.

### `runners.growth_analysis.FIT_SCHEMA`

```python
FIT_SCHEMA = 1
```

Bump when the fit itself changes what it writes for the same settings, so a table fitted by the older code is refitted rather than reused.

### `runners.growth_analysis.SHARED_DISTURBANCE_RECORD_KEY`

```python
SHARED_DISTURBANCE_RECORD_KEY = 'shared_disturbance_record'
```

``growth_scopes.json``'s key naming the record of the shared disturbances the run labelled its windows by.

### `runners.growth_analysis.FIT_TABLE_FINGERPRINT_KEY`

```python
FIT_TABLE_FINGERPRINT_KEY = 'table_fingerprint'
```

The record's fingerprint of the table it describes: a table changed on disk after the fit (rewritten, replaced, hand-edited) is not the one the record vouches for.

### `runners.growth_analysis.REFIT_ALWAYS_REASON`

```python
REFIT_ALWAYS_REASON = 'growth_analysis.calculate_growth is on: refitting every table'
```

Why a table is refitted when `calculate_growth` is on: not a staleness verdict.

### `runners.growth_analysis.FRAME_TIMES_PREVIEW_COST`

```python
FRAME_TIMES_PREVIEW_COST = ...
```

Why `friendchip plan` leaves the count to ``--count-all`` on an experiment with no frame-times record: the fit key holds the frame times, and building them opens every raw file, the read the export's count is gated on.

### `runners.growth_analysis.DISTURBANCES_PREVIEW_COST`

```python
DISTURBANCES_PREVIEW_COST = ...
```

... and the same for the shared disturbances, in the fit's key too.

### `runners.growth_analysis.SPLIT_PROVENANCE_NAME`

```python
SPLIT_PROVENANCE_NAME = 'split_provenance.json'
```

### `runners.growth_analysis.PRODUCTION_LINEAGE_POINTER`

```python
PRODUCTION_LINEAGE_POINTER = '_production_lineage.txt'
```

Written into a test-mode scratch lineage dir: the PRODUCTION lineage dir it was staged from, so the (large, read-only) tracking HDF5 is read in place.

### `runners.growth_analysis.WINDOW_RATE_COLUMN`

```python
WINDOW_RATE_COLUMN = 'growth_rate_sliding_window'
```

The per-window rate column of ``_updated.csv`` — a data format read by the warehouse, the notebooks and the downstream runners; never rename it.

### `runners.growth_analysis.TRACK_RATE_COLUMN`

```python
TRACK_RATE_COLUMN = 'growth_rate_perHour'
```

The per-track median columns (non-negative tracks; negative tracks in the `_neg` column, whether or not a non-negative track exists) and the per-window fit-quality columns of ``_updated.csv``.

### `runners.growth_analysis.NEGATIVE_TRACK_RATE_COLUMN`

```python
NEGATIVE_TRACK_RATE_COLUMN = 'growth_rate_perHour_neg'
```

### `runners.growth_analysis.WINDOW_FIT_COLUMNS`

```python
WINDOW_FIT_COLUMNS = ('rmse', 'r_squared')
```

### `runners.growth_analysis.read_window_rates`

```python
def read_window_rates(
    table_csv: str,
    *,
    stats: dict | None = None,
    presence_min_cells: int = MIN_CORROBORATED_CELLS,
) -> tuple
```

Read an ``_updated.csv`` back into per-window rate maps.

Returns ``(positive, bad, negative, positive table, mean, counts)``:
``positive`` / ``negative`` are ``{frame: {trackID: rate}}`` over the windows
with rate ≥ 0 / &lt; 0, built in FILE order (the downstream means read them in
that order); ``bad`` marks every row without a window rate; ``counts`` is
``{trackID: rows}``; ``mean`` is the positive-only window mean — NaN with no
window at all, 0.0 when every window is negative (an arrested colony).

``stats`` (optional) receives the whole-channel statistics ``growth_data.csv``
reports: cells per frame, the presence window, per-frame area and the
area-weighted window sums behind the biomass and cell-number rates, and
``original_track_of`` (``{segment trackID: original trackID}`` through
`label_stack_ids`), the cell `_agg_methods_from_nested` counts each window to;
and ``disturbed_windows``, the ``(frame, trackID)`` of each window labelled with
a shared disturbance, None when the table's windows were not labelled.

**Args:**

- `table_csv`: Path of one lineage table (`track_output_strack_updated.csv`) carrying the sliding-window rate column.
- `stats`: A dict to fill in place with the whole-channel statistics, or `None` (default) to skip computing them.
- `presence_min_cells`: The smoothed cells-per-frame count a frame needs to count as inside the channel's presence window (default `MIN_CORROBORATED_CELLS`, 3); only read when `stats` is given.

### `runners.growth_analysis.INTERFACE_KEPT_SHARE_COLUMN`

```python
INTERFACE_KEPT_SHARE_COLUMN = 'interface_kept_share'
```

Interface tables only: the share of the position × split × channel's cell-frames the interface cut kept (an unmeasurable cell-frame counts as not kept, as in `interface_verdicts`); 1.0 on the prototroph row of a default ``interface_<R>um`` scope, which is unselected.

### `runners.growth_analysis.CUT_REFUSED`

```python
CUT_REFUSED = 'not cut:'
```

Marks a worker note that a split could not be cut out of a whole-movie table, which the run carries into its message.

### `runners.growth_analysis.preview_resume`

```python
def preview_resume(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    count_expensive: bool = False,
) -> ResumePreview
```

How many window fits a re-run would reuse, and how many it would refit.

Read by ``friendchip plan``. Only the window fits resume, and only with
``growth_analysis.calculate_growth`` off; the tables and figures under
``Growth_rates_analysis/`` are always rebuilt. Each table's verdict is the
same ``_window_fit_decision`` the run makes. Its key holds the
frame times: with no ``Tiff/_frame_times.json`` and raw files present they
come from opening every raw file, so the count is left out, with a note
saying so, unless ``count_expensive`` asks for it. So is it when the
record of the shared disturbances, in the key too, is not current: finding them
reads every position's lineage table.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the `growth_analysis` section, the positions and the tracking tree are read.
- `test`: Preview the test-mode run, which fits scratch copies of the same tables (their records copied with them) for the test positions only.
- `count_expensive`: Build a missing frame-times record from the raw files, and look for the shared disturbances again, to count (``plan --count-all``); nothing is written either way.

### `runners.growth_analysis.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Compute growth rates from lineage tracking outputs.

Reads from Tracking/PosNN/&lt;channel>/lineage/ and writes:
  - &lt;tracking_root>/PosNN/&lt;ch>/lineage/track_output_strack_updated.csv
    (+ its `_jump_gate.json` sidecar and the fit record `_growth_fit_job.json`;
    with `calculate_growth` off a table is reused only when that record
    matches)
  - Growth_rates_analysis/&lt;scope>/growth_data.csv (one per analysis scope) and
    its figures under <scope>/plots/
  - Growth_rates_analysis/growth_scopes.json, shared_disturbances.json (the
    frames the windows are labelled by), split_provenance.json,
    factors.csv + factors.json, cell_identity.json
  - Growth_rates_analysis/cm_concentrations.csv (a legacy-schema sample sheet only)

Without `growth_analysis.selected_splits`, the splits come from the tracking
tree; while `splits.split_ranges` declares splits, a folder of a split it does
not declare (a renamed split) and the unsplit root (from before splits were
added) are named in the message and `details["stale_split_folders"]`, not
fitted.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Test mode (`--test`): only the highest-numbered position at the lowest and at the highest level of the grouping factor, lowest first (one position on an ungrouped or single-level experiment; a position with no level is never picked); every table and figure goes under `Growth_rates_analysis/Verifications/` (cleared first), the lineage recompute runs on scratch copies under `Growth_rates_analysis/Verifications/Tracking/`, and `Tiff/_frame_times.json` is read but never written, so the real tree is untouched.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_analysis.BIOMASS_WEIGHTED_AGREEMENT_STEM`

```python
BIOMASS_WEIGHTED_AGREEMENT_STEM = 'growth_rate_biomass_weighted_agreement'
```

The one figure per split that compares the reported rate with its biomass-weighted twin. It lands in the SHARED ``plots/`` beside the main growth-rate figures, whose names it cannot collide with (they are ``growth_rates_*`` / ``normalized_*`` / ``multi_*``); cleared per split directory before it is redrawn, so an existing file is always this run's.

### `runners.growth_analysis.CELL_NUMBER_AGREEMENT_STEM`

```python
CELL_NUMBER_AGREEMENT_STEM = 'growth_rate_cell_number_agreement'
```

### `runners.growth_analysis.cell_number_gaps`

```python
def cell_number_gaps(df: Any, *, min_cells: float | None = None) -> Any
```

Long table of whole-channel biomass rate vs cell-number rate.

One row per position x channel x split where the cell-number columns are
finite: ``biomass`` (the WHOLE-CHANNEL biomass-weighted rate, recovered as
cell-number + slope — not the proximity-filtered column), ``cell_number``,
``gap`` (= -d ln(mean cell area)/dt) and ``sparse`` (below ``min_cells``
cells/frame). The one door for the figure and its verifier. A table predating
the columns yields an empty frame.

**Args:**

- `df`: A `growth_data.csv` table (a DataFrame); `None`, an empty table or one without the cell-number columns gives an empty frame.
- `min_cells`: The sparse-channel threshold in cells per frame, compared with `cells_per_frame_median`; `None` or a value of 0 or below marks no row sparse.

### `runners.growth_analysis.SLIDING_WINDOW_TABLE_STEM`

```python
SLIDING_WINDOW_TABLE_STEM = 'sliding_window_distribution'
```

The table behind the per-position histograms, one per split in the whole chamber's ``plots/[<split>/]``: the figure's own bins and counts, so a reader draws a position's histogram without opening a lineage table.

### `runners.growth_analysis.SLIDING_WINDOW_TABLE_COLUMNS`

```python
SLIDING_WINDOW_TABLE_COLUMNS: tuple[str, ...] = ...
```

Its columns: one row per bin of one position x channel. ``position_label`` is the position's name beside its integer (``Pos04-02`` for 10402). ``n_positive`` counts the rates >= 0 in the bin, ``n_negative`` the rates below 0, as the figure's two colours; ``n_rates``, ``mean``, ``min`` and ``max`` are the channel's rates over the whole split (the figure's dashed and dotted lines), repeated per bin.

### `runners.growth_analysis.sliding_window_table_path`

```python
def sliding_window_table_path(plots_dir: Path, split_token: str) -> Path
```

``plots/[<split>/]sliding_window_distribution_whole_chamber[_<split>].csv``.

Writer and verifier share it.

**Args:**

- `plots_dir`: The whole chamber's ``plots/`` directory.
- `split_token`: The split's token; the root token is the unsplit layout.

### `runners.growth_analysis.sliding_window_histogram`

```python
def sliding_window_histogram(rates: Iterable[float]) -> pd.DataFrame | None
```

One position x channel's histogram rows, binned as the figure bins them.

The bins are `_signed_growth_bins` over every finite rate; each bin counts the
rates >= 0 and the rates below 0 apart (`numpy.histogram`, the last bin closed),
beside the rates' count, mean, minimum and maximum. ``None`` when no rate is
finite.

**Args:**

- `rates`: The sliding-window rates of one position x channel x split, one per cell-frame (`read_stack_growth_rates`'s values); NaN is left out.

### `runners.growth_analysis.LEFT_OUT_ATTR`

```python
LEFT_OUT_ATTR = 'friendchip_left_out'
```

``DataFrame.attrs`` key on a gated frame: the chambers its verdict took out.

### `runners.growth_analysis.verify_growth_analysis_outputs`

```python
def verify_growth_analysis_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict
```

Check every scope's growth_data.csv (and figures) that this run wrote.

Which scopes: the run-level ``growth_scopes.json`` run writes beside them —
an interface scope is absent legitimately on a monoculture or without a
proximity table, and only that record tells absent from deleted. A record
naming other scopes than the config now asks for (a changed distance) is
stale. No record (a pre-scope run) checks ``whole_chamber`` alone.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Check what a `test=True` run writes (its reduced positions, under `Growth_rates_analysis/Verifications/`) instead of the production tables it left alone; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.growth_database`

Growth Database — cross-experiment DuckDB builder (``growth-database``).

### `runners.growth_database.DEFAULT_DB_NAME`

```python
DEFAULT_DB_NAME = 'growth_database.duckdb'
```

### `runners.growth_database.SPARSE_FLAG_COLUMN`

```python
SPARSE_FLAG_COLUMN = 'below_min_cells'
```

The sparse-channel gate, carried as a COLUMN of `growth_data`: TRUE where the row's `cells_per_frame_median` is below its OWN experiment's `growth_analysis.min_cells_per_frame` (`experiments.min_cells_per_frame`), FALSE where it is not or that experiment turned the gate off (0), NULL where the count is NULL or absent (the gate could not judge it). Rows are never dropped: the warehouse keeps what each member wrote, and a reader that takes a LEVEL statistic filters `below_min_cells IS NOT TRUE` — the rows the runners' `drop_sparse_channels` keeps. Every rate view carries it through `g.*`.

### `runners.growth_database.PARTNER_FLAG_COLUMN`

```python
PARTNER_FLAG_COLUMN = 'partner_below_min_cells'
```

Beside it: TRUE where the row's own count is fine but its prototroph / auxotroph PARTNER at the same position and split is below the gate, in a split its experiment declared a dose split (the coupled replicate gate): a LEVEL statistic filters `partner_below_min_cells IS NOT TRUE` too. THE MEANING: TRUE only when the coupled gate took the row out; NULL when the pair was judged but the partner's count is unknown (and where the count column is absent); FALSE otherwise - which INCLUDES "not judged" (no dose split declared, a split outside the declaration, no pair), as well as "judged and fine". The views read `IS NOT TRUE`, so no statistic depends on the difference; read the experiment's `dose_splits` to tell them apart. The roles come from the member's identity rows and the dose splits from its config, both stored with the experiment (`experiments.dose_splits`), so the flag is reproducible.

### `runners.growth_database.DECLARED_FLAG_COLUMNS`

```python
DECLARED_FLAG_COLUMNS = (DECLARED_FLAG_COLUMN, DECLARED_REASON_COLUMN)
```

Beside it, the USER's call: `declared_excluded` (BOOLEAN) and `declared_exclusion_reason` on every growth_data row, from each experiment's OWN current `growth_analysis.excluded_positions` (the same door the runners read, `declared_exclusions`), never from the flag the member's table was analysed under. Rows stay; a level statistic also filters `declared_excluded IS NOT TRUE`. Two columns, not one, because the two reasons are different facts: a count, and a decision with its reason.

### `runners.growth_database.DIVISION_VERDICT_COLUMNS`

```python
DIVISION_VERDICT_COLUMNS = ('division_metrics_status', 'division_status_reason')
```

The `lineage_selection` table's division verdict per (channel, level): the status (`ok` / `refused` / `unassessed` / `unvalidated`) and its reason, as the stage's summary writes them; a refused level has its statistics blank (the division refusal). Both are text and present on every build, since a member whose every level passed writes an empty reason, which DuckDB typed DOUBLE, and a summary from before the verdict has neither column (NULL here).

### `runners.growth_database.SourceSpec`

```python
@dataclass(frozen=True)
class SourceSpec
    # constructor: __init__(
    table: str,
    rel: str,
    kind: str = 'csv',
    tag_col: str | None = None,
    tag_from: str | None = None,
    tag2_col: str | None = None,
    tag2_from: str | None = None,
    split_in_body: bool = False,
) -> None
```

Fields:

```python
table: str
rel: str
kind: str = 'csv'
tag_col: str | None = None
tag_from: str | None = None
tag2_col: str | None = None  # A SECOND discriminator, for a file whose identity needs two. The interface tables are the case: `radius_analysis/<split>/distance/ <condition>/growth_data_<variant>_<split>.csv` is one row per position, and both the radius condition and the variant (which channels were restricted) change what the rows MEAN — tagging only one silently pools the other. `dir_name` reads the file's own parent directory; the existing "parent" mode reads `sub`, which is `distance` here, not the condition.
tag2_from: str | None = None
split_in_body: bool = False  # The split is a COLUMN of the file, not a directory: one table spans every split (`partner_effect`, written at the `radius_analysis/` root). The path carries no split there, so tagging from it would blank the column; the body's label is normalised to the split token every other table carries.
```

One measure table sourced from a glob under ``Growth_rates_analysis/``.

``rel`` is a glob relative to the analysis root; every match is read and the
matches are concatenated (outer-join on columns, so heterogeneous per-view
summaries union cleanly). ``tag_col``/``tag_from`` capture a discriminator
that is only in the path, not the file body (e.g. the metric token in a
``significance/<metric>_significance_summary.csv`` filename).

### `runners.growth_database.SOURCE_SPECS`

```python
SOURCE_SPECS: tuple[SourceSpec, ...] = ...
```

### `runners.growth_database.ExperimentMeta`

```python
@dataclass
class ExperimentMeta
    # constructor: __init__(
    experiment_id: str,
    date: str,
    strain_condition: str,
    analysis_root: str,
    physical_analysis_root: str,
    params_sha256: str,
    friendchip_version: str,
    pixel_size_um: float,
    dq_trustworthy: bool | None,
    dq_verdict_json: str | None,
    n_positions: int,
    content_sha256: str,
    ingested_at: str,
    group_by_factor: str = '',
    dose_factor: str = '',
    microscope: str = '',
    group_by_quantity: str = '',
    experiment_group: str = '',
    friendchip_commit: str | None = None,
    friendchip_commit_dirty: bool | None = None,
    channel_organisms: dict[str, tuple[str, ...]] = dict(),
    cell_identity_rows: list[dict[str, Any]] = list(),
    min_cells_per_frame: float = MIN_CELLS_PER_FRAME,
    dose_splits: tuple[str, ...] = (),
    analysis_params_sha256: str = '',
    ingest_params_sha256: str = '',
    excluded_positions: dict[int, str] = dict(),
    stale_split_outputs: list[str] = list(),
    source_files: list[str] = list(),
) -> None
```

Fields:

```python
experiment_id: str
date: str
strain_condition: str
analysis_root: str
physical_analysis_root: str
params_sha256: str
friendchip_version: str
pixel_size_um: float
dq_trustworthy: bool | None
dq_verdict_json: str | None
n_positions: int
content_sha256: str
ingested_at: str
group_by_factor: str = ''
dose_factor: str = ''
microscope: str = ''
group_by_quantity: str = ''
experiment_group: str = ''
friendchip_commit: str | None = None
friendchip_commit_dirty: bool | None = None
channel_organisms: dict[str, tuple[str, ...]] = field(default_factory=dict)  # Values: ``(strain, role, culture, cell type label, colour)`` from the member's identity record.
cell_identity_rows: list[dict[str, Any]] = field(default_factory=list)  # The record's per-(position, channel) rows (`identity_rows`), for the `cell_identity` table — what a role-keyed reader joins on.
min_cells_per_frame: float = MIN_CELLS_PER_FRAME  # `growth_analysis.min_cells_per_frame` through its one resolver — the threshold `below_min_cells` was judged against for this experiment's rows.
dose_splits: tuple[str, ...] = ()  # `analysis.factors.dose_splits` through its one resolver (sanitised tokens; empty = unknown): the splits `partner_below_min_cells` couples within.
analysis_params_sha256: str = ''  # `_analysis_params_sha256`: the narrower digest a reader compares ACROSS replicates. A warehouse column only; never in `experiment_id` or a study hash.
ingest_params_sha256: str = ''  # `_ingest_params_sha256`: recorded in the study manifest only, never a warehouse column and no part of `experiment_id`.
excluded_positions: dict[int, str] = field(default_factory=dict)  # `growth_analysis.excluded_positions` through its one resolver — ``{position number: reason}``, what `declared_excluded` is stamped from.
stale_split_outputs: list[str] = field(default_factory=list)  # The directories (relative to the analysis root) whose outputs the ingest left out as an earlier run's: flat files of an unsplit run, or a split the config no longer declares (`_spec_files`), and each body table whose rows of such a split were left out, as ``<table> (rows of split <label>)`` (`_rows_left_out`).
source_files: list[str] = field(default_factory=list)
```

*No docstring.*

### `runners.growth_database.LEVEL_OUT_COLUMN`

```python
LEVEL_OUT_COLUMN = 'level'
```

The factor-neutral name every measure table carries its grouping level under, matching `factors.level` and `_helpers/factors.LEVEL_COLUMN`. This is the one column a cross-experiment view may name, because it is the only one whose spelling does not depend on which factor the experiment happens to vary.

### `runners.growth_database.RETIRED_INDEX_METRICS`

```python
RETIRED_INDEX_METRICS: frozenset[str] = ...
```

The `radius_interaction_index` metrics of the radius stage's retired analyses: the correlation length xi and its fit R², the strain-mixing index, and (below) the interaction matrix and time lag. A member not re-analysed since still holds them in its index; they are not ingested, so the warehouse carries the current analyses only.

### `runners.growth_database.RETIRED_INDEX_METRIC_PREFIXES`

```python
RETIRED_INDEX_METRIC_PREFIXES: tuple[str, ...] = ('a3_spearman_neighbour_', 'a5_spearman_lag')
```

Their metric families named by prefix: the interaction matrix's `a3_spearman_neighbour_<channel>` and the time lag's `a5_spearman_lag<L>`.

### `runners.growth_database.VIEW_REQUIREMENTS`

```python
VIEW_REQUIREMENTS: dict[str, tuple[str, frozenset[str]]] = ...
```

### `runners.growth_database.INGEST_COLUMNS`

```python
INGEST_COLUMNS: frozenset[str] = frozenset({'experiment_id', 'date', 'strain_condition', 'level'})
```

### `runners.growth_database.build_database`

```python
def build_database(
    roots: list[str] | None = None,
    out_path: Path | None = None,
    registry: Path | None = None,
    progress_callback: ProgressCallback | None = None,
    *,
    study_dir: Path | None = None,
) -> dict[str, Any]
```

Build the cross-experiment DuckDB database.

``study_dir`` names a study (`friendchip_study.json`, see ``friendchip.study``):
its include globs and exclusions become the roots, the database lands beside
the registry, and `_study_manifest.json` records what it was built from so
`friendchip study status` can say whether it is still current.

Returns a stats dict: roots_found, experiments_ingested, duplicates_skipped,
stale_split_outputs (per analysis root, the directories left out as an
earlier run's split outputs and the tables whose rows of an undeclared split
were), tables (name→rows), views, output_path.

Raises FileNotFoundError if no valid analysis root is found, ImportError if
duckdb is unavailable.

**Args:**

- `roots`: Experiment directories, or their `Growth_rates_analysis/` directories, or globs of either (`~` expanded, `**` allowed). Never defaults to the current directory; `None` adds none.
- `out_path`: The `.duckdb` file to write. `None` puts `growth_database.duckdb` beside the study registry when `study_dir` is given, else inside the directory the experiments share, beside them (with one experiment, beside that experiment).
- `registry`: A file listing more roots (a JSON array of paths, or one path per line with `#` comments); `None` for none.
- `progress_callback`: Called with each progress message (one string) and each warning; `None` sends them to the log at INFO instead.
- `study_dir`: A study directory holding `friendchip_study.json`; its include globs are added to `roots` and its exclusions dropped. `None` for no study.

## `friendchip.runners.growth_depth_analysis`

Chamber-depth growth runner: how per-window growth varies down the chamber.

### `runners.growth_depth_analysis.DEPTH_DIR_NAME`

```python
DEPTH_DIR_NAME = 'depth_analysis'
```

### `runners.growth_depth_analysis.PROVENANCE_SCOPE`

```python
PROVENANCE_SCOPE = 'inputs+params'
```

The marker a record carries so a later run can tell WHICH contract its fingerprints covered. Records written before 2026-09-19 recorded `inputs=[]` and `params=None` — existence of prior artifacts and nothing else — so they carry no marker and are read against that narrower contract.

### `runners.growth_depth_analysis.RUN_RECORD_NAME`

```python
RUN_RECORD_NAME = '_depth_run.json'
```

The run-level record beside the split directories, naming which splits this run wrote and which legitimately produced nothing. Without it a DELETED split directory is indistinguishable from a split that had no lineage data, and the verifier skipped both — so a surviving split answered for a deleted one.

### `runners.growth_depth_analysis.MAPS_FINGERPRINTED`

```python
MAPS_FINGERPRINTED = 'maps_fingerprinted'
```

Set in the whole chamber's run record once it fingerprints the depth x time maps beside it: the measurement parameters (the clock among them) and every split's lineage tables, what the maps are drawn from. A record without it was written with ``params=None`` and is read as before.

### `runners.growth_depth_analysis.P_METHOD_TRACK_CLUSTERED`

```python
P_METHOD_TRACK_CLUSTERED = 'ols_cr1_source_track_t_ntracks_minus_1'
```

How ``correlation_p`` is computed, recorded in every row and fingerprinted in the split record, so a table written before the method changed reads stale. OLS of the (ranked, for spearman) growth on the (ranked) depth, SEs cluster-robust (CR1) by track, p from t(n_tracks - 1): the rule the partner effect uses. The track is the ORIGINAL one (``source_trackID``), as there: the jump gate cuts one cell's track into segments with ids of their own, and a segment is not a second cell. Planted (tracks of 20-100 overlapping 5-frame windows, depth persistent per track, zero true effect, 600 reps), the p over every row held the null at 0.49-0.74; this held it at 0.055-0.105 (0.055-0.067 from 100 tracks).

### `runners.growth_depth_analysis.P_METHOD_TABLE_TRACK_CLUSTERED`

```python
P_METHOD_TABLE_TRACK_CLUSTERED = 'ols_cr1_track_t_ntracks_minus_1'
```

The same estimator on a table with no ``source_trackID`` (an older lineage table): clustered on its ``trackID``, the only track id it has. Also the value every table carried while the cluster was the ``trackID`` (before 2026-11-23).

### `runners.growth_depth_analysis.P_METHOD_ROWS_IID`

```python
P_METHOD_ROWS_IID = 'rows_iid_scipy'
```

A table without a track id cannot be clustered: scipy's p over rows, which treats overlapping windows as independent and is far too small. Said, not hidden.

### `runners.growth_depth_analysis.P_METHOD_UNDEFINED`

```python
P_METHOD_UNDEFINED = 'undefined_fewer_than_3_tracks'
```

With fewer than three tracks the cluster interval has no degrees of freedom.

### `runners.growth_depth_analysis.EXIT_SPEED`

```python
EXIT_SPEED = MAP_EXIT_SPEED
```

The speed's value name in a table's depth bins: `depth_time_bins` names its columns ``exit_speed_median`` and ``exit_speed_n``. No reporter value, so a reporter-only exclusion never leaves it out (`NOT_REPORTER_VALUES`).

### `runners.growth_depth_analysis.SPEED_TABLE_STEM`

```python
SPEED_TABLE_STEM = 'depth_exit_speed'
```

The speed table and figures, per split in the whole chamber's tree: ``depth_exit_speed_<scope>[_<split>].csv`` and ``depth_exit_speed_<channel>_<scope>[_<split>].png``.

### `runners.growth_depth_analysis.EXIT_SPEED_COLUMN`

```python
EXIT_SPEED_COLUMN = 'exit_speed_um_per_h'
```

The speed column of the table, in µm per hour, positive toward the exit.

### `runners.growth_depth_analysis.EXIT_SPEED_NOTE`

```python
EXIT_SPEED_NOTE = ...
```

What a speed figure computes and what its lines mean, in two lines at most; the clock and the reading are the wiki's.

### `runners.growth_depth_analysis.EXIT_SPEED_AXIS_LABEL`

```python
EXIT_SPEED_AXIS_LABEL = 'Speed toward the opening (µm h⁻¹, + = toward it)'
```

The speed figure's y axis and title. The code's word for the chamber's one way out is "the opening", the depth axis's zero ("Depth from the opening"), never the lab's "exit"; the table's names keep ``exit``.

### `runners.growth_depth_analysis.EXIT_SPEED_TITLE`

```python
EXIT_SPEED_TITLE = 'speed toward the opening vs chamber depth'
```

### `runners.growth_depth_analysis.LEGEND_LABEL_WIDTH_IN`

```python
LEGEND_LABEL_WIDTH_IN = 2.4
```

A level-key legend beside the panel: its labels' wrap width in inches. A level name can run to 45 characters and more; wrapped, it makes the legend taller, never the figure much wider.

### `runners.growth_depth_analysis.MAP_TABLE_STEM`

```python
MAP_TABLE_STEM = 'depth_time_map'
```

The whole-movie maps live at the whole chamber's depth_analysis ROOT, not in a split folder: time is their axis, so the medium switch is drawn inside them, and each split keeps its own time ticks and bracket. Nothing is pooled across a split: every bin is one frame. Interface scopes draw none (a map of the cells near a partner is a moving subset of the chamber, not the chamber).

### `runners.growth_depth_analysis.STATUS_LEGEND`

```python
STATUS_LEGEND = ...
```

What the bar above a panel means, a one-line key on every figure that draws one. Every kind in `_STATUS_COLOURS` is named (`TheFigureKeysAreExplainedTests`); where the record comes from is the wiki's.

### `runners.growth_depth_analysis.MAP_TIME_SINCE_CONDITION`

```python
MAP_TIME_SINCE_CONDITION = 'each condition began'
```

The depth x time maps' time axis restarts at each segment's first frame: a condition's start frame in ``movies.timelapse_labels`` when it is set, each split's first frame otherwise (`_segments`). The axis names which, in the timeline's own word: a condition need not be a medium.

### `runners.growth_depth_analysis.MAP_TIME_SINCE_SPLIT`

```python
MAP_TIME_SINCE_SPLIT = 'each split began'
```

### `runners.growth_depth_analysis.GAP_NOT_TRACKED`

```python
GAP_NOT_TRACKED = 'not tracked'
```

A depth x time map's label for a stretch no lineage table holds.

### `runners.growth_depth_analysis.GAP_IN_NO_SPLIT`

```python
GAP_IN_NO_SPLIT = 'in no split'
```

... and for a stretch a whole-movie tracking holds outside every declared split: tracked, but growth is fitted per split, so it has no value.

### `runners.growth_depth_analysis.GAP_NO_CELLS`

```python
GAP_NO_CELLS = 'no cells'
```

... and for a stretch inside a position's table that holds no cell: the chamber emptied and refilled, tracked throughout.

### `runners.growth_depth_analysis.GAP_READ_FAILED`

```python
GAP_READ_FAILED = 'read failed'
```

... and for a split of a position whose table could not be read (the run fails by name).

### `runners.growth_depth_analysis.GAP_GATED_OUT`

```python
GAP_GATED_OUT = 'gated out'
```

... and, in a group panel, for a stretch only a position the replicate gate left out of the group's median holds: tracked, not in the median.

### `runners.growth_depth_analysis.COLOUR_PERCENTILES`

```python
COLOUR_PERCENTILES: tuple[float, float] = (2.0, 98.0)
```

The percentiles of the plotted values a map's colour scale spans (per split, then the widest), so one bright chamber cannot set it.

### `runners.growth_depth_analysis.recorded_steady_state`

```python
def recorded_steady_state(source_dir: Path, *, test: bool = False) -> dict[str, Any]
```

``{channel: {value: {panel key: [interval, ...]}}}`` from data_quality's
verdict, read through the one verdict door; ``{}`` when there is
no verdict or it carries no steady-state record. A test run reads its own.

**Args:**

- `source_dir`: The experiment's source directory.
- `test`: Read the verdict a ``--test`` data_quality run wrote.

### `runners.growth_depth_analysis.EDGES_TABLE_STEM`

```python
EDGES_TABLE_STEM = 'depth_time_edges'
```

The edge table, its steady-state table and the edge figures, beside the maps at the whole chamber's root: where each depth x time panel changes.

### `runners.growth_depth_analysis.EDGES_STEADY_STEM`

```python
EDGES_STEADY_STEM = 'depth_time_edges_steady_state'
```

### `runners.growth_depth_analysis.EDGE_MEASURE`

```python
EDGE_MEASURE = 'growth_edge'
```

The growth edge's measure name in the steady-state table; a reporter's is ``<reporter value>_peak``.

### `runners.growth_depth_analysis.EDGES_NOTE`

```python
EDGES_NOTE = ...
```

What the edge figures draw, in a few words on each; the mouth band's rule is the wiki's. A reporter peak's line style per background (`_PEAK_STYLES`) is keyed in the figure's legend.

### `runners.growth_depth_analysis.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Compute chamber-depth growth correlations + profiles from lineage tables.

Without `growth_analysis.selected_splits`, while `splits.split_ranges` declares
splits, a lineage folder of a split it does not declare (a renamed split) and
the unsplit root (from before splits were added) are named in the message and
`details["stale_split_folders"]`, not analysed.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); reads the selected positions, channels and splits, the crop/stab rectangles (the chamber's orientation), `growth_depth_analysis.depth_bin_microns`, `chamber.chamber_depth_microns`, the pixel size and the replicate gate.
- `test`: Test mode (`--test`): only the first `_TEST_MAX_POSITIONS` of the selected tracked positions; writes each scope under `Growth_rates_analysis/Verifications/<scope>/depth_analysis/` instead of the real tree. The sparse-channel gate still reads the real whole-chamber `growth_data.csv`.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_depth_analysis.verify_growth_depth_analysis_outputs`

```python
def verify_growth_depth_analysis_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check the depth-analysis output dir and its guaranteed core files.

[INV-11] The outputs are a fixed aggregate set (not per-position); the
correlation summary + the two correlation plots are produced on every run
that finds any lineage data, so they are the verifiable core. The test-mode
output dir mirrors ``run``'s (Verifications/ subtree).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Check what a `test=True` run writes (the first `_TEST_MAX_POSITIONS` selected positions, under `Growth_rates_analysis/Verifications/<scope>/depth_analysis/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.growth_model`

Multi-experiment growth rate analysis: Greulich model fit + comparison plots.

### `runners.growth_model.OUTPUT_DIR_NAME`

```python
OUTPUT_DIR_NAME = 'growth_model'
```

### `runners.growth_model.GROWTH_MODEL_PLOTS_MANIFEST`

```python
GROWTH_MODEL_PLOTS_MANIFEST = '_growth_model_job.json'
```

back-compat: the record an earlier version of this runner wrote beside its normalised figures in the shared ``<scope>/plots/[<split>/]``. The figures and their record now live in ``growth_model/[<split>/]`` (one ``_job.json``); kept only so a run clears what an earlier one left in ``plots/``.

### `runners.growth_model.CM_COLUMN`

```python
CM_COLUMN = 'chloramphenicol_concentration'
```

The INTERNAL working name for the dose column. It is the aggregate's long-standing spelling and ~20 references downstream use it; the input is renamed to it once at the entry point whatever the bound factor is called, so the name never leaves this module (nothing emitted carries a dose column).

### `runners.growth_model.UNIFIED_CSV_NAME`

```python
UNIFIED_CSV_NAME = 'unified_growth_data.csv'
```

### `runners.growth_model.SUMMARY_MEAN`

```python
SUMMARY_MEAN = 'mean_rate'
```

The two value columns of a dose summary (`_dose_summary`, `_normalised_group`).

### `runners.growth_model.SUMMARY_SPREAD`

```python
SUMMARY_SPREAD = 'spread'
```

### `runners.growth_model.GREULICH_BISTABLE_BELOW`

```python
GREULICH_BISTABLE_BELOW = 2.0 / (3.0 * 3.0 ** 0.5)
```

Below this lambda0_star the Greulich cubic is bistable over a band of doses, so the model curve jumps (see `_greulich_roots`). The value is where the cubic's discriminant closes to a triple root.

### `runners.growth_model.GREULICH_RHO_BOUNDS`

```python
GREULICH_RHO_BOUNDS = (0.2, 3.0)
```

The Greulich fit's curve_fit box: rho = lambda0*/lambda0 in [0.2, 3.0], IC50* in [0.01, ceiling], the ceiling `_greulich_ic50_ceiling` of the top dose.

### `runners.growth_model.GREULICH_IC50_FLOOR`

```python
GREULICH_IC50_FLOOR = 0.01
```

### `runners.growth_model.GREULICH_BOUND_TOL`

```python
GREULICH_BOUND_TOL = 0.0001
```

A fitted parameter within this share of its box's span of a bound is ON it. Measured 2026-10-28: planted fits pinned on a rho bound land within 2.6e-8 of it (the Fig. S1(e) example 3.6e-7), interior fits at least 0.048 away; at 1e-4 the rule sits about six orders inside both.

### `runners.growth_model.GREULICH_IC50_CEILING_MULT`

```python
GREULICH_IC50_CEILING_MULT = 5
```

The IC50* ceiling of the fit's box, as a multiple of the top tested dose.

### `runners.growth_model.GREULICH_MIN_DOSES`

```python
GREULICH_MIN_DOSES = 4
```

A channel with fewer distinct doses than this (the drug-free one included) is not fitted: ``skipped: fewer than 4 concentrations``.

### `runners.growth_model.BASELINE_COLUMN`

```python
BASELINE_COLUMN = 'baseline_level0'
```

### `runners.growth_model.BASELINE_SENSITIVITY_COLUMN`

```python
BASELINE_SENSITIVITY_COLUMN = 'baseline_level0_min_cells_40'
```

### `runners.growth_model.SENSITIVITY_KEEP_COLUMN`

```python
SENSITIVITY_KEEP_COLUMN = '_survives_min_cells_40'
```

Marks, on the gated frame, the rows that survive the 40-cell sensitivity gate. A column rather than a second frame so both go through the SAME preparation (`_fit_frame`); `run_growth_model` splits it off before anything is fitted.

### `runners.growth_model.level0_baselines`

```python
def level0_baselines(df: Any, metric: str) -> dict[str, float]
```

``{channel: dose-0 mean the fit's normaliser used}``: the per-replicate
baselines (:func:`_replicate_baselines`, the ones that are strictly positive -
a channel/acquisition without one is left out of the fit, so out of this)
averaged over replicates. One acquisition (every experiment): exactly the
mean ``_date_level_normalised`` divided by. A channel without a usable dose-0
baseline is absent (blank in the table).

**Args:**

- `df`: A growth table with `channel`, the dose column `chloramphenicol_concentration`, the acquisition columns and `metric`; it is not modified.
- `metric`: The growth-rate column the fit normalises (e.g. `growth_rate`, `growth_rate_all_windows`).

### `runners.growth_model.with_baseline_columns`

```python
def with_baseline_columns(
    results: Any,
    df: Any,
    sensitivity_df: Any,
    metric: str,
) -> tuple[Any, bool]
```

``results`` (a fit table, one row per channel) with :data:`BASELINE_COLUMN`
and :data:`BASELINE_SENSITIVITY_COLUMN` added, and whether any channel's two
baselines differ (the figure footnote). Nothing in the fit is touched. The
sensitivity column is blank when ``sensitivity_df`` is None (the stage's own
gate is off or already at least as strict).

**Args:**

- `results`: The fit table from `fit_greulich`, one row per `channel`; a copy gains the two baseline columns, the input is not modified.
- `df`: The rows the fit normalised, at the stage's own cells-per-frame gate.
- `sensitivity_df`: The same rows at the stricter 40-cell gate, or `None` when that gate does not apply (the sensitivity column is then blank).
- `metric`: The growth-rate column the fit normalises.

### `runners.growth_model.baselines_differ`

```python
def baselines_differ(
    base: Mapping[str, float],
    sens: Mapping[str, float] | None,
) -> bool
```

Does the 40-cell baseline move any channel's (or take its baseline away)?

**Args:**

- `base`: `{channel: dose-0 mean}` at the stage's own gate (`level0_baselines`).
- `sens`: The same map at the 40-cell gate; `None` (no sensitivity) answers `False`.

### `runners.growth_model.BASELINE_REL_ERR_WARN`

```python
BASELINE_REL_ERR_WARN = 0.3
```

A baseline whose own relative spread exceeds this is too soft to divide by without saying so. Measured over 34 experiments' drug-treated splits: the prototroph's drug-free baseline has a median relative SEM of 4.6%, the auxotroph's 15.6% — and six auxotroph baselines exceed 30%, the worst at 94%. At that point a "fold change" is mostly denominator noise. Flagged, not dropped: the ratio is still the portable quantity across dates.

### `runners.growth_model.FIT_STATUS_OK`

```python
FIT_STATUS_OK = _FIT_STATUS_OK
```

The result-usability contract lives in `_helpers/scope.py` — TWO runners must agree on it (this one produces the status, `growth_database` filters on it), and a runner->runner import is exactly what the one-door rule exists to avoid. Re-exported here because this module is where every existing reader and test imports it from.

### `runners.growth_model.FIT_STATUS_UNCONSTRAINED`

```python
FIT_STATUS_UNCONSTRAINED = _FIT_STATUS_UNCONSTRAINED
```

### `runners.growth_model.SEM_ACROSS_DATES`

```python
SEM_ACROSS_DATES = 'across replicates'
```

What the error bars on the fit figure are the spread OF. Two different questions; the figure says which one it is answering.

### `runners.growth_model.SEM_ACROSS_POSITIONS`

```python
SEM_ACROSS_POSITIONS = 'across positions (single replicate)'
```

### `runners.growth_model.DEFAULT_MIC_THRESHOLD`

```python
DEFAULT_MIC_THRESHOLD = 0.01
```

### `runners.growth_model.HALF_INHIBITION_LEVEL`

```python
HALF_INHIBITION_LEVEL = 0.5
```

The level whose crossing is the half-inhibition dose.

### `runners.growth_model.CI_METHOD_KNOWN_SEM`

```python
CI_METHOD_KNOWN_SEM = 'absolute_sigma_t'
```

What `ci_method` said in tables written by the intermediate CI method: IC50*/λ0* ± t·SE and a multivariate-t Monte-Carlo for the doses, on the known-SEM (or the unweighted, anchor-free) covariance. A table without the column predates that method: its CIs scaled the covariance by chi2/(n − 2) with the anchor counted, used t(n_points − 2) and drew the MC from a normal. A current table's column reads ``CI_METHOD_PROFILE`` / ``CI_METHOD_PROFILE_MODEL``.

### `runners.growth_model.CI_METHOD_UNWEIGHTED`

```python
CI_METHOD_UNWEIGHTED = 'unweighted_anchor_free_t'
```

### `runners.growth_model.CI_BASIS_REPLICATES`

```python
CI_BASIS_REPLICATES = 'replicates'
```

What `ci_basis` says in the results table: which spread the CIs rest on. `ci_df` alone cannot tell a one-date fit (df from the positions of one chip, media-coupled technical replicates: within-day precision) from a study's (df from its replicates), and the one-date interval comes out the NARROWER of the two. Blank on a row with no fit.

### `runners.growth_model.CI_BASIS_POSITIONS`

```python
CI_BASIS_POSITIONS = 'positions'
```

### `runners.growth_model.CI_BASIS_MIXED`

```python
CI_BASIS_MIXED = 'mixed'
```

### `runners.growth_model.CI_BASIS_RESIDUALS`

```python
CI_BASIS_RESIDUALS = 'residuals'
```

### `runners.growth_model.FIT_STATUS_LACK_OF_FIT`

```python
FIT_STATUS_LACK_OF_FIT = 'refused: lack of fit'
```

The lack-of-fit refusal. A "refused:" status, so the result- usability contract (`fit_usability`) already sends it everywhere a refused fit goes: no curve, no usable MIC, its own panel, the warehouse's filter.

### `runners.growth_model.LACK_OF_FIT_ALPHA`

```python
LACK_OF_FIT_ALPHA = 0.05
```

Significance level of that test. Measured on planted curves (part i): no correct-model fit refused at this level, and 89-100% of 5-10% rebounds at CV &lt;= 0.10.

### `runners.growth_model.CI_METHOD_PROFILE`

```python
CI_METHOD_PROFILE = 'profile_sandwich_cut'
```

What ``ci_method`` says for the intervals below. ``CI_METHOD_PROFILE`` when the replicate design carried the adjustment; ``CI_METHOD_PROFILE_MODEL`` when it could not (a replicate with no positive baseline, a singular covariance) and the cut fell back to the fit's own covariance.

### `runners.growth_model.CI_METHOD_PROFILE_MODEL`

```python
CI_METHOD_PROFILE_MODEL = 'profile_model_cut'
```

### `runners.growth_model.fit_greulich`

```python
def fit_greulich(
    df: Any,
    metric: str = 'growth_rate',
    *,
    mic_threshold: float = DEFAULT_MIC_THRESHOLD,
) -> tuple[Any, Any]
```

Fit the Greulich model per channel to the normalised dose-response.

Returns ``(results, curve)``: one row per channel with the estimates, their
95% CIs, R²/RMSE, the model MIC and a ``status``, and the fitted curve of
every channel whose fit is usable (``fit ok`` or ``unconstrained``).

The ladder, first match wins: phase is skipped; fewer than
``GREULICH_MIN_DOSES`` doses is skipped; a non-monotone response is REFUSED,
never fitted (an interaction between strains can make a dose response
non-monotone, and the model is monotone-decreasing by construction);
an optimiser error is ``fit failed``; R² not above 0 is ``refused`` (its
numbers kept as diagnostics); a significant lack of fit is ``refused: lack
of fit`` (likewise kept); an IC50 standard error reaching the IC50 is
``unconstrained``, and so is one whose standard error could not be estimated
(a singular covariance); anything else is ``fit ok``. R² and RMSE
are unweighted even when the fit is weighted by ``_fit_sigma``.

**The standard errors**: with SEMs the covariance is the SEMs'
own (``absolute_sigma``); without SEMs the residuals scale it, with the
anchor out of the dof (``_covariance_rule``). ``ci_df`` is the replicate
units behind each SEM − 1 (``_greulich_ci_df``); the ``unconstrained`` rule
and the lack-of-fit test read these.

**The 95% CIs**: every interval — IC50*, λ0*, the
half-inhibition dose and the model MIC — is a profile-likelihood interval
of the fit's own weighted chi², with its cut scaled by the covariance that
carries the shared baseline and day errors (``_greulich_intervals``). Each
holds its estimate, follows the curve's asymmetry and never runs below zero;
an end that reaches the fit's box is open (0 or +inf). The row records the
method (``ci_method``) and each cut's df (``*_ci_df``).

**Lack of fit**: a weighted fit whose curve misses its points by
more than their SEMs allow (``_lack_of_fit``, F test at
``LACK_OF_FIT_ALPHA``) is ``refused: lack of fit``, after the R² refusal and
before ``unconstrained``; its numbers stay as diagnostics, with
``lack_of_fit_F`` / ``_df`` / ``_p`` on every fitted row.

Every row carries the same columns in the same order, ``IC50_extrapolated``
(NaN until a fit returns) just before ``status``, so the CSV header does not
depend on which channel fitted first.

**Args:**

- `df`: A growth table, one row per position and channel (with one acquisition, each row counts as one position in the SEM), not yet normalised, with `channel`, the dose column `chloramphenicol_concentration`, `metric`, and `date` / `microscope` when known (`date` defaults to ``"unknown"``); it is normalised to each acquisition's dose-0 mean and reduced to mean ± SEM per dose here.
- `metric`: The growth-rate column to fit.
- `mic_threshold`: The inhibition cutoff for the model MIC, as a fraction of the drug-free baseline (default 0.01, i.e. growth at 1% of it).

### `runners.growth_model.PARAMETER_BOXES_IN_PANEL_MAX`

```python
PARAMETER_BOXES_IN_PANEL_MAX = 2
```

The most fitted groups whose parameter boxes are drawn inside the fit figure's panel, under its top right. More (the dose crossed with another factor, a box per curve) and the boxes go in a grid under the panels, where they cannot cover a curve or a point.

### `runners.growth_model.NOT_FITTED_REPORTED`

```python
NOT_FITTED_REPORTED = 'Not fitted, reported rate (left):'
```

The heads of the fit figure's two refusal lists when it has the second fit's panel. The figure's one legend hangs beside that panel, so a bare "Not fitted:" there read as the second fit's while that panel listed its own: each names its fit. A figure with one fit keeps the bare head.

### `runners.growth_model.NOT_FITTED_SECOND`

```python
NOT_FITTED_SECOND = 'Not fitted, biomass-weighted rate:'
```

### `runners.growth_model.decorate_output_name`

```python
def decorate_output_name(
    base: str,
    *,
    metric: str | None = None,
    split: str | None = None,
    scope: str | None = None,
) -> str
```

``<base>_<metric-token>[_<scope>]_<split>.ext`` — the repo-wide output naming form.

``scope`` is the analysis scope (``whole_chamber``, ``interface_5um``) of a
single-experiment fit, between the metric and the split like every scoped
analysis; ``None`` — a study or a hand-given table, which
has no scope — leaves the name as it was.

ORDER MATTERS and is set by what `plots/` already does: the descriptor comes
first, then the qualifier, then the split. Leading with the metric
(`all_windows_greulich_model_fit_starveddrug.png`) sorts every file by trajectory
instead of by what it shows, and buries the subject.

growth_model used to write UN-TOKENED names (``greulich_model_fit.png``), which
is why `reanalyse` had to separate the two trajectories with an extra
``growth_model/<metric>/`` directory level *above* the split subdirs — a tree
shape no other analysis has. Tokening the filename the way `significance`
already does (``growth_rate_all_windows_anova_results_starveddrug.csv``) lets the
directory level go, so growth_model matches ``<analysis>/<split>/`` like
everything else.

**Args:**

- `base`: The undecorated file name, extension included (e.g. `greulich_model_fit.png`).
- `metric`: The metric column the file shows; `None` adds no metric token.
- `split`: The split label; sanitised into the suffix, `None` or empty adds none (an unsplit run).
- `scope`: The analysis scope; `None` adds none.

### `runners.growth_model.run_growth_model`

```python
def run_growth_model(
    df: Any,
    out_dir: Path,
    *,
    expt_config: str | None = None,
    metric: str = 'growth_rate',
    mic_threshold: float = DEFAULT_MIC_THRESHOLD,
    progress_callback: ProgressCallback | None = None,
    axis: GroupAxis | None = None,
    split_label: str | None = None,
    plots_dir: Path | None = None,
    fit: bool = True,
    scope: str | None = None,
) -> dict[str, Any]
```

Run the full growth model analysis on a (unified) growth DataFrame.

``scope`` is the analysis scope the frame describes, carried into every
filename (``decorate_output_name``); None for a study.

``plots_dir`` is where the growth-rate SUMMARY figures go. ``None`` (every
FriendChip caller) keeps them here, beside the fit whose
input they are; a separate directory is still honoured for a library caller.

``fit=False`` draws that summary family and nothing else. A split where the
dose does not apply (``baseline``/``starved`` — the drug is present only in
``starvedDrug``) gets no dose-response fit, but it still gets these figures
rather than being skipped whole. Normalising a split's rates to the chambers
that will later carry dose 0 is a CONTROL view, not a dose-response — it is how you see the
chambers were equivalent before the drug — so the fit's gate has no business
suppressing it.

``axis`` is the bound dose factor, used for the x-axis label. It defaults to
None (the Cm wording) because this entry point is also fed a unified
cross-experiment frame that has no single bound factor; a per-experiment
caller should always pass it, or a non-Cm dose is mislabelled.

df must contain: position, channel, growth_rate,
                 ``chloramphenicol_concentration``, date.
``mic_threshold`` is the inhibition cutoff (fraction of the drug-free
baseline) used for both the model-based and data-driven MIC.
Returns a stats dict with keys: plots_written, fit_status, mic.

**Args:**

- `df`: The growth table of one split (and one scope), with the columns listed above; a copy is used, the input is not modified. A frame whose ``split_label`` names more than one split raises `ValueError` (`refuse_pooled_splits`).
- `out_dir`: The directory every fit table and figure of this call is written to (created if needed).
- `expt_config`: The experiment type that names and colours each channel in the figures (a colour preset name, or the `ExperimentStyle` `resolve_expt_config` returns); `None` gives the role-not-declared labels. On a study (rows with cell identity) each cell type takes its identity record's colour, the preset's only where the rows carry none.
- `metric`: The growth-rate column to fit; a frame without it raises `ValueError`.
- `mic_threshold`: The inhibition cutoff for the model and data MIC, as a fraction of the drug-free baseline.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.
- `axis`: The bound dose factor, for the figures' axis labels.
- `split_label`: The split this frame is, carried into every file name; `None` for an unsplit run.
- `plots_dir`: Where the summary figures go; `None` puts them in `out_dir`.
- `fit`: `False` draws only the summary figures and fits nothing.
- `scope`: The analysis scope, carried into every file name.

### `runners.growth_model.splits_with_dose`

```python
def splits_with_dose(
    labels: list[str],
    config: Mapping[str, Any] | None,
) -> tuple[list[str], list[str]]
```

Split the label list into (fit these, skip these) by the dose factor's scope.

``analysis.factors.dose_splits`` declares which splits the dose applies to,
and fitting every split found would fit a Greulich dose-response in
splits where the drug is not present at all. When splits are sequential
MEDIA SWITCHES (``baseline`` → ``starved`` → ``starvedDrug``) and the drug
exists only in ``starvedDrug``, a position's dose label outside it is a
position-block identifier, useful only as a NOISE FLOOR for the drug effect.
Fitting an IC50 to it fits the noise floor. Measured over one corpus-wide
run: of 103 successful fits, all 37 in the drug-free splits had an unusable
IC50 while every usable one was in the drug split.

READ, never inferred from the split NAME — a name is not a declaration,
which is why the key exists. An empty or absent ``dose_splits`` means the
experiment has not declared one and every split is fitted as before: that is
the single-window design, not a licence to guess. Matching is
case-insensitive because configs say ``starvedDrug`` while the data's
``split_label`` is ``starveddrug``.

**Args:**

- `labels`: The split labels found in the data, as the table spells them.
- `config`: The experiment config (the loaded `friendchip_config.json`) or `None`; only `analysis.factors.dose_splits` is read, and `None` or no declaration keeps every split.

### `runners.growth_model.splits_with_dose_across_members`

```python
def splits_with_dose_across_members(
    labels: list[str],
    df: Any,
    config: Mapping[str, Any] | None,
) -> tuple[list[str], list[str], dict[str, str]]
```

``(fit these, skip these, {skipped label: reason})`` for a possibly-study frame.

A STUDY root holds a registry and outputs — no experiment config — so
``growth-model --base-dir`` reaches ``run_from_paths`` with ``config=None``,
``splits_with_dose``'s absent-declaration policy applies, and every split is
fitted. Experiments that individually declare only ``starvedDrug`` are correctly
skipped for ``baseline``/``starved`` per experiment and then FITTED there after
aggregation — the declaration is lost exactly where the pooling happens.

Precedence: a declaration on the config passed in wins (the per-experiment
run, unchanged). Otherwise each contributing member is asked, per split,
through the ``source_file`` provenance its own rows carry. The reconciliation
policy, stated rather than inferred:

* **No contributing member declares** → fit, exactly as before. Silence is
  the single-window design, never a licence to guess from the split's NAME.
* **Every declaring member includes the split** → fit.
* **Every declaring member excludes it** → skip; the dose is not there.
* **They disagree** → skip, naming the disagreement. Pooling a split where
  the drug is present for one experiment and absent for another is precisely
  what the per-experiment skip exists to prevent, and there is no defensible
  way to average across that.

**Args:**

- `labels`: The split labels found in the data.
- `df`: The (possibly cross-experiment) growth table; its `split_label` and `source_file` columns name which member each row came from. `None`, or a frame without those columns, keeps every split.
- `config`: The experiment config, or `None` for a study; a config that declares `analysis.factors.dose_splits` decides alone.

### `runners.growth_model.iter_channel_entries`

```python
def iter_channel_entries(
    section: Mapping[str, Any] | None,
) -> list[tuple[str | None, str, Any]]
```

``(split, channel, value)`` for a `fit_status`/`mic` map of EITHER shape.

`run_from_paths` returns a flat ``{channel: value}`` for an unsplit experiment
and a split-nested ``{split: {channel: value}}`` for a split one, and the shape
is not announced anywhere. The CLI summary assumed the flat one, so on every
split experiment it compared a whole channel dict against ``"fit ok"`` (never
equal, so each split printed as skipped even when all its fits succeeded) and
read ``mic_model`` off a channel map (so every split printed ``nan``) — a false
summary over correct output. This is the one door that tells the
two apart, so a caller renders what actually happened.

A split's value is a MAP of channels; a channel's value is a status string or a
MIC record. That is what distinguishes them, and it is checked per entry rather
than once, so a mixed result (a split that was skipped outright beside one that
fitted) still reads correctly.

**Args:**

- `section`: The `fit_status` or `mic` map of a `run_from_paths` result, flat or split-nested; `None` gives an empty list.

### `runners.growth_model.OutputDirNamedLikeScope`

```python
class OutputDirNamedLikeScope(ValueError)
```

A fit by path was given an output directory inside a directory named
like a scope; nothing was read further, written or removed.

### `runners.growth_model.scope_named_output_refusal`

```python
def scope_named_output_refusal(out_root: Path) -> str | None
```

Why an output directory named like a scope is refused, or ``None``.

``out_root`` is the directory a fit by path writes its ``growth_model/``
under (``--output-dir``). Named like a scope it is, in an experiment, the
growth_model stage's tree: the same file names, checked against a record
this command does not write, so the command never writes there, and `run_from_paths` refuses it alike.

**Args:**

- `out_root`: The directory whose ``growth_model/`` the fit would write to.

### `runners.growth_model.unscoped_table_refusal`

```python
def unscoped_table_refusal(
    data_path: Path,
    out_root: Path | None = None,
    *,
    has_scope_column: bool,
) -> str | None
```

Why a growth table given by path is refused, or ``None`` when it is not.

A table with no scope (no ``scope`` column, and a directory that is not a
scope directory) is fitted into ``growth_model/`` under un-tokened names,
and in a split without a dose its clear removes every fit file there. In an
experiment's analysis directory that folder holds the fits of the scope
tables fitted by path, so a fit that would be written there, or anywhere
below it (a scope directory's ``growth_model/`` included), is
refused before anything is read further, written or removed. A
table sitting there and fitted into a directory outside it is not.

**Args:**

- `data_path`: The growth table given by path.
- `out_root`: The directory whose ``growth_model/`` the fit would write to; ``None`` is the table's own directory.
- `has_scope_column`: Whether the table carries a ``scope`` column; a table that does is fitted per scope and is never refused here.

### `runners.growth_model.scoped_table_refusal`

```python
def scoped_table_refusal(
    data_path: Path,
    out_root: Path | None = None,
    *,
    has_scope_column: bool,
) -> str | None
```

Why a table with a ``scope`` column given by path is refused, or
``None`` when it is not.

Such a table (an aggregate) is fitted per scope into
``<root>/<scope>/growth_model/``, and each scope it does not carry has this
metric's earlier fits removed there. When ``<root>`` is an experiment's
analysis directory those are the growth_model stage's own fits, under the
same names and checked against a record this command does not write, so
the fit is refused before anything is written or removed, as a scope-named
``--output-dir`` is; so is a ``<root>`` anywhere
below one.

**Args:**

- `data_path`: The growth table given by path.
- `out_root`: The directory each scope's ``growth_model/`` would go under (``--output-dir``); ``None`` is the table's analysis root.
- `has_scope_column`: Whether the table carries a ``scope`` column; a table that does not is never refused here.

### `runners.growth_model.run_from_paths`

```python
def run_from_paths(
    data_path: Path,
    cm_path: Path | None = None,
    out_dir: Path | None = None,
    *,
    expt_config: str | None = None,
    metric: str = 'growth_rate',
    mic_threshold: float = DEFAULT_MIC_THRESHOLD,
    progress_callback: ProgressCallback | None = None,
    config: dict[str, Any] | None = None,
    source_dir: Path | None = None,
    scope: str | None = None,
    positions: Collection[int] | None = None,
    gate: ReplicateGate | None = None,
) -> dict[str, Any]
```

Load data from disk and run run_growth_model.

data_path: unified_growth_data.csv (already has ``chloramphenicol_concentration``)
           OR growth_data.csv (requires cm_path).
cm_path:   cm_concentrations.csv — only needed when data_path lacks
           ``chloramphenicol_concentration``.

**Args:**

- `data_path`: The growth table to fit: a single experiment's `growth_data.csv` or a study's `unified_growth_data.csv`. A missing file raises `FileNotFoundError`.
- `cm_path`: The legacy per-position dose table (`cm_concentrations.csv`), read only when the table has no dose column; `None` looks for one at the table's analysis root (the parent of a scope directory).
- `out_dir`: The output directory; `None` writes to `growth_model/` at the table's analysis root, or to `<scope>/growth_model/` there for a table with a `scope` column. A table holding several scopes gets one directory per scope, the scope inserted above `out_dir`'s last part. One experiment's scope table is written to `out_dir` itself, never a `<scope>/` level.
- `expt_config`: The experiment type that names and colours each channel in the figures; `None` gives the role-not-declared labels. On a study (rows with cell identity) each cell type takes its identity record's colour, the preset's only where the rows carry none.
- `metric`: The growth-rate column to fit.
- `mic_threshold`: The inhibition cutoff for the MIC, as a fraction of the drug-free baseline.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.
- `config`: The experiment config (the loaded `friendchip_config.json`) of a single-experiment fit; it sets the replicate gate, the dose axis and `analysis.factors.dose_splits`. `None` (a study) uses the study gate, groups by cell type and fits the aggregate's `dose` column.
- `source_dir`: The experiment's source directory, where the sample sheet and cell identity are read; `None` resolves the dose axis from the analysis root's parent and reads no cell identity, so no channel is split by cell type.
- `scope`: The analysis scope the table is; `None` fits each scope a `scope` column names, separately, and a table without that column takes the scope its directory names (`<analysis>/<scope>/growth_data.csv`), so the scope token is in every file name. A table with no scope at all whose fit would land in or below an experiment's analysis directory raises `UnscopedTableInAnalysisRoot`, nothing written or removed (`unscoped_table_refusal`); a table with a `scope` column whose scope directories would be in or below an experiment's raises `ScopedTableInAnalysisRoot` (`scoped_table_refusal`); and, with no `scope` given, an `out_dir` inside a directory named like a scope raises `OutputDirNamedLikeScope` (`scope_named_output_refusal`).
- `positions`: The position numbers whose rows are fitted, as if the table held no other; `None` fits every row. Only the experiment stage passes it, from ``positions.selected``: a study, or a table fitted by path, is never narrowed by an experiment's positions.
- `gate`: The replicate gate the fit is drawn under, the one the experiment stage built once for every scope and metric and names in its records; `None` builds it here from `config` (`replicate_gate`), or the study gate when `config` is `None`.

### `runners.growth_model.coupled_exclusions`

```python
def coupled_exclusions(stats: Mapping[str, Any]) -> dict[str | None, list[str]]
```

:func:`sparse_exclusions`' twin for the rows a partner's count left out
(the coupled gate).

**Args:**

- `stats`: A `run_from_paths` result (one scope's, or several under `scopes`).

### `runners.growth_model.gate_notes`

```python
def gate_notes(stats: Mapping[str, Any]) -> dict[str | None, dict[str, str]]
```

What each gate could not do, per scope (``None`` when the result is one
scope's) and per split: the ``sparse_gate_notes`` a `run_from_paths` result
carries (the sparse gate's "could not run" reason, the coupled gate's "not
applied" note). For a caller that runs several metrics and says
each note once.

**Args:**

- `stats`: A `run_from_paths` result (one scope's, or several under `scopes`).

### `runners.growth_model.sparse_exclusions`

```python
def sparse_exclusions(stats: Mapping[str, Any]) -> dict[str | None, list[str]]
```

The sparse channels a `run_from_paths` result left out, per scope (``None``
when the result is one scope's). For a caller that runs several metrics and
reports the exclusion once.

**Args:**

- `stats`: A `run_from_paths` result (one scope's, or several under `scopes`).

### `runners.growth_model.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Fit the Greulich dose-response for ONE experiment, from its config.

growth_model is also path-driven (``--base-dir`` / ``--growth-data``). Reached
only through a private CLI adapter, it would sit outside
``GROWTH_ANALYSIS_STAGE_ORDER`` — the list `run_pipeline.sh`, `friendchip
batch pipeline` and the SLURM `final` case all render from — and a batch
rerun would silently produce **no growth_model output anywhere**, because the
only caller that ran it is a command a batch never uses.

This is that adapter as a stage, so the one list reaches every consumer and
the stage writes a report `friendchip status` and `batch` can read. The
cross-experiment CLI is unchanged: it still fits a whole study from a path.

One fit per analysis scope growth_analysis wrote (``scopes_available``),
each into ``<scope>/growth_model/`` with its summary figures beside it — never pooled. The whole chamber decides
the stage's success; an interface scope that cannot be fitted is reported.
A metric column an interface scope's table does not carry (the cell-number
rate is whole-chamber only) skips that scope with the reason, rc=0; on the
whole chamber it fails the metric.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the dose factor, the replicate gate and the `growth_significance` metric and experiment type are read.
- `test`: Test mode (`--test`): fits the full run's `growth_data.csv` of each scope and the real scope record, with no reduction, and writes under `Growth_rates_analysis/Verifications/<scope>/growth_model/` instead of the real tree. Never the tables `growth_analysis --test` wrote: those keep one position per level, too few for a dose-response fit.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_model.no_dose_reason`

```python
def no_dose_reason(
    config: Mapping[str, Any],
    source_dir: Path,
    *,
    quiet: bool = False,
) -> str | None
```

Why a dose-response fit does not apply to this experiment, or None.

Set when the experiment's factors are KNOWN and no numeric, varying factor is
bound to the dose role (``dose`` unbound, ``"none"``, or a categorical or
constant factor). The stage and the path-driven ``growth-model --growth-data``
both skip at rc=0 on it, so neither fits the grouping factor in the dose's
place. With no factor table the fit detects the axis itself.

**Args:**

- `config`: The experiment config (``analysis.factors`` binds the roles).
- `source_dir`: The experiment's source directory, holding the sample sheet.
- `quiet`: True reads the sheet without logging its warnings, for the verifier: the stage logged them when it ran.

### `runners.growth_model.FACTOR_BINDINGS_KEY`

```python
FACTOR_BINDINGS_KEY = 'factor_bindings'
```

The ``_job.json`` key naming the factors ``group_by`` and ``dose`` resolved to.

### `runners.growth_model.REPLICATE_GATE_KEY`

```python
REPLICATE_GATE_KEY = 'replicate_gate'
```

The records' key naming the replicate gate the fit ran with (`replicate_gate_record`): a declared exclusion or another threshold changes the fit, and can regroup its curves, without touching ``growth_data.csv``, so a fit drawn under another gate is stale. That includes a reworded exclusion reason: the figures' foot caption names each declared position with its reason (`active_exclusions`), so the outputs carry the old text.

### `runners.growth_model.RUN_RECORD_NAME`

```python
RUN_RECORD_NAME = '_growth_model_run.json'
```

The run's own record at ``<scope>/growth_model/``: every directory it wrote a ``_job.json`` into. Without it the verifier could only check the records it happened to FIND, so a deleted ``<split>/`` directory verified clean.

### `runners.growth_model.SKIP_RECORD_NAME`

```python
SKIP_RECORD_NAME = '_growth_model_skipped.json'
```

Written into the output dir when every metric's fit refused the data.

### `runners.growth_model.verify_growth_model_outputs`

```python
def verify_growth_model_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check the Greulich fit against the record THIS run wrote beside it.

[INV-11] mirrors ``run``: the same output root (``Verifications/`` under
``--test``), and the same SKIP — a categorical axis has no dose, so run
returns rc=0 having written nothing and the verifier must agree rather than
report the absent directory as a loss.

Outputs here are never cleared, so an existence check gets strictly more
permissive with time: last week's fit satisfies this week's verifier. Hence
``manifest_contradicts_disk`` on the ``_job.json`` ``run`` writes last.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Check what a `test=True` run writes (the fit of each scope's full table, under `Growth_rates_analysis/Verifications/<scope>/growth_model/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.growth_movies`

Growth movies runner.

### `runners.growth_movies.MOVIES_DIR_NAME`

```python
MOVIES_DIR_NAME = 'movies'
```

### `runners.growth_movies.BLACK`

```python
BLACK = (0.0, 0.0, 0.0)
```

### `runners.growth_movies.LIGHT_GRAY`

```python
LIGHT_GRAY = (0.75, 0.75, 0.75)
```

### `runners.growth_movies.NONINTERFACE_TINT_MIX`

```python
NONINTERFACE_TINT_MIX = 0.5
```

Share of the channel's own colour in a NON-INTERFACE cell's tint (the rest is LIGHT_GRAY). One grey for both channels made identity invisible exactly where a viewer judges segmentation by channel: on one experiment the grey cells in a corner of a chamber were read as "uncoloured GFP cells" and were mCherry cells beyond 15 um of any partner. Greyed on purpose - the growth ramp on interface cells must stay the only saturated colour in the frame.

### `runners.growth_movies.NONINTERFACE_LIGHTNESS`

```python
NONINTERFACE_LIGHTNESS = 20.0
```

The CIE lightness L* (0 black, 100 white) every NON-INTERFACE cell is drawn at, whatever its strain's colour and the brightness scale. The tint used to keep LIGHT_GRAY's lightness, so under an absolute window, where slow interface cells draw dark, the cells the caption calls faint were the lightest in the frame of the movie. 20 sits above `GHOST_UNMEASURED` (about 10) and below the middle of a bright strain colour's growth ramp.

### `runners.growth_movies.GHOST_UNMEASURED`

```python
GHOST_UNMEASURED = (0.1, 0.1, 0.11)
```

A cell with NO growth measurement at this frame — distinct from both the background (black) and the interface grey, and darker than any measured cell.

### `runners.growth_movies.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``. Declared, not inferred by symbol grep — that mis-classified ``tracking`` and ``data_quality``. Kept honest by a rule in the maintainers' test suite.

### `runners.growth_movies.ramp_colour`

```python
def ramp_colour(
    base: tuple[float, float, float],
    growth: float,
    lo: float = 0.0,
    hi: float = 1.0,
) -> tuple[float, float, float]
```

``base`` dimmed by where ``growth`` falls in the window ``[lo, hi]``.

The position in the window is clamped to [0, 1] and mapped to a brightness
of 0.1 … 1.0, which multiplies each channel: growth at or below ``lo`` draws
at a tenth of the base colour, at or above ``hi`` at the full base colour.
Brightness only — the hue and saturation of ``base`` are kept. A zero-width
window puts every cell at the floor.

**Args:**

- `base`: The full-brightness RGB colour, each channel in [0, 1].
- `growth`: The cell's growth rate, in h⁻¹.
- `lo`: Bottom of the brightness window (h⁻¹); growth at or below it draws at the floor. Default 0.0.
- `hi`: Top of the brightness window (h⁻¹); growth at or above it draws at full brightness. Default 1.0.

### `runners.growth_movies.SHIPPED_PERCENTILE_RANGE`

```python
SHIPPED_PERCENTILE_RANGE = (5.0, 95.0)
```

The percentile pair `growth_movies.brightness_scale.range` ships with. It is percentiles in `hybrid` and `percentile`; in `absolute` the same key is an h⁻¹ window, where this pair would draw every cell at the dimmest level.

### `runners.growth_movies.ABSOLUTE_DEFAULT_WINDOW`

```python
ABSOLUTE_DEFAULT_WINDOW = (0.0, 0.7)
```

The h⁻¹ window `absolute` uses while `range` is still `SHIPPED_PERCENTILE_RANGE` (a config whose mode alone was switched), or is absent or unreadable.

### `runners.growth_movies.absolute_window_note`

```python
def absolute_window_note(config: Mapping[str, Any] | None) -> str | None
```

The sentence saying `absolute` mode replaced the default percentile range.

`None` unless the mode is `absolute` and `range` is still
`SHIPPED_PERCENTILE_RANGE`. Each movie runner logs it once per run.

**Args:**

- `config`: The experiment config, read for `growth_movies.brightness_scale`.

### `runners.growth_movies.slot_ramp_colour`

```python
def slot_ramp_colour(
    slot: str,
    growth: float,
    expt_config: str | None,
    lo: float,
    hi: float,
) -> tuple[float, float, float]
```

The growth ramp (`ramp_colour`) on ``slot``'s preset colour.

**Args:**

- `slot`: The renderer slot (`A` or `B`) whose base colour is ramped.
- `growth`: The cell's growth rate, in h⁻¹.
- `expt_config`: The colour style: normally a `slot_style` keyed by renderer slot; a bare style or preset name fills the slots with its channels in display order.
- `lo`: Bottom of the brightness window (h⁻¹).
- `hi`: Top of the brightness window (h⁻¹).

### `runners.growth_movies.noninterface_tint`

```python
def noninterface_tint(slot: str, expt_config: str | None) -> tuple[float, float, float]
```

The faint strain tint of a cell OUTSIDE the interaction radius.

LIGHT_GRAY carrying ``NONINTERFACE_TINT_MIX`` of the slot's base colour, so
a non-interface cell still says which strain it is without competing with
the growth ramp drawn on the interface cells, then scaled in linear light
to the lightness ``NONINTERFACE_LIGHTNESS`` (the hue kept). Every far cell is
drawn equally dark whatever the strain's colour and the brightness window,
below the middle of a bright strain colour's growth ramp.

**Args:**

- `slot`: The renderer slot (`A` or `B`) whose base colour tints the grey.
- `expt_config`: The colour style: normally a `slot_style` keyed by renderer slot; a bare style or preset name fills the slots with its channels in display order.

### `runners.growth_movies.cell_colour`

```python
def cell_colour(
    label: int,
    slot: str,
    expt_config: str | None,
    *,
    t: int | None = None,
    rates: Mapping[tuple[int, int], float] | None = None,
    proximity: Mapping[tuple[int, int], bool] | None = None,
    window: tuple[float, float] = (0.0, 1.0),
    tint_far_cells: bool = False,
) -> tuple[float, float, float]
```

The colour one labelled cell is drawn in at stack index ``t``.

First match wins:

1. label 0 is background → black;
2. ``proximity`` given (interface movies) and the cell is not marked as near a partner
   at ``t`` → the slot's `noninterface_tint` when ``tint_far_cells``, else
   the ramp at zero growth;
3. no ``rates`` mapping at all → the ramp at zero growth (a flat colouring);
4. a rate recorded for ``(label, t)`` → the ramp at that rate;
5. otherwise → `GHOST_UNMEASURED`.

An EMPTY ``rates`` mapping is not "no mapping": it says the channel measured
nothing, so every cell is a ghost. The ramp uses ``window``,
the slot's own brightness window.

**Args:**

- `label`: The cell's label id in the mask frame; 0 is background.
- `slot`: The renderer slot (`A` or `B`) the cell belongs to.
- `expt_config`: The colour style: normally a `slot_style` keyed by renderer slot; a bare style or preset name fills the slots with its channels in display order.
- `t`: The stack index of the frame; `None` (default) skips the proximity test and the rate lookup, so the cell draws as a ghost unless `rates` is `None`.
- `rates`: The slot's `{(label id, stack index): rate}` map in h⁻¹; `None` (default) draws every cell at zero growth, an empty map draws every cell as a ghost.
- `proximity`: The slot's `{(label id, stack index): near a partner}` map for interface movies; `None` (default) means no interface selection.
- `window`: The slot's `(lo, hi)` brightness window in h⁻¹ (default `(0.0, 1.0)`).
- `tint_far_cells`: Draw a cell away from the interface in the slot's `noninterface_tint` instead of the ramp at zero growth (default `False`).

### `runners.growth_movies.label_edges`

```python
def label_edges(labels: np.ndarray) -> np.ndarray
```

Boolean mask of every cell pixel that touches something other than its cell.

A pixel with a non-zero label is an edge when any of its four orthogonal
neighbours carries a different label or lies outside the frame. The line is
one pixel thick and INSIDE each cell, so two touching cells each mark their
own side; background is never an edge.

**Args:**

- `labels`: A 2-D integer label image (0 = background).

### `runners.growth_movies.render_growth_frame`

```python
def render_growth_frame(
    t: int,
    labels_a: np.ndarray,
    labels_b: np.ndarray,
    expt_config: str | None,
    out_dir: str,
    *,
    window_a: tuple[float, float] = (0.0, 1.0),
    window_b: tuple[float, float] = (0.0, 1.0),
    rates_a: Mapping[tuple[int, int], float] | None = None,
    rates_b: Mapping[tuple[int, int], float] | None = None,
    proximity_a: Mapping[tuple[int, int], bool] | None = None,
    proximity_b: Mapping[tuple[int, int], bool] | None = None,
    tint_far_cells: bool = False,
    caption: str | None = None,
) -> None
```

Colour one pair of label frames by growth and write it as ``frame_<t>.png``.

Each slot's cells are coloured by `cell_colour` with that slot's rates,
proximity map and window; the two are composited by `_two_slot_composite`
and written by `_write_frame_png` (upscaled, optional caption strip inside
the frame). Shared with `growth_radius_movies`, which passes the proximity
maps, ``tint_far_cells=True`` and a caption.

**Args:**

- `t`: The stack index of the frame; also the number in the written `frame_<t>.png`.
- `labels_a`: Slot A's 2-D label frame.
- `labels_b`: Slot B's 2-D label frame, the same shape.
- `expt_config`: The colour style: normally a `slot_style` keyed by renderer slot; a bare style or preset name fills the slots with its channels in display order.
- `out_dir`: Directory the PNG is written into.
- `window_a`: Slot A's `(lo, hi)` brightness window in h⁻¹ (default `(0.0, 1.0)`).
- `window_b`: Slot B's `(lo, hi)` brightness window in h⁻¹ (default `(0.0, 1.0)`).
- `rates_a`: Slot A's `{(label id, stack index): rate}` map, as `cell_colour` reads it (default `None`).
- `rates_b`: Slot B's `{(label id, stack index): rate}` map, as `cell_colour` reads it (default `None`).
- `proximity_a`: Slot A's interface map, as `cell_colour` reads it; `None` (default) for a whole-chamber movie.
- `proximity_b`: Slot B's interface map, as `cell_colour` reads it; `None` (default) for a whole-chamber movie.
- `tint_far_cells`: Passed to `cell_colour`: tint cells away from the interface rather than drawing them at zero growth (default `False`).
- `caption`: Text drawn in a strip inside the frame; `None` (default) draws none.

### `runners.growth_movies.render_unfiltered_frame`

```python
def render_unfiltered_frame(
    t: int,
    labels_a: np.ndarray,
    labels_b: np.ndarray,
    colour_a: tuple[float, float, float],
    colour_b: tuple[float, float, float],
    out_dir: str,
) -> None
```

One frame in fixed slot colours (no rates, tints or ghosts) as ``frame_<t>.png``.

**Args:**

- `t`: The stack index of the frame; also the number in the written `frame_<t>.png`.
- `labels_a`: Slot A's 2-D label frame.
- `labels_b`: Slot B's 2-D label frame, the same shape.
- `colour_a`: The RGB (each in [0, 1]) every slot A cell is filled with.
- `colour_b`: The RGB (each in [0, 1]) every slot B cell is filled with.
- `out_dir`: Directory the PNG is written into.

### `runners.growth_movies.MovieNotWritten`

```python
class MovieNotWritten(RuntimeError)
```

A movie this call was asked to write was not written (frame or encode failure).

Raised rather than returned: `run` already turns a raising render into a
named failure with no record, and a return value is what both renderers used
to drop. An older movie on disk stays there — the encoder
publishes atomically — but it is never recorded as this run's.

### `runners.growth_movies.render_unfiltered_movie`

```python
def render_unfiltered_movie(
    labels_a: np.ndarray | None,
    labels_b: np.ndarray | None,
    out_file: str,
    expt_config: str | None,
    *,
    config: Mapping[str, Any] | None = None,
    frames_a: np.ndarray | None = None,
    frames_b: np.ndarray | None = None,
) -> None
```

Every cell in its slot's fixed preset colour, one frame per stack index.

``frames_a``/``frames_b`` are the stacks' absolute frame numbers; two that
disagree raise `ValueError` (`_check_frame_numbers`). A frame that fails to
render, or an encode that writes nothing, raises `MovieNotWritten`.

**Args:**

- `labels_a`: Slot A's label stack (frames × height × width); `None` renders nothing.
- `labels_b`: Slot B's label stack, the same shape; `None` renders nothing.
- `out_file`: Path of the MP4 to write.
- `expt_config`: The colour style: normally a `slot_style` keyed by renderer slot; a bare style or preset name fills the slots with its channels in display order.
- `config`: The experiment config, read for the frame-render worker sizing and `movies.gpu_encode`; `None` (default) uses the defaults.
- `frames_a`: Absolute frame number of each plane of `labels_a`; `None` when unknown.
- `frames_b`: Absolute frame number of each plane of `labels_b`; `None` when unknown.

### `runners.growth_movies.render_growth_movie`

```python
def render_growth_movie(
    labels_a: np.ndarray | None,
    labels_b: np.ndarray | None,
    out_file: str,
    expt_config: str | None,
    rates_a: dict[tuple[int, int], float] | None = None,
    rates_b: dict[tuple[int, int], float] | None = None,
    *,
    config: Mapping[str, Any] | None = None,
    frames_a: np.ndarray | None = None,
    frames_b: np.ndarray | None = None,
) -> dict[str, float]
```

The growth-rate movie of two label stacks, one frame per stack index.

``rates_a``/``rates_b`` are the (smoothed) ``{(label id, stack index): rate}``
maps; ``None`` is taken as "measured nothing", so every cell draws as a
ghost. Each slot's brightness window comes from its own map
(`_brightness_window`). Returns per slot the mean of the non-negative rates
(0.0 when none, and for stacks that cannot be drawn). Two stacks whose recorded
frame numbers disagree raise `ValueError`; a frame that fails to render, or an
encode that writes nothing, raises `MovieNotWritten`.

**Args:**

- `labels_a`: Slot A's label stack (frames × height × width); `None` renders nothing.
- `labels_b`: Slot B's label stack, the same shape; `None` renders nothing.
- `out_file`: Path of the MP4 to write.
- `expt_config`: The colour style: normally a `slot_style` keyed by renderer slot; a bare style or preset name fills the slots with its channels in display order.
- `rates_a`: Slot A's (smoothed) rate map in h⁻¹ (default `None`, measured nothing).
- `rates_b`: Slot B's (smoothed) rate map in h⁻¹ (default `None`, measured nothing).
- `config`: The experiment config, read for `growth_movies.brightness_scale`, the frame-render worker sizing and `movies.gpu_encode`; `None` (default) uses the defaults.
- `frames_a`: Absolute frame number of each plane of `labels_a`; `None` when unknown.
- `frames_b`: Absolute frame number of each plane of `labels_b`; `None` when unknown.

### `runners.growth_movies.StitchedLineage`

```python
class StitchedLineage(tuple)
```

Fields:

```python
frames: np.ndarray | None
omitted_splits: tuple[str, ...]
split_starts: tuple[int, ...]
segment_breaks: dict[int, tuple[int, ...]]
```

``(labels, sliding_window, frame_map)`` plus the frame identity behind them.

It unpacks as the 3-tuple every caller has always received. A caller (or a
test stub) that hands back a PLAIN 3-tuple is read by `_stitched_identity`
as unnumbered — the legacy positional path — never as numbered.

``frames`` is the absolute frame number of every stack index, or ``None``
when the retained stack is not fully numbered (a pre-absolute-numbering
output, or a mix). ``omitted_splits`` names each lineage directory that was
asked for and is NOT in the stack; every other field describes
only what was retained, so the four always agree with each other.
``split_starts`` is the stack index at which each retained split begins
(``(0)`` for one split): track ids repeat per split, so a per-label
operation along the stack must not cross them.
``segment_breaks`` maps a label to the stack indices where a new jump-gate
segment of it begins, which a smoothing window must not cross either.

### `runners.growth_movies.ChannelStack`

```python
@dataclass(frozen=True)
class ChannelStack
    # constructor: __init__(
    labels: np.ndarray,
    sliding_window: dict[tuple[int, int], float],
    frames: np.ndarray | None = None,
    split_starts: tuple[int, ...] = (),
    segment_breaks: Mapping[int, tuple[int, ...]] = dict(),
) -> None
```

Fields:

```python
labels: np.ndarray
sliding_window: dict[tuple[int, int], float]
frames: np.ndarray | None = None
split_starts: tuple[int, ...] = ()  # Stack index where each stitched split begins (empty: one split).
segment_breaks: Mapping[int, tuple[int, ...]] = field(default_factory=dict)  # Label -> stack indices where a new jump-gate segment of it begins.
```

One channel's label stack, its growth keys and its frame identity.

``sliding_window`` is keyed ``(trackID, index into labels)``; ``frames`` holds
the absolute frame number of each index, or ``None`` for an output written
before absolute numbering.

#### `runners.growth_movies.ChannelStack.head`

```python
def head(n: int) -> ChannelStack
```

The first ``n`` planes, with the growth keys and frames that go with them.

### `runners.growth_movies.smooth_channel_rates`

```python
def smooth_channel_rates(
    stack: ChannelStack,
    window: int,
    method: str,
    min_obs: int,
) -> dict[tuple[int, int], float]
```

A channel stack's rates smoothed for the movie: the ONE call both runners make.

Within a split and within a jump-gate segment of a label, never across either, so a runner cannot pass one boundary and forget the
other.

**Args:**

- `stack`: The channel's stack: its `{(label id, stack index): rate}` map, split starts and jump-gate segment breaks.
- `window`: The smoothing window, in stack entries of one label; 1 or less leaves the rates unchanged (`growth_movies.movie_smoothing_window`).
- `method`: `median`, `ema`, or anything else for the mean (`growth_movies.movie_smoothing_method`).
- `min_obs`: The fewest non-NaN values a window needs; with fewer the entry keeps its own rate (`growth_movies.movie_smoothing_min_obs`).

### `runners.growth_movies.ChannelAlignment`

```python
@dataclass(frozen=True)
class ChannelAlignment
    # constructor: __init__(
    stacks: dict[str, ChannelStack],
    frame_map: dict[int, int],
    dropped: dict[str, int],
    refused: str | None = None,
) -> None
```

Fields:

```python
stacks: dict[str, ChannelStack]
frame_map: dict[int, int]
dropped: dict[str, int]
refused: str | None = None
```

Outcome of `_align_channel_stacks`.

``stacks`` share one timeline (index ``i`` is the same acquisition in each);
``frame_map`` is absolute frame → index on it (empty when unnumbered);
``dropped`` counts, per channel, the frames that were not on it. ``refused``
is the stated reason when no shared timeline exists — ``stacks`` is then
empty, and nothing may be rendered from these inputs.

### `runners.growth_movies.MOVIES_MANIFEST_NAME`

```python
MOVIES_MANIFEST_NAME = '_movies_manifest.json'
```

### `runners.growth_movies.OTHER_DEFINITION_REASON`

```python
OTHER_DEFINITION_REASON = ...
```

Why a movie recorded under another definition is rendered again, once.

### `runners.growth_movies.MovieRecord`

```python
class MovieRecord(NamedTuple)
```

Fields:

```python
inputs: list[Path]
params: dict[str, Any]
```

What ONE movie is drawn from, to compare with what it was drawn from before.

``params`` holds the resolved values its frames show, never a file that holds
every split's rows, and an ``output_definition``.

### `runners.growth_movies.MovieRecords`

```python
class MovieRecords
    # constructor: __init__(
    movies_dir: Path,
    *,
    stage: str,
    schema_version: int,
    keep: bool = True,
) -> None
```

One movie directory's ``_movies_manifest.json``, true at every moment of a run.

The one resume decision of both movie stages and the one writer of the record
([INV-21]). A movie's entry leaves the file BEFORE the movie may be replaced
(`begin`) and returns once the new one is on disk (`finish`), so a run killed or
failed part-way vouches for nothing it did not finish and keeps what it did.
The directory holds every position's movie: an entry this run never asks about
stays as it was, while its file does (`close`).

**Args:**

- `movies_dir`: The directory holding the movies and their record.
- `stage`: The stage name the record carries.
- `schema_version`: The record's ``schema_version``.
- `keep`: ``False`` for a run that writes no record (``--test``).

#### `runners.growth_movies.MovieRecords.item_is_complete`

```python
def item_is_complete(name: str, record: MovieRecord, *, force: bool) -> ResumeDecision
```

May the movie ``name`` be reused? The question run, plan and verify ask.

#### `runners.growth_movies.MovieRecords.contradictions`

```python
def contradictions(records: Mapping[str, MovieRecord]) -> dict[str, str]
```

``{movie: reason}`` for each recorded movie of ``records`` that a re-run
would render again: the verifier's half of `item_is_complete`.

#### `runners.growth_movies.MovieRecords.begin`

```python
def begin(*names: str) -> None
```

This run sets out to replace ``names``: nothing vouches for them now.

#### `runners.growth_movies.MovieRecords.finish`

```python
def finish(name: str) -> None
```

``name`` was rendered from what `item_is_complete` was asked about, and is on disk.

Its entry also names the code that drew it (`code_stamp`), outside the
comparison: a movie kept later keeps the entry it was drawn under, and
`friendchip status` names one another version drew.

#### `runners.growth_movies.MovieRecords.drop`

```python
def drop(*names: str) -> list[str]
```

Remove the entries of ``names`` this run had in scope and did not draw;
returns the ones there were. Writes nothing when there are none.

#### `runners.growth_movies.MovieRecords.describe`

```python
def describe(extra: Mapping[str, Any]) -> None
```

What the stage says of the whole directory, beside the items. Written
only when it is not what the record already says.

#### `runners.growth_movies.MovieRecords.close`

```python
def close() -> None
```

Drop the entries whose movie is gone, whoever rendered it.

### `runners.growth_movies.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many positions x splits a re-run would KEEP, and how many it re-renders.

Read by ``friendchip plan``. The jobs, each movie's record
and the verdict on it are the render loop's own (`_drawn_lineages`,
`_movie_records`, `MovieRecords.item_is_complete`). A position's split is kept
only when each of its movies is, the unfiltered one included.

``skip_movies`` is reported as a note: with movies switched off this stage
renders none, and "0 to skip" would read as "nothing already done".

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the `growth_movies` section and `paths.source_directory` are read.
- `test`: Preview the test-mode run, which never resumes: the answer is a note that every movie re-renders into `Growth_rates_analysis/Verifications/whole_chamber/movies/`, not a count.

### `runners.growth_movies.shown_slots`

```python
def shown_slots(
    style: Any,
    slots: Mapping[str, SplitLineage],
) -> dict[str, dict[str, Any]]
```

``{slot: the channel drawn in it, its colour, the frames it is cut to}``.

The resolved half of a movie's record that no input file carries: which
channel is drawn over which, the colour its cells take at this position (the
sheet's, so a changed cell type renders again), and the window that picks a
split's planes out of a whole-movie stack (``None`` on a stack of its own).

**Args:**

- `style`: The position's `slot_style`.
- `slots`: Renderer slot -> the lineage outputs drawn in it.

### `runners.growth_movies.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Create per-position growth-rate movies.

Reads MIDAP HDF5 files + updated CSVs from Tracking/PosNN/&lt;Channel>/lineage/.
Writes movies to Growth_rates_analysis/whole_chamber/movies/. The summary
figures that used to be drawn here are growth_analysis's.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Test mode (`--test`): only the first position (the first in `positions.selected` as written, else the first `PosNN` directory), each split's stacks cut to their first `_TEST_FRAMES` (10) frames, each movie drawn and encoded from those frames into `Growth_rates_analysis/Verifications/whole_chamber/movies/` after the earlier test movies there are cleared; no resume record is read or written.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_movies.verify_growth_movies_outputs`

```python
def verify_growth_movies_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check that output directories exist and contain expected files.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Check the output root a `test=True` run writes (`Growth_rates_analysis/Verifications/whole_chamber/movies/`) instead of the real one; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.growth_of`

### `runners.growth_of.OPTICAL_FLOW_GR_DIR_NAME`

```python
OPTICAL_FLOW_GR_DIR_NAME = 'Optical_flow_GR'
```

### `runners.growth_of.FlowAlignment`

```python
@dataclass
class FlowAlignment
    # constructor: __init__(
    fx: np.ndarray,
    fy: np.ndarray,
    mask_files: list[Path],
    mask_frame_numbers: list[int],
    pair_starts: list[int],
    stride: int | None,
    dropped: dict[str, list[tuple[int, int]]] = dict(),
) -> None
```

Fields:

```python
fx: np.ndarray
fy: np.ndarray
mask_files: list[Path]
mask_frame_numbers: list[int]
pair_starts: list[int]
stride: int | None
dropped: dict[str, list[tuple[int, int]]] = field(default_factory=dict)
```

Flow fields matched to mask pairs by absolute frame identity.

``fx[k]``/``fy[k]`` measure the pair
``(mask_frame_numbers[pair_starts[k]], mask_frame_numbers[pair_starts[k] + 1])``.
``mask_files`` holds only masks that take part in a kept pair, in frame order;
two neighbours in it are a pair only if listed in ``pair_starts``.

#### `runners.growth_of.FlowAlignment.pairs`

```python
@property
pairs: list[tuple[int, int]]
```

*No docstring.*

#### `runners.growth_of.FlowAlignment.n_dropped`

```python
@property
n_dropped: int
```

*No docstring.*

### `runners.growth_of.verify_outputs`

```python
def verify_outputs(config: Mapping[str, Any], *, test: bool = False) -> dict[str, Any]
```

Thin wrapper so ``registry.verify_stage`` can call verification with just config.

Without it the registry falls back to matching ``verify_growth_of_outputs`` by
name and calls it with ``(config)``, which takes three positional arguments — so
`friendchip verify growth_of` raised TypeError rather than verifying anything
(measured 2026-08-13; it had never worked). Resolves the same scope ``run``
produces, including the test-mode reduction, per [INV-11].

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); with `growth_of.enabled` false the check returns complete with a note; otherwise `paths.source_directory`, the position, channel and split selections and the `growth_of` geometry are read.
- `test`: Check what a `test=True` run writes (the highest-numbered position and the first selected split, flows from `Optical_flow_analysis/Verifications/`, rates under `Optical_flow_GR/Verifications/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

### `runners.growth_of.verify_growth_of_outputs`

```python
def verify_growth_of_outputs(
    gr_root: Path,
    jobs: list[tuple[str, str, str, str]],
    analysis_type: str,
    *,
    config: Mapping[str, Any] | None = None,
    of_root: Path | None = None,
    geometry: GrowthOfGeometry | None = None,
) -> dict[str, Any]
```

Verify one growth-rates file per job, mirroring run's output scope.

``jobs`` is the exact ``(pos, analysis_dirname, channel, split_name)``
list run iterates — already filtered to selected channels and (in test mode)
the reduced position/split set — so verification never expects outputs run did
not attempt. The file lives in the split subdirectory when ``split_name`` is set,
and is ``growth_rates_xROI.txt`` in multi-ROI mode (matching _process_multi_roi).
A cross-product over flat mask/pairing/channel lists would falsely report missing
outputs whenever splits are used or a channel lacks OF data.

**Args:**

- `gr_root`: The growth-rates root (`Optical_flow_GR/`, or its `Verifications/` for a test run).
- `jobs`: The `(position, analysis_dirname, channel, split_name)` jobs `run` iterates; `split_name` `""` is unsplit.
- `analysis_type`: `growth_of`'s analysis type; `"multi"` expects `growth_rates_xROI*.txt`, anything else `growth_rates*.txt`.
- `config`: The experiment config; with `of_root`, used to rebuild each job's inputs and parameters for the manifest check. `None` checks each manifest against disk without them.
- `of_root`: The optical-flow root the rates were computed from (`Optical_flow_analysis/`, or its `Verifications/`); `None` skips the inputs and parameters check, as for `config`.
- `geometry`: `growth_of`'s resolved geometry; `None` resolves it from `config` when `config` and `of_root` are both given.

### `runners.growth_of.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Growth rates from the biomass flux across each chamber's opening.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `growth_of.enabled` (a disabled stage returns rc=0 with a note), `paths.source_directory`, the position, channel and split selections and the `growth_of` geometry are read.
- `test`: Test mode (`--test`): only the highest-numbered position and the first selected split; reads the flows `optical_flow --test` wrote (`Optical_flow_analysis/Verifications/`) and writes under `Optical_flow_GR/Verifications/` instead of the real tree.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

## `friendchip.runners.growth_radius_analysis`

Growth rate vs partner-proximity radius correlation runner.

### `runners.growth_radius_analysis.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``. Declared, not inferred by symbol grep — that mis-classified ``tracking``'s local ``_split_is_complete``. Kept honest by a rule in the maintainers' test suite.

### `runners.growth_radius_analysis.MARKER_STYLE_CYCLE`

```python
MARKER_STYLE_CYCLE = ['o', 's', 'D', '^', 'v', 'P', 'X', '+', 'x']
```

### `runners.growth_radius_analysis.DEFAULT_RADIUS_RANGE_UM`

```python
DEFAULT_RADIUS_RANGE_UM = (1.3, 26.0)
```

The sweep in MICRONS (`radius_range_um` / `radius_step_um`).

### `runners.growth_radius_analysis.DEFAULT_RADIUS_STEP_UM`

```python
DEFAULT_RADIUS_STEP_UM = 2.6
```

### `runners.growth_radius_analysis.DEFAULT_DENSITY_TOLERANCE`

```python
DEFAULT_DENSITY_TOLERANCE = 1.0
```

### `runners.growth_radius_analysis.DEFAULT_OUTPUT_PREFIX`

```python
DEFAULT_OUTPUT_PREFIX = 'partner_fraction_radius'
```

### `runners.growth_radius_analysis.NEIGHBOURHOOD_FRAME_STRIDE`

```python
NEIGHBOURHOOD_FRAME_STRIDE = 15
```

Every Nth frame the centroid (point-pattern) analytics sample: a constant since `growth_radius_analysis.mixing_frame_stride` was retired with the mixing index, whose default it is, so a sweep measured under that default is reused.

### `runners.growth_radius_analysis.MIN_PEAK_POSITIONS`

```python
MIN_PEAK_POSITIONS = 2
```

Positions that must contribute at a radius for its mean annulus correlation to be the peak: one position is one chamber, not a replicate.

### `runners.growth_radius_analysis.TEST_MAX_RADII`

```python
TEST_MAX_RADII = 5
```

### `runners.growth_radius_analysis.INTERACTION_INDEX_STEM`

```python
INTERACTION_INDEX_STEM = 'interaction_index'
```

### `runners.growth_radius_analysis.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many splits a re-run would REUSE, and how many it would recompute.

Read by ``friendchip plan``. The unit here is the SPLIT,
not the position: this stage's only reused outputs are the per-split raw and
correlations CSVs, and the measurement that produces them is all-or-nothing
across the split's positions. Counting positions would imply a granularity
the resume does not have.

Scope comes from ``_resolve_split_scope`` — shared with ``run`` — and the
verdict from the same ``job_is_complete`` with the same ``owns_dir=False``,
the same ``_measurement_inputs``/``_measurement_params``, through the one
``_sweep_reuse_decision`` ``run`` asks (both CSVs there, the per-level views
record, no moved grouping level).

Test mode and ``--force`` both make the answer "recompute everything" by
construction, and are reported as a note rather than as a redo count: neither
is a statement about what is on disk.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Preview the test-mode run, which never resumes: the answer is a note that every split is recomputed, not a count.

### `runners.growth_radius_analysis.RADIUS_SOURCE_CORR_LENGTH`

```python
RADIUS_SOURCE_CORR_LENGTH = 'lambda'
```

### `runners.growth_radius_analysis.RADIUS_SOURCE_PEAK`

```python
RADIUS_SOURCE_PEAK = 'peak'
```

### `runners.growth_radius_analysis.RADIUS_SOURCE_MANUAL`

```python
RADIUS_SOURCE_MANUAL = 'manual'
```

### `runners.growth_radius_analysis.RADIUS_SOURCE_REFUSED`

```python
RADIUS_SOURCE_REFUSED = 'refused'
```

No radius could be measured for this group. A row is still written so the refusal is *stated* — an omitted row is indistinguishable from a group that was never present, and in `growth_radius_movies` it would silently borrow another level's radius via the any-level fallback.

### `runners.growth_radius_analysis.AUTO_CONDITION`

```python
AUTO_CONDITION = 'auto'
```

The derived distance condition, RETIRED (decision 1): distances are the configured `distances_microns` only. A bundle an earlier run wrote under this name is removed by `_retire_auto_condition`.

### `runners.growth_radius_analysis.PARTNER_FRACTION_N_BINS`

```python
PARTNER_FRACTION_N_BINS = 10
```

FIXED partner-fraction bin edges for the per-condition table below. Fixed, not quantile: quantile bins per (channel, level) are useless across replicates — each experiment would put its bin centres somewhere else, and a study cannot average curves whose x differs. Equal bins over [0, 1]; a cell whose neighbourhood is all partner sits in the last one (the right edge is closed).

### `runners.growth_radius_analysis.PARTNER_FRACTION_BIN_EDGES`

```python
PARTNER_FRACTION_BIN_EDGES: tuple[float, ...] = ...
```

### `runners.growth_radius_analysis.PARTNER_FRACTION_BINS_STEM`

```python
PARTNER_FRACTION_BINS_STEM = 'partner_fraction_bins'
```

### `runners.growth_radius_analysis.RETIRED_ANALYSES`

```python
RETIRED_ANALYSES: tuple[_RetiredAnalysis, ...] = ...
```

This stage's retired analyses. Nothing a current run writes is matched; a test sweeps a real run's whole tree to hold that.

### `runners.growth_radius_analysis.MONOCULTURE_SKIP_REASON`

```python
MONOCULTURE_SKIP_REASON = 'monoculture'
```

``details["reason"]`` of the run on a declared monoculture, which has no partner and so nothing for this stage to measure.

### `runners.growth_radius_analysis.PARTNER_EFFECT_RECORD`

```python
PARTNER_EFFECT_RECORD = '_partner_effect_job.json'
```

This stage's record of the partner_effect files it wrote, at the `radius_analysis/` root beside them ([INV-21]: co-located, two writers' worth of naming — the per-split sweep records live in the split dirs).

### `runners.growth_radius_analysis.PARTNER_EFFECT_FIT_MODEL`

```python
PARTNER_EFFECT_FIT_MODEL = 'chamber_fixed_effects_cr1_track'
```

The fit and its interval, as the record fingerprints them; the same token the table writes in ``se_method``.

### `runners.growth_radius_analysis.LEVEL_VIEWS_RECORD`

```python
LEVEL_VIEWS_RECORD = '_level_views_job.json'
```

Beside each split's sweep CSVs: the sparse-channel threshold its PER-LEVEL views were drawn with. The reuse record leaves the threshold out on purpose (the CSVs keep every position), but the A2 neighbourhood view is drawn only when the sweep recomputes — so without this a changed threshold reused the CSVs and left those figures drawn under the old one.

### `runners.growth_radius_analysis.DENSITY_ADJUSTED_DIR_NAME`

```python
DENSITY_ADJUSTED_DIR_NAME = 'density_adjusted'
```

The former home of the partner-effect tables, now in `whole_chamber/radius_analysis/`, kept to clear what it left.

### `runners.growth_radius_analysis.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Run the interaction-distance analysis.

The correlation-vs-radius sweep + the A1 peak table + A2 are produced once at the
``radius_analysis/`` base (distance-independent); every distance-dependent
output (density panels, partner-fraction bins) is produced per
*condition* under ``radius_analysis/distance/`` — one ``manual_<R>um`` per
``growth_radius_analysis.distances_microns`` entry (the data-driven ``auto``
condition is retired, and an earlier run's ``distance/auto/`` is removed).
Without `growth_radius_analysis.selected_splits`, while `splits.split_ranges`
declares splits, a lineage folder of a split it does not declare (a renamed
split) and the unsplit root (from before splits were added) are named in the
message and `details["stale_split_folders"]`, not swept.
A real run that returns rc=0 removes the retired analyses' files
(`RETIRED_ANALYSES`) from every base directory and ``distance/<condition>/``
bundle on disk, those of a split left out of the selection and of a distance
no longer configured included, and lists them in
`details["retired_files_removed"]`.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Test mode (`--test`): only the last (highest-numbered) position and the first `TEST_MAX_RADII` (5) radii of the sweep grid, plus the configured distances; writes under `Growth_rates_analysis/Verifications/whole_chamber/radius_analysis/` instead of the real tree, and never reuses an earlier measurement.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_radius_analysis.verify_growth_radius_analysis_outputs`

```python
def verify_growth_radius_analysis_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

*No docstring.*

## `friendchip.runners.growth_radius_movies`

Radius-interface growth movies runner.

### `runners.growth_radius_movies.MOVIES_SUBDIR`

```python
MOVIES_SUBDIR = 'movies'
```

The movies' directory inside their scope, as ``whole_chamber/movies/`` is growth_movies'.

### `runners.growth_radius_movies.MOVIE_GLOB`

```python
MOVIE_GLOB = '*_partner_movie_interface_*.mp4'
```

Every movie this runner writes, either view: ``<pos>_partner_movie_interface[_both]_<R>um[_<split>].mp4``.

### `runners.growth_radius_movies.VIEW_BOTH`

```python
VIEW_BOTH = 'interface_both'
```

The two views of the interface at R, one per interface scope family. ``VIEW_BOTH`` colours both strains' interface cells (``interface_both_<R>um``); ``VIEW_DEFAULT`` colours every cell of the channel the scope keeps whole — the prototroph — and the other strain's interface cells (``interface_<R>um``, the Applet's per-distance movie with the proximity selection in place of its own-density filter). The default view exists where ``growth_analysis`` wrote its scope: a prototroph/auxotroph pair.

### `runners.growth_radius_movies.VIEW_DEFAULT`

```python
VIEW_DEFAULT = 'interface'
```

### `runners.growth_radius_movies.VIEWS`

```python
VIEWS: tuple[str, ...] = (VIEW_BOTH, VIEW_DEFAULT)
```

### `runners.growth_radius_movies.LEGACY_MOVIE_PREFIX`

```python
LEGACY_MOVIE_PREFIX = f'_partner_movie{scope_file_suffix(WHOLE_CHAMBER)}'
```

back-compat: an older tree holds the movies in the condition directory (`whole_chamber/radius_analysis/[<split>/]distance/<condition>/`) as ``<pos>_partner_movie_whole_chamber[_<split>].mp4``, the split-less spelling being the older still, with their ``_movies_manifest.json``. Kept only so a run clears what an unmigrated tree still holds there; the maintainers' one-off migration moves them instead of re-rendering.

### `runners.growth_radius_movies.LEGACY_MOVIE_GLOB`

```python
LEGACY_MOVIE_GLOB = f'*{LEGACY_MOVIE_PREFIX}*.mp4'
```

### `runners.growth_radius_movies.movie_scope`

```python
def movie_scope(radius_um: float, view: str = VIEW_BOTH) -> str
```

The scope an interface movie at ``radius_um`` belongs to: ``interface_both_<R>um``
for the both-strains view, ``interface_<R>um`` for the default one.

**Args:**

- `radius_um`: The interface distance, in µm.
- `view`: `VIEW_BOTH` (default, both strains at the interface) or `VIEW_DEFAULT` (the prototroph whole, the other strain at the interface).

### `runners.growth_radius_movies.partner_movie_name`

```python
def partner_movie_name(
    pos: str,
    split: str | None,
    radius_um: float,
    view: str = VIEW_BOTH,
) -> str
```

``<pos>_partner_movie_<scope>[_<split>].mp4`` — the one spelling.

Scope then split, like every scoped output.

**Args:**

- `pos`: The position name, e.g. `Pos03`.
- `split`: The sanitised split token; `None` (an unsplit experiment) adds no split suffix.
- `radius_um`: The interface distance, in µm.
- `view`: `VIEW_BOTH` (default) or `VIEW_DEFAULT`; picks the scope in the name.

### `runners.growth_radius_movies.movie_dir`

```python
def movie_dir(
    analysis_dir: Path,
    radius_um: float,
    split: str | None,
    view: str = VIEW_BOTH,
) -> Path
```

``<analysis_dir>/<scope>/movies/[<split>/]`` — written and read.

**Args:**

- `analysis_dir`: The experiment's `Growth_rates_analysis/` directory.
- `radius_um`: The interface distance, in µm.
- `split`: The sanitised split token; `None` (an unsplit experiment) adds no split subdirectory.
- `view`: `VIEW_BOTH` (default) or `VIEW_DEFAULT`; picks the scope directory.

### `runners.growth_radius_movies.INTERFACE_VARIANT`

```python
INTERFACE_VARIANT = 'interface'
```

The `plots/` family this stage USED to redraw per condition, now retired: growth_movies draws it per scope. The names are kept only so `PLOT_GLOBS` can clear what an earlier run left. Two variants: ``interface``                 — both channels restricted to interface cells ``chamber_<proto>_interface_<aux>`` — whole-chamber prototroph against interface auxotroph; which channel is which came from the sheet, so it is ``chamber_GFP_interface_mCherry`` on the usual pairing. growth_movies' per-scope successor of that variant is retired too: the default ``interface_<R>um`` scope IS that comparison.

### `runners.growth_radius_movies.CHAMBER_GFP_VARIANT`

```python
CHAMBER_GFP_VARIANT = 'chamber_GFP_interface_mCherry'
```

### `runners.growth_radius_movies.CHAMBER_VARIANTS`

```python
CHAMBER_VARIANTS: tuple[str, ...] = (CHAMBER_GFP_VARIANT, 'chamber_mCherry_interface_GFP')
```

The chamber variant names the PROTOTROPH channel first; under an mCherry prototroph (preset ``AuxProt``) it is the second spelling.

### `runners.growth_radius_movies.INTERFACE_SUMMARY_NAME`

```python
INTERFACE_SUMMARY_NAME = 'interface_growth_summary'
```

One table per split, in `radius_analysis/[<split>/]`, joining every condition: one row per (channel, level, condition, scope) with the mean/SD over positions. This is the self-serve answer to "how do the rates move across no interface / 5 / 10 / 15 µm / auto" — before it that comparison was a one-off script over five files (the user, 2026-09-03). Ingested by growth_database.

### `runners.growth_radius_movies.PLOT_GLOBS`

```python
PLOT_GLOBS: tuple[str, ...] = ...
```

### `runners.growth_radius_movies.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``. Declared, not inferred by symbol grep — that mis-classified ``tracking`` and ``data_quality``. Kept honest by a rule in the maintainers' test suite.

### `runners.growth_radius_movies.PREVIEW_IS_EXPENSIVE`

```python
PREVIEW_IS_EXPENSIVE = False
```

The preview reads condition manifests and stats files, never a data table: the radius comes from the manifest, and the raw partner-fraction table is not an input. Reading that table cost minutes on one experiment.

### `runners.growth_radius_movies.MovieOutcome`

```python
class MovieOutcome(enum.Enum)
```

What became of one submitted interface movie.

The line between a SKIP and a FAILURE is the rule: a skip is a named,
legitimate loss (rc=0 while another movie was written); a failure fails the
position (rc=1), as it does in `growth_movies`.

### `runners.growth_radius_movies.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many interface movies a re-run would SKIP, and how many re-render.

Read by ``friendchip plan``. The unit is one movie —
(position × condition) — which is exactly the unit ``run``'s own resume
pre-pass works in, and it asks the same `MovieRecords.item_is_complete` of the
same records (`_MovieScope.records_at`), from the scope ``_resolve_movie_scope``
builds for both.

Building that scope reads the condition manifests and stats the inputs —
no data table since the raw radius table stopped being one.

A skip reason from the producer (a declared monoculture has no partner, so
there is nothing to render) is a NOTE, not zero movies: those are different
facts. So are the two modes in which ``run`` renders regardless of any
record — ``--test``/``--force`` and render-nothing ``skip_movies`` — which come from
the shared `_effective_movie_mode`, because deciding them twice is how the
preview came to promise SKIP for work the run always redoes.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Preview the test-mode run, which never resumes: the answer is a note that every movie re-renders into `Verifications/`, not a count.

### `runners.growth_radius_movies.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Render interface-only growth movies driven by partner-fraction radius data.

Cells above partner_fraction_threshold at radius_microns are colour-coded by
growth rate; all other cells carry a faint tint of their channel's colour
(`growth_movies.noninterface_tint`, always on and not a setting), so which
strain a far cell is stays legible.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Test mode (`--test`): only the first (lowest-numbered) position, each movie cut to `_TEST_FRAMES_PER_MOVIE` (10) frames inside its own split; movies go under `Growth_rates_analysis/Verifications/`, in the real tree's layout (`interface[_both]_<R>um/movies/[<split>/]`), instead of the real tree, and no resume record is read or written.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_radius_movies.verify_growth_radius_movies_outputs`

```python
def verify_growth_radius_movies_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Verify the radius_movies output against THIS run's own render manifest.

The previous implementation globbed for any
``radius_analysis/**/distance/<condition>/*_partner_movie.mp4`` and passed if
one existed anywhere. Movies are not cleared between runs, so leftovers from
an earlier render satisfied it: measured on one experiment, a run whose own
message read *"Wrote 0 interface movie(s)"* was recorded ``verified`` against
28 movies rendered nine hours earlier at different radii. A verifier that a
previous run's artifacts can satisfy is not a verifier.

So the check is now scoped to what ``run`` produced, via the
``_movies_manifest.json`` it writes beside each condition's movies
(`movie_dir`, [INV-21]): every condition in scope must carry a manifest, every
movie the manifest names must exist, and a manifest naming no movies at all is
a failure — the run had nothing to say. Positions the run deliberately skipped
(no interface data, missing labels) are reported, not demanded. A recorded movie
a re-run would render again is listed under ``stale_records`` with why, and is
not `ok`: the run's own question ([INV-11]).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: When `True` nothing is checked: a test run writes no manifest, so the result is `ok` with a note saying the movies were not verified.

## `friendchip.runners.growth_significance`

Growth significance runner.

### `runners.growth_significance.RESUMES_WORK`

```python
RESUMES_WORK = True
```

A re-run skips a split whose outputs are current. Read by ``friendchip plan``; ``preview_resume`` counts them.

### `runners.growth_significance.SIGNIFICANCE_DIR_NAME`

```python
SIGNIFICANCE_DIR_NAME = 'significance'
```

### `runners.growth_significance.read_growth_with_levels`

```python
def read_growth_with_levels(
    growth_csv: str,
    level_table_csv: str,
    metric: str,
    axis: GroupAxis | None = None,
    *,
    gate: ReplicateGate | None = None,
    positions: Collection[int] | None = None,
    dropped_out: list[str] | None = None,
    declared_out: list[str] | None = None,
    coupled_out: list[str] | None = None,
    sensitivity_out: list[pd.DataFrame] | None = None,
    verdict_out: list[Any] | None = None,
    quiet: bool = False,
) -> pd.DataFrame
```

One scope's growth rows, each carrying its grouping level and group label.

``level_table_csv`` (the derived ``cm_concentrations.csv``) is consulted only
when no ``axis`` resolves — :func:`_level_frame` decides. The steps run in a
fixed order because the order is behaviour: level coverage is judged on every
row, then the sparse-channel gate removes rows, and only then are
rows without a measurable metric dropped. ``positions`` (the numbers a
``positions.selected`` narrowing keeps) removes every other
position's rows FIRST, so coverage, both gates and the sensitivity frame see
only the positions read. ``gate`` is the stage's
``replicate_gate(config)`` (``None`` = off: an exported table behaves as
before). Names of SPARSE position × channels are appended to
``dropped_out``, of positions the user DECLARED out (with the reason) to ``declared_out``, and of rows left out only because their
prototroph / auxotroph partner is below the gate to
``coupled_out``, when given. The gate's own verdict (over EVERY split of the
table; the coupled gate judges per split) is appended to ``verdict_out`` for
the per-split figure captions, which read it through
``left_out_items(..., split=)``.

``sensitivity_out``: when given, the stage's
own threshold is on and below ``SENSITIVITY_MIN_CELLS`` and the count could
run, the same rows through the
SAME door at the stricter gate (:func:`sensitivity_gate`, so the partner
coupling comes with it) are appended as one more frame, prepared exactly like
the returned one and named in none of the ``*_out`` lists. Nothing leaves the
returned frame because of it.

Raises FileNotFoundError for an absent growth table; ValueError for an absent
required column (the message says "missing required columns", which
``_run_scope`` keys a skip on), for partial level coverage, and for a frame
with no rows left. Never reads config, never writes.

**Args:**

- `growth_csv`: Path of the scope's `growth_data.csv`.
- `level_table_csv`: Path of the derived `cm_concentrations.csv`, the fallback level source when `axis` has no values.
- `metric`: The growth-rate column analysed; it becomes `metric_value`.
- `axis`: The bound grouping factor, whose per-position values give each row its level; `None` falls back to `level_table_csv`.
- `gate`: The stage's replicate gate; `None` turns the sparse, declared and coupled exclusions off.
- `positions`: The position numbers to keep, read before anything else; `None` keeps every position of the table.
- `dropped_out`: Appended to with the sparse position × channel names, when given.
- `declared_out`: Appended to with the declared-out positions and their reasons, when given.
- `coupled_out`: Appended to with the rows the coupled gate left out, when given.
- `sensitivity_out`: Appended to with the `SENSITIVITY_MIN_CELLS` sensitivity frame, when given and it applies.
- `verdict_out`: Appended to with the gate's verdict over the whole table, when given.
- `quiet`: Say nothing of what the gates left out: a check or a preview of a run that says it itself.

### `runners.growth_significance.compact_letter_display`

```python
def compact_letter_display(comparisons: pd.DataFrame | None) -> pd.DataFrame | None
```

Compute compact letter display assignments from a Tukey HSD table.

Insert-and-absorb algorithm: a letter denotes a set of groups that are pairwise
*not* significantly different. Start with every group in one set, then for each
significantly-different pair split any set containing both (dropping sets that
become a subset of another). The naive "first letter wins then drop" greedy is
wrong on overlapping comparisons — e.g. A≈B, B≈C, A≠C must yield A=a, B=ab, C=b,
but the greedy drops B after it takes A's letter and never shares with C.

**Args:**

- `comparisons`: A Tukey HSD table with `group1`, `group2` and `reject` columns; `None` or empty gives `None`.

### `runners.growth_significance.plot_levels_box_strip`

```python
def plot_levels_box_strip(
    frame: pd.DataFrame,
    channel: str,
    metric: str,
    out_path: str | Path,
    value_col: str,
    comparisons: pd.DataFrame | None,
    colours: dict[str, str],
    axis: GroupAxis | None = None,
    y_label: str | None = None,
) -> None
```

Box + jittered strip of one channel's values per level, with CLD letters
and significance brackets from ``comparisons`` (a Tukey table, or None).

Shared by this runner and ``growth_significance_multi``. Draw order is
pixel-visible (later artists sit on top, and the style door reads the
limits set before it), so it is fixed: boxes, strip, letters, provisional
limits, ticks, style, title, then the brackets — stacked above the letters
and solved against the final floor and layout — and the final
limits. An empty frame draws and writes nothing.

**Args:**

- `frame`: One channel's rows, with `level_label` and `value_col`; empty draws nothing.
- `channel`: The channel (or cell type) drawn, for its colour and the title.
- `metric`: The metric column the values are of, for the default y label and the title.
- `out_path`: The PNG written (atomically).
- `value_col`: The column of `frame` plotted.
- `comparisons`: A Tukey HSD table for the letters and brackets, or `None` for neither.
- `colours`: The channel palette (`channel_color_map`).
- `axis`: The bound grouping factor, for the x label and the title; `None` uses the default dose wording.
- `y_label`: The y-axis label; `None` uses the metric's label.

### `runners.growth_significance.analyse_levels`

```python
def analyse_levels(
    frame: pd.DataFrame,
    out_dir: str,
    metric: str,
    alpha: float,
    expt_config: str | None,
    *,
    channels: list[str] | None = None,
    axis: GroupAxis | None = None,
    split_suffix: str = '',
    sensitivity: pd.DataFrame | None = None,
    failed: list[str] | None = None,
) -> None
```

Compare the grouping levels within each channel, and write every table
and figure of one (scope, split, metric) into ``out_dir``.

Per channel: descriptive statistics per level; then, with ≥ 2 levels, a
one-way ANOVA, a Kruskal–Wallis test, Dunn's post-hoc, effect sizes and Tukey
HSD (each best-effort), and the box + strip figure (not guarded: a failure
there fails the stage). Groups are taken in lexicographic label order.
``sensitivity`` (:func:`sensitivity_level_columns`, normalised view only) is
merged onto the summary's rows as columns, after the figures that read the
summary were drawn; it changes no row, test or figure statistic.
``channels`` restricts the per-channel analysis; the paired-strain scatter
still sees the whole frame. Within one experiment these statistics are
DESCRIPTIVE — dose is assigned by position block, so it is confounded with chamber position;
``growth_significance_multi`` is the inferential runner.

**Args:**

- `frame`: One split's rows from `read_growth_with_levels` (`channel`, `level`, `level_label`, `metric_value`).
- `out_dir`: The (scope, split) output directory; this metric's earlier files there are cleared first.
- `metric`: The metric the values are of; it tokens every file name.
- `alpha`: The significance level for Tukey, Dunn and Dunnett.
- `expt_config`: The experiment type that names and colours each channel (a colour preset name, or the `ExperimentStyle` `resolve_expt_config` returns); `None` gives the role-not-declared table.
- `channels`: Analyse only these channels; `None` analyses all.
- `axis`: The bound grouping factor, for labels and the `vs_<axis>` file names; `None` uses the default dose wording.
- `split_suffix`: Appended to every file stem: the scope suffix plus the split suffix (e.g. `_whole_chamber_<split>`).
- `sensitivity`: The `SENSITIVITY_MIN_CELLS` columns from `sensitivity_level_columns`, merged onto the summary; `None` adds none.
- `failed`: Appended to with the name of each best-effort part that raised (it is also in the log), when given.

### `runners.growth_significance.RUN_RECORD_NAME`

```python
RUN_RECORD_NAME = '_significance_run.json'
```

The record a scope's run writes into its ``significance/`` directory after the swap: the table it read (fingerprinted) and the positions, when narrowed. The verifier reads a tree from another table or another selection as stale; without it a `--positions` run's files passed the full config's verify.

### `runners.growth_significance.sensitivity_level_columns`

```python
def sensitivity_level_columns(
    frame: pd.DataFrame,
    sensitivity_frame: pd.DataFrame,
    gates: tuple[float, float],
) -> tuple[pd.DataFrame | None, bool]
```

The `SENSITIVITY_MIN_CELLS` sensitivity of the zero-dose-normalised
summary, as COLUMNS keyed ``(channel, level_label)`` (user
2026-11-05: "report the gain at 40 beside it"), and whether it differs from the
stage's own numbers.

Columns, not rows: this table is read by the warehouse and the notebooks,
which count every row of a level, so a second set of rows would be counted
twice. ``frame`` is the stage's frame at its own threshold (the one the
normalised statistics are computed on); ``sensitivity_frame`` the same rows at
the stricter gate. No test is recomputed. A channel with no usable baseline at
the stage's threshold is not in the normalised view and not here; one that
loses it at `SENSITIVITY_MIN_CELLS` has blank ``*_min_cells_40`` columns.
``None`` when nothing normalises.

**Args:**

- `frame`: The stage's rows at its own cells-per-frame threshold.
- `sensitivity_frame`: The same rows at the stricter `SENSITIVITY_MIN_CELLS` gate.
- `gates`: `(stage threshold, sensitivity threshold)` in cells per frame, written on every row.

### `runners.growth_significance.VIOLIN_RATE_BIN`

```python
VIOLIN_RATE_BIN = 0.01
```

Bin of the rates, in h⁻¹: `growth_analysis` writes them to two decimals.

### `runners.growth_significance.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many splits a re-run would KEEP, and how many it would redo, for
``friendchip plan``: the decision `run` takes on each split of each analysis
scope.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Preview the test-mode run, which never resumes: the answer is a note that every split is recomputed, not a count.

### `runners.growth_significance.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

ANOVA + Tukey significance per analysis scope.

Reads each scope's ``growth_data.csv`` — the scopes growth_analysis wrote
(``scopes_available``: ``whole_chamber`` and each ``interface_<R>um``) — and
writes ``Growth_rates_analysis/<scope>/significance/[<split>/]`` with the scope
token in every name. Scopes are never pooled. The whole chamber decides the
stage's success; an interface scope that cannot be analysed is reported.

A split whose record matches what it would be computed from now is skipped and its
files stay untouched; `details["scopes"][<scope>]["splits_reused"]`
names it, and every other entry of `details` covers it as if it had run.
``--force`` and test mode skip nothing.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the `growth_significance` section (metric, alpha, experiment type) and the replicate gate are read.
- `test`: Test mode (`--test`): only the first `_TEST_MAX_CHANNELS` channels (sorted) and the first `_TEST_ROWS_PER_GROUP` rows per (channel, level), no `SENSITIVITY_MIN_CELLS` sensitivity columns and no per-cell family; writes under `Growth_rates_analysis/Verifications/<scope>/significance/` instead of the real tree. The input is the real `growth_data.csv` of each scope and the real scope record, never the test chain's: `growth_analysis --test` keeps one position per level, which leaves ANOVA, Tukey and Dunnett no residual degrees of freedom.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_significance.verify_growth_significance_outputs`

```python
def verify_growth_significance_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Every scope run analysed has its significance tree ([INV-11]: the same
``scopes_available`` loop, the same per-scope directory and filenames).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Check what a `test=True` run writes (under `Growth_rates_analysis/Verifications/<scope>/significance/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.growth_significance_multi`

Multi-replicate growth significance analysis.

### `runners.growth_significance_multi.OUTPUT_DIR_NAME`

```python
OUTPUT_DIR_NAME = 'growth_significance_multi'
```

### `runners.growth_significance_multi.UNIFIED_CSV_NAME`

```python
UNIFIED_CSV_NAME = 'unified_growth_data.csv'
```

### `runners.growth_significance_multi.acquisition_identity`

```python
def acquisition_identity(df: pd.DataFrame) -> pd.Series
```

The ACQUISITION each row came from: ``date``, plus ``microscope`` where one
is recorded.

The ONE door for replicate identity in this module. ``_prepare_df`` writes it
into ``biological_replicate`` — which ``_collapse_to_replicates``,
``normalise_to_level_zero``, the ANOVA block term and ``n_replicates`` all read
— and ``run_from_paths`` validates split schemes with it.

It was re-derived there as a bare ``groupby("date")``, so two instruments
imaged on ONE day collapsed into a single scheme entry and the mismatch guard
could never fire: a study where instrument A ran rich+poor and instrument B
ran poor alone passed validation, and the run then compared ``rich`` with one
acquisition against ``poor`` with two — exactly the mismatched-scheme
comparison the guard exists to refuse.

**Args:**

- `df`: A study growth table; `date` (and `microscope` when present) are read, a frame without `date` gives `"unknown"` for every row.

### `runners.growth_significance_multi.axis_is_dose`

```python
def axis_is_dose(prepared: pd.DataFrame) -> bool
```

Is this prepared frame's level an ordered numeric DOSE with a zero?

Frame-shaped wrapper over ``levels_are_dose``; the predicate itself is
shared, because growth_model gates its Greulich fit on the same question.

**Args:**

- `prepared`: A prepared frame with the level column; an empty one, or one without it, is not a dose.

### `runners.growth_significance_multi.SENSITIVITY_COLUMNS`

```python
SENSITIVITY_COLUMNS: tuple[str, ...] = ...
```

The columns the 40-cell sensitivity adds to the normalised summary's per-level ``ALL`` rows: COLUMNS, not rows, because the file holds one row per level and its readers count every row of a level.

### `runners.growth_significance_multi.NORMALISED_COLUMN`

```python
NORMALISED_COLUMN = 'normalized_value'
```

The ratio column `normalise_to_level_zero` adds. It is the response of the normalised block ANOVA's formula, so it must stay a valid patsy identifier.

### `runners.growth_significance_multi.normalise_to_level_zero`

```python
def normalise_to_level_zero(
    frame: pd.DataFrame,
    value_column: str,
    refused: list[str] | None = None,
) -> pd.DataFrame
```

Each row's value divided by its own acquisition's drug-free mean.

The baseline of a (cell type, ``biological_replicate``) pair is the mean of its
rows at level 0 (``numpy.isclose`` default tolerances); a baseline that is not strictly
positive is no baseline (``has_positive_baseline``: a negative one reverses
the order) and the pair's ``"<cell type> / <replicate>"`` is
appended to ``refused`` when given. Every row is
left-merged onto its pair's baseline, so the input's row order is kept and
the index becomes 0..n-1. A row whose pair has no usable baseline, a row
whose baseline is zero or negative, and a row whose value is NaN are dropped;
only the first kind is counted in the warning. The ratio lands in
``NORMALISED_COLUMN``, after every input column. The input is not modified.

Needs a numeric level: the caller gates on ``axis_is_dose``.

**Args:**

- `frame`: Collapsed rows with the level column, `biological_replicate` and `value_column` (a cell type is derived when absent); not modified.
- `value_column`: The column divided by its baseline.
- `refused`: Appended to with each `"<cell type> / <replicate>"` without a usable baseline, when given.

### `runners.growth_significance_multi.two_way_block_anova`

```python
def two_way_block_anova(replicates: pd.DataFrame, value_col: str) -> pd.DataFrame
```

Type-II ANOVA of a randomized-block design: level + replicate, additive.

``replicates`` holds one value per (acquisition, level) — the collapsed rows —
in ``value_col``, with the factors in ``level_label`` and
``biological_replicate``. There is deliberately NO interaction term: with
one value per cell of the design the level × replicate interaction IS the
residual. Those two column names become the table's row labels
(``C(level_label)``, ``C(biological_replicate)``, ``Residual``), which are
written verbatim, so they are data format. Unguarded: a factor with a single
level raises, and the caller gates and guards the call.

**Args:**

- `replicates`: One value per (acquisition, level), with `level_label` and `biological_replicate`.
- `value_col`: The column analysed (the formula's response).

### `runners.growth_significance_multi.block_effect_sizes`

```python
def block_effect_sizes(table: pd.DataFrame) -> pd.DataFrame
```

η² and partial η² for every term of a ``two_way_block_anova`` table.

η² divides a term's sum of squares by the whole ``sum_sq`` column, Residual
included; partial η² divides it by itself plus the Residual's. A ratio whose
denominator is not positive is NaN. One row per non-Residual term, in table
order, columns ``factor, sum_sq, df, F, p_value, eta_sq, partial_eta_sq``.
A table with no ``sum_sq``, no Residual row or no other term gives an empty
frame with no columns.

**Args:**

- `table`: A `two_way_block_anova` table (`sum_sq`, `df`, `F`, `PR(>F)` by term).

### `runners.growth_significance_multi.replicate_level_summary`

```python
def replicate_level_summary(
    rows: pd.DataFrame,
    value_column: str,
    metric: str,
) -> list[dict[str, Any]]
```

Descriptive statistics of one cell type's rows per (replicate, level), then
per level over every replicate (``biological_replicate`` = ``"ALL"``).

Groups follow pandas' sorted groupby order (level labels compare as text);
a group with no non-NaN value is skipped. Each record carries
``biological_replicate, level, level_label, n, mean, sd, sem, ci95_low,
ci95_high, metric`` in that order. Nothing is written.

**Args:**

- `rows`: One cell type's rows with `biological_replicate`, `level` and `level_label`.
- `value_column`: The column summarised.
- `metric`: The metric name written on every record.

### `runners.growth_significance_multi.write_level_means`

```python
def write_level_means(
    frame: pd.DataFrame,
    value_column: str,
    out_dir: Path,
    file_stem: str,
    expt_config: str | None,
    y_axis_text: str,
    title: str,
    axis: GroupAxis | None = None,
    *,
    name_suffix: str = '',
) -> list[str]
```

Write the per-level and per-replicate mean tables, then (dose axis only)
the replicate-overlay figure. Returns the written file names.

``<stem>_cell_type_means.csv`` holds pandas' mean and std per (cell type,
level) and is written BEFORE the figure's NaN-to-0 fill, so a one-row cell
keeps an empty ``std_value``. ``<stem>_replicate_means.csv`` holds the mean
per (cell type, replicate, level). The group is the cell type. ``<stem>_growth_rates.png`` draws each
replicate as a faint dotted line under the per-level mean ± std; it needs a
numeric dose with a zero and is skipped, with a stated reason, otherwise.

**Args:**

- `frame`: One split's prepared rows (a cell type is derived when absent); empty writes nothing.
- `value_column`: The column averaged.
- `out_dir`: The directory the tables and figure are written to.
- `file_stem`: The stem every file name starts with (the metric and view, e.g. `<metric>_raw`).
- `expt_config`: The experiment type whose preset colours a cell type the rows carry no identity colour for (the identity record's colour wins); `None` gives the role-not-declared colours.
- `y_axis_text`: The figure's y-axis label.
- `title`: The figure's title.
- `axis`: The bound grouping factor, for the x label; `None` uses the default dose wording.
- `name_suffix`: Appended to every file stem (the scope and split suffixes).

### `runners.growth_significance_multi.RATIO_TEST_COLUMNS`

```python
RATIO_TEST_COLUMNS: tuple[str, ...] = ...
```

Columns :func:`reference_ratio_tests` adds to the normalised summary's rows (the ``ALL`` row of each dosed level); every other row leaves them blank.

### `runners.growth_significance_multi.reference_ratio_tests`

```python
def reference_ratio_tests(
    rows: pd.DataFrame,
    value_column: str,
    *,
    cell_type: Any,
) -> list[dict[str, Any]]
```

Per dosed level, a one-sample test that the ratio to the acquisition's own
level 0 differs from the reference.

``rows`` is one cell type's collapsed, normalised rows (one ratio per
acquisition and level). Level 0 is the reference and is not tested. Per dose
the replicate ratios go through a one-sample t test of ``ln(ratio)`` against 0
(the geometric mean ratio against 1; ``ratio_test_estimate`` is that mean),
``df = n - 1``. When ANY dosed ratio of the cell type is not positive it
cannot be logged, so the whole family is tested on the raw ratio against 1
instead (``ratio_test_estimate`` is then the arithmetic mean) - one test per
family, so the Holm correction ranks like with like. The p values of a cell
type's tested doses are Holm-adjusted together (``ratio_test_p_holm``).
A dose with fewer than 2 replicates, or ratios identical to each other,
is not tested and says so in ``ratio_test``.

Returns summary-shaped records (``biological_replicate`` = ``"ALL"``) that
:func:`compare_levels_per_channel` appends, one per dosed level.

**Args:**

- `rows`: One cell type's collapsed, normalised rows (one ratio per acquisition and level).
- `value_column`: The ratio column tested.
- `cell_type`: The cell type, written on every record.

### `runners.growth_significance_multi.compare_levels_per_channel`

```python
def compare_levels_per_channel(
    frame: pd.DataFrame,
    metric: str,
    alpha: float,
    out_dir: Path,
    expt_config: str | None,
    value_column: str,
    analysis: str,
    y_axis_text: str,
    axis: GroupAxis | None = None,
    *,
    name_suffix: str = '',
    reference_excluded: bool = False,
    sensitivity_frame: pd.DataFrame | None = None,
    gates: tuple[float, float] | None = None,
) -> list[str]
```

Compare the levels of each cell type in ``frame`` (one split, one metric).

``reference_excluded`` is the NORMALISED view's setting: level 0
is each acquisition's own baseline, so every ratio there is exactly 1.0 and
the group has no variance. It stays in the summary, the means and the
figures, but it is a REFERENCE, not a sample: the one-way ANOVA, Tukey HSD
and the block ANOVA run on the dosed levels only (a single dosed level makes
them impossible and they are skipped with the reason logged), and the
summary gains a per-dose one-sample test of the ratio against the reference
(:func:`reference_ratio_tests`). The raw view never sets it.

``sensitivity_frame`` (normalised view only):
the same rows with the replicate gate at ``SENSITIVITY_MIN_CELLS`` (the same
door, so the partner coupling comes with it). The summary's per-level ``ALL``
rows gain COLUMNS (:data:`SENSITIVITY_COLUMNS`): the normalised mean at that
gate, its n and the per-dose ratio test there (t, p, Holm over the cell type's
doses tested at 40, computed apart from the 20 column; ``gates`` = the stage's
threshold and the sensitivity one, also written on every row). Blank, n 0,
where nothing survives the stricter gate; blank on the reference level, which
is not tested. No rows are added, and nothing else reads it: no chamber
leaves any test, figure or other table because of it. The file has no
baseline column (each acquisition's own is 1 by construction), so there is no
``baseline_level0_min_cells_40`` here.

The group is the CELL TYPE (`CELL_TYPE_COLUMN`) and each file
names it (`cell_type_token`: ``raw_tukey_Prototroph``). Per cell type, on
its non-NaN rows: the replicate × level summary; with two or
more levels a one-way ANOVA row, a Tukey HSD table and, on a numeric dose
in the raw view, a Dunnett table against level 0; with two or more
replicates as well, the two-way block ANOVA and its effect sizes; and always
the box + strip figure. Then the summary, one-way and effect-size tables,
each one file over every cell type, and the partial-η² figure. The
statistics are best-effort, each in its own guard. ``analysis`` (``raw`` /
``norm``) leads every file name.

Returns the written names in this order: per cell type (Tukey, Dunnett,
two-way, box figure), then summary, one-way, effect sizes and the effect figure — the
last is listed even if its best-effort drawing failed.

**Args:**

- `frame`: One split's prepared rows for one metric (a cell type is derived when absent).
- `metric`: The metric the values are of; it tokens every file name.
- `alpha`: The significance level for Tukey and Dunnett.
- `out_dir`: The directory every table and figure is written to (created if needed).
- `expt_config`: The experiment type whose preset colours a cell type the rows carry no identity colour for (the identity record's colour wins); `None` gives the role-not-declared colours.
- `value_column`: The column compared (the raw value, or the ratio in the normalised view).
- `analysis`: `raw` or `norm`, which leads every file name.
- `y_axis_text`: The box figures' y-axis label.
- `axis`: The bound grouping factor, for labels and the `vs_<axis>` file names; `None` uses the default dose wording.
- `name_suffix`: Appended to every file stem (the scope and split suffixes).
- `reference_excluded`: `True` in the normalised view: level 0 is a reference, not a sample.
- `sensitivity_frame`: The same rows at the 40-cell gate (normalised view only). The sensitivity columns are added whenever `reference_excluded` and `gates` are set; `None` or an empty frame then writes them blank, n 0.
- `gates`: `(stage threshold, sensitivity threshold)` in cells per frame; `None` adds no sensitivity columns.

### `runners.growth_significance_multi.metric_scope_skip_reason`

```python
def metric_scope_skip_reason(metric: str, scope: str) -> str | None
```

Why ``metric`` is not run on ``scope``, or None when it applies.

The cell-number rate (``growth_rate_cell_number_all_windows``, an opt-in
metric: ``--metric`` names it, ``both`` never includes it) is d ln N/dt over
the WHOLE channel - the mean cell area it is built on needs every cell - so
``growth_analysis`` never writes it for an interface scope, whose rows are a
partner-rich subset (an aggregate back-fills the column as NaN there).
Testing it on those rows would test nothing, so the metric is skipped with
this reason instead.

**Args:**

- `metric`: The metric column requested.
- `scope`: The analysis scope its rows belong to.

### `runners.growth_significance_multi.run_significance_multi`

```python
def run_significance_multi(
    df: pd.DataFrame,
    out_dir: Path,
    *,
    expt_config: str | None = None,
    metric: str = 'both',
    alpha: float = 0.05,
    progress_callback: ProgressCallback | None = None,
    min_cells: float = MIN_CELLS_PER_FRAME,
    name_suffix: str = '',
    scope: str = WHOLE_CHAMBER,
) -> dict[str, Any]
```

Run multi-replicate significance analysis on a unified growth DataFrame.

An acquisition whose data_quality verdict is False (the aggregate's
``dq_trustworthy``; True and None - the stage never ran - stay, as in the
warehouse's views) is left out FIRST and named in ``dq_untrustworthy_excluded``. In the normalised view level 0 is the reference, not a sample: see :func:`compare_levels_per_channel`. ``scope`` names the
analysis scope the rows belong to, which only decides whether an opt-in
metric applies (:func:`metric_scope_skip_reason`).

Rows a member DECLARED excluded (each row's ``declared_excluded`` +
reason, stamped by ``friendchip aggregate`` from the member's config) and rows below ``min_cells`` cells per frame
(``cells_per_frame_median``) are left out FIRST, through the same door growth_significance and growth_model
use: a near-empty chamber is not a replicate, and
here it would carry a whole chamber's weight in `_collapse_to_replicates`
and, at level 0, set the baseline every normalised value is divided by.
An aggregate has no single experiment's config, so the default applies
(no corpus config overrides it); ``0`` turns the gate off.

df must contain: position, channel, &lt;metric>, date, and a grouping level —
either `level` + `axis_factor` (what `friendchip aggregate` writes since
2026-08-18) or the legacy `chloramphenicol_concentration`. The axis may be
CATEGORICAL: grouping, ANOVA, Tukey, CLD and the box plots work on named
levels, while the two dose-only views (normalisation to level 0, and the
replicate-overlay line plot) skip with a stated reason.

``metric`` defaults to ``"both"`` — both the positive-only (``growth_rate``)
and signed (``growth_rate_all_windows``) trajectories are run side-by-side
(the data-science review's headline correction; mirrors ``growth_significance``).
All output files are ``{metric}_``-tokened so the two coexist in one ``out_dir``.
A specific column name restricts to that single trajectory. A requested metric
whose column is absent from the unified data is skipped with a warning rather
than failing the whole run; the run fails only if *no* metric produces output.

The frame must hold **at most one split**. Splits are sequential media
switches and are dispatched by :func:`run_from_paths`; this entry point
REFUSES a multi-split frame rather than pooling one (see below).

Returns: {written, n_replicates, n_levels, metrics, axis}. ``axis`` names
the factor the ``n_levels`` groups are levels OF, so a caller can say
"4 Medium group(s)" instead of asserting Cm (was ``n_cm_groups``).
A frame whose every acquisition is judged untrustworthy, or whose every row
is a sparse channel or declared excluded, is not an error: the requested
metrics' earlier files in ``out_dir`` are removed and the result carries
``skipped: True`` with ``skipped_reason``.

**Args:**

- `df`: One scope's study growth table holding at most one split, with the columns listed above.
- `out_dir`: The output directory; this run's earlier files for its metrics are cleared first.
- `expt_config`: The experiment type whose preset colours a cell type the rows carry no identity colour for (the identity record's colour wins); `None` gives the role-not-declared colours.
- `metric`: `both`, or one metric column to run alone.
- `alpha`: The significance level for the post-hoc tests.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.
- `min_cells`: The sparse-channel threshold in median cells per frame; `0` turns the gate off.
- `name_suffix`: Appended to every file stem (the scope and split suffixes).
- `scope`: The analysis scope the rows belong to.

### `runners.growth_significance_multi.unscoped_table_refusal`

```python
def unscoped_table_refusal(
    data_path: Path,
    out_root: Path | None = None,
    *,
    has_scope_column: bool,
) -> str | None
```

Why a growth table given by path is refused, or ``None`` when it is not.

A table with no scope (no ``scope`` column, and a directory that is not a
scope directory) is analysed as the whole chamber, into
``whole_chamber/growth_significance_multi/`` under ``_whole_chamber``
names. In an experiment's analysis directory those are the results of the
whole chamber's own table given by path, which it would replace, so a run
that would write there, or anywhere below it, is refused
before anything is written or removed, as growth-model refuses one. A table sitting there and run into another directory
is not.

**Args:**

- `data_path`: The growth table given by path.
- `out_root`: The directory each scope's ``growth_significance_multi/`` would go under; ``None`` is the table's own directory.
- `has_scope_column`: Whether the table carries a ``scope`` column; a table that does is analysed per scope and is never refused here.

### `runners.growth_significance_multi.scoped_table_refusal`

```python
def scoped_table_refusal(
    data_path: Path,
    out_root: Path | None = None,
    *,
    has_scope_column: bool,
) -> str | None
```

Why a table with a ``scope`` column given by path is refused, or
``None`` when it is not.

Such a table (an aggregate) is analysed per scope into
``<root>/<scope>/growth_significance_multi/``, and each scope it does not
carry has this metric's earlier results removed there. When ``<root>`` is an
experiment's analysis directory those are the results of the experiment's
own scope tables given by path, under the same names, so the run is refused
before anything is written or removed, as growth-model refuses one; so is a ``<root>`` anywhere below one.

**Args:**

- `data_path`: The growth table given by path.
- `out_root`: The directory each scope's ``growth_significance_multi/`` would go under; ``None`` is the table's analysis root.
- `has_scope_column`: Whether the table carries a ``scope`` column; a table that does not is never refused here.

### `runners.growth_significance_multi.run_from_paths`

```python
def run_from_paths(
    data_path: Path,
    out_dir: Path | None = None,
    *,
    expt_config: str | None = None,
    metric: str = 'both',
    alpha: float = 0.05,
    progress_callback: ProgressCallback | None = None,
) -> dict[str, Any]
```

Load unified_growth_data.csv from disk and run run_significance_multi.

``metric`` defaults to ``"both"`` (both growth trajectories); see
``run_significance_multi``.

When a data verdict (every acquisition untrustworthy, every row sparse or
declared excluded) leaves no scope or split with anything to compare, that is
not an error: every scope's earlier files are removed and the result carries
``skipped: True``, a ``skipped_reason`` naming each scope and split, every
removed file in ``removed_outputs`` and the per-scope ``scopes``.

**Args:**

- `data_path`: The study's `unified_growth_data.csv`; a missing file raises `FileNotFoundError`, one with no rows `ValueError`.
- `out_dir`: The output directory; each scope gains its own level above its last part (`<parent>/<scope>/<name>/`). `None` writes to `<scope>/growth_significance_multi/` in the table's home: beside the table, or above it for a table inside a scope directory. A table with no `scope` column takes the scope its directory names (`<analysis>/<scope>/growth_data.csv`), so one experiment's interface table is filed and named as that scope; a table outside a scope directory is the whole chamber. Such a table written under an experiment's analysis directory (by default, one sitting in it) raises `UnscopedTableInAnalysisRoot`, nothing written or removed (`unscoped_table_refusal`); a table with a `scope` column whose scope directories would be an experiment's (by default, one sitting in its analysis directory) raises `ScopedTableInAnalysisRoot` (`scoped_table_refusal`).
- `expt_config`: The experiment type whose preset colours a cell type the rows carry no identity colour for (the identity record's colour wins); `None` gives the role-not-declared colours.
- `metric`: `both`, or one metric column to run alone.
- `alpha`: The significance level for the post-hoc tests.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

## `friendchip.runners.growth_time_analysis`

Growth rate over time analysis runner.

### `runners.growth_time_analysis.RESUMES_WORK`

```python
RESUMES_WORK = True
```

A re-run skips a split whose outputs are current. Read by ``friendchip plan``; the decision is `_split_decision`.

### `runners.growth_time_analysis.TEST_MAX_FRAMES`

```python
TEST_MAX_FRAMES = 60
```

### `runners.growth_time_analysis.TIME_ANALYSIS_DIR_NAME`

```python
TIME_ANALYSIS_DIR_NAME = 'time_analysis'
```

### `runners.growth_time_analysis.POSITIVE_METRIC`

```python
POSITIVE_METRIC = 'growth_rate'
```

### `runners.growth_time_analysis.SIGNED_METRIC`

```python
SIGNED_METRIC = 'growth_rate_all_windows'
```

### `runners.growth_time_analysis.CELL_NUMBER_TIME_METRIC`

```python
CELL_NUMBER_TIME_METRIC = CELL_NUMBER_METRIC
```

The cell-number rate over time: d ln N/dt frame by frame, the whole channel's biomass-weighted rate minus the local slope of ln(mean cell area). A population quantity, so it is NEVER interface-selected — it is written for the whole chamber only, never under an interface scope — and its frame table holds one value per frame, not a mean over windows (no spread). The whole-channel biomass rate travels with it (`biomass_rate`) and is drawn dashed, because the pair is the reading: above the dashed line the cells divide faster than they grow (reductive division), below it they elongate.

### `runners.growth_time_analysis.TIME_METRICS`

```python
TIME_METRICS = (SIGNED_METRIC, POSITIVE_METRIC, CELL_NUMBER_TIME_METRIC)
```

### `runners.growth_time_analysis.PROVENANCE_SCOPE`

```python
PROVENANCE_SCOPE = 'inputs+params'
```

The marker a record carries so a later run knows WHICH contract it was written under. Before 2026-09-19 this stage wrote no record at all and the verifier globbed every combined CSV one level down: selecting a split whose outputs did not exist passed on another split's files, and a narrowed run failed because a preserved out-of-scope split's CSV named other positions.

### `runners.growth_time_analysis.RUN_RECORD_NAME`

```python
RUN_RECORD_NAME = '_growth_time_run.json'
```

The run-level record beside the split directories: which of the requested splits produced output, and which legitimately produced none. Without it a DELETED split directory reads exactly like a split that had no data.

### `runners.growth_time_analysis.window_frame_table`

```python
def window_frame_table(
    nested: Mapping[Any, Mapping[Any, float]],
    channel: str,
    *,
    min_frames: int,
    start_frame: int,
    end_frame: int,
) -> pd.DataFrame | None
```

One row per frame: the mean, SD, count and SE of that frame's window rates.

``nested`` is ``{frame: {trackID: rate}}``. The frame window is applied
first, then the ``min_frames`` track-length rule. Each window counts once,
unweighted; the SD of a frame holding a single window is 0.0, not NaN, and
the SE is that SD over the square root of the count. None when nothing is
left to tabulate.

**Args:**

- `nested`: The window rates as `{frame: {trackID: rate}}`, in h⁻¹.
- `channel`: The channel's name, used only in the log lines.
- `min_frames`: The fewest frames a track must hold a window on, inside the frame window, to be kept; 1 or less keeps every track.
- `start_frame`: First absolute frame number kept (inclusive).
- `end_frame`: Last absolute frame number kept (inclusive); a negative value leaves the window open at the top.

### `runners.growth_time_analysis.cell_number_frame_table`

```python
def cell_number_frame_table(
    stats: Mapping[str, Any],
    settings: _TimeSettings,
    *,
    start_frame: int,
    end_frame: int,
    pos_num: int | None = None,
) -> pd.DataFrame | None
```

The cell-number rate per frame, as a frame table the curves can draw.

Same columns as :func:`window_frame_table` so the combine/plot path is shared:
``mean_growth_rate`` is the cell-number rate on that frame, ``count`` the cells
on it, and ``std_growth_rate`` / ``se_growth_rate`` NaN — one population value
per frame has no spread across windows. Plus ``biomass_rate`` (the whole
channel's, drawn dashed beside it) and ``mean_cell_area_um2``.

**Args:**

- `stats`: One channel's whole-channel statistics, as `read_window_rates` fills them (`frame_area`, `frame_cells`, `frame_window_sums`); missing keys read as empty.
- `settings`: The stage settings; its frame interval (`time_between_images_min`), window length (`min_image_number`), pixel size (µm) and recorded acquisition times are read.
- `start_frame`: First absolute frame number kept (inclusive).
- `end_frame`: Last absolute frame number kept (inclusive); a negative value leaves the window open at the top.
- `pos_num`: The position number whose recorded acquisition times are used; `None` (default) uses the nominal interval.

### `runners.growth_time_analysis.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Growth-rate time series per analysis scope, split by split.

Without `growth_time_analysis.selected_splits`, while `splits.split_ranges` declares
splits, a lineage folder of a split it does not declare (a renamed split) and
the unsplit root (from before splits were added) are named in the message and
`details["stale_split_folders"]`, not analysed.

A split whose records match what it would be computed from now is skipped and its
files stay untouched; `details["splits_reused"]` names it, and every
other entry of `details` covers it as if it had run. ``--force`` and test mode
skip nothing.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the `growth_time_analysis` and `growth_analysis` sections, the factors and the replicate gate are read.
- `test`: Test mode (`--test`): the positions `growth_analysis --test` takes (the highest-numbered one at the lowest and at the highest level), at most each split's first frame and the `TEST_MAX_FRAMES` frames after it; reads the real lineage tables and the real scope record, and writes under `Growth_rates_analysis/Verifications/<scope>/time_analysis/` instead of the real tree.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.growth_time_analysis.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many splits a re-run would KEEP, and how many it would redo, for
``friendchip plan``: the decision `run` takes on each split. A
split with no tracking output yet is counted as unknown.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Preview the test-mode run, which never resumes: the answer is a note that every split is recomputed, not a count.

### `runners.growth_time_analysis.verify_growth_time_analysis_outputs`

```python
def verify_growth_time_analysis_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Return a dict with 'ok' bool and 'missing' / 'found' file lists.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Check what a `test=True` run writes (the same reduced positions and per-split frame window, under `Growth_rates_analysis/Verifications/<scope>/time_analysis/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.interaction_model`

Interaction-model runner (Phase B of the interaction-analytics expansion).

### `runners.interaction_model.RESUMES_WORK`

```python
RESUMES_WORK = True
```

A re-run skips a split whose outputs are current. Read by ``friendchip plan``; the decision is `_split_decision`.

### `runners.interaction_model.INTERACTION_MODEL_DIR_NAME`

```python
INTERACTION_MODEL_DIR_NAME = 'interaction_model'
```

### `runners.interaction_model.PROVENANCE_SCOPE`

```python
PROVENANCE_SCOPE = 'inputs+params'
```

The marker a split's record carries: it fingerprints the files the split read, the lineage tables and the range table of growth_radius_analysis that the length cross-check reads (`_a1_range_table_path`; none there fingerprints as none), as well as what decided its fits.

### `runners.interaction_model.ELL_S_BAR_NOTE`

```python
ELL_S_BAR_NOTE = 'Error bars: fit precision only, not chamber-to-chamber spread.'
```

The foot note of every figure that draws ``screening_length_se`` as an error bar. The SE is the fit's precision with the cell-frames taken as independent; leaving one chamber out moved ℓ_s about 10 times further (median 9.6), so the bar is not the error between chambers. Says what the bar covers and calculates nothing new.

### `runners.interaction_model.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Fit the analytic screened-diffusion cross-feeding model from the lineage tables.

While `splits.split_ranges` declares splits, a lineage folder of a split it does
not declare (a renamed split) and the unsplit root (from before splits were
added) are named in the message and `details["stale_split_folders"]`, not
fitted.

A split whose record matches what it would be fitted from now is skipped and its
files stay untouched; `details["splits_reused"]` names it, and every
other entry of `details` covers it as if it had run. ``--force`` and test mode skip
nothing, and a split with nothing to fit leaves no record, so it is read every time.

A position whose lineage table could not be read is named per split in
`details["failed_positions_by_split"]` and the message, its split keeps no
record, and the run returns rc=1, never the not-applicable skip.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); reads the source directory, the `interaction_model` section, the grouping factor and the replicate gate.
- `test`: Test mode (`--test`): only the first `_TEST_MAX_POSITIONS` positions read, and a group is fitted from `_TEST_MIN_CELLS_FOR_FIT` cells instead of `_MIN_CELLS_FOR_FIT`; writes under `Growth_rates_analysis/Verifications/whole_chamber/interaction_model/` instead of the real tree, and reads the radius analysis's range table from that same `Verifications/` tree (its test output). The sparse-channel gate still reads the real whole-chamber `growth_data.csv`.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.interaction_model.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many splits a re-run would KEEP, and how many it would redo, for
``friendchip plan``: the decision `run` takes on each split. A
split with no rate table yet is counted as unknown.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Preview the test-mode run, which never resumes: the answer is a note that every split is recomputed, not a count.

### `runners.interaction_model.verify_interaction_model_outputs`

```python
def verify_interaction_model_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check the interaction-model output directory and its core files.

[INV-11] The outputs are a fixed aggregate set (not per-position). The
per-Monod plots are best-effort, but a successful run always writes the
summary CSV + the ℓ_s-vs-Cm plot (any run that fits ≥1 group), so those are the
verifiable core.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the grouping factor decides the names checked, and the settings the fit reads (`interaction_model`, the replicate gate) are checked against each split's record.
- `test`: Check what a `test=True` run writes (under `Growth_rates_analysis/Verifications/whole_chamber/interaction_model/`) instead of the full run's outputs ([INV-11]).

## `friendchip.runners.lineage`

Lineage runner.

### `runners.lineage.TRACKING_TABLE_RE`

```python
TRACKING_TABLE_RE = re.compile('tracking_table_time(\\d+)\\.csv$')
```

### `runners.lineage.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``; declared, not inferred by symbol grep. Kept honest by a rule in the maintainers' test suite.

### `runners.lineage.LINEAGE_TABLE_COLUMNS`

```python
LINEAGE_TABLE_COLUMNS = ...
```

Column order of the lineage table (MIDAP's format; public, do not rename).

### `runners.lineage.IDENTITY_CONFIDENCE_NAME`

```python
IDENTITY_CONFIDENCE_NAME = 'identity_confidence.json'
```

Written by segmentation's derivation beside each derived channel's masks.

### `runners.lineage.REPORTER_LOCAL_BOX_UM`

```python
REPORTER_LOCAL_BOX_UM = 6.6
```

The side, in µm, of the square around each cell pixel whose cell-free pixels give the ``local`` reporter background. Measured on a reporter experiment, 2026-11-27: the field varied 1.5-1.7x along the chamber in every position, so a per-frame median read the gradient as expression; a 51 px box at 0.13 µm/px took the cell / background ratio from 0.72-1.42 across the chamber to 0.96-1.09. Converted to an odd pixel count by `_local_box_px`.

### `runners.lineage.REPORTER_LOCAL_MIN_FREE_PIXELS`

```python
REPORTER_LOCAL_MIN_FREE_PIXELS = 10
```

Fewer cell-free pixels than this in the box around a cell (averaged over the cell's pixels) is no estimate of its local background: the cell reads NaN. Measured on the same experiment: at 50, 7-37% of a packed chamber's cells read NaN with no steadier ratio along the chamber; at 10, at most 0.2%.

### `runners.lineage.REPORTER_LOCAL_FOOTPRINT_SHARE`

```python
REPORTER_LOCAL_FOOTPRINT_SHARE = 0.5
```

Which cell-free pixels the ``local`` background may use: those inside the chamber's footprint, a pixel some cell covers in at least this share of the frames since a cell first covered it, over the job's frames. The medium channel beyond the opening (bright, cells rarely there) and the PDMS beyond the walls (never covered) are then left out. Measured on a reporter experiment, 2026-11-27, where the field is brightest at the opening. Without the footprint the depth tenth nearest it read 41-48 counts below the chamber's middle and the closed end's up to 59 above (a typical signal is ~10); with it, 19-25 below and 12-20 above, the rest of the trend possibly the cells' own. A share of all frames instead left a chamber's growth front without a value (5% of one position's cells); since-first-covered does not (0.09%).

### `runners.lineage.REPORTER_BAND_UM`

```python
REPORTER_BAND_UM = 4.0
```

The height, in µm, of the band of chamber depth, centred on a cell's centroid row and across the whole chamber, whose cell-free in-chamber pixels give the ``band`` reporter background: their MEDIAN. Measured on a reporter experiment, 2026-11-27: it follows the field along the chamber as ``local`` does, but one bright cluster's light is a small share of a band's free pixels where it is most of a 6.6 µm box's, so a clustered ON cell read 0.66 of its band reading against ``local`` (isolated ON cells 0.85). Converted to an odd pixel count by `_band_px`.

### `runners.lineage.crop_mask_shape_refusal`

```python
def crop_mask_shape_refusal(
    frame_shape: Sequence[int],
    mask_shape: Sequence[int],
) -> str | None
```

Why a position's crop no longer fits its masks, or ``None``.

Segmentation cut its masks from the crop rectangle as it was then; when the
rectangle has been redrawn since, the cropped frames differ in size from the
masks and nothing measured on them lines up.

**Args:**

- `frame_shape`: ``(height, width)`` of a raw frame through today's crop.
- `mask_shape`: ``(height, width)`` of the position's segmentation masks.

### `runners.lineage.REPORTER_GLOW_SIGNAL_MULTIPLE`

```python
REPORTER_GLOW_SIGNAL_MULTIPLE = 1.0
```

A position's outside-chamber reporter background is called raised when it sits above the experiment's floor by more than this many typical cell signals: then a glow over that field is as large as what the cells add, and neither background subtraction can be read there. Measured on a reporter experiment, 2026-11-20: one position's outside background sat about 370 counts over a floor the other 14 shared within 20, against a cell signal of about 40.

### `runners.lineage.REPORTER_GLOW_MIN_POSITIONS`

```python
REPORTER_GLOW_MIN_POSITIONS = 3
```

Positions with a measured outside background the check needs: with two the floor is a point between them, not a position's value.

### `runners.lineage.REPORTER_GLOW_FLOOR_PERCENTILE`

```python
REPORTER_GLOW_FLOOR_PERCENTILE = 25
```

The floor is this percentile of the positions' outside backgrounds, taken as the position at or below it (``method="lower"``), so the floor is always one position's own value: a glow only adds to the camera's floor, so the clean positions are the low tail. The median moved up into the glow once half the positions or more glowed and then named too few of them; an interpolated quartile does the same with few positions (415, 475, 480 gives 445, naming neither glowing one). The lower quartile stays on a clean position until about three quarters glow. With four positions or fewer it is their minimum, so there one position reading low sets the floor; with more it does not. On the reporter experiment of 2026-11-20 the 14 clean positions sit within 5 counts of each other, under a cell signal of 8 (GFP) to 60 (mCherry), so both floors name the same two.

### `runners.lineage.TEST_RUN_FRAMES`

```python
TEST_RUN_FRAMES = 5
```

The frames a ``--test`` run builds per job: the first this many tracking tables of each channel's first split.

### `runners.lineage.GLOW_WINDOW_TEST_RUN`

```python
GLOW_WINDOW_TEST_RUN = ...
```

What the reporter background check compared, recorded on each reporter's check: a ``--test`` run builds `TEST_RUN_FRAMES` frames of one position's first split, so the other positions' earlier tables enter it over the same window, never over the whole movie, which a slow drift or a split's later medium would set apart from those few frames. A full run and a run ``--positions`` narrowed read every split whole.

### `runners.lineage.GLOW_WINDOW_WHOLE_MOVIE`

```python
GLOW_WINDOW_WHOLE_MOVIE = 'every split, whole movie'
```

### `runners.lineage.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Build cell lineages from STRACK tracking tables and write MIDAP-style output.

Reads:
  Tracking/PosNN/&lt;Channel>/[&lt;split>/]tracking_output/tracking_table_timeN.csv
  Segmentation_masks/PosNN/&lt;Channel>/[&lt;split>/]*_cp_masks.tif
  Tiff/PosNN/&lt;Channel>/*.tif  (crop/stab sidecar applied if present)

Writes to Tracking/PosNN/&lt;Channel>/[&lt;split>/]lineage/.

A channel tracked once over the declared split span (its root
`tracking_manifest.json` carries the whole-movie layout marker) is built once,
into the channel root's `lineage/`, whose `lineage_manifest.json` then carries
the marker and the span every reader of `lineage/` asks; the per-split folders
an earlier run left beside it are superseded, named in the message and
`details["superseded_split_folders"]`, never built. A whole-movie tracking over
another span than the splits declare now is named as a loss: re-run tracking.

While `splits.split_ranges` declares splits, a tracking folder of a split it
does not declare (a renamed split) and the channel root's unsplit
`tracking_output/` (from before splits were added) are an earlier run's: they
are named in the message and `details["stale_split_folders"]`, not built. So is a folder an older tracking wrote a `+` split into without
the sign (`CA/` for `+CA`), by its name or, when another declared split
owns the name, by the split its `tracking_manifest.json` records; the log
gives each one's rename.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position selection, lineage's channel selection, the `lineage` section, the TIFF root and the sample sheet are read.
- `test`: Test mode (`--test`): only the highest-numbered position, only the first tracking output of each channel (the channel root's `tracking_output/` when it is a tracking over the declared split span, or the unsplit run and `splits.split_ranges` declares no split; else the first declared split's directory by name), and a stack of at most 5 frames; reads the real `Tracking/` output and writes under `Tracking/PosNN/<Channel>/[<split>/]Verifications/lineage/` instead of the real `lineage/`. Positions without tracking output are not reported as losses.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.lineage.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many lineage jobs a re-run would SKIP, and how many it would redo.

Read by ``friendchip plan``. Jobs come from
``_resolve_lineage_jobs`` — the same resolver ``run`` and
``verify_lineage_outputs`` share ([INV-11]) — and the verdict from the same
``job_is_complete`` call ``_process_one`` makes, ``owns_dir=False`` included.
That flag is not incidental: ``lineage/`` is SHARED with ``growth_analysis``,
so a whole-directory count reads 6 files against a manifest of 4 and refuses
to resume on every real experiment while every fixture passes.

**This is the expensive preview**, and deliberately so. ``run`` makes this
decision in the WORKER precisely because ``_lineage_inputs`` stats every
tracking table, and 120 jobs of that over SMB is minutes of serial driver
time. Asking here pays that on the driver, once, because the alternative —
a cheaper approximation — is the preview that disagrees with the run.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the same keys `run` reads, plus `--force`.
- `test`: Preview the test-mode run (the highest-numbered position, the first split of each channel, under `[<split>/]Verifications/lineage/`) instead of the full one.

### `runners.lineage.verify_lineage_outputs`

```python
def verify_lineage_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check the lineage/ dirs run produced, and that they are THIS run's.

Existence alone is not a tie to this run — lineage outputs are left in place,
so the next run's verifier is satisfied by the previous one's files. Each
job's own `_job.json` ([INV-21]) is checked alongside: `owns_dir=False`
because `lineage/` is SHARED — `growth_analysis` writes
`track_output_strack_updated.csv` and its jump-gate sidecar in beside
lineage's four files, so a whole-directory count reads 6 against a manifest of
4. That is the same trap that made lineage un-resumable on every real
experiment until 2026-08-10, and it is invisible to a fixture directory,
which only ever holds what the stage under test wrote.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the same keys `run` reads.
- `test`: Check what a `test=True` run writes (the highest-numbered position, the first split of each channel, under `[<split>/]Verifications/lineage/`) instead of the full run's outputs, and report no position as unresolved; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.lineage_selection`

Lineage-selection runner (Phase C of the interaction-analytics expansion).

### `runners.lineage_selection.LINEAGE_SELECTION_DIR_NAME`

```python
LINEAGE_SELECTION_DIR_NAME = 'lineage_selection'
```

### `runners.lineage_selection.PROVENANCE_SCOPE`

```python
PROVENANCE_SCOPE = 'inputs+params'
```

The marker a split's record carries once it fingerprints the lineage tables the split read (`split_input_files`). A record written before carries none: it was written with no inputs, so it is read against that narrower contract (its settings), and a processed experiment does not turn stale on the upgrade.

### `runners.lineage_selection.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Infer phenotypic selection from the lineage trees.

Chronological against retrospective selection. While `splits.split_ranges`
declares splits, a lineage folder of a split it does not declare (a renamed
split) and the unsplit root (from before splits were added) are named in the
message and `details["stale_split_folders"]`, not analysed.

A position whose lineage table could not be read is named per split in
`details["failed_positions_by_split"]` and the message, its split keeps no
record, and the run returns rc=1.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); reads the source directory, the `lineage_selection` section, the frame interval and pixel size, the crop rectangles, the grouping factor and the replicate gate.
- `test`: Test mode (`--test`): only the first `_TEST_MAX_POSITIONS` positions read, with a group kept from 4 tracks (instead of `lineage_selection.min_tracks_per_group`) and from one position (instead of two); writes under `Growth_rates_analysis/Verifications/whole_chamber/lineage_selection/` instead of the real tree. The sparse-channel gate still reads the real whole-chamber `growth_data.csv`.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.lineage_selection.verify_lineage_selection_outputs`

```python
def verify_lineage_selection_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check the lineage-selection output directory and its core files.

[INV-11] The outputs are a fixed aggregate set (not per-position). The
landscape/distribution plots are best-effort, but a successful run always
writes the summary CSV + the strength-vs-Cm plot, so those are the verifiable
core.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the channels, splits, grouping factor and `lineage_selection` settings decide the names checked.
- `test`: Check what a `test=True` run writes (under `Growth_rates_analysis/Verifications/whole_chamber/lineage_selection/`) instead of the full run's outputs ([INV-11]).

## `friendchip.runners.movies`

### `runners.movies.MOVIES_OUTPUT_DIR`

```python
MOVIES_OUTPUT_DIR = 'Movies'
```

### `runners.movies.ChannelPaint`

```python
@dataclass(frozen=True)
class ChannelPaint
    # constructor: __init__(
    colour: str,
    natural: bool = False,
    display_range: tuple[float, float] | None = None,
    smooth_px: float = 0.0,
    mode: str = 'image',
    background: str = 'gap',
    range_unit: str = 'counts',
    range_percentiles: tuple[float, float] | None = None,
    range_note: str = '',
) -> None
```

Fields:

```python
colour: str
natural: bool = False
display_range: tuple[float, float] | None = None
smooth_px: float = 0.0
mode: str = 'image'
background: str = 'gap'
range_unit: str = 'counts'
range_percentiles: tuple[float, float] | None = None
range_note: str = ''
```

How one channel is painted into the composite: a colour, or no tint at all.

`natural` is not expressible as a colour, which is why this is a record and not
a string. "Natural" means the channel's own greyscale, and that requires
bypassing `boost_factor` — which is GLOBAL. The obvious encoding, white at
`opacity / boost`, is lossy: `boost` may be below 1 (the setting allows 0.1),
and the alpha it would need is then above 1 and clamps, so the channel silently
renders dimmer than asked. It would also go stale the moment someone changed the
boost, which is the status-record-outliving-its-subject shape this repo bans.

The opacity is still folded into `colour`'s alpha by `_apply_opacity`, for a
natural channel too — a natural channel at 40% is an ordinary thing to want. Only
the RGB is discarded.

#### `runners.movies.ChannelPaint.coerce`

```python
@classmethod
def coerce(value: Any) -> ChannelPaint
```

Accept a bare colour string, so a caller that has no opinion needs none.

### `runners.movies.CELL_GHOST_GREY`

```python
CELL_GHOST_GREY = 0.22
```

The grey (0-1, untinted, unboosted, times the channel's opacity) a cell-painted channel draws a cell with no reading in, and every pixel of a frame no lineage table holds.

### `runners.movies.CellFrame`

```python
@dataclass(frozen=True)
class CellFrame
    # constructor: __init__(labels: np.ndarray | None, values: Mapping[int, float]) -> None
```

Fields:

```python
labels: np.ndarray | None
values: Mapping[int, float]
```

One frame's cells for a channel painted per cell.

`labels` is the lineage label plane (track ids, 0 = background), or None when
no lineage table holds the frame; `values` maps a label to its reporter mean
minus the background. A label with no entry has no reading.

### `runners.movies.CellPaintSource`

```python
class CellPaintSource
    # constructor: __init__(
    channel: str,
    background: str,
    stacks: list[tuple[H5Frames, FrameIndex, dict[int, dict[int, float]]]],
    stamp: tuple[int, ...],
) -> None
```

One reporter channel's per-cell readings at one position, over every split.

Each lineage directory (root and splits) brings its label stack and readings;
an absolute frame number finds the stack holding it. Counts what it could not
paint, for the log line at the end of a movie.

#### `runners.movies.CellPaintSource.shape`

```python
@property
shape: tuple[int, ...]
```

*No docstring.*

#### `runners.movies.CellPaintSource.frame`

```python
def frame(frame_no: int) -> CellFrame
```

The cells and readings at absolute frame `frame_no` (counted).

### `runners.movies.IMAGE_RANGE_FRAMES`

```python
IMAGE_RANGE_FRAMES = 8
```

Frames read per position, evenly spaced over its listing, to sample an image-painted channel's pixels.

### `runners.movies.IMAGE_RANGE_PIXELS_PER_FRAME`

```python
IMAGE_RANGE_PIXELS_PER_FRAME = 20000
```

Pixels kept from each sampled frame (a regular stride over the cropped, blurred plane), so a large frame does not outweigh the others or fill the memory.

### `runners.movies.RANGE_MAX_READINGS`

```python
RANGE_MAX_READINGS = 2000000
```

Readings kept per channel at most (a regular stride over all of them); a cell paint usually holds fewer, and every one is used.

### `runners.movies.RANGE_HISTOGRAM_BINS`

```python
RANGE_HISTOGRAM_BINS = 48
```

Bins of the preview's histogram, log-spaced over the positive readings.

### `runners.movies.RANGE_QUANTILE_STEPS`

```python
RANGE_QUANTILE_STEPS = 1000
```

Steps of the quantile table the preview sends beside the histogram: the reading at every 100 / RANGE_QUANTILE_STEPS percent, so dragging a range line in percentile mode sets the percentile of the experiment's own readings at 0.1 % resolution, not an estimate from the histogram's bins.

### `runners.movies.ResolvedRange`

```python
@dataclass(frozen=True)
class ResolvedRange
    # constructor: __init__(
    channel: str,
    unit: str,
    mode: str,
    background: str | None,
    percentiles: tuple[float, float] | None,
    counts: tuple[float, float] | None,
    readings: int,
    nonpositive: int,
    sampled: str,
    reason: str = '',
    edges: tuple[float, ...] = (),
    bins: tuple[int, ...] = (),
    quantiles: tuple[float, ...] = (),
) -> None
```

Fields:

```python
channel: str
unit: str
mode: str
background: str | None
percentiles: tuple[float, float] | None
counts: tuple[float, float] | None
readings: int
nonpositive: int
sampled: str
reason: str = ''
edges: tuple[float, ...] = ()
bins: tuple[int, ...] = ()
quantiles: tuple[float, ...] = ()  # The reading at each of `RANGE_QUANTILE_STEPS` + 1 evenly spaced percentiles (0 to 100), the preview only: what a dragged line's percentile is read off.
```

One fluorescence channel's display range over the experiment's readings.

`counts` is the (min, max) the movie maps to black and full colour, or None
when a range in percentiles could not be resolved (`reason` says why). For a
channel whose range is typed in counts it is that range, as typed. `edges` and
`bins` are the histogram of the positive readings (log-spaced edges, counts per
bin), filled only when asked for (the preview); `nonpositive` counts the
readings at or below 0, which a log axis cannot show.

### `runners.movies.resolve_display_ranges`

```python
def resolve_display_ranges(
    config: Mapping[str, Any],
    channels: Sequence[tuple[str, ChannelPaint | str]],
    *,
    positions: Sequence[str],
    src_dir: Path,
    tiff_source: str,
    tiff_dir: str,
    denoised_root: Path | None = None,
    histogram: bool = False,
    cached: bool = False,
) -> dict[str, ResolvedRange]
```

Each fluorescence channel's display range over the experiment's readings.

The one door the run and the preview share. A channel whose range is
in percentiles (`range_unit: percentile`) gets them resolved to counts with
`np.nanpercentile` over its readings: for a cell paint every cell reading
(reporter mean minus its paint background) of every lineage table at
`positions`, every split and frame; for an image paint a sample of the pixels
the movie draws (`IMAGE_RANGE_FRAMES` frames per position, after crop/stab and
the blur). No readings, or a max that does not come out above the min, leaves
it unresolved, with the reason. A LIF-direct image paint is sampled from the
TIFF export, which holds other counts than the raw file when the export was
rescaled; it is then left unresolved and says so.

**Args:**

- `config`: The experiment config; the channels' paint settings are read off `channels`, the lineage tables and TIFFs are found through it.
- `channels`: The run's channels and paints (`_resolve_active_channels`); a bare colour string and a phase channel are skipped.
- `positions`: The positions to read (`range_positions`: the experiment's), all of them, also for a test run, a subset movie or a preview of one position.
- `src_dir`: The experiment's source directory (the TIFF and Tracking trees).
- `tiff_source`: `movies.tiff_source`, as resolved.
- `tiff_dir`: The resolved TIFF root (`_tiff_root`), as a string.
- `denoised_root`: The configured denoised set, for ``crop_stab_denoised``.
- `histogram`: Also resolve every channel whose range is typed in counts, and fill each result's histogram (the preview); the run leaves both out.
- `cached`: Keep the readings between calls, keyed on the inputs' mtimes (the preview); the run reads once.

### `runners.movies.PREVIEW_MAX_SIDE`

```python
PREVIEW_MAX_SIDE = 768
```

### `runners.movies.MoviePreview`

```python
@dataclass(frozen=True)
class MoviePreview
    # constructor: __init__(
    image_bgr: np.ndarray,
    frame_number: int,
    channels: tuple[tuple[str, ChannelPaint], ...],
    frame_numbers: tuple[int, ...],
    notes: tuple[str, ...],
    counts: tuple[ChannelCounts, ...] = (),
    ranges: tuple[ResolvedRange, ...] = (),
) -> None
```

Fields:

```python
image_bgr: np.ndarray
frame_number: int
channels: tuple[tuple[str, ChannelPaint], ...]
frame_numbers: tuple[int, ...]
notes: tuple[str, ...]
counts: tuple[ChannelCounts, ...] = ()
ranges: tuple[ResolvedRange, ...] = ()
```

One composited preview frame, plus what it took to make it.

`channels` is what `_resolve_active_channels` actually decided, effective
colours included — so the panel can state the phase-off default and the
metadata-detected preset rather than leaving the user to run a movie to find
out. `notes` carries every reason something was skipped; a preview that
silently drops a channel is the failure this whole block is written against.

### `runners.movies.ChannelCounts`

```python
@dataclass(frozen=True)
class ChannelCounts
    # constructor: __init__(
    channel: str,
    p1: float,
    median: float,
    p99_9: float,
    background: str | None = None,
    unread: int = 0,
) -> None
```

Fields:

```python
channel: str
p1: float
median: float
p99_9: float
background: str | None = None
unread: int = 0
```

One fluorescence channel's counts on the previewed frame (after crop/stab).

Taken on the values the display range is applied to — after `smooth_px` — so
the numbers read straight into `display_min` / `display_max`. A low percentile
of a frame is not the background in general (it moves with how much of the
frame the cells cover), which is why these are shown, never written.

### `runners.movies.preview_frame`

```python
def preview_frame(
    config: Mapping[str, Any],
    pos_name: str,
    *,
    frame_number: int | None = None,
    max_side: int = PREVIEW_MAX_SIDE,
) -> MoviePreview
```

Composite one frame exactly as `movies` would draw it, at preview size.

`frame_number` defaults to the middle of the timeline rather than the first
frame: frame 1 of a microfluidics acquisition is very often an empty chamber,
which is the least useful thing a colour preview could show.

Raises `ValueError` when there is nothing to draw — the caller turns that into
a message, because "no preview" with a reason is the point and a blank panel
is not.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the TIFF root, `channels.selected` (the channels drawn), the `movies` section (source, per-channel enable and paint, preset) and the crop/stab rectangles are read.
- `pos_name`: The position to preview (`PosNN`); a chamber previews its whole image under a source that applies no crop, as its movie does.
- `frame_number`: The absolute frame number to draw; one not held by every enabled channel is replaced by the nearest that is (with a note). `None` takes the middle of the frames all enabled channels share.
- `max_side`: The longest side of the preview in px; a larger frame is downscaled to it (default `PREVIEW_MAX_SIDE`, 768).

### `runners.movies.range_positions`

```python
def range_positions(config: Mapping[str, Any]) -> list[str]
```

The positions a range in percentiles is resolved over: the experiment's.

Every analysed position (`_resolve_positions`), plus any the movie's own
selection adds, never just the movie's: a movie of the no-drug positions and
one of the drug positions, rendered apart, must map the same counts, or one
cell reads bright in one and dim in the other (on a reporter
experiment two chambers alone gave 120-680 counts where the whole experiment
gives about 189-2,627).

**Args:**

- `config`: The experiment config.

### `runners.movies.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Render one timelapse movie per position from the TIFFs or the raw file.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the `movies` section, the position and channel selections, the frame ranges and the crop/stab rectangles are read.
- `test`: Test mode (`--test`): only the first position and the first 20 frames of its timeline; reads the real TIFFs (or raw file) and writes under `Movies/Verifications/` instead of `Movies/`.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.movies.verify_movies_outputs`

```python
def verify_movies_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    written: Sequence[str] | None = None,
) -> dict[str, Any]
```

Return a dict with 'ok' bool and 'movies_found' count.

verify-record-exempt: `movies` is a SIDE TOOL, not a pipeline stage, and this
verifier is deliberately lenient — it requires only that one configured
position produced a movie, because a per-position skip here is a normal
outcome (a position the user did not want, a source file that has moved on).
Tightening it to "this run wrote these files" would report a deliberate
partial render as a failure, and nothing downstream consumes `Movies/`, so
the stale-artifact hazard the rule guards costs nothing here. The strict
counterpart already exists where it matters: `growth_movies` clears its stale
output and `growth_radius_movies` reads its own `_movies_manifest.json`. What
it does hold to: a position the run would refuse (`_movie_geometry_refusal`:
[INV-06] at use, or a denoised set cut under other geometry than now) is named in ``refused`` and fails it, whatever movie of it is
left on disk.

From `run` it is handed ``written``, the movies THIS run published, and checks
those: each present and not empty. Standalone it looks at ``Movies/`` itself, top
level only — movies writes nowhere deeper, and ``rglob`` let a sibling tool's
``Movies/single_track/PosNN_…`` or a ``--test`` movie under ``Verifications/``
cover a position — and never at a ``*.tmp.mp4`` a killed render
left staged (the writer is atomic).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, `movies.layout` and the movie position selection are read. Not read when `written` is given.
- `test`: Look in `Movies/Verifications/` (where a `test=True` run writes) instead of `Movies/`; ignored when `written` is given.
- `written`: The movie paths this run published; when given, only these are checked (each present and non-empty, and at least one). `None` looks at the top level of the output directory instead.

## `friendchip.runners.optical_flow`

### `runners.optical_flow.OPTICAL_FLOW_DIR_NAME`

```python
OPTICAL_FLOW_DIR_NAME = 'Optical_flow_analysis'
```

### `runners.optical_flow.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``; declared, not inferred by symbol grep. Kept honest by a rule in the maintainers' test suite.

### `runners.optical_flow.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many optical-flow jobs a re-run would SKIP, and how many redo.

Read by ``friendchip plan``. Scope comes from
``_resolve_of_scope`` — shared with ``run`` and the verifier — and the
verdict from the same ``_job_is_done`` ``_process_job`` consults, over the
dependencies ``_job_dependencies`` resolves for both ([INV-11]). It used to
pass only the frame range and split names here, which is the same thinness
the run side had: a preview promising a skip while the run
recomputes is a status record about work that has not happened yet.

A disabled stage is reported as a note rather than as work: `optical_flow` is
off by default, and "0 jobs to skip" would read as "nothing to do here"
instead of "you have not turned this on".

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `optical_flow.enabled` (a disabled stage returns a note), `paths.source_directory`, the `optical_flow` section, the position and channel selections, each position's frame range, the split names, the crop/stab rectangles and `--force` are read.
- `test`: Preview the test-mode run (the highest-numbered position, the first 11 frames of its frame range when one is set, no visualisations, under `Optical_flow_analysis/Verifications/`) instead of the full one.

### `runners.optical_flow.verify_optical_flow_outputs`

```python
def verify_optical_flow_outputs(
    config: Mapping[str, Any],
    sc: _OfScope,
) -> dict[str, Any]
```

Check each job's ``magnitude.h5``, and that it is THIS run's.

An existence check gets strictly more permissive with time: the outputs are
never cleared, so a later run's verifier is satisfied by an earlier one's h5 —
including after the frame range or the split selection changed, which is
exactly what the job manifest right beside it records.

It asks ``_job_is_done``'s own question, over ``_job_dependencies``' full
dependency set. It used to call ``manifest_contradicts_disk`` with **no
arguments at all**, while its caller resolved the current frame range and
splits and discarded them as ``_fr``/``_sp`` — so a record for frames 1–10
with intact files verified clean under a configuration now saying 1–20, which
preview and run both call a redo.

It also makes the same applicability call the run makes. Requiring
``magnitude.h5`` for every configured position × channel reported a stage
INCOMPLETE after a successful run on any experiment where a channel is simply
not at some positions — the case ``_process_job`` skips by design.

A job with NO manifest predates the record and is not reported stale, so an
already-processed experiment does not start failing verification ([INV-21]).

A job whose numbers are complete and whose frame sheets or video are owed is
listed under ``figures_not_drawn`` and is not a pass (a plain re-run redraws
them); figures a redraw gave up on are listed under ``figures_given_up`` and
do not fail it (``_figure_state``).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the crop/stab rectangles and the channel applicability at each position are read from it.
- `sc`: The stage's resolved scope (`_resolve_of_scope`): the roots, positions, channels, mask types, pairing mode, frame ranges and split names `run` used.

### `runners.optical_flow.verify_outputs`

```python
def verify_outputs(config: Mapping[str, Any], *, test: bool = False) -> dict[str, Any]
```

The one door for this stage's verification — used by the registry AND by
``run``, so the two cannot answer differently ([INV-11]).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); with `optical_flow.enabled` false the check returns complete with a note.
- `test`: Check what a `test=True` run writes (the highest-numbered position, the first 11 frames of its frame range when one is set, under `Optical_flow_analysis/Verifications/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

### `runners.optical_flow.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Farneback optical flow per position, mask type and channel (HDF5 output).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `optical_flow.enabled` (a disabled stage returns rc=0 with a note), `paths.source_directory`, the `optical_flow` section, the position and channel selections, each position's frame range, the split names and the crop/stab rectangles are read.
- `test`: Test mode (`--test`): only the highest-numbered position and the first 11 frames of its frame range (of its Phase listing when no range is set), no visualisations; reads the real masks and TIFFs and writes under `Optical_flow_analysis/Verifications/` instead of the real tree.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

## `friendchip.runners.proximity`

Partner proximity per cell-frame, measured from masks and tracks alone.

### `runners.proximity.STAGE`

```python
STAGE = 'proximity'
```

### `runners.proximity.PROXIMITY_MANIFEST_NAME`

```python
PROXIMITY_MANIFEST_NAME = '_proximity_job.json'
```

### `runners.proximity.measure_pair`

```python
def measure_pair(
    cells: tuple[pd.DataFrame, pd.DataFrame],
    labels: tuple[np.ndarray, np.ndarray],
    frame_indices: tuple[Any, Any],
    distances_um: Sequence[float],
    pixel_size_um: float,
    window: tuple[int, int, int, int] = (0, 0, 0, 0),
) -> tuple[pd.DataFrame, pd.DataFrame]
```

Each channel's proximity table: one row per input cell-frame, keyed by
(`trackID`, `frame`) and sorted by frame then trackID.

A row is measured when BOTH stacks hold its frame; otherwise every fraction
is NaN. Pure: no I/O, so the stage worker and the tests share it.

**Args:**

- `cells`: The two channels' lineage rows (`trackID`, `frame`, `x`, `y`, centroids in px), one table per channel in the pair's order. Each output has one row per input row, keyed by `trackID` and `frame`, but sorted by frame then trackID rather than kept in input order.
- `labels`: The two channels' label stacks (frames x height x width), in the same order.
- `frame_indices`: Each stack's `FrameIndex`, mapping an absolute frame number to its stack index.
- `distances_um`: The distances to measure at, in µm; one partner and one own fraction column each.
- `pixel_size_um`: The image's pixel size in µm/px, which turns each distance into a disk radius in px.
- `window`: Pixels of the crop past the chamber's walls, ``(top, bottom, left, right)``, which every disk leaves out (`chamber_window`); all 0 is the whole frame.

### `runners.proximity.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Measure partner and own fractions per cell-frame at every configured distance.

Without `growth_analysis.selected_splits`, while `splits.split_ranges` declares
splits, a lineage folder of a split it does not declare (a renamed split) and
the unsplit root (from before splits were added) are named in the message and
`details["stale_split_folders"]`, not measured.

A position tracked once over the declared split span (both channels'
whole-movie layout) is measured once, into its root `lineage/`, for every
split: each split's cut keeps the lineage stage's ids the table is keyed by.
A position whose two channels are in different layouts is named in
`details["mixed_layout_positions"]`, not measured.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position selection, `growth_analysis.selected_splits`, `growth_radius_analysis.distances_microns`, the pixel size and the channel pair are read.
- `test`: Test mode (`--test`): only the highest-numbered position (every split there); writes each table under `lineage/Verifications/` instead of beside the real lineage outputs, and a position without data is not reported as a loss.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.proximity.verify_proximity_outputs`

```python
def verify_proximity_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Every job ``run`` resolves has both tables, and their records agree with disk.

The same scope as ``run`` ([INV-11]). A table is tied to THIS run by its
manifest: its inputs (both channels) and its parameters (distances, pixel
size, density definition) must still be the ones it records.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the same keys `run` reads.
- `test`: Check what a `test=True` run writes (the highest-numbered position, each table under `lineage/Verifications/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.segmentation`

### `runners.segmentation.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``; declared, not inferred by symbol grep. Kept honest by a rule in the maintainers' test suite.

### `runners.segmentation.OMNIPOSE_DIR_SUFFIX`

```python
OMNIPOSE_DIR_SUFFIX = '_omnipose'
```

### `runners.segmentation.OMNIPOSE_BUILTIN_MODELS`

```python
OMNIPOSE_BUILTIN_MODELS: tuple[str, ...] = ...
```

The built-in networks `segmentation.omnipose.model_phase` and ``model_fluorescence`` accept by name: Omnipose's two-channel 2D networks with a boundary output, its ``C2_BD_MODELS``, the shape this stage's evaluation was written for. Its other names are Cellpose networks, a 3D plant network and an affinity network. Listed here because the page and `verify` read the key in an environment without Omnipose, and because Omnipose turns a name it does not know into ``cyto`` without an error.

### `runners.segmentation.OMNIPOSE_MODEL_KEYS`

```python
OMNIPOSE_MODEL_KEYS = ('model_phase', 'model_fluorescence')
```

The `segmentation.omnipose` keys that name a network, for Phase and for fluorescence.

### `runners.segmentation.OMNIPOSE_MIN_SIZE_PX`

```python
OMNIPOSE_MIN_SIZE_PX = 30
```

Omnipose's smallest object, an AREA in pixels (its ``min_size``): an object under it is dropped. A pixel value tuned on images at 0.13 um per pixel; no stage scales it by the pixel size. The default of `segmentation.omnipose.min_size`.

### `runners.segmentation.OMNIPOSE_DEFAULTS`

```python
OMNIPOSE_DEFAULTS: dict[str, Any] = ...
```

`segmentation.omnipose` — the eval knobs that shape the Phase masks, and the values every run used before they were keys. The resume record folds them in ONLY when they differ from these, so every manifest written before the key existed stays valid; see `_resume_params`.  ``presmooth_sigma`` is a Gaussian blur in pixels applied to the Omnipose INPUT only, before ``normalize99``. 0 = no filter call at all, the historic behaviour. It is recorded only when non-zero, so a config that already set the other two keys (an experiment of 2026-09-03: -4 / untiled) keeps its manifests.  ``min_size`` and ``flow_threshold`` are Omnipose's own two settings of those names, fixed at these values until they became keys; recorded, like the blur, only away from them.

### `runners.segmentation.PRESMOOTH_SIGMA_MAX`

```python
PRESMOOTH_SIGMA_MAX = 3.0
```

Bounds for `presmooth_sigma`. Above ~1 px one microscope's masks already degrade (merges +21% at 1.0), so 3 is a sanity ceiling, not a recommendation.

### `runners.segmentation.OMNIPOSE_DEFAULT_CHANNELS`

```python
OMNIPOSE_DEFAULT_CHANNELS: tuple[str, ...] = ('Phase',)
```

`segmentation.omnipose.channels` — the channels the pair above is applied to; every other channel Omnipose segments runs at `OMNIPOSE_DEFAULTS`. Phase only, because that is the only model the dropout sweep evaluated: applied to `bact_fluor_omni` as well, -4 / untiled made the mCherry pass emit ONE label covering the whole field on an empty mCherry frame, and the mask-majority rule then called every Phase cell mCherry on that frame (two positions of one experiment, 398 frames).

### `runners.segmentation.FIELD_LABEL_MAX_FRACTION`

```python
FIELD_LABEL_MAX_FRACTION = 0.25
```

A label covering more than this fraction of the field is not a cell, whatever Omnipose says — it is the fluorescence model masking an empty frame or the Phase model masking an empty chamber (`mask_threshold` -5). Dropped before the masks are saved AND when the derivation reads them back, so masks already on disk are covered without re-running Omnipose. A confluent chamber is ~1000 cells of ~150 px each in a ~200k px field: one label at a quarter of the field is ~300 merged cells, which nothing legitimate produces.

### `runners.segmentation.BOUNDARY_THICKNESS_PX`

```python
BOUNDARY_THICKNESS_PX = 3
```

The border Omnipose's edge cleaning reads, a LENGTH in pixels (its ``boundary_thickness``): a tracked mask with any pixel inside it is removed. A pixel value tuned on images at 0.13 um per pixel; no stage scales it by the pixel size.

### `runners.segmentation.EVIDENCE_BLOB_MIN_CELLS`

```python
EVIDENCE_BLOB_MIN_CELLS = 4
```

An evidence label that is the majority cover of this many Phase cells or more is a blob, not a red cell, and the derivation does not read it. A red cell's fluorescence mask covers its own Phase cell (a filament is still ONE Phase cell), two at a division or a touching pair, rarely three. Since the evidence is saved uncleaned, blobs touching the frame edge survive too: one 25,470 px label (the frame's median red mask is 256 px) called 152 Phase cells mCherry on one position of a swapped-orientation experiment, every one of them in the ambiguous colour band. Measured on four experiments: labels calling >= 4 cells are 302 on that experiment, 14 on its twin acquired on another microscope and 2 on each usual-orientation experiment. The cells under a dropped label are called by their own calibrated ratio, as any cell the evidence does not cover.

### `runners.segmentation.BLOB_ROLE_RATIO`

```python
BLOB_ROLE_RATIO = 0.5
```

Under a dropped blob, a cell the calibrated ratio leaves GFP but whose own colour still leans red (calibrated ratio above this) goes to the sheet's PROTOTROPH channel when that channel is the red one. The blob is a dense red region and the calibration was fitted with mCherry = auxotroph, so in a swapped pairing the ratio understates a red prototroph: set IX labelled all 14 confident swapped cells of this kind red. In the usual pairing the prototroph is green, so the rule changes nothing there (9 of 10 usual cells of this kind were labelled green). Designed on set IX; tested on set X.

### `runners.segmentation.omnipose_setting_refusal`

```python
def omnipose_setting_refusal(config: Mapping[str, Any]) -> str | None
```

Why the segmentation stage cannot use ``segmentation.omnipose``, or ``None``.

The one rule for the Omnipose settings that are refused rather than read as their
default: a run, its preview and its verification ask it before any
frame is read, and the webapp's save asks it before it writes. Refused: a model
that is neither one of `OMNIPOSE_BUILTIN_MODELS` nor a file that can be read, a
``min_size`` or ``flow_threshold`` that is not a number of 0 or more, a
``min_size`` with a fraction, and a ``tile`` that is not ``true`` or ``false``.
A key `segmentation.omnipose.channels` keeps from every channel is held to it too.

**Args:**

- `config`: The experiment config; the ``segmentation.omnipose`` block is read, and the source directory, where a relative model path starts.

**Returns:** One sentence naming the key, the value as given and why it cannot be used; ``None`` when every setting is usable.

### `runners.segmentation.omnipose_model_refusals`

```python
def omnipose_model_refusals(config: Mapping[str, Any]) -> dict[str, str]
```

``{key: why}`` for each ``segmentation.omnipose`` model this machine cannot use.

The model half of `omnipose_setting_refusal`. The answer is about this machine: a
path that cannot be read here may be readable where the stage runs.

**Args:**

- `config`: The experiment config, read as `omnipose_setting_refusal` reads it.

### `runners.segmentation.MIN_REFERENCE_CELLS`

```python
MIN_REFERENCE_CELLS = 5
```

### `runners.segmentation.BACKGROUND_PERCENTILE`

```python
BACKGROUND_PERCENTILE = 5.0
```

### `runners.segmentation.GFP_REFERENCE_MAX_RAW_RATIO`

```python
GFP_REFERENCE_MAX_RAW_RATIO = 0.3
```

### `runners.segmentation.GFP_REFERENCE_FALLBACK`

```python
GFP_REFERENCE_FALLBACK = 'carry_forward'
```

### `runners.segmentation.MASK_MAJORITY_OVERLAP`

```python
MASK_MAJORITY_OVERLAP = 0.5
```

### `runners.segmentation.OVERLAP_CONFIRMED`

```python
OVERLAP_CONFIRMED = 0.8
```

### `runners.segmentation.A3_DARK_SIGNAL`

```python
A3_DARK_SIGNAL = 0.04
```

### `runners.segmentation.A3_WASHOUT_FRAME_SHARE`

```python
A3_WASHOUT_FRAME_SHARE = 0.1
```

### `runners.segmentation.A3_MIN_AREA_UM2`

```python
A3_MIN_AREA_UM2 = 1.1
```

### `runners.segmentation.GFP_EVIDENCE_COVER`

```python
GFP_EVIDENCE_COVER = 0.5
```

### `runners.segmentation.GFP_EVIDENCE_FULL`

```python
GFP_EVIDENCE_FULL = 0.95
```

### `runners.segmentation.NO_EVIDENCE_BAND`

```python
NO_EVIDENCE_BAND = (0.5, 0.9)
```

### `runners.segmentation.MCHERRY_RESTORE_PERCENTILE`

```python
MCHERRY_RESTORE_PERCENTILE = 75.0
```

### `runners.segmentation.IDENTITY_RULES`

```python
IDENTITY_RULES = CONFIG_CHOICES['segmentation.gfp_derivation.identity_rule']
```

### `runners.segmentation.PLANE_FLOOR`

```python
PLANE_FLOOR = 0.35
```

### `runners.segmentation.IDENTITY_SIDECAR_NAME`

```python
IDENTITY_SIDECAR_NAME = 'identity_frames.json'
```

Per-frame identity record + presence window, written beside the derived masks for EVERY identity rule since 2026-09-06: {frame, phase, gfp, mcherry, unassigned, gfp_present, mcherry_present} per frame, and per channel the first and last corroborated frame. Was `identity_plane.json`, plane-only.

### `runners.segmentation.DERIVED_MANIFEST_NAME`

```python
DERIVED_MANIFEST_NAME = '_derived_job.json'
```

The derivation's own resume/verification record. A SECOND record name in these mask directories on purpose: `_job.json` is Omnipose's — segmentation writes it for the channel it segments — and a derivation record under that name would overwrite it (the two-writers-one-directory rule in _helpers/resume.py).

### `runners.segmentation.LEGACY_GFP_CONFIDENCE_SIDECAR_NAME`

```python
LEGACY_GFP_CONFIDENCE_SIDECAR_NAME = 'gfp_assignment_confidence.json'
```

The retired GFP confidence sidecar, `{stem: {label: 1 - raw mCherry share}}`. No longer written or read; a derivation deletes one an earlier version left. `identity_confidence.json` carries the same raw share.

### `runners.segmentation.IDENTITY_CONFIDENCE_NAME`

```python
IDENTITY_CONFIDENCE_NAME = 'identity_confidence.json'
```

Per-label identity confidence beside EACH derived channel's masks: the raw share of the called colour (`share`, the mirror of the GFP sidecar's number) and the same share in the CALIBRATED two-channel signal (`calibrated`), with the per-frame references the validated rule builds. Lineage merges `calibrated` into both channels' `assignment_confidence` (`share` is recorded, not merged). A label or frame that could not be measured is absent, and the reason is written — never a default number.

### `runners.segmentation.IDENTITY_CONFIDENCE_SCHEMA`

```python
IDENTITY_CONFIDENCE_SCHEMA = 1
```

### `runners.segmentation.ORPHAN_MAX_PHASE_TOUCH`

```python
ORPHAN_MAX_PHASE_TOUCH = 0.2
```

### `runners.segmentation.DERIVE_IO_THREADS`

```python
DERIVE_IO_THREADS = 8
```

Threads used to overlap the derivation's per-frame file I/O. Derivation is I/O-bound, not compute-bound: measured 2026-09-04, the same frames derive in 23 ms each from local disk and ~740 ms each over the CIFS share, so ~97% of it is waiting on the network. The share answers concurrent requests — 44 -> 20 ms per read and 66 -> 32 ms per write going from 1 to 8 threads, plateauing there. Eight is that plateau; more buys nothing and costs memory, because every in-flight frame holds four arrays.

### `runners.segmentation.RESUME_INERT_SEGMENTATION_KEYS`

```python
RESUME_INERT_SEGMENTATION_KEYS = ...
```

### `runners.segmentation.DERIVED_INPUT_SCHEMA`

```python
DERIVED_INPUT_SCHEMA = 2
```

The derivation record's input schema (the rule for a widened fingerprint). A record WITHOUT ``input_schema`` was written while the derivation never resumed: its inputs were the masks alone, which cannot vouch for the fluorescence the rule also reads, so it re-derives once — what every run did before. 2 = the masks + the fluorescence the rule read; params include the registration.

### `runners.segmentation.CARRY_LINK_IOU`

```python
CARRY_LINK_IOU = 0.2
```

Carried identity: a Phase cell on a frame with no fluorescence is linked to the previous frame's cell by one-to-one mutual-best IoU at least CARRY_LINK_IOU, and a cell that leaves unmatched (a daughter, a reshaped outline) to the previous cell covering at least CARRY_LINK_COVER of its own area. Measured on six 61-frame windows of two real 1:1 experiments (one per microscope) with the calls hidden on 2 of every 3 frames: 0.5 / 0.3 left 4-10% of bulk cell-frames unassigned, 0.3 / 0.2 left 0.3-0.7% with no rise in wrong calls (bulk 0.00-0.02%, interface 0.07-1.2%, about the real calls' own frame-to-frame flip rate there; 6.9% on one 262-cell interface where that flip rate was 9%). Checked on five windows of five other experiments the thresholds never saw: bulk wrong 0.00-0.09%, interface wrong 0.03-1.3% and unassigned 0.5-3.3%. The per-window numbers are on the tracker.

### `runners.segmentation.CARRY_LINK_COVER`

```python
CARRY_LINK_COVER = 0.3
```

### `runners.segmentation.AbsentChannelReport`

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

### `runners.segmentation.sweep_absent_channel_masks`

```python
def sweep_absent_channel_masks(
    config: Mapping[str, Any],
    *,
    apply: bool = False,
) -> AbsentChannelReport
```

Directories on disk for a channel the sheet declares holds NO strain.

Masks, exported TIFFs (``Tiff/PosNN/<channel>``) and denoised copies alike
(the TIFFs since 2026-09-08: the sample sheet now gates the export itself, and
the frames exported before that gate are what the movies rendered as a panel of
bleed-through for a strain that is not in the chamber).

The guard in `_process_position` stops new ones being written; this finds the ones
an earlier run already left. It exists because those positions will not be
re-segmented — they are complete and every batch skips them — so the only other
route to a clean tree would be re-running a stage that has nothing left to do, at
the price of re-deriving every position.

Reads the SAME declaration as the guard, so the two cannot disagree, and reports
``(directory, file count)`` per candidate in ``found``. Dry-run unless ``apply``:
this deletes real masks, and the list is meant to be read before it is acted on.
Once applied, disk decides what was removed: a directory still present after
``rmtree`` (which can raise having deleted part of the tree, or return while a
co-tenant holds it) is a failure, with the error or "still present after removal".

A directory reached through a symbolic link anywhere from the first folder
below the experiment (``Segmentation_masks/``, the Tiff root's or
``Denoised_images/``, itself included) down is in ``skipped`` with the reason, never in ``found``, never
removed (`reached_through_link`): a scratch copy of an experiment
may link a top folder, a denoised set, a position or a channel into the real
one. The experiment folder itself, and the folders above a Tiff root
configured outside it, are not asked: they are what the config names. With
the Tiff root the experiment folder (``tiff_directory`` ``"."``) the check of
its folders starts at each position folder.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the TIFF root and the sample sheet's per-position channel declaration are read.
- `apply`: When true, delete each directory found and record it in ``removed`` or ``failures``; when false (the default), delete nothing.

### `runners.segmentation.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Run Omnipose segmentation for all configured positions.

Reads positions/channels from config. Prefers denoised TIFFs when
config["segmentation"]["use_denoised"] is true (off by default): the set the
configured denoising names, refused when only another method's set is there
(``_find_denoised_root``). With no denoised output it falls back to raw TIFFs and
reads crop/stabilisation sidecar JSON to apply transforms.

Output: Segmentation_masks/PosNN/&lt;channel>/&lt;stem>_cp_masks.tif

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position and channel selections, each position's frame range, the `segmentation` section, the denoising settings, the crop/stab rectangles and the sample sheet are read.
- `test`: Test mode (`--test`): only the highest-numbered position and the first frame of each channel there, whatever the frame range; writes under `Segmentation_masks/Verifications/` instead of the real tree, and deletes no stale masks (it logs what it would remove).
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.segmentation.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many (position, channel) jobs a re-run would SKIP, and how many redo.

Read by ``friendchip plan``. Every input to the answer is
the one ``run`` uses: ``_resolve_scope`` for the positions and output root,
``_resolve_source_mode`` + ``_resolve_channel_source`` for the file list and
``apply_transform``, ``_segmentation_job_params`` for the fingerprint, and
``job_is_complete`` — with the same ``owns_dir=False`` — for the decision.
A preview that re-derived any of those could disagree with the run it
predicts, and a count that is confidently wrong is worse than none.

A **derived** GFP channel is skip or redo by the decision ``run`` makes —
``_derivation_call`` + ``_derivation_resume_decision``, the same builder and record
key — and redo whenever its Phase or mCherry is re-segmented first (their masks'
fingerprint will move). It was ``unknown`` while the derivation never resumed; it stays ``unknown`` only where run could not derive either.
A channel the sheet declares holds no strain here IS a skip — ``run`` never
invokes Omnipose for it.

Cost: this stats every source TIFF, which over SMB is the slow part of this
stage's own start-up. `plan` is a deliberate question; do not call it per job.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the same keys `run` reads.
- `test`: Preview the test-mode run (the highest-numbered position, one frame per channel, under `Segmentation_masks/Verifications/`) instead of the full one.

### `runners.segmentation.verify_segmentation_outputs`

```python
def verify_segmentation_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check that expected mask files exist, are non-empty, and are THIS run's.

The existence half derives what to expect from the current SOURCE frames, and
that is not a tie to this run: masks are left in place, so a later run's
verifier is satisfied by an earlier one's output. Worse, a source frame
deleted alongside its mask makes both sides agree. So each channel's own
`_job.json` ([INV-21]) is checked too — the record `run` writes last, inside
the mask directory it describes.

The stage parameters ARE checked, and the source is resolved through the same
doors `run` uses — `_resolve_source_mode` for the root and
`_resolve_channel_source` for each channel's file list and `apply_transform`.
This used to read `_tiff_root` directly and decline the fingerprint on the
grounds that reproducing `apply_transform` meant re-deriving it; sharing the
resolver is not re-deriving it. What the private path cost: on the legacy
`Tiff_crop_stab` tree that `run` explicitly supports, the verifier looked only
in the absent `Tiff/` root, skipped every position and returned ok with
`expected_files=0` — an empty `Segmentation_masks/` was enough to verify a run
whose every mask had been deleted. With `use_denoised` it also
enumerated the raw frame set while the run segmented the denoised one.

A requested position with no source directory is NAMED rather than skipped, and
an empty expected scope is reported as a failure: vacuous success is the status
record this repo keeps banning ([INV-21]).

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the same keys `run` reads.
- `test`: Check what a `test=True` run writes (the highest-numbered position, the first frame of each channel, under `Segmentation_masks/Verifications/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

## `friendchip.runners.single_cell_analysis`

Single-cell analysis runner (Phase 4 of the data-science expansion).

### `runners.single_cell_analysis.RESUMES_WORK`

```python
RESUMES_WORK = True
```

A re-run skips a split whose outputs are current. Read by ``friendchip plan``; the decision is `_split_decision`.

### `runners.single_cell_analysis.SINGLE_CELL_DIR_NAME`

```python
SINGLE_CELL_DIR_NAME = 'single_cell'
```

### `runners.single_cell_analysis.PROVENANCE_SCOPE`

```python
PROVENANCE_SCOPE = 'inputs+params'
```

The marker a split's record carries: it fingerprints the files the split read as well as what decided its numbers.

### `runners.single_cell_analysis.DIVISION_CALIBRATION_COLUMNS`

```python
DIVISION_CALIBRATION_COLUMNS: tuple[str, ...] = ('k_div_over_cell_number', 'k_div_validated_over_cell_number')
```

Divisions per tracked cell-hour ÷ the cell-number growth rate: both estimate d ln N/dt, one by counting divisions and one without a single division call (biomass rate − d ln(mean cell area)/dt, over the WHOLE lineage table). 1 = the division count agrees with how fast the number of cells actually grew. The calibration measured validated ≈ 1 at dose 0 and 1.1-1.6 under the drug. Blank where the cell-number rate is below ``_LAG_GROWTH_THRESHOLD``: a ratio over a population that is not growing is noise.

### `runners.single_cell_analysis.BALANCED_GROWTH_PER_DIVISION`

```python
BALANCED_GROWTH_PER_DIVISION = 1.0 / float(np.log(2.0))
```

Growth per recorded division, λ / (ln2 · k_div), in balanced growth. k_div is counted per TRACKED cell-hour, and each division adds exactly one cell, so in an asynchronous population (growing exponentially, or held at steady state by outflow) divisions per cell-hour equal λ: λ / k_div = 1 and λ / (ln2 · k_div) = 1/ln2 ≈ 1.44 — not 1. A ratio below it means more divisions were counted than the growth accounts for, i.e. EXTRA divisions.

### `runners.single_cell_analysis.DIVISION_VALIDATION_CAVEAT`

```python
DIVISION_VALIDATION_CAVEAT = ...
```

The division-coupling figure's key to its coloured marks. Why they are a lower bound (a merged mother passes validation; the tuning sweep; the crop-border deletion) is on the wiki page's How to interpret, not on the figure.

### `runners.single_cell_analysis.CIRCULARITY_BIN_WIDTH`

```python
CIRCULARITY_BIN_WIDTH = 0.005
```

Circularity is 4 pi area / perimeter^2 of a cell's mask outline: 1 is a disc and it falls toward 0 as a cell lengthens (about 0.69 for a capped rod three times as long as wide, 0.28 at ten). Both are lineage's columns, in pixels, so the ratio needs no pixel size. A worker bins each frame's values at this width, so the driver holds one histogram per (channel, position, frame), not a row per cell-frame; the table's quantiles are read off it, good to this width.

### `runners.single_cell_analysis.CIRCULARITY_MAX`

```python
CIRCULARITY_MAX = 1.2
```

The binned range. A pixel outline measures a small cell's perimeter short, so a few values pass 1; those above the top are counted apart (``n_above_range``).

### `runners.single_cell_analysis.CIRCULARITY_RIDGE_BANDWIDTH`

```python
CIRCULARITY_RIDGE_BANDWIDTH = 0.025
```

The ridges' smoothing: a Gaussian of this standard deviation, in circularity.

### `runners.single_cell_analysis.CIRCULARITY_MIN_CELL_FRAMES`

```python
CIRCULARITY_MIN_CELL_FRAMES = 100
```

The fewest cell-frames a ridge is drawn from. Each ridge is scaled to its own area, so a few dozen cell-frames would draw as tall as a few hundred thousand; a chamber below it is named on its baseline instead.

### `runners.single_cell_analysis.CIRCULARITY_TIME_WINDOWS`

```python
CIRCULARITY_TIME_WINDOWS = 3
```

The over-time figure cuts a split's frames into this many equal windows, because shape can drift through a split and a ridge pooled over it mixes early and late cells; on a co-culture experiment of 2026-12-16 one chamber's median moved by about a quarter of the range within one split.

### `runners.single_cell_analysis.FILAMENT_MERGE_CAVEAT`

```python
FILAMENT_MERGE_CAVEAT = ...
```

Measured on masks an AI agent scored blind, by eye: under the drug 8 of 28 scorable long masks of one prototroph were two cells merged, against 2 of 45 of its auxotroph partner's. Travels with every summary row of the section, because it changes how a fraction is read; the text names no strain or drug, because every user's outputs carry it. The figures leave it to the wiki's How to interpret.

### `runners.single_cell_analysis.GENERATION_TIME_METHOD`

```python
GENERATION_TIME_METHOD = 'kaplan_meier_validated_cycles_pooled_per_level'
```

How the generation time is estimated. Recorded in ``_job.json``: a table built by another rule (the median over recorded divisions) reads stale.

### `runners.single_cell_analysis.SIZE_COMPLETION_CAVEAT`

```python
SIZE_COMPLETION_CAVEAT = ...
```

Travels with D2's sizes. They are means over COMPLETED cycles — born and dividing inside the window — which over-represents short cycles: the naive mother→daughter birth-size ratio can read a fall in size where the cohort birth size is flat. A cohort / complete-tree design is the unbiased estimator; it is not this view.

### `runners.single_cell_analysis.CYCLE_VALIDATION_NOTE`

```python
CYCLE_VALIDATION_NOTE = ...
```

The basis every restricted view states.

### `runners.single_cell_analysis.HOMEOSTASIS_COMPLETION_COLUMN`

```python
HOMEOSTASIS_COMPLETION_COLUMN = 'validated_cycle_share_of_observable_tracks'
```

The size-homeostasis summary's survivor-bias column: the cycles its slope is fit on (validated, the post-switch transient left out) over the tracks whose cycle could be observed at the levels kept. Not the cycle-completion table's ``completion_fraction_validated`` (validated cycles over validated births), whose name it carried until 2026-11-23. Recorded in ``_job.json``.

### `runners.single_cell_analysis.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Compute single-cell dose-response views from the lineage tables.

Fully split-aware: a multi-split timelapse (e.g. ``rich`` frames 1–26 then
``poor`` 27–382) is analysed one split at a time, each written to its own
``single_cell/<split>/`` subfolder; an unsplit experiment writes flat to
``single_cell/`` as before. While `splits.split_ranges` declares splits, a
lineage folder of a split it does not declare (a renamed split) and the
unsplit root (from before splits were added) are named in the message and
`details["stale_split_folders"]`, not analysed.

A split whose record matches what it would be computed from now is skipped and its
files stay untouched; `details["splits_reused"]` names it, and every
other entry of `details` covers it as if it had run. ``--force`` and test mode
skip nothing.

A position whose lineage table could not be read is named per split in
`details["failed_positions_by_split"]` and the message, its split keeps no
record, and the run returns rc=1.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); reads the source directory, the `single_cell_analysis` section, the frame times, the grouping factor, the reporter channels and the replicate gate.
- `test`: Test mode (`--test`): only the first `_TEST_MAX_POSITIONS` positions read; writes under `Growth_rates_analysis/Verifications/whole_chamber/single_cell/` instead of the real tree. The sparse-channel gate still reads the real whole-chamber `growth_data.csv`.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.

### `runners.single_cell_analysis.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many splits a re-run would KEEP, and how many it would redo, for
``friendchip plan``: the decision `run` takes on each split. A
split with no rate table yet is counted as unknown.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`).
- `test`: Preview the test-mode run, which never resumes: the answer is a note that every split is recomputed, not a count.

### `runners.single_cell_analysis.verify_single_cell_analysis_outputs`

```python
def verify_single_cell_analysis_outputs(
    config: Mapping[str, Any],
    *,
    test: bool = False,
) -> dict[str, Any]
```

Check the single-cell output directory and its guaranteed core files.

[INV-11] The runner's outputs are a fixed aggregate set (not per-position);
the per-view files are best-effort, but the shape views are produced whenever
the lineage CSVs carry ``major_axis_length`` — which any current-pipeline run
does — so the shape summary + its two plots are the verifiable core.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the grouping factor, the reporter channels and the `single_cell_analysis` settings decide the files checked.
- `test`: Check what a `test=True` run writes (under `Growth_rates_analysis/Verifications/whole_chamber/single_cell/`) instead of the full run's outputs ([INV-11]).

## `friendchip.runners.single_track_movie`

Single-track diagnostic movie runner (side tool).

### `runners.single_track_movie.STAGE`

```python
STAGE = 'single_track_movie'
```

### `runners.single_track_movie.MOVIE_ROOT`

```python
MOVIE_ROOT = 'Movies'
```

### `runners.single_track_movie.OUTPUT_SUBDIR`

```python
OUTPUT_SUBDIR = 'single_track'
```

### `runners.single_track_movie.CHANNEL_DEFAULT`

```python
CHANNEL_DEFAULT = 'mCherry'
```

### `runners.single_track_movie.NOMINAL_INTERVAL_MIN`

```python
NOMINAL_INTERVAL_MIN = DEFAULT_TIME_BETWEEN_IMAGES_MIN
```

### `runners.single_track_movie.SCRATCH_KIND`

```python
SCRATCH_KIND = 'single_track_frames'
```

### `runners.single_track_movie.COLUMN_MEDIAN_SOURCES`

```python
COLUMN_MEDIAN_SOURCES = ('growth_rate_perHour', 'growth_rate_sliding_window')
```

### `runners.single_track_movie.SLOPE_SOURCE`

```python
SLOPE_SOURCE = 'log2_area_slope_per_hour'
```

### `runners.single_track_movie.SCORE_LADDER`

```python
SCORE_LADDER = (*COLUMN_MEDIAN_SOURCES, SLOPE_SOURCE)
```

### `runners.single_track_movie.TERCILE_POOL`

```python
TERCILE_POOL = 20
```

### `runners.single_track_movie.ROLLING_WINDOW`

```python
ROLLING_WINDOW = 5
```

### `runners.single_track_movie.TRACK_COLOURS`

```python
TRACK_COLOURS = ('#2a78d6', '#eb6834', '#1baf7a')
```

### `runners.single_track_movie.LOG_AREA_YLABEL`

```python
LOG_AREA_YLABEL = 'log2(area)  (one unit = one doubling)'
```

### `runners.single_track_movie.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
    channel: str = CHANNEL_DEFAULT,
    pos: str | None = None,
    split: str | None = None,
    track_id: int | None = None,
    min_frames: int | None = None,
    max_frames: int | None = None,
    min_growth_rate: float | None = None,
    max_growth_rate: float | None = None,
    time_between_images_min: float | None = None,
    multi_track: bool = False,
    min_shared_frames: int = 20,
    length_weight: float = 0.3,
) -> StageResult
```

Render a single-track log2(area) movie for the highest-growth eligible track.

``split`` pins one split directory (refused on a channel growth_analysis does
not read: it has no cut), also where a root ``lineage/`` sits beside
it; left unset, every declared split's cut is scanned on a channel tracked over
the whole movie (one not cut yet refuses the run, naming growth_analysis);
otherwise each position's root ``lineage/`` when it has one, else every split.
The winner's split is carried into the message and the
output filename — a trackID is only unique within one independently-tracked
split, and in two cuts of one movie it has two scores.

``multi_track`` draws the three-track figure instead (module docstring). There
``min_frames`` defaults to ``min_shared_frames`` and ``max_frames`` to no
limit; ``track_id`` is refused. ``min_frames`` / ``max_frames`` left None mean
10 / 20 for the movie.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position selection and `growth_analysis.time_between_images_min` are read.
- `test`: Test mode (`--test`): only one position, `pos` when it is given, else the first found under `Tracking/`; reads the real lineage tables; the render is full quality and is written under `Movies/single_track/Verifications/` instead of `Movies/single_track/`.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.
- `channel`: The channel to pick tracks from (a channel folder name; common spellings are normalised, others pass through).
- `pos`: Only scan this position (a name like `Pos03` or its number); `None` scans every position.
- `split`: Only scan this split directory, matched as a split token (case and separators aside, so a filename's token finds it), also where the position has a root `lineage/` beside its splits; `None` scans every declared split's cut of a channel tracked over the whole movie, else each position's root `lineage/` when it has one, else every split.
- `track_id`: Draw this trackID instead of the highest-scoring track. It must still pass the frame-count and growth-score filters, and where several scanned positions or splits hold it the best-scoring one is drawn (narrow with `pos` / `split`). Refused with `multi_track`; `None` chooses.
- `min_frames`: The fewest finite-area frames a track may have; `None` means 10 for the movie. With `multi_track` the floor is the larger of this and `min_shared_frames` (`min_shared_frames` when `None`).
- `max_frames`: The most finite-area frames a track may have; `None` means 20 for the movie and no limit for `multi_track`.
- `min_growth_rate`: Keep only tracks whose growth score is at least this, in the score's unit: the track's median `growth_rate_perHour`, else its median sliding-window rate (both ln per hour), else its fitted log2(area) slope (doublings per hour). `None` sets no floor.
- `max_growth_rate`: Keep only tracks whose growth score (as for `min_growth_rate`, in the same unit) is at most this; `None` sets no ceiling.
- `time_between_images_min`: The frame interval in minutes for the time axis and the score; `None` reads `growth_analysis.time_between_images_min` (else the nominal interval).
- `multi_track`: Draw the three-track figure (one log2(area) PNG and two frame PNGs) instead of the movie.
- `min_shared_frames`: With `multi_track`, how many frames the three tracks must share (at least 1).
- `length_weight`: With `multi_track`, the weight W in `(1 - W) * spread + W * length` that scores each triple, between 0 and 1.

## `friendchip.runners.tracking`

Tracking runner: links each frame's cell masks into tracks with STRACK, per split.

### `runners.tracking.TEST_FRAME_COUNT`

```python
TEST_FRAME_COUNT = 10
```

### `runners.tracking.SPLIT_EXCLUDE_DIRS`

```python
SPLIT_EXCLUDE_DIRS = frozenset({'masks', 'midap_tracking'})
```

### `runners.tracking.RESUMES_WORK`

```python
RESUMES_WORK = True
```

Does a re-run of this stage SKIP work that is already complete? Read by ``friendchip plan``; declared, not inferred by symbol grep. Kept honest by a rule in the maintainers' test suite.

### `runners.tracking.TRACKING_TABLE_COLUMNS`

```python
TRACKING_TABLE_COLUMNS: tuple[str, ...] = ...
```

The nine columns of every timepoint table, in file sequence. Public: lineage reads them by name, and the unnamed index column is written before them.

### `runners.tracking.verify_tracking_outputs`

```python
def verify_tracking_outputs(
    config: Mapping[str, Any],
    positions: list[str],
    channels: list[str],
    tracking_root: Path,
    masks_root: Path,
    *,
    split_ranges: list[tuple[str, int, int]] | None = None,
    frame_ranges: Mapping[str, tuple[int, int] | None] | None = None,
    test_frame_count: int | None = None,
) -> dict[str, Any]
```

Verify every expected per-split timepoint CSV exists (mirrors run scope).

[INV-11]: rather than accepting any single ``tracking_table_time0.csv`` (which
passed even when a run crashed after frame 0), this re-derives the exact
per-split frame scope from the masks via the shared ``_resolve_mask_groups``
and checks ``tracking_table_time{0..N-1}.csv`` for each split — the same files
``_process_channel`` writes.

That count is still derived from the MASKS, so it cannot tell this run's CSVs
from a previous run's — and a mask deleted alongside its output moves both
sides together. So each split's ``tracking_manifest.json`` is consulted too,
through the same ``_split_is_complete`` the resume path uses, which adds the
one check no re-derivation can make: the masks these CSVs were computed from
are still the masks on disk (re-segmenting a position leaves the tracking
output valid-looking and wrong). A split with NO manifest is a tree written
before the stage recorded one and is not reported — failing every
already-processed experiment would be a reporting regression, not a finding.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); the `tracking` section and the sample sheet's per-position channel declaration are read.
- `positions`: The position names to check (`PosNN`), already reduced for test mode by the caller.
- `channels`: The channel names to check (tracking's channel selection).
- `tracking_root`: The tracking output root (`Tracking/`, or `Tracking/Verifications/` for a test run); each channel is read at `<root>/<position>/<channel>/`.
- `masks_root`: The `Segmentation_masks/` root the expected per-split frame scope is derived from.
- `split_ranges`: `(label, start frame, end frame)` per split, as `_resolve_split_ranges` returns them; `None` or empty groups the masks by the split subdirectory they sit in (masks directly in the channel directory are the unsplit group).
- `frame_ranges`: Position -> the experiment's `(start, end)` frame range there; a position absent or mapped to `None` takes every mask.
- `test_frame_count`: In test mode, how many frames are kept: the last N mask frames across all splits (`run` passes 10). `None` keeps every frame.

### `runners.tracking.preview_resume`

```python
def preview_resume(config: Mapping[str, Any], *, test: bool = False) -> ResumePreview
```

How many splits a re-run would SKIP, and how many it would redo.

Read by ``friendchip plan``. Asks :func:`_split_is_complete`, the same
decision ``_process_split`` makes, over the same ``_resolve_mask_groups`` the run and
verifier share ([INV-11]); never a second enumeration. Stats every mask frame, so
do not call per job. An absent masks tree is ``unknown`` with a note, not "redo all".

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position selection, tracking's channel selection, the split ranges, each position's frame range and the `tracking` section are read.
- `test`: Preview the test-mode run (the highest-numbered position, the last 10 mask frames across all splits, under `Tracking/Verifications/`) instead of the full one.

### `runners.tracking.verify_outputs`

```python
def verify_outputs(config: Mapping[str, Any], *, test: bool = False) -> dict[str, Any]
```

Thin wrapper so registry.verify_stage can call verification with just config.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position selection, tracking's channel selection, the split ranges and each position's frame range are read, and the `tracking` section for the stale-record check.
- `test`: Check what a `test=True` run writes (the highest-numbered position, the last 10 mask frames across all splits, under `Tracking/Verifications/`) instead of the full run's outputs; the scope is `run`'s own ([INV-11]).

### `runners.tracking.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Track each channel's masks with STRACK, once per (position, channel).

With `splits.split_ranges` declared, each (position, channel) is tracked once
over the declared split span (the first split's start to the last split's
end, within the position's export range) into the channel root's
`tracking_output/`, its `tracking_manifest.json` carrying the whole-movie
layout marker and the span; no `<split>/` folder is written, and one an
earlier per-split run left is not touched (lineage names it superseded).
Moving a split inside the span re-tracks nothing; changing the span
re-tracks the movie. Without a declaration the unsplit run
tracks the export range, as before.

**Args:**

- `config`: The experiment config (the loaded `friendchip_config.json`); `paths.source_directory`, the position and channel selections, the split ranges, the frame ranges and the `tracking` section are read.
- `test`: Test mode (`--test`): only the highest-numbered position and the last 10 mask frames of what a full run tracks (the split span's last frames); reads the real `Segmentation_masks/` and writes under `Tracking/Verifications/` instead of `Tracking/`, and never resumes.
- `progress_callback`: Called with each progress message (one string) on the driver; `None` sends them to the log at INFO instead.
