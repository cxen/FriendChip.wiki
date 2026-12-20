# Developer reference: `_helpers.resume`

*Generated from the source (v1.5.0, commit `v1.5.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Records that decide whether a job's outputs can be kept ([INV-21]).

Each record lies inside the output directory it describes. It is written last,
atomically, and checked against the disk. A job is complete only when:

1. its record (``_job.json``) exists and can be read;
2. ``n_outputs`` matches the files on disk;
3. ``inputs_fingerprint`` matches the current inputs, where the stage checks them.

Deleting an output directory therefore makes the job run again, and so does a job killed
while writing, which leaves no record. The rule behind it: a status record must be
checked against the thing it describes.

When two stages write into one directory, the second passes ``name=`` for a record of
its own, and the first passes ``owns_dir=False``, so the other stage's files do not
change its count.

Each worker writes only its own record. ``.friendchip/reports/`` is for reporting, and
nothing here reads it.

### `_helpers.FORCED_REASON`

```python
FORCED_REASON = 'forced: recomputing regardless of any record'
```

The reason every forced decision carries — one string, so a log can be grepped for it. "Forced" covers ``--force`` and test mode alike: both ask for an answer that ignores whatever record is on disk.

### `_helpers.JOB_MANIFEST_NAME`

```python
JOB_MANIFEST_NAME = '_job.json'
```

### `_helpers.ResumeDecision`

```python
@dataclass(frozen=True)
class ResumeDecision
    # constructor: __init__(complete: bool, reason: str) -> None
```

Fields:

```python
complete: bool
reason: str
```

Whether a job may be skipped, and — always — why.

### `_helpers.fingerprint_inputs`

```python
def fingerprint_inputs(paths: Iterable[Path], *, grid_ns: int = _MTIME_GRID_NS) -> str
```

Hash the identity of a job's inputs without reading them.

``(name, size, mtime_ns)`` per file costs one ``stat`` each — cheap enough to
run on every resume check, and it changes when a mask is re-segmented, which
is exactly the staleness the old checkpoints could not see.

The mtime is quantised onto ``grid_ns`` so the same tree fingerprints the same
on local disk and on the share — see :data:`_MTIME_GRID_NS`. ``grid_ns=1``
reproduces the pre-2026-09-20 hash, which is what
:func:`inputs_fingerprint_matches` needs to recognise a record written before
this changed.

**Args:**

- `paths`: The input files, in any order (sorted before hashing); a missing file is hashed as missing, not skipped. Only names, not directories, enter the hash.
- `grid_ns`: The mtime quantum in nanoseconds (default 100); ``1`` gives the old, unquantised hash.

### `_helpers.fingerprint_params`

```python
def fingerprint_params(params: Mapping[str, Any] | None) -> str
```

Stable hash of a stage's own config section.

Changing a tracking parameter must invalidate its outputs. Same device
``growth_database`` already uses for provenance.

**Args:**

- `params`: The settings to hash, JSON-serialised with sorted keys (other types through ``str``). ``None``, empty or unserialisable gives ``""``, which `job_is_complete` never treats as a change.

### `_helpers.inputs_fingerprint_matches`

```python
def inputs_fingerprint_matches(recorded: str, paths: Iterable[Path]) -> bool
```

Does ``recorded`` still describe ``paths``?

Accepts the pre-2026-09-20 spelling as well, because the hash's VALUE changed
when the mtime grid went in: without this, the first run after the upgrade
would invalidate every manifest on every machine — turning a fix for a
needless recompute into one last needless recompute everywhere. An empty
``recorded`` is not a contradiction; records written before the fingerprints
existed have none.

**Args:**

- `recorded`: The ``inputs_fingerprint`` a record holds (``"sha256:…"``); empty passes.
- `paths`: The job's current input files.

### `_helpers.item_fingerprint`

```python
def item_fingerprint(
    *,
    inputs: Iterable[Path] | None = None,
    params: Mapping[str, Any] | None = None,
) -> dict[str, str]
```

The pair of hashes that decides whether ONE item in a shared directory is stale.

Same two questions ``job_is_complete`` asks — did the inputs move, did the
parameters change — recorded per item rather than per directory.

**Args:**

- `inputs`: The job's input files, fingerprinted by name, size and mtime (`fingerprint_inputs`); ``None`` is no inputs.
- `params`: The settings the job's output depends on (`fingerprint_params`); ``None`` or empty records no parameter fingerprint.

### `_helpers.item_is_complete`

```python
def item_is_complete(
    output_dir: Path,
    item: str,
    items: Mapping[str, Any] | None,
    *,
    inputs: Iterable[Path] | None = None,
    params: Mapping[str, Any] | None = None,
    force: bool = False,
) -> ResumeDecision
```

Whether this one output may be skipped, where a directory holds many.

``job_is_complete`` decides for a whole directory. Where every position's movie lies
in one directory, a file count cannot say which position is out of date. ``items``
is the record the stage wrote beside the outputs, keyed by filename.

The item must be recorded, its file must be on disk, and both fingerprints must
match ([INV-21]). A file that is not recorded is not complete: it may be an earlier
run's.

``force`` answers "not complete" before any record is read.

Unlike ``job_is_complete``, a record without ``params_sha256`` always fails, because
``item_fingerprint`` has always written one.

**Args:**

- `output_dir`: The shared directory holding the item's file.
- `item`: The output's file name, the key in ``items``.
- `items`: The stage's per-item record (`load_manifest_items`); ``None`` or not a mapping means nothing is recorded.
- `inputs`: The job's input files, fingerprinted by name, size and mtime (`fingerprint_inputs`); ``None`` is no inputs.
- `params`: The settings the output depends on (`fingerprint_params`); ``None`` or empty fingerprints as ``""``. The recorded hash must equal it exactly.
- `force`: Answer "not complete" without reading the record.

### `_helpers.job_is_complete`

```python
def job_is_complete(
    output_dir: Path,
    *,
    inputs: Iterable[Path] | None = None,
    params: Mapping[str, Any] | None = None,
    suffixes: tuple[str, ...] | None = None,
    check_inputs: bool = False,
    deep: bool = False,
    owns_dir: bool = True,
    name: str = JOB_MANIFEST_NAME,
    force: bool = False,
    require_params: bool = False,
) -> ResumeDecision
```

Whether this job may be skipped. Outputs on disk alone are never enough.

``check_inputs`` also compares the input files, so a job whose inputs changed runs
again.

``owns_dir=False`` is for a directory shared with other outputs, or with a second
stage. The file count means nothing there, so every recorded output must be present
instead.

``name`` selects the record when a directory holds more than one
(:func:`job_manifest_path`).

``require_params`` (with ``params``) refuses a record without ``params_sha256``,
which cannot say what it was computed with.

``force`` is the caller's ``--force`` or test mode. It answers "not complete" before
any record is read, and every run path passes it.

Always returns a *reason*. Pass the decision to `log_resume_decision`, which logs it
either way.

**Args:**

- `output_dir`: The job's output directory, where its record lives.
- `inputs`: The job's current input files, compared by name, size and mtime (`fingerprint_inputs`) only with ``check_inputs``. ``None`` is no inputs.
- `params`: The settings the output depends on (`fingerprint_params`). ``None`` or empty skips the check. A record without a fingerprint passes unless ``require_params`` is set.
- `suffixes`: Lower-case file-name endings that count as outputs in the whole-directory count (e.g. ``(".tif")``); ``None`` counts every file except the records and writer temps.
- `check_inputs`: Also compare the recorded input fingerprint with ``inputs`` (an empty recorded one passes).
- `deep`: Also require every recorded output file to be present when the job owns the directory (always required with ``owns_dir=False``).
- `owns_dir`: ``True`` when the job owns the whole directory (the file count must match); ``False`` for a named subset (every recorded output must be present instead).
- `name`: The record's file name; default ``_job.json``, another name for a second writer in the same directory.
- `force`: The caller's ``--force`` or test mode: answer "not complete" without reading the record.
- `require_params`: With ``params`` given, a record holding no parameter fingerprint is not complete, instead of being accepted as legacy.

### `_helpers.job_manifest_path`

```python
def job_manifest_path(output_dir: Path, name: str = JOB_MANIFEST_NAME) -> Path
```

Where a stage's record for this directory lives.

``name`` exists for the case a directory has **two** owners. ``accessory_masks``
writes its binary/shadow masks IN PLACE beside `segmentation`'s masks, so the
`_job.json` already there is segmentation's — a second record under the same
name would overwrite it and un-resume an hour of GPU work. A differently-named
record co-locates just as well and cannot collide.

**Args:**

- `output_dir`: The job's output directory, where its record lives.
- `name`: The record's file name; default ``_job.json``, another name for a second writer in the same directory.

### `_helpers.load_manifest_items`

```python
def load_manifest_items(path: Path) -> dict[str, Any]
```

`items` of a movie resume manifest, or `{}` when absent/unreadable (= re-render).

**Args:**

- `path`: The manifest file (e.g. ``_movies_manifest.json``); an ``items`` that is not a dict also gives ``{}``.

### `_helpers.log_resume_decision`

```python
def log_resume_decision(job: str, decision: ResumeDecision) -> None
```

Say why, either way. Silence is what made the original bug invisible.

**Args:**

- `job`: The job's label, as the log line names it.
- `decision`: The `job_is_complete` / `item_is_complete` answer; its ``reason`` is logged at INFO as "Skipping" or "Running".

### `_helpers.manifest_contradicts_disk`

```python
def manifest_contradicts_disk(
    output_dir: Path,
    *,
    inputs: Iterable[Path] | None = None,
    params: Mapping[str, Any] | None = None,
    suffixes: tuple[str, ...] | None = None,
    check_inputs: bool = False,
    owns_dir: bool = True,
    name: str = JOB_MANIFEST_NAME,
    require_params: bool = False,
    require_manifest: bool = False,
) -> str | None
```

Why this job's record disagrees with what is on disk, else None.

For verification, as :func:`job_is_complete` is for resuming. Asking only whether a
file exists is not enough: an earlier run's files would pass a run that wrote none.

A contradiction is a recorded output that is gone, a file count that changed, or
stage parameters that changed since.

An absent record is not a contradiction and returns ``None``, because experiments
processed before a stage kept records have none. Two options make it stricter, for
stages whose old outputs cannot say what they were computed with:

* ``require_manifest``: an absent record is a contradiction;
* ``require_params``: so is a record without a parameter fingerprint.

**Args:**

- `output_dir`: The job's output directory, where its record lives.
- `inputs`: The job's current input files, compared by name, size and mtime (`fingerprint_inputs`) only with ``check_inputs``. ``None`` is no inputs.
- `params`: The settings the output depends on (`fingerprint_params`). ``None`` or empty skips the check. A record without a fingerprint passes unless ``require_params`` is set.
- `suffixes`: Lower-case file-name endings that count as outputs in the whole-directory count (e.g. ``(".tif")``); ``None`` counts every file except the records and writer temps.
- `check_inputs`: Also compare the recorded input fingerprint with ``inputs`` (an empty recorded one passes).
- `owns_dir`: ``True`` when the job owns the directory, so the file count must match. ``False`` skips the count. Recorded outputs must be present either way.
- `name`: The record's file name; default ``_job.json``, another name for a second writer in the same directory.
- `require_params`: With ``params`` given, a record holding no parameter fingerprint is not complete, instead of being accepted as legacy.
- `require_manifest`: Treat an absent record as a contradiction instead of returning ``None``.

### `_helpers.read_job_manifest`

```python
def read_job_manifest(
    output_dir: Path,
    name: str = JOB_MANIFEST_NAME,
) -> dict[str, Any] | None
```

The record a stage wrote for this directory, or None if there is none.

``job_is_complete`` answers "may this be skipped?" and is the door for that
question. This one is for the narrower case of a stage that must know WHICH
CONTRACT an existing record was written under before it can ask: when a
stage widens what its ``params`` cover, every record already on disk hashed
the narrower set, so comparing the new hash against it would report every
previously-correct output as "stage parameters changed". A record that says
what it covers can be read as legacy instead — the same discipline as an
absent fingerprint being optional rather than a contradiction.

Returns the parsed object only when it is a dict; an unreadable or malformed
record reads as absent, because a caller asking this question is deciding how
much to trust it, never whether the work is done.

**Args:**

- `output_dir`: The job's output directory, where its record lives.
- `name`: The record's file name; default ``_job.json``, another name for a second writer in the same directory.

### `_helpers.write_job_manifest`

```python
def write_job_manifest(
    output_dir: Path,
    *,
    stage: str,
    job: str,
    outputs: Iterable[Path] | None = None,
    inputs: Iterable[Path] | None = None,
    params: Mapping[str, Any] | None = None,
    extra: Mapping[str, Any] | None = None,
    name: str = JOB_MANIFEST_NAME,
    stamp_code: bool = False,
) -> Path
```

Record a completed job **beside its outputs**. Call this LAST.

Written atomically via temp + ``os.replace``, so a job killed part-way leaves
either no manifest or a complete one — never a partial record claiming work
that did not finish.

**Args:**

- `output_dir`: The directory the job wrote (created if absent); the record goes inside it.
- `stage`: The stage's name, stored in the record.
- `job`: The job's label (e.g. a position and channel), stored in the record.
- `outputs`: The files the job wrote; only their names are stored, sorted, with their count.
- `inputs`: The job's input files, fingerprinted by name, size and mtime (`fingerprint_inputs`); ``None`` is no inputs.
- `params`: The settings the job's output depends on (`fingerprint_params`); ``None`` or empty records no parameter fingerprint.
- `extra`: More keys merged into the record last (they can overwrite the standard ones).
- `name`: The record's file name; default ``_job.json``, another name for a second writer in the same directory.
- `stamp_code`: Also record the code that wrote the outputs (`friendchip.stages.reports.code_stamp`), for a stage that keeps splits. Provenance only, never compared.
