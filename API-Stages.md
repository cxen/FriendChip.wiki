# API: Stages

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.stages.base`](#friendchipstagesbase)
- [`friendchip.stages.registry`](#friendchipstagesregistry)
- [`friendchip.stages.reports`](#friendchipstagesreports)

## `friendchip.stages.base`

### `stages.base.ConfigIssue`

```python
@dataclass(frozen=True)
class ConfigIssue
    # constructor: __init__(stage: str, message: str, severity: str = 'error', path: str = '') -> None
```

Fields:

```python
stage: str
message: str
severity: str = 'error'
path: str = ''
```

One reason a stage cannot run with this config, and the key it concerns.

### `stages.base.ResumePreview`

```python
@dataclass(frozen=True)
class ResumePreview
    # constructor: __init__(
    stage: str,
    skip: int = 0,
    redo: int = 0,
    unknown: int = 0,
    reasons: tuple[str, ...] = (),
    note: str = '',
    caveats: tuple[str, ...] = (),
) -> None
```

Fields:

```python
stage: str
skip: int = 0
redo: int = 0
unknown: int = 0
reasons: tuple[str, ...] = ()  # A few human-readable reasons from the redo side, for the user to read. Sampled, not exhaustive: this is a summary line, not a log.
note: str = ''  # Set when no count could be produced at all, saying WHY. A preview that silently reports 0/0 for an experiment it could not read is the same lie.
caveats: tuple[str, ...] = ()  # Caveats that qualify a count WITHOUT invalidating it — a skip that rests on weaker evidence than a fresh one would. Separate from ``note``, which means "no count at all": putting a caveat there suppresses the numbers, which is the opposite of saying more (measured 2026-09-19 on lineage's legacy-record caveat, which hid a perfectly good 180/180).
```

What a re-run of one stage would SKIP and what it would REDO.

Answered by asking the runner's own resume decision about each job it would
dispatch — never by re-deriving a job list beside it. A preview that can
disagree with the real decision is the "status record that lies" class this
repo has been bitten by four times (a status record must be derived from, or
validated against, the artifact it describes): a count that
is confidently wrong is worse than no count, because the user acts on it.

``unknown`` is not an error and not zero. A stage may be unable to answer for
some jobs — inputs not present yet, an upstream stage not run — and saying so
is the whole point of separating it from ``redo``.

#### `stages.base.ResumePreview.total`

```python
@property
total: int
```

*No docstring.*

### `stages.base.not_counted_note`

```python
def not_counted_note(cost: str) -> str
```

The `ResumePreview.note` of a count left out until ``plan --count-all``.

One wording for every gated count: a stage gated whole (its
``PREVIEW_IS_EXPENSIVE``) and a preview that finds, on this experiment, that
its count would read data rather than walk directories.

**Args:**

- `cost`: What counting would read, as a clause ("counting this stage opens each raw file's header ..."), with no closing full stop.

### `stages.base.StagePlan`

```python
@dataclass(frozen=True)
class StagePlan
    # constructor: __init__(
    stage: str,
    title: str,
    source_directory: Path | None,
    runner_module: str,
    checks: tuple[str, ...] = (),
    command: tuple[str, ...] = (),
    resumes_work: bool = False,
    resume_preview: ResumePreview | None = None,
) -> None
```

Fields:

```python
stage: str
title: str
source_directory: Path | None
runner_module: str
checks: tuple[str, ...] = ()
command: tuple[str, ...] = ()
resumes_work: bool = False  # True when a re-run SKIPS work already complete; False when every job recomputes. Derived from the runner's own RESUMES_WORK declaration.
resume_preview: ResumePreview | None = None  # The NUMBERS behind ``resumes_work``, when the runner can produce them. ``None`` means the runner exposes no ``preview_resume``, which is a different fact from "nothing to skip" and is reported as such.
```

What a stage would run and check, and whether a re-run skips finished work.

### `stages.base.StageResult`

```python
@dataclass(frozen=True)
class StageResult
    # constructor: __init__(
    stage: str,
    return_code: int,
    message: str = '',
    details: dict[str, Any] = dict(),
) -> None
```

Fields:

```python
stage: str
return_code: int
message: str = ''
details: dict[str, Any] = field(default_factory=dict)
```

How a stage ended: its return code (0 is success), its message and its details.

### `stages.base.DISABLED_REASON`

```python
DISABLED_REASON = 'disabled'
```

The ``details["reason"]`` of a stage the config switched off. The pipeline runs the optical-flow stages on every experiment and each returns at once, rc=0, unless the config turns it on; such a run sends no notification and is never called stale (`is_disabled`).

### `stages.base.disabled_result`

```python
def disabled_result(stage: str, message: str) -> StageResult
```

The result of a stage the config switched off: rc=0, marked as disabled.

**Args:**

- `stage`: The stage name.
- `message`: Which setting turned it off, and how to turn it on.

### `stages.base.is_disabled`

```python
def is_disabled(details: Any) -> bool
```

Whether a stage result's (or report's) ``details`` mark a switched-off stage.

**Args:**

- `details`: A `StageResult.details` or a stage report's ``details`` block; anything that is not a mapping reads as not disabled.

### `stages.base.config_patch_to_save`

```python
def config_patch_to_save(result: StageResult, *, test: bool) -> Mapping[str, Any] | None
```

The config changes a finished stage asks its caller to save, or `None`.

The one place a caller reads a stage's proposed config patch. A test run
saves nothing: it covers a reduced scope, and the patch it proposes
describes that scope, not the experiment. A bio2tiff test export once
narrowed the real `positions.selected` to its one test position, and every
later stage with it.

**Args:**

- `result`: The stage's result; its `details["config_patch"]` is read, and only when `return_code` is 0.
- `test`: Whether the run was a test run; `True` always returns `None`.

### `stages.base.Runner`

```python
class Runner(Protocol)
```

Structural contract every stage runner module satisfies.

The registry imports a runner module and calls ``module.run(...)``. Typing the
module as ``Runner`` lets the type checker verify the call site and removes the
need for runtime signature introspection and int|None return-tolerance in
``run_stage`` — a runner returns a ``StageResult`` by contract.

#### `stages.base.Runner.run`

```python
def run(
    config: Mapping[str, Any],
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

*No docstring.*

## `friendchip.stages.registry`

### `stages.registry.TIFF_UPSTREAM`

```python
TIFF_UPSTREAM = 'Tiff'
```

The `upstream_path` marker for "the experiment's TIFF root": a NAME, never joined as written. `validate_stage` resolves it through `_tiff_root`, so a custom `paths.tiff_directory` is the directory checked.

### `stages.registry.StageDefinition`

```python
@dataclass(frozen=True)
class StageDefinition
    # constructor: __init__(
    name: str,
    title: str,
    section: str,
    runner_module: str,
    upstream_path: str | None = None,
    notify_plots: bool = False,
    env: str = '',
    output_root: str = '',
    requires_rois: bool = True,
    positions_selected_by: str | None = None,
    extra_split_roots: tuple[str, ...] = (),
    clears_unsplit_root: bool = False,
) -> None
```

Fields:

```python
name: str
title: str
section: str
runner_module: str
upstream_path: str | None = None
notify_plots: bool = False  # Whether the stage attaches figures to its notification. Off by default: a stage's text message goes out alone. A stage that opts in attaches the figures its runner names in `details["notification_plots"]`, never its `key_plots`, which stay the full record in the report. Only growth_analysis opts in, with its headline figure, one per split (user: one reanalysis of a 3-split experiment sent 256 figures in 29 albums, most runners passing every PNG they wrote). data_quality was the first stage opted out, for its per-position montages.
env: str = ''  # The pixi environment the stage runs in. `run_pipeline.sh`'s order (PIPELINE_STAGE_ORDER) names it too, and a test holds the two equal; `batch` and `describe` read it from here.
output_root: str = ''  # Where the stage writes, relative to the experiment directory: ``PosNN`` / ``<Channel>`` / ``<scope>`` / ``<split>`` are placeholders and ``[…]`` is present only on a split experiment (on tracking, lineage and proximity, only on one an older version tracked split by split). Declared here so `describe` can say it without importing a runner; `OutputRootsMatchTheRunnersTests` holds every literal segment to a constant of the runner module.
requires_rois: bool = True  # Whether every selected position needs its cropping AND stabilisation rectangles. Every stage after the export crops on the fly or reads the crop for depth; a missing pair used to mean a silent full-frame run, so `validate_stage` refuses it. Only bio2tiff opts out.
positions_selected_by: str | None = None  # The config key that selects this stage's positions when it is not ``positions.selected``. The CLI refuses ``--positions`` on such a stage, so a run that looks narrowed never exports everything under a narrowed report scope. Only bio2tiff sets it, as it exports the positions of the selected Mark-and-Find groups. Whether it should honour ``--positions`` instead is the user's decision.
extra_split_roots: tuple[str, ...] = ()  # Split-bearing outputs the stage writes besides ``output_root``, spelled like it (``[<split>/]`` for a split folder, ``<split>`` in a file name). `split_output_roots` adds ``output_root`` itself when it holds a split.
clears_unsplit_root: bool = False  # Whether `run_stage` also removes the flat files an unsplit run left beside ``output_root``'s split folders once splits are declared (`clear_unsplit_root_outputs`), matched against the runner's own ``_OUTPUT_GLOBS``, a ``_vs_cm`` dose name also under each factor of the sheet. Only for a stage whose run, with splits declared, writes nothing flat there: its splits come from the declared door and its globs name only its own files.
```

What FriendChip knows of a stage without importing it: its title, config section,
runner, environment, inputs and output folder.

#### `stages.registry.StageDefinition.split_output_roots`

```python
def split_output_roots() -> tuple[str, ...]
```

Every output root of this stage that holds one folder or file per split.

What `run_stage` clears for a split ``splits.split_ranges`` no longer
declares (`clear_undeclared_split_outputs`).

### `stages.registry.STAGES`

```python
STAGES: dict[str, StageDefinition] = ...
```

### `stages.registry.ALIASES`

```python
ALIASES = {'segment': 'segmentation', 'track': 'tracking'}
```

The stage aliases, each a subcommand the CLI builds from this table and a word every other stage argument (``verify``, ``validate --stage``, ``plan --stage``, ``batch``) reads as its stage. Nothing else is accepted: a stage is spelled with underscores, and the hyphenated commands that exist (``growth-model``, ...) are other tools.

### `stages.registry.normalize_stage_name`

```python
def normalize_stage_name(name: str) -> str
```

The registered stage a name or alias stands for.

**Args:**

- `name`: A stage name as registered, or one of ``ALIASES``; anything else is returned unchanged (``get_stage`` then refuses it).

### `stages.registry.get_stage`

```python
def get_stage(name: str) -> StageDefinition
```

The definition of a stage, by its name or an accepted alias.

**Args:**

- `name`: The stage name.

**Raises:**

- `KeyError`: There is no such stage.

### `stages.registry.SWITCHED_STAGES`

```python
SWITCHED_STAGES: dict[str, str] = ...
```

The stages the config can switch off, each with the switch that turns it on. accessory_masks has none of its own: it is on when optical flow is and reads its masks (`_helpers.accessory_masks_not_needed`).

### `stages.registry.stage_switched_off`

```python
def stage_switched_off(config: Mapping[str, Any], stage_name: str) -> bool
```

Whether the config switches *stage_name* off, so a run returns at once.

The same reading the runner makes before any work; `validate_stage` asks it
so a switched-off stage is never refused for the inputs it will not read. A
switch that is not a JSON bool reads as on here, and the runner refuses it
by name.

**Args:**

- `config`: The experiment config.
- `stage_name`: A registered stage name.

### `stages.registry.validate_stage`

```python
def validate_stage(
    config: Mapping[str, Any],
    stage_name: str,
    *,
    check_upstream: bool = True,
) -> list[ConfigIssue]
```

Everything that stops a stage from running with this config; an empty list when
nothing does.

**Args:**

- `config`: The experiment config.
- `stage_name`: The stage to check.
- `check_upstream`: Also require the folder the stage reads to exist.

### `stages.registry.stage_statuses`

```python
def stage_statuses(config: Mapping[str, Any]) -> dict[str, dict[str, Any]]
```

For each stage: its title, whether its required settings are filled in, and which
are not.

**Args:**

- `config`: The experiment config.

### `stages.registry.plan_stage`

```python
def plan_stage(
    config: Mapping[str, Any],
    stage_name: str,
    *,
    count: bool = True,
    count_expensive: bool = False,
) -> StagePlan
```

One stage's plan. ``count=False`` skips the resume SKIP/REDO tally.

The tally is the expensive half — it asks each stage's own resume decision
about every job it would dispatch, which stats that stage's input tree. On a
local experiment that is milliseconds; over SMB it is the same directory
walk the stage itself pays at start-up. `plan --no-count` exists so the
cheap answer stays available.

**Args:**

- `config`: The experiment config; validated for the stage, and its ``source_directory`` named in the plan. Nothing is run or written.
- `stage_name`: A registered stage name or alias (``segment``, ``track``); an unknown one, a hyphenated spelling included, raises ``KeyError``.
- `count`: Ask the runner's ``preview_resume`` how many jobs it would skip or redo; ``False`` leaves ``resume_preview`` as ``None``.
- `count_expensive`: Also count a stage whose preview has to read data (``plan --count-all``). Otherwise it gets a "not counted" note.

### `stages.registry.run_stage`

```python
def run_stage(
    config: Mapping[str, Any],
    stage_name: str,
    *,
    test: bool = False,
    progress_callback: ProgressCallback | None = None,
) -> StageResult
```

Run one stage: check the config, call its runner, record the result and notify.

A config the stage cannot use is refused before the runner is loaded. After a
successful real run, outputs of splits the config no longer declares are removed.

**Args:**

- `config`: The experiment config.
- `stage_name`: The stage to run.
- `test`: Run the reduced test, whose outputs go under ``Verifications/`` and which leaves no report.
- `progress_callback`: Called with each progress message.

### `stages.registry.verify_stage`

```python
def verify_stage(
    config: Mapping[str, Any],
    stage_name: str,
    *,
    test: bool = False,
) -> StageResult
```

Call the stage's verify function and update the checkpoint without re-running.

**Args:**

- `config`: The experiment config, passed to the runner's ``verify_outputs`` (or ``verify_<stage>_outputs``); the stage report is written under its ``source_directory``.
- `stage_name`: A registered stage name. A stage whose runner has no verify function returns rc=2 without writing anything.
- `test`: Check test-mode outputs, where the runner's verify function takes ``test=``. No report is then written, nor when the config itself is refused (rc=1).

## `friendchip.stages.reports`

### `stages.reports.REPORT_ROOT`

```python
REPORT_ROOT = '.friendchip/reports'
```

Where a stage's per-run REPORT lands. Named `reports/`, not `checkpoints/`, because it is a reporting artifact and nothing may consult it to decide whether work needs doing — resume is decided from a record co-located with the outputs ([INV-21]). The old name invited exactly that confusion, and a stage skipping on a sibling "checkpoint" was a real data-loss bug.

### `stages.reports.LEGACY_CHECKPOINT_ROOT`

```python
LEGACY_CHECKPOINT_ROOT = '.friendchip/checkpoints'
```

Pre-R4 location. Read-only: an experiment processed before the rename keeps showing its status rows instead of appearing unrun.

### `stages.reports.report_directory`

```python
def report_directory(config: Mapping[str, Any]) -> Path | None
```

Where an experiment's stage reports lie, or ``None`` with no source directory.

**Args:**

- `config`: The experiment config.

### `stages.reports.legacy_report_directory`

```python
def legacy_report_directory(config: Mapping[str, Any]) -> Path | None
```

Where older versions kept an experiment's stage reports, or ``None`` with no
source directory. Read, never written.

**Args:**

- `config`: The experiment config.

### `stages.reports.set_run_scope`

```python
def set_run_scope(positions: Sequence[str] | None) -> None
```

Declare that this process covers only *positions* of whatever stage it runs.

Only the CLI can know this. The config alone cannot: a narrowed run and a
one-position experiment have identical ``positions.selected``, and treating
the second as partial would shard every small experiment for no reason.

**Args:**

- `positions`: The position names this process covers (``Pos03``). ``None`` or empty means the whole experiment: ``<stage>.json``, or a per-task shard in a SLURM array.

### `stages.reports.clear_run_scope`

```python
def clear_run_scope() -> None
```

Forget the scope. For tests, and for a process that runs more than one stage.

### `stages.reports.current_run_scope`

```python
def current_run_scope() -> dict[str, Any] | None
```

What part of a stage this process covers, or None for "all of it".

An array task with no declared positions is STILL partial — SLURM_ARRAY_TASK_ID
is proof that siblings exist, even if this task never learned their names.
Every array task also records its array's size, with or without
``--positions``, so `status` can name a sibling that never wrote a report and tell one array from another; a variable that is
unset or not an integer is left out.

### `stages.reports.EARLIER_ARRAY_TASKS`

```python
EARLIER_ARRAY_TASKS = 'earlier_array_tasks'
```

The report key naming the array tasks whose reports this shard replaced. A re-run writes over the shard of the same positions (or task number), and with it went the proof that the first array's task had reported, and how it ended: `status` would call that task lost, and a complete array incomplete.

### `stages.reports.stage_report_path`

```python
def stage_report_path(config: Mapping[str, Any], stage: str) -> Path | None
```

Where this stage's report is WRITTEN — a shard when the run is partial.

**Args:**

- `config`: The experiment config; only its ``source_directory`` is read, and ``None`` comes back when it is unset.
- `stage`: The stage name, as the report file is named (``segmentation``).

### `stages.reports.whole_stage_report_path`

```python
def whole_stage_report_path(config: Mapping[str, Any], stage: str) -> Path | None
```

The unsharded ``<stage>.json``, whatever this process's scope is.

**Args:**

- `config`: The experiment config; only its ``source_directory`` is read, and ``None`` comes back when it is unset.
- `stage`: The stage name, as the report file is named (``segmentation``).

### `stages.reports.existing_stage_report_path`

```python
def existing_stage_report_path(config: Mapping[str, Any], stage: str) -> Path | None
```

Where this stage's report can be READ from — new location, else legacy.

Readers use this so an experiment processed before the rename still renders
its status. Writers always use the new path; nothing migrates files, because
a report is regenerated by the next run anyway.

**Args:**

- `config`: The experiment config; only ``source_directory`` is read. Unset gives ``None``; otherwise the new path is returned even when neither file exists.
- `stage`: The stage name, as the report file is named (``segmentation``).

### `stages.reports.CODE_STAMP_KEY`

```python
CODE_STAMP_KEY = 'written_by'
```

The key under which a split's resume record names the code that wrote its outputs (`code_stamp`).

### `stages.reports.code_stamp`

```python
def code_stamp() -> dict[str, Any]
```

``{friendchip_version, commit, dirty}`` of the code running now.

The one reading of the running code, for a stage report's ``process`` block
and for the record a stage keeps beside a split's outputs, under
`CODE_STAMP_KEY`: what `friendchip status` reads to name a split kept from
another version (`splits_from_other_code`). ``commit`` and ``dirty`` are
None outside a git checkout (`_git_state`); the version is always there.

PROVENANCE ONLY: never a fingerprint input, so recording it redoes nothing
and a split kept under the same inputs and settings stays kept.

### `stages.reports.EXPORT_PART_TIMES`

```python
EXPORT_PART_TIMES = ...
```

The two parts of an export that later stages read, as its report says them apart: bio2tiff's ``details`` flag to the report's time field. The frames are everything in ``Tiff/`` but the clock, ``Tiff/_frame_times.json``.

### `stages.reports.write_stage_checkpoint`

```python
def write_stage_checkpoint(
    config: Mapping[str, Any],
    stage: str,
    checkpoint: str,
    *,
    message: str = '',
    return_code: int | None = None,
    details: Mapping[str, Any] | None = None,
    ran_at: str | None = None,
    outputs_changed_at: str | None = None,
    export_part_times: Mapping[str, str] | None = None,
    process: Mapping[str, Any] | None = None,
) -> Path | None
```

Write one stage report atomically; a write error is logged, never raised.

**Args:**

- `config`: The experiment config; the report goes under its ``source_directory`` (a shard when this process has a run scope). ``None`` comes back when it is unset.
- `stage`: The stage name the report file is named after.
- `checkpoint`: The label ``status`` reads (``started``, ``verified``, ``partial``, ``failed``).
- `message`: The stage's one-line outcome.
- `return_code`: ``None`` for a start record, else the stage's exit code.
- `details`: The stage's details; ``outputs_changed: False`` carries the previous report's ``outputs_changed_at`` forward.
- `ran_at`: When the stage last ran over these outputs; default now. A ``verify`` passes the run's time.
- `outputs_changed_at`: When the outputs last changed, overriding the ``outputs_changed`` rule; ``verify`` passes the run's value.
- `export_part_times`: ``bio2tiff`` only: the run's ``frames_changed_at`` and ``clock_changed_at``, passed by ``verify``; default from the details.
- `process`: The ``process`` block to record instead of this process's own, as ``verify`` passes the producing run's. An empty mapping records none.

### `stages.reports.REFUSED_BEFORE_WRITING`

```python
REFUSED_BEFORE_WRITING = 'refused_before_writing'
```

The ``details`` key a run sets when it was refused before it wrote, removed or moved anything (an export with no raw file; bio2tiff's ``_refused``). Its readers read what was there before it, so `suspect_downstream` does not name them. Its own key: ``outputs_changed: False`` alone is also what a failed run that resumed every other job says (tracking with one position's masks missing), whose readers stay named.

### `stages.reports.refused_before_writing_details`

```python
def refused_before_writing_details(
    config: Mapping[str, Any],
    stage: str,
) -> dict[str, Any]
```

The details of a run refused before it wrote, removed or moved anything.

They say so (`REFUSED_BEFORE_WRITING`, ``outputs_changed: False``) only when
the report they replace hides nothing: none at all, a run that finished, or
another such refusal. Over a run that never finished or one that
failed, its outputs may be what that run left half-written, so the details
are empty and its readers stay named, as they were before the refusal; so
too under a run scope (``--positions``), whose shard is not the whole report.

**Args:**

- `config`: The experiment config; its stage report is read, not written.
- `stage`: The stage name the report file is named after.

### `stages.reports.write_stage_result`

```python
def write_stage_result(
    config: Mapping[str, Any],
    result: StageResult,
    *,
    checkpoint: str | None = None,
) -> Path | None
```

Record how a stage ended, for `friendchip status`.

A run that succeeded while its own check found outputs missing is recorded as
partial.

**Args:**

- `config`: The experiment config.
- `result`: What the stage returned.
- `checkpoint`: The word to record; ``None`` works it out from the result.

**Returns:** The report file, or ``None`` with no source directory.

### `stages.reports.RUN_RECORDED_NO_DETAILS`

```python
RUN_RECORDED_NO_DETAILS = 'run_recorded_no_details'
```

The ``details`` key a verification writes beside its own when the run it keeps from succeeded and recorded no details at all, so the record is never read as one whose run's details a failed verify dropped (for the declaration stages such a run is a skip from before skips said so). A later verify carries it; a re-run writes its own details.

### `stages.reports.write_verification_result`

```python
def write_verification_result(
    config: Mapping[str, Any],
    result: StageResult,
) -> Path | None
```

Write what ``friendchip verify`` found, keeping what the run recorded.

A verification rebuilds no output. Its report has its own verdict and
``updated_at``, and keeps the rest of the whole-stage report:

- after a run that succeeded: ``ran_at``, ``outputs_changed_at`` (with an export's
  part times), the ``process`` block and every detail. A run that recorded no
  details is marked ``RUN_RECORDED_NO_DETAILS``;
- after a run that failed: ``ran_at``, ``outputs_changed_at`` and ``process``, not
  the details. A failed verification of a skip keeps them too;
- after a run that never finished (``return_code: null``): ``ran_at`` and
  ``process``. ``outputs_changed_at`` is dated now: nothing records when the
  killed run wrote.

A missing ``process`` block stays absent.

With no readable whole-stage report, or with a newer or unreadable ``--positions``
report, the verification is a fresh record dated now. Its ``process`` block is the
one every report agrees on (``_agreed_producer``), else absent.

**Args:**

- `config`: The experiment config; the report is read from and written under its ``source_directory`` (from the legacy location when only that one exists).
- `result`: The verification's result; its ``details`` hold only ``verification``.

### `stages.reports.STATUS_NEVER_FINISHED`

```python
STATUS_NEVER_FINISHED = 'never finished'
```

### `stages.reports.STATUS_FAILED`

```python
STATUS_FAILED = 'failed'
```

### `stages.reports.STATUS_PARTIAL`

```python
STATUS_PARTIAL = 'partial'
```

### `stages.reports.STATUS_OK`

```python
STATUS_OK = 'ok'
```

### `stages.reports.STATUS_MISSING`

```python
STATUS_MISSING = 'not run'
```

### `stages.reports.STATUS_RUNNING`

```python
STATUS_RUNNING = 'running'
```

`return_code: null` and the writing process is still alive. NOT a problem — this is what a healthy stage looks like while you watch it.

### `stages.reports.STATUS_UNKNOWN`

```python
STATUS_UNKNOWN = 'unknown'
```

`return_code: null` and liveness could not be checked from here — the report was written on another host (SLURM), or psutil is unavailable. Neither reading is asserted; the summary names both.

### `stages.reports.read_stage_reports`

```python
def read_stage_reports(config: Mapping[str, Any]) -> list[dict[str, Any]]
```

Every stage report for this experiment, newest field set intact.

Stages are returned in pipeline order, with stages that have no report at all
included as ``not run`` — absence is a fact a reader needs, and a table that
silently omitted them would be the same "report only the survivors" mistake
the runner rules warn about.

A stage the config switches off (the optical-flow stages unless enabled) has
no row, neither its ``not run`` nor the report of a run that did nothing.

**Args:**

- `config`: The experiment config; its ``source_directory`` is read, to find ``.friendchip/reports/`` (and the legacy ``.friendchip/checkpoints/``), and the optical-flow switches. Nothing is written.

### `stages.reports.stage_status`

```python
def stage_status(config: Mapping[str, Any], stage: str) -> dict[str, Any]
```

One stage's status row, the same row `friendchip status` prints.

Ask here whether a stage finished. ``return_code`` alone misses a running stage
(``null``) and a ``partial`` one (0), and the whole-stage report alone misses a
later ``--positions`` run that failed.

The row folds the whole-stage report and every ``--positions`` shard
(`read_stage_reports`). It holds ``status`` (ok, partial, failed, never finished,
running, unknown or not run), ``return_code``, ``message``, ``updated_at`` and:

- ``whole_report``: a whole-stage report is on record;
- ``coverage_known``: that, or the config's ``positions.selected`` names the
  positions. Without either, an ``ok`` covers only the positions the shards saw;
- ``whole_row``: the whole-stage report's own row, or None;
- ``unfinished_elsewhere``: the other hosts whose unfinished shards alone keep the
  stage from ``ok``.

**Args:**

- `config`: The experiment config. An unset directory, no readable report, or a stage switched on since a run that was switched off gives ``not run``.
- `stage`: The stage name, as the report file is named (``segmentation``).

### `stages.reports.STAGE_CONSUMES`

```python
STAGE_CONSUMES: dict[str, tuple[str, ...]] = ...
```

### `stages.reports.CLOCK_ONLY_READERS`

```python
CLOCK_ONLY_READERS = frozenset({'growth_time_analysis', 'growth_of'})
```

The stages that read the export's clock (``Tiff/_frame_times.json``) and nothing else of it: a change of the frames reaches them through lineage or optical_flow.

### `stages.reports.CLOCK_AND_FRAMES_READERS`

```python
CLOCK_AND_FRAMES_READERS = ...
```

The stages that read the clock and the frames. data_quality re-registers the masks on the frames and draws them; lineage_selection's records hold each chamber's wall as it was measured on the Phase frames; the other three measure it where no reading is recorded (`measure_back_walls`).

### `stages.reports.MOVIES_CELL_PAINT_SETTING`

```python
MOVIES_CELL_PAINT_SETTING = 'movies.channels.*.paint'
```

The enumerated setting that turns the movies' cell paint on: a channel of ``movies.channels`` whose ``paint`` is ``cell``.

### `stages.reports.CELL_PAINTED_CHANNELS`

```python
CELL_PAINTED_CHANNELS = 'cell_painted_channels'
```

The movies report's ``details`` key naming the channels the render painted per cell (always present on a run that wrote a movie, possibly empty).

### `stages.reports.SEGMENTATION_DENOISED_SETTING`

```python
SEGMENTATION_DENOISED_SETTING = 'segmentation.use_denoised'
```

The setting that has segmentation read the denoised set.

### `stages.reports.OPTICAL_FLOW_DENOISED_SETTING`

```python
OPTICAL_FLOW_DENOISED_SETTING = 'optical_flow.denoised_method'
```

The setting that has optical flow read a denoised set: a method name.

### `stages.reports.MOVIES_SOURCE_SETTING`

```python
MOVIES_SOURCE_SETTING = 'movies.tiff_source'
```

The enumerated setting whose ``crop_stab_denoised`` has the movies read the denoised set.

### `stages.reports.MOVIES_DENOISED_SOURCES`

```python
MOVIES_DENOISED_SOURCES = frozenset({'crop_stab_denoised'})
```

The ``movies.tiff_source`` values that read the denoised set (the renderer's ``_READS_DENOISED``, held to it by a parity test).

### `stages.reports.MOVIES_DRAWN_SOURCE`

```python
MOVIES_DRAWN_SOURCE = 'tiff_source'
```

The movies report's ``details`` key naming the ``movies.tiff_source`` the movies were drawn from (always present on a run that wrote a movie).

### `stages.reports.CONDITIONAL_CONSUMES`

```python
CONDITIONAL_CONSUMES: dict[str, dict[str, str]] = ...
```

Edges a setting turns on, beside the static `STAGE_CONSUMES`: ``{stage: {upstream: setting}}``, the read happening only where the setting (a key of `_READ_CONDITIONS`) says so for this config. A read made only under a setting that is off by default belongs here, never in the static map, or status names it against every experiment that leaves the setting off. Status reads them with the experiment's config (`consumer_map`); without one, only the static map stands. `friendchip describe --json` gives each registry stage's static ``reads`` and, beside them, these as ``reads_when`` (upstream to setting).

### `stages.reports.consumer_map`

```python
def consumer_map(config: Mapping[str, Any] | None = None) -> dict[str, tuple[str, ...]]
```

``{stage: (upstream, ...)}``: the stages each stage reads, for this config.

The static `STAGE_CONSUMES`, plus each edge of `CONDITIONAL_CONSUMES` whose
setting turns the read on in ``config``. REPORTING ONLY ([INV-21]): status
reads it to say which records outlived their inputs, and nothing decides work
from it.

**Args:**

- `config`: The experiment config the conditional edges are judged on; `None` gives the static map alone.

### `stages.reports.DECLARATION_STAGES`

```python
DECLARATION_STAGES = ...
```

The stages that honour `growth_analysis.excluded_positions` and name it in their report's ``details["declared_excluded"]``.

### `stages.reports.REPORTER_DECLARATION_STAGES`

```python
REPORTER_DECLARATION_STAGES = ...
```

The stages that honour `acquisition.reporter_excluded_positions` in their reporter readout and name it in ``details["reporter_excluded"]``.

### `stages.reports.COUPLED_GATE_STAGES`

```python
COUPLED_GATE_STAGES = ...
```

The stages whose level statistics go through the coupled replicate gate and name what it left out in ``details["coupled_excluded"]`` (always present, possibly empty): a successful report without that key ran BEFORE the gate existed. ``data_quality`` honours the declaration only.

### `stages.reports.declaration_status`

```python
def declaration_status(
    config: Mapping[str, Any],
    rows: list[dict[str, Any]],
) -> dict[str, Any]
```

The declared exclusions, and the stages that last ran under a different
declaration.

The statistics of such a stage still include a position excluded since, or leave out
one restored. Every report its status row folds is judged, and the first
that differs is named. Keys:

- ``declared`` (``{"Pos02": reason}``), ``error``;
- ``stale``: ``[(stage, ran_under)]``;
- ``reporter_declared``, ``reporter_stale``: the same for
  ``acquisition.reporter_excluded_positions``;
- ``coupled_stale``: stages that ran before the coupled replicate gate, where the
  experiment arms it;
- ``details_lost``: stages whose report holds only a verification, so the gates
  their run applied cannot be read. They are not judged stale.

A stage that skipped applied nothing and is not judged. Nothing is
decided from a report here ([INV-21]).

**Args:**

- `config`: The experiment config: the exclusions, ``analysis.factors.dose_splits`` and ``source_directory``. Strain roles come from the identity record, never the live sheet.
- `rows`: The status rows of :func:`read_stage_reports` (``stage``, ``status``, ``updated_at``, …); not mutated. Only stages whose status is ``ok`` are judged.

### `stages.reports.reporter_background_status`

```python
def reporter_background_status(
    config: Mapping[str, Any],
    rows: list[dict[str, Any]],
) -> list[dict[str, Any]]
```

The positions lineage's reports on record name with a raised
outside-chamber reporter background, each marked ``declared`` when
``acquisition.reporter_excluded_positions`` already leaves its reporter
readout out. Read from ``details.reporter_background_raised`` of the newest
report that compared the position, a run `--positions` narrowed included
(`_lineage_glow_verdicts`); a report from before the check has
none, so nothing is named. A report is read, never a decision made from it
([INV-21]); never raises.

**Args:**

- `config`: The experiment config; its ``source_directory`` locates lineage's reports, and its reporter-only exclusions mark ``declared``.
- `rows`: The status rows of :func:`read_stage_reports`; not mutated. Only a lineage row whose status is ``ok`` or ``partial`` is read.

### `stages.reports.reporter_background_not_rechecked`

```python
def reporter_background_not_rechecked(
    config: Mapping[str, Any],
    rows: list[dict[str, Any]],
) -> list[dict[str, str]]
```

The lineage tables a run `--positions` narrowed left out of its reporter
background check because their record says they were built under other
settings, as ``{position, table, reason}``, one per table.

Such a run compares its positions with the others' earlier tables, leaving
out one whose record contradicts the current settings
(``details.reporter_background_check[*].earlier_tables_left_out``), so a
position an earlier run named raised would go unchecked without a word.
Read from the shards on record (`_lineage_glow_verdicts`); a table whose
position a newer report compared is not named. A report from before the list
has none, so nothing is named; a report is read, never a decision made from
it ([INV-21]); never raises.

**Args:**

- `config`: The experiment config; its ``source_directory`` locates lineage's reports.
- `rows`: The status rows of :func:`read_stage_reports`; not mutated. Only a lineage row whose status is ``ok`` or ``partial`` is read.

### `stages.reports.montage_review_status`

```python
def montage_review_status(
    config: Mapping[str, Any],
    rows: list[dict[str, Any]],
) -> dict[str, Any] | None
```

[INV-26]: `io.montage_review.review_state`, asked only once data_quality
has run to success (a failed or absent one has a louder line already).

One classifier for `friendchip status` and the webapp's Pipeline Status, so
the two never disagree about whether a look is owed.

**Args:**

- `config`: The experiment config; its ``source_directory`` locates the data_quality montage. ``None`` comes back when it is unset.
- `rows`: The status rows of :func:`read_stage_reports` (``stage``, ``status``, ``updated_at``, …); not mutated.

### `stages.reports.distance_name_collision_status`

```python
def distance_name_collision_status(config: Mapping[str, Any]) -> list[dict[str, Any]]
```

The radius bundle names that configured distances share.

Derived from the config's ``growth_radius_analysis.distances_microns`` by the
rule the radius stage names its bundles with (`io.scopes.radius_bundle_collisions`),
so a collision is named before the stage runs and stops being named once the
list is fixed, whatever the stage's last report recorded. The first distance
listed gets the ``manual_<R>um`` bundle and the others none. One entry per
name, ``{"bundle", "measured_um", "unmeasured_um"}``; empty when there is
none. Never raises.

**Args:**

- `config`: The experiment config, as a stage reads it.

### `stages.reports.data_quality_status`

```python
def data_quality_status(
    config: Mapping[str, Any],
    rows: list[dict[str, Any]],
) -> dict[str, Any] | None
```

What data_quality's verdict says, read from the verdict file the study
readers read, once data_quality has run to success.

A job that raised or found no rows, or a split whose every job did, makes the
verdict REVIEW NEEDED, and a false verdict takes the acquisition out of the
study statistics; this names those gaps. A verdict written before the gaps
gated it can read ``trustworthy`` beside them (``predates_gate``): re-running
data_quality rewrites it. Never raises; ``None`` when there is nothing to say.

**Args:**

- `config`: The experiment config; its ``source_directory`` locates the verdict. ``None`` comes back when it is unset.
- `rows`: The status rows of :func:`read_stage_reports` (``stage``, ``status``, ``updated_at``, …); not mutated.

### `stages.reports.suspect_downstream`

```python
def suspect_downstream(
    rows: list[dict[str, Any]],
    config: Mapping[str, Any] | None = None,
) -> list[tuple[str, str]]
```

Stages reporting success whose INPUT stage did not complete.

Returns ``(stage, blocking_stage)`` pairs from `consumer_map` — a real
consumer map, not pipeline order. This is the check that was missing on
2026-08-06, when growth_radius_movies would have run on a radius stage the
OOM killer had stopped, and nothing said so.

A failed input whose run recorded that it wrote nothing (the row's
``wrote_nothing``, `_run_wrote_nothing`) is not named: an export refused for
want of a raw file over TIFFs already on disk is a failed row of its own,
never missing input. A failed verification always names its
readers, over a fully resumed run too.

**Args:**

- `rows`: The status rows of :func:`read_stage_reports` (``stage``, ``status``, ``updated_at``, …); not mutated.
- `config`: The experiment config, which turns on the conditional edges (`CONDITIONAL_CONSUMES`); `None` judges the static map alone.

### `stages.reports.stale_downstream`

```python
def stale_downstream(
    rows: list[dict[str, Any]],
    config: Mapping[str, Any] | None = None,
) -> list[tuple[str, str]]
```

Stages reporting success whose input stage has since finished again.

:func:`suspect_downstream` asks whether an input stage failed. This asks whether it
ran later, over the same map of consumers. After a partial re-run every stage can
read ``ok`` while a table still comes from inputs that no longer exist.

For reporting only. No runner may read this ([INV-21]), and it starts no re-run: the
user decides what to recompute.

An export is judged by the part the stage reads: a re-run that changed only the
clock (``Tiff/_frame_times.json``) names the stages that read it, and one that
changed only the frames names the stages that read those.

A stage with no timestamp on either side gives no row, because nothing can be said
about it.

**Args:**

- `rows`: The status rows of :func:`read_stage_reports`; not mutated. ``outputs_changed_at`` is preferred over ``updated_at``, so a fully resumed re-run does not count.
- `config`: The experiment config, which turns on the conditional edges (`CONDITIONAL_CONSUMES`); `None` judges the static map alone.

### `stages.reports.report_hosts`

```python
def report_hosts(rows: list[dict[str, Any]]) -> list[dict[str, Any]]
```

Which machine wrote each stage's report, newest first.

``.friendchip/`` travels with a copy of an experiment, also with the webapp's "Work
locally" copy-back. A stage can then read ``ok`` on a machine where it never ran,
because its report came from another.

This does not judge which reports are out of date. It says where each came from
(``process.host``), so a reader can see that one experiment's reports come from two
machines.

**Args:**

- `rows`: The status rows of :func:`read_stage_reports`; not mutated. Stages with no report are skipped; a sharded stage contributes each of its ``hosts``.

### `stages.reports.producing_checkout`

```python
def producing_checkout(
    exp_dir: Path,
    stage: str,
    config: Mapping[str, Any] | None = None,
) -> tuple[str | None, str | None, bool | None]
```

``(version, commit, dirty)`` of the code that ran ``stage`` in ``exp_dir``.

Read from the stage's reports. A config's ``friendchip_version`` names only the tool
that last saved the config.

The reports on record are read (`_reports_on_record`): the whole-stage report and
every ``--positions`` shard written after it. A whole-stage report is left out once
every selected position has been re-run since.

Each value is the one every report agrees on. It is None when a report lacks it,
names another or cannot be read, or when there is none, and the caller then falls
back.

For a provenance column only. It is not part of any fingerprint ([INV-21]), so a
commit never changes `params_sha256`, `experiment_id` or a study's content hash.

**Args:**

- `exp_dir`: The experiment directory being read; its ``.friendchip/reports/`` (else the legacy location) is used, not the config's recorded ``source_directory``.
- `stage`: The stage whose report's ``process`` block is read (``growth_analysis``).
- `config`: The experiment's config, read only for ``positions.selected``. With None or no selection, the whole-stage report stays on record beside later shards.

### `stages.reports.report_checkouts`

```python
def report_checkouts(rows: list[dict[str, Any]]) -> list[dict[str, Any]]
```

Which FriendChip checkout (Pixi manifest) wrote each stage's report,
newest first, each with ``exists_here``: is that manifest a file on THIS
machine, judged now.

A staged copy carries its reports, so a recorded path may name another
machine's disk: it is reported as absent, never used silently. More than
one entry means the reports were not all written by the same code. A report
older than the record names no manifest and is left out — no warning.

**Args:**

- `rows`: The status rows of :func:`read_stage_reports` (``stage``, ``status``, ``updated_at``, …); not mutated. Each row's ``manifest``, ``friendchip_version`` and ``pixi_env`` are read.

### `stages.reports.SPLIT_RESUME_RECORDS`

```python
SPLIT_RESUME_RECORDS: dict[str, str] = ...
```

The stages that keep a split whose record still matches its inputs and settings, and the record each keeps per split. The two movie stages keep one record per split folder, an entry per movie in it. The radius sweep's is the record of what was drawn from it, the last a split is given.

### `stages.reports.splits_from_other_code`

```python
def splits_from_other_code(config: Mapping[str, Any]) -> list[dict[str, Any]]
```

Per stage, the kept results that another FriendChip version wrote.

A stage keeps a split whose record matches its inputs and settings. The code version
is not compared, so a fix reaches such a split only under ``--force``. Each record
names the code that wrote it (`code_stamp`).

A result is a split's record (``_job.json``) or, for the movie stages, one movie
that record names. Results whose record names no version are counted too. A record
of this version is not named, whatever its commit.

For reporting only ([INV-21]). Returns
``[{stage, this_version, n, other_versions ({version: n}), unrecorded, sample}]``,
without the stages that have nothing to name. ``sample`` holds the first
`_OTHER_CODE_SAMPLE` results by path, relative to ``Growth_rates_analysis/``.

**Args:**

- `config`: The experiment config; only its source directory is read.
