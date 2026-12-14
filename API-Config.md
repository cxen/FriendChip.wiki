# API: Config

*Generated from the source (v1.2.0, commit `v1.2.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.config.adapters`](#friendchipconfigadapters)
- [`friendchip.config.roi_import`](#friendchipconfigroi_import)
- [`friendchip.config.schema`](#friendchipconfigschema)
- [`friendchip.config.store`](#friendchipconfigstore)
- [`friendchip.config.template`](#friendchipconfigtemplate)

## `friendchip.config.adapters`

### `config.adapters.source_directory`

```python
def source_directory(config: Mapping[str, Any]) -> str
```

The experiment root: THE one resolver, for execution and validation alike.

Precedence, and what counts as unset — stated once because five copies of
this function once disagreed on both:

1. ``paths.source_directory``, then 2. ``experiment.source_directory``.
   ``paths`` wins because it is the key staging rewrites: a staged working
   config keeps ``experiment.source_directory`` pointing at the ORIGIN, so a
   resolver that asked ``experiment`` first put every notification sidecar
   beside the origin while the run wrote to the working dir.
3. A value counts only if it is a non-blank string (or a path object); it is
   returned stripped. A blank ``paths`` value falls through to
   ``experiment`` rather than masking it, and anything else — an int, a
   dict, a legacy top-level ``source_directory`` — is not a source root.

Returns ``""`` when nothing qualifies. :func:`source_dir_path` is the
expanded, resolved form.

**Args:**

- `config`: A FriendChip config mapping; only ``paths.source_directory`` and ``experiment.source_directory`` are read. A value loaded from a file is already anchored at the file's directory by ``load_config``.

### `config.adapters.origin_directory`

```python
def origin_directory(config: Mapping[str, Any]) -> str
```

Where the experiment came from, when "Work locally" staging is in use.

Empty unless the user staged the experiment onto a local disk. See
``paths.origin_directory`` in ``config/store.py``.

**Args:**

- `config`: A FriendChip config mapping; only ``paths.origin_directory`` is read, and a non-string value counts as unset.

### `config.adapters.working_directory`

```python
def working_directory(config: Mapping[str, Any]) -> str
```

Where this experiment's work is being done, when it is staged elsewhere.

The mirror of :func:`origin_directory`, and set on the OTHER config: staging
writes it into the origin's own config so that opening the origin can say
"the work is over there" instead of presenting a shell of an experiment with
no ``Tiff/``, no crop rectangles and no stage reports. Empty when the
experiment is not staged, and cleared by "Finish working locally".

**Args:**

- `config`: A FriendChip config mapping; only ``paths.working_directory`` is read, and a non-string value counts as unset.

### `config.adapters.image_source_directory`

```python
def image_source_directory(config: Mapping[str, Any]) -> str
```

Directory holding the raw ``.lif``/``.nd2`` — bio2tiff's INPUT.

This is the ONE place staging diverges from `source_directory`. Under "Work
locally" the raw acquisition stays on the share (101 GiB on the measured
experiment; copying it locally would not fit beside the derived trees and
would save nothing, since bio2tiff already streams it at line rate), while
every *output* keeps deriving from `source_directory`.

Falls back to `source_directory` when no origin is set, so an unstaged
experiment behaves exactly as before.

**Args:**

- `config`: A FriendChip config mapping; ``paths.origin_directory`` is read, then the ``source_directory`` keys.

### `config.adapters.experiment_identity_directory`

```python
def experiment_identity_directory(config: Mapping[str, Any]) -> str
```

The directory whose NAME identifies the experiment.

A second question from :func:`image_source_directory`, resolving to the same
place for the same reason: a working directory is a scratch location
(`/scratch/friendchip/run1`), so anything that reads identity out of the path
— the date and strain condition `growth_database` keys an experiment by, the
name burned into a movie overlay — must read the ORIGIN, not the staging
destination. Kept separate from `image_source_directory` because the two
would not necessarily move together: one is "where the pixels are", this is
"what this experiment is called".

Falls back to `source_directory` when no origin is set, so an unstaged
experiment behaves exactly as before.

**Args:**

- `config`: A FriendChip config mapping; ``paths.origin_directory`` is read, then the ``source_directory`` keys.

### `config.adapters.source_dir_path`

```python
def source_dir_path(config: Mapping[str, Any]) -> Path | None
```

Resolved experiment source directory, or ``None`` if unset.

Single home for what the CLI and webapp each used to define locally as
``_source_dir_from_config``. Resolves eagerly (the CLI relied on this; the
webapp re-resolves at its call sites, so the extra ``resolve`` is a no-op
there).

A relative value in a config FILE is already absolute here: ``load_config``
anchors it at the file's directory. One still relative in memory
came from no file, so it resolves against the cwd.

**Args:**

- `config`: A FriendChip config mapping, resolved through :func:`source_directory` (``~`` is expanded).

## `friendchip.config.roi_import`

Read crop/stabilisation rectangles out of a file another tool wrote.

### `config.roi_import.normalise_position_name`

```python
def normalise_position_name(name: object) -> str | None
```

``Pos1`` / ``Position001`` / ``pos_07`` / ``7`` → ``Pos01``-style, else None.

**Args:**

- `name`: A position key as another tool spelled it: a string (case-insensitive ``pos``/``position`` prefix optional) or a positive int. Zero, a negative number, a bool or anything else gives ``None``.

### `config.roi_import.rect_outside_frame`

```python
def rect_outside_frame(
    rect: list[int],
    bounds: tuple[int, int],
    rotation_deg: float = 0.0,
) -> bool
```

True when ``[left, top, right, bottom]`` is not inside the frame.

The frame is given as ``(height, width)``. With a ``rotation_deg`` (the
image's turn, `friendchip.image.rotation`), the rect is in the turned frame
and must also stay off the corners the turn leaves empty
(`rect_leaves_source`).

THE bounds test: the webapp's doors and the stages that apply the rect both
ask it (`CropStabBoundsHaveOneDefinitionTests`). Numpy slicing
truncates silently (``_helpers.imaging``), so a rect reaching past the frame
gives a smaller crop with no error. ``coerce_rect`` already
refuses a negative origin or an empty rect on the way in; a hand-edited
config reaches a stage without it, so those are checked here too.

**Args:**

- `rect`: ``[left, top, right, bottom]`` in raw-frame pixels, right and bottom exclusive.
- `bounds`: The raw frame's ``(height, width)`` in pixels.
- `rotation_deg`: The image's turn in degrees; 0 for none.

### `config.roi_import.RoiImport`

```python
@dataclass
class RoiImport
    # constructor: __init__(
    source: Path,
    format: str,
    rects: dict[str, dict[str, list[int]]] = dict(),
    skipped: list[dict[str, str]] = list(),
    rotations: dict[str, float] = dict(),
) -> None
```

Fields:

```python
source: Path
format: str
rects: dict[str, dict[str, list[int]]] = field(default_factory=dict)
skipped: list[dict[str, str]] = field(default_factory=list)
rotations: dict[str, float] = field(default_factory=dict)  # A FriendChip config's per-image turn, ``crop_stabilisation.image_rotation_deg``: its rects are in the turned frames; the older spellings never turn.
```

What a rect file held, in FriendChip's own spelling.

#### `config.roi_import.RoiImport.rotation_of`

```python
def rotation_of(name: str) -> float
```

The turn the file's rects for ``name`` were drawn under (a chamber: its image's).

**Args:**

- `name`: A position or chamber name as `normalise_position_name` gives it.

### `config.roi_import.read_roi_file`

```python
def read_roi_file(path: str | Path) -> RoiImport
```

Parse *path* into a :class:`RoiImport`.

Raises ``FileNotFoundError`` / ``ValueError`` for a missing, unreadable or
unrecognised file; a position with an unusable rect is *skipped with a
reason*, never dropped silently.

**Args:**

- `path`: The JSON file to read (``~`` is expanded): a FriendChip config, a legacy ``crop_stab_config.json`` or an Applet ``config.json``, told apart by their keys. Nothing is written.

## `friendchip.config.schema`

### `config.schema.FieldDefinition`

```python
@dataclass(frozen=True)
class FieldDefinition
    # constructor: __init__(
    name: str,
    label: str,
    kind: str = 'text',
    required: bool = False,
    default: Any = None,
    help_text: str = '',
) -> None
```

Fields:

```python
name: str
label: str
kind: str = 'text'
required: bool = False
default: Any = None
help_text: str = ''
```

*No docstring.*

### `config.schema.SectionDefinition`

```python
@dataclass(frozen=True)
class SectionDefinition
    # constructor: __init__(
    name: str,
    title: str,
    description: str,
    fields: tuple[FieldDefinition, ...] = (),
) -> None
```

Fields:

```python
name: str
title: str
description: str
fields: tuple[FieldDefinition, ...] = ()
```

*No docstring.*

### `config.schema.RequiredSetting`

```python
@dataclass(frozen=True)
class RequiredSetting
    # constructor: __init__(path: str, label: str, help_text: str = '') -> None
```

Fields:

```python
path: str
label: str
help_text: str = ''
```

*No docstring.*

### `config.schema.SECTION_DEFINITIONS`

```python
SECTION_DEFINITIONS: dict[str, SectionDefinition] = ...
```

### `config.schema.GLOBAL_STAGE_REQUIREMENTS`

```python
GLOBAL_STAGE_REQUIREMENTS: tuple[RequiredSetting, ...] = ...
```

### `config.schema.STAGE_REQUIREMENTS`

```python
STAGE_REQUIREMENTS: dict[str, tuple[RequiredSetting, ...]] = ...
```

### `config.schema.requirement_payload`

```python
def requirement_payload(requirement: RequiredSetting) -> dict[str, Any]
```

*No docstring.*

### `config.schema.stage_requirements`

```python
def stage_requirements(stage_name: str) -> tuple[RequiredSetting, ...]
```

The settings a stage needs before it can run, the global ones first.

**Args:**

- `stage_name`: A registered stage name, as spelled in the stage registry, never a hyphenated spelling; a stage with no requirements of its own gets the global ones only.

### `config.schema.config_value`

```python
def config_value(config: Mapping[str, Any], dotted_path: str) -> Any
```

*No docstring.*

### `config.schema.value_is_missing`

```python
def value_is_missing(value: Any) -> bool
```

*No docstring.*

### `config.schema.missing_stage_requirements`

```python
def missing_stage_requirements(
    config: Mapping[str, Any],
    stage_name: str,
) -> tuple[RequiredSetting, ...]
```

*No docstring.*

### `config.schema.schema_payload`

```python
def schema_payload() -> dict[str, Any]
```

*No docstring.*

### `config.schema.section_statuses`

```python
def section_statuses(config: Mapping[str, Any]) -> dict[str, dict[str, Any]]
```

*No docstring.*

## `friendchip.config.store`

### `config.store.DEFAULT_CONFIG_FILENAME`

```python
DEFAULT_CONFIG_FILENAME = 'friendchip_config.json'
```

### `config.store.PIPELINE_SCRIPT_NAME`

```python
PIPELINE_SCRIPT_NAME = 'run_pipeline.sh'
```

### `config.store.SCHEMA_VERSION`

```python
SCHEMA_VERSION = 12
```

### `config.store.DEFAULT_MAX_STEP_GROWTH_RATE_PER_HOUR`

```python
DEFAULT_MAX_STEP_GROWTH_RATE_PER_HOUR = 0.2 * math.log(2) * 60.0 / 5.0
```

### `config.store.SUPERSEDED_KEYS`

```python
SUPERSEDED_KEYS: dict[tuple[str, str], str] = ...
```

### `config.store.REMOVED_KEYS`

```python
REMOVED_KEYS: frozenset[tuple[str, str]] = ...
```

### `config.store.DEFAULT_PIXEL_SIZE_UM`

```python
DEFAULT_PIXEL_SIZE_UM = 0.13
```

µm/px when a config names none: the 100× oil objective (user's calibration). Every stage's fallback names this constant, never the number.

### `config.store.DEFAULT_TIME_BETWEEN_IMAGES_MIN`

```python
DEFAULT_TIME_BETWEEN_IMAGES_MIN = 5.0
```

Minutes between frames when neither the config nor ``Tiff/_frame_times.json`` times them: the default ``time_between_images_min`` of every stage that reads one, and their shared fallback.

### `config.store.DEFAULT_DORMANT_THRESHOLD_PER_HOUR`

```python
DEFAULT_DORMANT_THRESHOLD_PER_HOUR = 0.02
```

h⁻¹: a window growing slower than this in magnitude is dormant (``growth_significance.dormant_threshold``), and single_cell_analysis takes the same bar for "growing" (its lag and its no-growth blanks), so the two stages agree on which cells are not growing.

### `config.store.DEFAULT_MAX_GPU_JOBS`

```python
DEFAULT_MAX_GPU_JOBS = 6
```

``compute.max_gpu_jobs`` as shipped: the ceiling on jobs per GPU, and what the planner reads when the key is missing, ``null`` or ``0``. 6 from the 12-position sweep, 1 -> 6 = 2.78x.

### `config.store.legacy_pixel_size_um`

```python
def legacy_pixel_size_um(config: Mapping[str, Any]) -> float | None
```

The one µm/px a pre-schema-12 per-channel map stood for — None for a scalar.

The ONE rule: the schema-12 migration rewrites the file with it,
``load_stage_config`` and the resolver apply it to a config not yet migrated,
so a run and a migrated file agree.

**Args:**

- `config`: An experiment config; only ``growth_analysis.pixel_size_um`` is read, and a scalar there gives ``None``.

### `config.store.legacy_pixel_size_disagreement`

```python
def legacy_pixel_size_disagreement(config: Mapping[str, Any]) -> list[float]
```

The other values a legacy map held beside the one it converts to (sorted).

Empty for a scalar or a map whose values agree. On the corpus these are the
one microscope's files' own calibration (0.1296 / 0.1301) under raw channel names, which
no run ever read; the conversion keeps the value the data were made with.

**Args:**

- `config`: An experiment config; only ``growth_analysis.pixel_size_um`` is read.

### `config.store.CONVERTED_KEYS`

```python
CONVERTED_KEYS: dict[tuple[str, str], tuple[str, str, Any]] = ...
```

Keys whose VALUE is converted into a successor, possibly in another section (schema v6). ``(section, old) -> (section, new, convert(config, old_value))``. Carried by `carry_legacy_values` only when the successor is absent, before the default back-fill, then pruned like a rename.

### `config.store.REMOVED_NESTED_KEYS`

```python
REMOVED_NESTED_KEYS: frozenset[tuple[str, str, str]] = ...
```

### `config.store.DEFAULT_INTERFACE_THRESHOLDS`

```python
DEFAULT_INTERFACE_THRESHOLDS: dict[float, float] = {5.0: 0.1, 10.0: 0.2, 15.0: 0.3}
```

The share of a cell's disk the partner must cover for the cell to be AT the interface at each distance (µm), absent any config. CHOSEN by the user 2026-10-01: roughly the closest QUARTER of cells at every distance, each value the partner fraction that keeps that quarter, rounded. One cut for every distance would not do: a wider disk holds more of the cell's own colony, so a uniform cut admits cells ever deeper in it as the distance grows, and the interface population would change with the distance it is drawn at.

### `config.store.PRE_CALIBRATION_INTERFACE_THRESHOLD`

```python
PRE_CALIBRATION_INTERFACE_THRESHOLD = 0.1
```

The uniform cut every interface scope used before the per-distance calibration — a movie colouring default, never calibrated. A config still holding exactly this scalar is converted to the per-distance default (schema 7).

### `config.store.INTERFACE_THRESHOLD_PER_DISTANCE_SCHEMA`

```python
INTERFACE_THRESHOLD_PER_DISTANCE_SCHEMA = 7
```

The schema whose ``interface_threshold`` is per distance (above).

### `config.store.DEFAULT_MIN_PEAK_CORRELATION`

```python
DEFAULT_MIN_PEAK_CORRELATION = 0.05
```

The peak-correlation noise floor: the smallest mean annulus correlation reported as a peak. A profile of pure noise still has a positive maximum somewhere, so "must be positive" alone would report a peak in groups with nothing to report; the floor sits above what noise alone typically produces (some noise peaks still clear it). A floor only: a kept peak says only that the correlation cleared it; compare a level's peak with the same strain's peak at dose 0 within the same split.

### `config.store.MIN_PEAK_CORRELATION_FLOOR_SCHEMA`

```python
MIN_PEAK_CORRELATION_FLOOR_SCHEMA = 11
```

The schema whose ``min_peak_correlation`` default is the noise floor (above).

### `config.store.legacy_min_peak_correlation`

```python
def legacy_min_peak_correlation(config: Mapping[str, Any]) -> float | None
```

The floor a pre-schema-11 config MEANT by an explicit zero — None otherwise.

Every real config carried ``min_peak_correlation: 0.0`` because the default
back-fill wrote it while nothing read the key, so no user chose it.
Only an exact zero (int or float, never a bool) in a config older than schema
11 maps to :data:`DEFAULT_MIN_PEAK_CORRELATION`. The ONE rule: the schema-11
migration rewrites the file with it, ``load_stage_config`` and the runner apply it
to a config not yet migrated, so a CLI stage and a migrated file agree.

**Args:**

- `config`: An experiment config; ``schema_version`` (absent or unreadable = 0) and ``growth_radius_analysis.min_peak_correlation`` are read.

### `config.store.legacy_interface_threshold`

```python
def legacy_interface_threshold(config: Mapping[str, Any]) -> dict[str, float] | None
```

The per-distance cut a pre-schema-7 config MEANT — None when it says so itself.

Only the exact uncalibrated scalar (0.1) in a config older than schema 7, and only
when every configured distance has a calibrated default; a scalar the user chose,
or distances the default does not cover, are left as written (uniform). The ONE
rule: the schema-7 migration rewrites the file with it and the resolver applies it
to a config not yet migrated, so a CLI stage and a migrated file agree.

**Args:**

- `config`: An experiment config; ``schema_version`` (absent or unreadable = 0), ``growth_radius_analysis.interface_threshold`` (else the older ``growth_radius_movies.partner_fraction_threshold``) and ``growth_radius_analysis.distances_microns`` (µm) are read. The returned map is keyed by the distance spelled with ``:g``.

### `config.store.LEGACY_ROLE_VALUES`

```python
LEGACY_ROLE_VALUES: dict[tuple[str, str, str], str] = ...
```

### `config.store.LEGACY_SCALAR_VALUES`

```python
LEGACY_SCALAR_VALUES: dict[tuple[str, str], dict[str, str]] = ...
```

### `config.store.legacy_value_paths`

```python
def legacy_value_paths(config: Mapping[str, Any]) -> list[str]
```

Every stored value that still works but no longer says what it does.

Two shapes: a role spelled ``""`` (``analysis.factors.*``) and a scalar naming
something removed (``compute.backend: "ray"``).

**Args:**

- `config`: An experiment config; nothing is changed. Also reports the schema-7, -11 and -12 values the ``legacy_*`` helpers reinterpret.

### `config.store.rewrite_legacy_values`

```python
def rewrite_legacy_values(config: dict[str, Any]) -> list[str]
```

Spell every mute value out loud, in place; return the paths rewritten.

Behaviour-preserving by construction — the resolvers already read the old and
new spellings identically, so this changes what the file SAYS and never what
the run does. Only the exact legacy value is touched: a real factor name, an
explicit ``"none"``, and a deliberate ``"serial"`` are all statements the user
made.

**Args:**

- `config`: An experiment config, MUTATED in place: every path :func:`legacy_value_paths` would report is rewritten. Unlike the role and scalar rows, the interface-threshold and peak-correlation rewrites change what the stored value means (the resolvers already apply the same rule to an unmigrated config).

### `config.store.superseded_key_paths`

```python
def superseded_key_paths(config: Mapping[str, Any]) -> list[str]
```

``["section.old_key", ...]`` for every renamed or removed key still present.

**Args:**

- `config`: An experiment config, as stored; nothing is changed. A renamed key whose value is ``null`` is not reported.

### `config.store.carry_legacy_values`

```python
def carry_legacy_values(config: dict[str, Any]) -> list[str]
```

Fill each successor key from its legacy spelling, in place, WITHOUT deleting.

The carrying half of :func:`prune_superseded_keys`, split out because it must
run **before** ``default_config`` is merged underneath a stored config while
the deleting half must not. Both halves ask "is the successor absent?", and a
back-fill answers that question with a default -- so a legacy-only value
(``interaction_model.lambda_min_microns: 7`` with no
``screening_length_min_um``; both derivation toggles off with no
``identity_rule``) read as "the user already set the new key", and the old one
was then dropped as redundant. Converting first is what keeps the user's
intent distinguishable from a default.

Non-destructive on purpose: the legacy key stays, so ``superseded_key_paths``
still reports it and the webapp's staleness banner still offers a migration.
Returns the successor paths written.

**Args:**

- `config`: An experiment config as stored, MUTATED in place: successor keys are filled, ``acquisition.channel_names`` and ``channels.selected`` may be completed (with ``bio2tiff.unnamed_raw_channels`` / ``detected_channels`` updated), and a legacy ``configs`` list is emptied once merged. A renamed key's successor is written when absent or ``null``; a converted key's successor, and ``identity_rule``, only when the key is absent altogether. A legacy ``configs`` list merges into an existing distances list.

### `config.store.prune_superseded_keys`

```python
def prune_superseded_keys(config: dict[str, Any]) -> list[str]
```

Drop renamed keys in place; return the paths removed.

The value is carried over to the new name (:func:`carry_legacy_values`)
**only when the new key is absent**. That is deliberate and matches what the
runners already do: they read the new name first, so when both exist the new
one is what takes effect and deleting the old changes nothing. Carrying over
in that case would silently *alter* behaviour during a cleanup, which is the
opposite of what a migration is for. A config predating the new key entirely
still keeps the user's intent.

**Args:**

- `config`: An experiment config, MUTATED in place: :func:`carry_legacy_values` runs first, then every renamed, converted and removed key is deleted.

### `config.store.GROWTH_ANALYSIS_STAGE_ORDER`

```python
GROWTH_ANALYSIS_STAGE_ORDER: tuple[tuple[str, str], ...] = ...
```

### `config.store.PIPELINE_FLOW_STAGE_ORDER`

```python
PIPELINE_FLOW_STAGE_ORDER: tuple[tuple[str, str], ...] = ...
```

### `config.store.PIPELINE_STAGE_ORDER`

```python
PIPELINE_STAGE_ORDER: tuple[tuple[str, str], ...] = ...
```

### `config.store.utc_now_iso`

```python
def utc_now_iso() -> str
```

*No docstring.*

### `config.store.default_config`

```python
def default_config(source_dir: str | Path | None = None) -> dict[str, Any]
```

*No docstring.*

### `config.store.FILE_RELATIVE_PATH_KEYS`

```python
FILE_RELATIVE_PATH_KEYS: tuple[tuple[str, str], ...] = ...
```

The directory-valued keys a config FILE may spell relative to ITSELF. A relative value here names a directory relative to the file's own directory, never to the process cwd: that is what lets the shipped demo config (``examples/friendchip_config.json``, ``"."``) work wherever the repository is cloned. ``paths.tiff_directory`` is deliberately absent: it is relative to the EXPERIMENT, and every reader already joins it to ``source_directory``.

### `config.store.anchor_path`

```python
def anchor_path(raw: str | Path, config_path: str | Path) -> Path
```

``raw`` as an absolute, resolved path, a relative value read against the
directory holding ``config_path`` (``~`` expands first, so it is never relative).

THE rule for a relative directory in a config, shared by
:func:`load_config` (which anchors in memory), the [INV-02] write guard and
:func:`save_config`'s spelling check, so the three cannot disagree.

**Args:**

- `raw`: A directory value as a config spells it (absolute, ``~``-prefixed or relative such as ``"."``).
- `config_path`: The config FILE the value was read from (or will be written to); a relative ``raw`` is joined to this file's directory, never to the cwd.

### `config.store.with_file_spellings`

```python
def with_file_spellings(path: str | Path, config: Mapping[str, Any]) -> dict[str, Any]
```

``config`` with the relative spellings the file at ``path`` already holds.

A copy of ``config`` in which every :data:`FILE_RELATIVE_PATH_KEYS` value that
the file on disk spells RELATIVE (``"."``) gets that spelling back, as long as
the in-memory value names the same directory. :func:`load_config` anchors
``"."`` to an absolute path in memory (every runner builds output paths from
it); without this, the first save after any load would write that absolute
path, so a tracked config run in place (``examples/``) would name one
machine's home directory and a copy of the directory would refuse to run. A
value that names another directory, or a file with no relative spelling,
leaves ``config`` as it is. Reads the file; never writes it.

**Args:**

- `path`: The config file about to be written (the experiment's ``<source_directory>/friendchip_config.json``); a missing or unreadable file means no spelling is kept.
- `config`: The in-memory config to be saved; not mutated (a deep copy is returned).

### `config.store.UnreadableConfigError`

```python
class UnreadableConfigError(ValueError)
```

A config file that exists but cannot be read as a JSON object.

Raised by :func:`load_config`. A ``ValueError``, so every caller that already
refuses a bad config keeps doing so; the CLI catches this one type at its
entry point and names the file in one line instead of a traceback.

### `config.store.unreadable_config_refusal`

```python
def unreadable_config_refusal(exc: ValueError, *, outcome: str, retry: str) -> str
```

The one sentence that refuses a config file which cannot be read.

**Args:**

- `exc`: The read error; its text names the file and what is wrong with it.
- `outcome`: What did not happen, e.g. ``"Not opened"`` or ``"Stopped"``.
- `retry`: What to do once the file is fixed, e.g. ``"run the command again"``.

### `config.store.load_config`

```python
def load_config(path: str | Path, *, create_default: bool = False) -> dict[str, Any]
```

The config at ``path`` as a dict; ``{}`` (or the defaults) when absent.

A relative :data:`FILE_RELATIVE_PATH_KEYS` value is anchored at the FILE's
directory here, in memory only (the file is untouched), so no reader ever
resolves it against the process cwd (see :func:`anchor_path`).

**Args:**

- `path`: The config file to read (``~`` expanded), normally ``<source_directory>/friendchip_config.json``. A file that cannot be read, is not JSON, or is not a JSON object raises :class:`UnreadableConfigError` (a ``ValueError``).
- `create_default`: When the file is absent, return ``default_config`` for its directory instead of ``{}``. Nothing is written either way.

### `config.store.load_stage_config`

```python
def load_stage_config(path: str | Path) -> dict[str, Any]
```

A config as a STAGE reads it: ``load_config`` + ``carry_legacy_values``.

The one door for legacy config KEYS. ``load_config``
returns the raw JSON and only ``migrate`` / webapp startup carried an old
key's value into its successor, so every runner kept its own fallback read
(``lambda_min_microns``, px ``radius_range``, ...) — eight copies of the
store's own table. Carrying here, in memory and never saved, lets a runner
read only the current key: an unmigrated config still runs with its values.

**Args:**

- `path`: The experiment's ``friendchip_config.json``, read through :func:`load_config` (so a relative directory is anchored at the file). The file is never rewritten; the legacy carry, the schema-11 peak correlation floor and the schema-12 pixel size are applied in memory.

### `config.store.order_like_schema`

```python
def order_like_schema(data: Any, schema: Any = _UNSET) -> Any
```

Return ``data`` with its keys in ``default_config`` order.

``default_config`` already returns a deliberate, meaningful order — identity
(``schema_version`` / ``experiment``), then acquisition, then every stage in the
order it RUNS, then infrastructure. ``json.dumps(..., sort_keys=True)`` threw that
away, so a saved config came back with 35 alphabetised top-level sections and the
four or five keys a human actually reads scattered among ~30 runner blocks — the
user's "top level information gets lost after other runners add their parts".

Keys absent from the schema are appended **sorted**, not in insertion order. That
matters: ``sort_keys`` was there to make the on-disk bytes a FUNCTION of the
content, so a diff shows only real changes. Schema order keeps that property (it
is a fixed order, just a better one); insertion order would not, since it varies
by code path. Free-form maps (``splits.split_ranges``, position tables,
``notifications.telegram_topics``) have no schema counterpart and so keep exactly
today's alphabetical order.

**Args:**

- `data`: The config (or any sub-value) to reorder; lists keep their order and only their elements are recursed into. Not mutated.
- `schema`: The template whose key order to follow at this level; omitted = ``default_config``. ``None`` or a non-mapping orders every key alphabetically (used for list elements and free-form maps).

### `config.store.config_json_text`

```python
def config_json_text(config: Mapping[str, Any]) -> str
```

Serialise an experiment config in schema order, with a trailing newline.

The one door for config JSON text: the live file (via ``save_config``) and the
``.json.old`` backups both migration paths keep. A backup written in a different
key order would turn the after-vs-before diff into a whole-file reshuffle, which
is the one moment a user actually reads it.

**Args:**

- `config`: The experiment config to serialise (indent 2); not mutated. Keys are written as given, so a caller that wants the file's relative spellings passes it through :func:`with_file_spellings` first.

### `config.store.save_json_atomic`

```python
def save_json_atomic(
    path: str | Path,
    data: Mapping[str, Any],
    *,
    sort_keys: bool = True,
) -> None
```

*No docstring.*

### `config.store.save_text_atomic`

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

### `config.store.RUNTIME_ONLY_KEYS`

```python
RUNTIME_ONLY_KEYS: tuple[str, ...] = ('_force_recompute', '_file_positions_selected')
```

Keys that exist only for the lifetime of one command and must never reach the file. `--force` sets `_force_recompute` on the in-memory config, and `run_stage_command` then deep-merges bio2tiff's returned patch into THAT config and saves it — so one `bio2tiff --force` wrote the flag into `friendchip_config.json`, and every later ordinary segmentation/tracking run read it back and redid all completed jobs without being asked. Stripped at the write primitive, so no call path can reintroduce it. `--positions` sets `_file_positions_selected`, the file's own selection, for the run it narrows.

### `config.store.save_config`

```python
def save_config(path: str | Path, config: Mapping[str, Any]) -> None
```

*No docstring.*

### `config.store.apply_config_patch`

```python
def apply_config_patch(
    config: Mapping[str, Any],
    patch: Mapping[str, Any],
) -> dict[str, Any]
```

Deep-merge a config patch without dropping unrelated sections.

The result also gets ``schema_version`` when it has none, and a fresh
``last_updated``.

**Args:**

- `config`: The config to start from; not mutated.
- `patch`: The keys to set; a nested mapping merges key by key, any other value (a list included) replaces the old one whole. Not mutated.

### `config.store.reconcile_config`

```python
def reconcile_config(
    base: Mapping[str, Any],
    local: Mapping[str, Any],
    remote: Mapping[str, Any],
) -> dict[str, Any]
```

Three-way merge: replay ``base -> local`` on top of ``remote``.

``base`` is the config as it was last read from or written to the file,
``local`` the in-memory copy that has drifted from it, ``remote`` what the
file says now. A key ``local`` did not touch takes ``remote``'s value; a key
it did takes ``local``'s, and a key it DELETED stays deleted.

A plain deep-merge of ``local`` over ``remote`` cannot do this, and that was
the bug: every already-present in-memory value won, whether it
had been edited or was merely stale, so an externally restored ROI or a
key deleted outside the webapp was silently resurrected by the next save of
an unrelated field. A merge also cannot express a deletion at all -- it only
ever adds -- which is why this is a merge function and not a patch.

**Args:**

- `base`: The config as last read from or written to the file.
- `local`: The in-memory copy that may have been edited since ``base``.
- `remote`: What the file says now. None of the three is mutated; ``last_updated`` and ``friendchip_version`` are left out of the merge (``last_updated`` is set fresh).

### `config.store.config_health`

```python
def config_health(
    config: Mapping[str, Any],
    config_path: str | Path | None = None,
) -> dict[str, Any]
```

Report how far an experiment's config + pipeline script are behind.

Pure and cheap (a dict walk over ``default_config`` plus at most one small
file read), so it is safe to call at stage start on every run. Advisory only:
missing keys are *not* breakage — runners fall back to their own defaults —
so nothing here should ever fail a stage.

``script`` is one of ``current`` / ``stale`` / ``user_owned`` / ``missing`` /
``unknown`` (no config_path given, so it wasn't checked).

**Args:**

- `config`: The experiment config as stored (not default-merged, or nothing would be missing); its ``source_directory`` seeds the defaults compared against.
- `config_path`: The config file whose sibling ``run_pipeline.sh`` is checked; ``None`` skips the script check (``script`` stays ``unknown``).

### `config.store.migrate_config`

```python
def migrate_config(
    config_path: str | Path,
) -> tuple[list[str], list[str], list[str], Path | None, str]
```

Bring an older experiment's config + pipeline script up to date.

A config written by an older FriendChip simply lacks the keys added since —
``load_config`` returns the raw JSON, so runners fall back to their own inline
defaults, which can drift from ``default_config`` and which the webapp cannot
show a control for. This fills every missing key with its current default while
preserving *every* existing value (defaults are merged *underneath* the config,
so a user's setting always wins), then refreshes ``run_pipeline.sh``.

Returns ``(added_key_paths, removed_key_paths, rewritten_value_paths,
script_path_written_or_None, prior_script_state)``, where the last is the
``config_health`` ``script`` value from *before* the migration, so a caller can
say whether the script was created, refreshed, or replaced-with-a-backup.
Adding nothing and returning None means the experiment was already current.

Removals are keys superseded by a RENAME, which the ``missing_keys`` diff cannot
see because an obsolete key is present, not absent; rewrites are role VALUES
superseded by a meaning change (schema v3), which neither diff can see because
the key is neither missing nor obsolete. All three are reported separately
because calling a deletion an "added key" — or a rewrite a deletion — is exactly
the sort of status record this repo keeps banning.

**Args:**

- `config_path`: The experiment's ``friendchip_config.json``; the migrated config is saved back to that same file (so the [INV-02] location rule applies), the previous one kept as ``friendchip_config.json.old`` when any key or value changes, and ``run_pipeline.sh`` is regenerated beside it. An empty or absent config raises ``ValueError``.

### `config.store.config_path_for_source`

```python
def config_path_for_source(source_dir: str | Path) -> Path
```

*No docstring.*

### `config.store.generate_pipeline_script`

```python
def generate_pipeline_script(
    config_path: str | Path,
    *,
    pixi_manifest: Path | None = None,
    replace_edited: bool = False,
) -> Path | None
```

Write run_pipeline.sh next to the config, refreshing a stale one in place.

The script contains all pipeline stage commands prefilled with the config
path and pixi manifest, ready to run once configuration is complete.

An existing script is *regenerated* when FriendChip itself wrote it (its
recorded body digest still matches what's on disk) and the current template
would produce something different — otherwise adding a stage to the pipeline
would never reach experiments configured before the change, which is how
``data_quality`` came to be missing from every pre-2026-07-25 experiment.

A script that has been hand-edited (digest mismatch), or generated before
digests existed (no digest at all), is treated as user-owned:

* ``replace_edited=False`` (the default, used on the automatic path when the
  webapp opens an experiment) leaves it completely alone and returns None.
  A user edits the script (its manual steps are commented commands to run
  by hand), so silently replacing an edited one during a routine open would
  discard those edits without the user having requested anything.
* ``replace_edited=True`` (``friendchip migrate``, i.e. the user explicitly
  asked) moves it aside to ``run_pipeline.sh.old`` and writes the current
  version at the canonical name, so ``./run_pipeline.sh`` keeps working
  unchanged and the previous version stays available to diff against.

Returns the path written, or None when nothing was written.

**Args:**

- `config_path`: The experiment's ``friendchip_config.json``; the script is written into the same directory and names this path in its commands.
- `pixi_manifest`: The ``pixi.toml`` the commands pass to ``--manifest-path``; ``None`` looks it up (``PIXI_PROJECT_MANIFEST``, else the nearest one above this package) and writes a placeholder if none is found.
- `replace_edited`: Replace a hand-edited or undigested script, keeping it as ``run_pipeline.sh.old`` (see above); ``False`` leaves such a script alone.

## `friendchip.config.template`

Start an experiment's config from another experiment's config.

### `config.template.EXPERIMENT_SPECIFIC_PATHS`

```python
EXPERIMENT_SPECIFIC_PATHS: tuple[str, ...] = ...
```

### `config.template.template_patch`

```python
def template_patch(template: Mapping[str, Any]) -> dict[str, Any]
```

The template minus :data:`EXPERIMENT_SPECIFIC_PATHS` — what transfers.

Retired keys, and the superseded spellings of experiment-specific keys, are
dropped too.

**Args:**

- `template`: Another experiment's loaded config; not mutated (a deep copy is pruned).

### `config.template.apply_template`

```python
def apply_template(
    base: Mapping[str, Any],
    template: Mapping[str, Any],
) -> dict[str, Any]
```

Deep-merge the transferable part of *template* onto *base*.

**Args:**

- `base`: The config to start from (usually ``default_config`` for the new experiment); not mutated.
- `template`: Another experiment's loaded config, reduced by :func:`template_patch` before the merge.

### `config.template.InitReport`

```python
@dataclass
class InitReport
    # constructor: __init__(
    config_path: Path,
    template: Path | None,
    reference_file: Path | None = None,
    positions: int = 0,
    frame_count: int = 0,
    channels: list[str] = list(),
    pixel_size_um: float | None = None,
    interval_min: float | None = None,
    interval_source: str = 'template',
    gaps: list[dict[str, Any]] = list(),
    warnings: list[str] = list(),
    left_to_set: list[str] = list(),
    channel_naming: list[str] = list(),
    unnamed_channels: list[str] = list(),
) -> None
```

Fields:

```python
config_path: Path
template: Path | None
reference_file: Path | None = None
positions: int = 0
frame_count: int = 0
channels: list[str] = field(default_factory=list)
pixel_size_um: float | None = None  # The file's one calibration written to the config, or None.
interval_min: float | None = None
interval_source: str = 'template'
gaps: list[dict[str, Any]] = field(default_factory=list)
warnings: list[str] = field(default_factory=list)
left_to_set: list[str] = field(default_factory=list)
channel_naming: list[str] = field(default_factory=list)  # ``raw → name (how)`` per channel, and the raw channels nobody named.
unnamed_channels: list[str] = field(default_factory=list)
```

What ``initialise_experiment`` did, for the terminal and for tests.

### `config.template.initialise_experiment`

```python
def initialise_experiment(
    source_dir: str | Path,
    template_path: str | Path | None,
    *,
    discover: Callable[[Mapping[str, Any]], dict[str, Any]] | None = None,
    pixel_sizes: Callable[[str | Path], dict[str, Any]] | None = None,
    timestamps: Callable[[str | Path], dict[str, Any]] | None = None,
) -> InitReport
```

Create ``<source_dir>/friendchip_config.json`` from a template + the file.

Refuses to touch an existing config: a template is a starting point, and
silently re-applying one over hand-set values is the kind of rewrite this
repo bans. Delete the config (or don't pass a template) to start over.

The three probes are injectable so the logic is testable without a
microscopy file; the defaults are the webapp's own Scan / Detect readers
and :func:`friendchip.inspect.read_frame_timestamps`.

**Args:**

- `source_dir`: The new experiment's directory (``~`` expanded, resolved); it must exist, and the config is written into it and nowhere else.
- `template_path`: An existing experiment's ``friendchip_config.json`` whose transferable keys seed the new one; ``None`` starts from the built-in defaults. A named template that is missing or empty is refused.
- `discover`: The Scan probe, config in, ``{"patch", "reference", "errors"}`` out; ``None`` uses bio2tiff's ``discover_bio2tiff_inputs``.
- `pixel_sizes`: Reads per-channel pixel sizes from the reference raw file; ``None`` uses ``read_physical_pixel_sizes_per_channel``.
- `timestamps`: Reads the reference raw file's frame timestamps; ``None`` uses ``read_frame_timestamps``. A step in the recorded interval keeps the template's or default interval instead of the file's.
