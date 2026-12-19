# API: Stages

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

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

*No docstring.*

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

*No docstring.*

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

*No docstring.*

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
output_root: str = ''  # Where the stage writes, relative to the experiment directory: ``PosNN`` / ``<Channel>`` / ``<scope>`` / ``<split>`` are placeholders and ``[…]`` is present only on a split experiment. Declared here so `describe` can say it without importing a runner; `OutputRootsMatchTheRunnersTests` holds every literal segment to a constant of the runner module.
requires_rois: bool = True  # Whether every selected position needs its cropping AND stabilisation rectangles. Every stage after the export crops on the fly or reads the crop for depth; a missing pair used to mean a silent full-frame run, so `validate_stage` refuses it. Only bio2tiff opts out.
positions_selected_by: str | None = None  # The config key that selects this stage's positions when it is not ``positions.selected``. The CLI refuses ``--positions`` on such a stage, so a run that looks narrowed never exports everything under a narrowed report scope. Only bio2tiff sets it, as it exports the positions of the selected Mark-and-Find groups. Whether it should honour ``--positions`` instead is the user's decision.
extra_split_roots: tuple[str, ...] = ()  # Split-bearing outputs the stage writes besides ``output_root``, spelled like it (``[<split>/]`` for a split folder, ``<split>`` in a file name). `split_output_roots` adds ``output_root`` itself when it holds a split.
clears_unsplit_root: bool = False  # Whether `run_stage` also removes the flat files an unsplit run left beside ``output_root``'s split folders once splits are declared (`clear_unsplit_root_outputs`), matched against the runner's own ``_OUTPUT_GLOBS``, a ``_vs_cm`` dose name also under each factor of the sheet. Only for a stage whose run, with splits declared, writes nothing flat there: its splits come from the declared door and its globs name only its own files.
```

*No docstring.*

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

*No docstring.*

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

*No docstring.*

### `stages.registry.stage_statuses`

```python
def stage_statuses(config: Mapping[str, Any]) -> dict[str, dict[str, Any]]
```

*No docstring.*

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
- `count_expensive`: Also count a stage whose preview reads data rather than walking directories (``plan --count-all``); otherwise such a stage gets a "not counted" note instead of numbers.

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

*No docstring.*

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
- `test`: Passed on as ``test=`` when the runner's verify function takes it (test-mode outputs under ``Verifications/``); otherwise the same verification runs. When ``True`` the stage report is not written. Otherwise it is written by ``write_verification_result``, which keeps what the run that made the outputs recorded: when it ran and its ``process`` block always, its details when it succeeded or when the report is a skip (``skipped``), whose details stay through failed verifications too. A verification the config refuses (a switch that is neither true nor false, an unreadable exclusion) judged no output: rc=1 with the refusal in the message, and no report is written.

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

*No docstring.*

### `stages.reports.legacy_report_directory`

```python
def legacy_report_directory(config: Mapping[str, Any]) -> Path | None
```

*No docstring.*

### `stages.reports.set_run_scope`

```python
def set_run_scope(positions: Sequence[str] | None) -> None
```

Declare that this process covers only *positions* of whatever stage it runs.

Only the CLI can know this. The config alone cannot: a narrowed run and a
one-position experiment have identical ``positions.selected``, and treating
the second as partial would shard every small experiment for no reason.

**Args:**

- `positions`: The position names this process covers (``Pos03``); blanks are dropped. ``None`` or an empty list declares the whole experiment, so reports go to the unsharded ``<stage>.json``, except inside a SLURM array task, which still writes its own per-task shard.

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
Such a task also records its array's size, so `status` can name a sibling
that never wrote a report; a variable that is unset or not an
integer is left out.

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

- `config`: The experiment config; only its ``source_directory`` is read. ``None`` comes back when it is unset; otherwise the new path is returned even when neither file exists.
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
- `process`: The ``process`` block to record instead of this process's own; a ``verify`` passes the block of the run that made the outputs, or the one its shards agree on. An empty mapping records no block at all: no producer is on record, and a verify does not put its own there.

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

*No docstring.*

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

Write what ``friendchip verify`` found, keeping what the RUN recorded.

A verification rebuilds no output, so it never changes who made the outputs
or when: the report it writes carries its own verdict (the message, the
return code, the checkpoint, ``details["verification"]``) and its own time
(``updated_at``), and keeps the rest from the stage's whole-stage report:

- after a run that SUCCEEDED (return code 0, ``verified`` or ``partial``):
  when the stage ran (``ran_at``, its own staleness), when its outputs last
  changed (``outputs_changed_at``, its consumers' staleness), the ``process``
  block (the machine, checkout and commit that made the outputs) and every
  detail the run wrote (``declared_excluded``, ``coupled_excluded``,
  ``skipped``, ...), with the new ``verification`` in place of the old.
  Keys are carried as present or absent, so an empty record stays empty and
  a missing one stays missing. A run that recorded no details at all (a
  skip from before skips said so) is marked ``RUN_RECORDED_NO_DETAILS``
  beside the verification, so the record is not read as one whose run's
  details were lost;
- after a run that FAILED (a non-zero return code; a failed verification
  reads the same): ``ran_at``, ``outputs_changed_at`` and ``process``. The
  outputs on disk are no newer than that record. Its details are not
  carried: nothing vouches for the declaration all the outputs were made
  under. The one exception is a failed verification of a SKIP (``skipped``
  in its details): the run applied no declaration and wrote no output, so
  its details are carried and the record still says it was a skip;
- after a run that never FINISHED (``return_code: null``: killed, or a start
  record left by a restart): ``ran_at`` and ``process`` of that start
  record. ``outputs_changed_at`` is the one value NOT kept: a start record
  holds the time from before the run, and when the killed run last wrote is
  recorded nowhere, so keeping it could hide a partial rewrite from the
  stage's consumers. It is dated at the verification, the latest it can be.

A ``process`` block the previous report does not have (a report from before
the block was recorded) stays absent; the verification never writes its own
in its place.

With no whole-stage report to keep from (none, an unreadable one, a run over
``--positions`` shards only, or a shard written after it) the verification is
written as a fresh record, dated now as a run's would be, with the stage's
details left behind. It still never names itself as the producer:
its ``process`` block is the one every report on record agrees on
(``_agreed_producer``), and absent when they do not or none is on record.

**Args:**

- `config`: The experiment config; the report is read from and written under its ``source_directory`` (the previous report from the legacy location when only that one exists).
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

One stage's status row — the same row `friendchip status` prints.

Folds the whole-stage report (new location, else legacy) and every
``--positions`` shard exactly as `read_stage_reports` does, and
answers with ``status`` in {ok, partial, failed, never finished, running,
unknown, not run} plus the row's ``return_code`` / ``message`` /
``updated_at``. This is the ONE door for "did this stage finish?" — a caller
that reads ``return_code`` itself misses the start record (``null`` while
running) and the ``partial`` checkpoint (rc 0 by decision), which is how a
batch driver came to launch seven exports at once on 2026-08-30; and one
that reads the whole-stage report alone misses a ``--positions`` re-run that
failed after it.

Three keys say what the row speaks for, beside the status row's own:
``whole_report`` (a whole-stage report is on record, so every position the
stage ran over is accounted for) and ``coverage_known`` (that, or the
config's ``positions.selected`` names the positions; with neither, a row of
shards alone counts only the positions it saw, and its ``ok`` is no
whole-stage ``ok``), and ``whole_row`` (the whole-stage report's own row,
unfolded; None with no such report). The row's ``unfinished_elsewhere`` names
the other hosts whose unfinished shards are all that keeps a whole-stage
``ok`` from being the answer.

**Args:**

- `config`: The experiment config; its ``source_directory`` is read, ``positions.selected`` as the positions the shards are counted against, and for a run the config switched off, the switch now: switched on since, it reads ``not run``. An unset directory or no readable report gives ``not run``.
- `stage`: The stage name, as the report file is named (``segmentation``).

### `stages.reports.STAGE_CONSUMES`

```python
STAGE_CONSUMES: dict[str, tuple[str, ...]] = ...
```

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

The experiment's declared exclusions, and which successful
stage last ran under a DIFFERENT declaration — a report on record names
another set (or none), so its level statistics still include a chamber the
user has since excluded, or leave out one they have restored. The reports on
record are those its status row folds (`_reports_on_record`): the
whole-stage report and every ``--positions`` shard written after it, each
judged; the first that differs is the one named.

``{"declared": {"Pos02": reason}, "error": "", "stale": [(stage, ran_under)],
"coupled_stale": [stage], "reporter_declared": {"Pos10": reason},
"reporter_stale": [(stage, ran_under)]}``. ``reporter_declared`` is
``acquisition.reporter_excluded_positions`` when the experiment has reporters, and ``reporter_stale`` the reporter-mode stages whose report names
another reporter-only set; judged only when either side names one. ``coupled_stale`` names the stages that ran
BEFORE the coupled replicate gate where it is armed for this
experiment (a prototroph + auxotroph pair is bound and a dose split declared):
their report lacks ``details["coupled_excluded"]``, so their level
statistics still hold a chamber whose partner is below the gate. A report is
read, never a decision made from it ([INV-21]); a stage that skipped
(``details.skipped``, or a report with empty details: a skip from before
skips said so, ``RUN_RECORDED_NO_DETAILS`` once a verify has passed it)
applied nothing and is not judged. ``details_lost``
names the stages whose report holds nothing but a verification: a
verification that failed after the run, then one that passed, leaves the
run's details behind (`write_verification_result`), so which gates the run
applied cannot be read; such a stage is not judged as stale for any gate,
which would name a cause status cannot know.

**Args:**

- `config`: The experiment config: ``growth_analysis.excluded_positions`` and ``analysis.factors.dose_splits`` are read, the strain roles come from the identity record the analyses were drawn by (never the live sample sheet), and the stage reports from under its ``source_directory``.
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

Stages reporting success whose INPUT stage has since finished AGAIN.

The sibling of :func:`suspect_downstream`, over the same checked consumer
map: that one asks whether an input stage failed, this one asks whether it
ran *later*. Both are "the record outlived its subject"; only the second
survives a pipeline where every stage says ``ok``.

Measured 2026-09-18 on one experiment while asking what had changed in the
results. ``growth_analysis`` re-ran on 09-18 and
rewrote ``growth_data.csv``; ``growth_model`` and ``interaction_model`` did
not, so their tables were four days old and derived from a file that no
longer existed. What a reader would have quoted moved with it — one IC50
(drug split, GFP, positive_only) read 9.510 stale against 10.021 current,
+5.4%. It
was proven to be staleness rather than a code change: ``growth_model`` is
deterministic, and the pre-change code over the CURRENT table also returns
10.021. ``friendchip status`` said every stage was ``ok``, and it was right —
each stage did succeed when it ran. Nothing asked whether a stage's output
was still downstream of its inputs, which is what a partial re-run (exactly
what ``reanalyse`` invites) leaves behind.

REPORTING ONLY. No runner may read this ([INV-21]), and it deliberately does
not trigger a re-run: deciding what to recompute is the user's call and a
cascade is how an afternoon disappears.

A stage with no timestamp on either side is skipped — "cannot tell" must not
read as "stale", and it must not read as "fine" either, which is why the
absent case simply produces no row rather than a verdict.

**Args:**

- `rows`: The status rows of :func:`read_stage_reports` (``stage``, ``status``, ``updated_at``, …); not mutated. The upstream's ``outputs_changed_at`` is preferred over its ``updated_at``, so a fully resumed re-run is not counted.
- `config`: The experiment config, which turns on the conditional edges (`CONDITIONAL_CONSUMES`); `None` judges the static map alone.

### `stages.reports.report_hosts`

```python
def report_hosts(rows: list[dict[str, Any]]) -> list[dict[str, Any]]
```

Which machine wrote each stage's report, newest first.

The SECOND way a report outlives its subject, and a fix for the per-process
scope above does not touch it: `.friendchip/` travels with a staged copy of
an experiment. Measured 2026-08-24 on one experiment's cluster tree — three
stages had run there, and eleven more reports sat beside them from a
workstation run five days earlier, all rc=0. `friendchip status` answered
"every stage ok" for a pipeline that had run three stages on that machine.
The webapp's "Work locally" copy-back includes `.friendchip/` on by default,
so this is reachable through the supported path, not just one operator's
rclone flags.

`process.host` was already recorded and already the only thing that
distinguishes them; nothing read it. This does not GUESS which reports are
stale — it reports where each came from and lets a reader see that a single
experiment's reports come from two machines, which is a fact and is enough.

**Args:**

- `rows`: The status rows of :func:`read_stage_reports` (``stage``, ``status``, ``updated_at``, …); not mutated. Stages with no report are skipped; a sharded stage contributes every host in its ``hosts``.

### `stages.reports.producing_checkout`

```python
def producing_checkout(
    exp_dir: Path,
    stage: str,
    config: Mapping[str, Any] | None = None,
) -> tuple[str | None, str | None, bool | None]
```

``(version, commit, dirty)`` of the code that ran ``stage`` in ``exp_dir``.

Read from that stage's reports, because a config's ``friendchip_version`` is
stamped by whichever tool last SAVED the config and read 0.19.0 on
experiments analysed far past that tag. The reports read are
those on record (`_reports_on_record`): the whole-stage report and every
``--positions`` shard written after it, or the shards alone,
less a whole-stage report every selected position has since been re-run
past. Each value is the one every report on record agrees on,
and None when one of them lacks it or names another (the outputs are more
than one checkout's), when a report cannot be read, or with no report at
all (older experiments): the caller falls back.

REPORTING ONLY: this fills a provenance column. It is not a fingerprint
input ([INV-21]), so a commit never changes `params_sha256`, `experiment_id`
or a study's content hash. A runner reads reports only through this door.

**Args:**

- `exp_dir`: The experiment directory being read; its ``.friendchip/reports/`` (else the legacy location) is used, not the config's recorded ``source_directory``.
- `stage`: The stage whose report's ``process`` block is read (``growth_analysis``).
- `config`: The experiment's config, read only for ``positions.selected``, the positions the shards are counted against. None, or no selection, keeps the whole-stage report on record beside the shards written after it: the conservative reading.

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

The stages that keep a split whose record still matches its inputs and settings, and the record each keeps per split. The two movie stages keep one record per split folder, an entry per movie in it.

### `stages.reports.splits_from_other_code`

```python
def splits_from_other_code(config: Mapping[str, Any]) -> list[dict[str, Any]]
```

Per stage that keeps a split by its record, the kept results on disk that
another FriendChip version wrote, or whose record names no version.

A stage keeps a split whose record matches its inputs and settings; the code
is not part of that comparison, so a fix reaches such a split only under
``--force``. Each record names the code that wrote it (`code_stamp`); this
reads them. A result is a split's record (``_job.json``) or, for the movie
stages, one movie on disk the split folder's record names. A record of THIS
version is not named whatever its commit: development commits move far more
often than an analysis is re-run, so a line per commit would be noise; the
commit is recorded for provenance.

REPORTING ONLY ([INV-21]): it reads the records the stages keep beside their
outputs and decides nothing. Returns ``[{stage, this_version, n,
other_versions ({version: n}), unrecorded, sample}]``, a stage with nothing
to name left out; ``sample`` holds the first `_OTHER_CODE_SAMPLE` results by
path, relative to ``Growth_rates_analysis/``.

**Args:**

- `config`: The experiment config; only its source directory is read.
