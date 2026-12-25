# Developer reference: `_helpers.split_resume`

*Generated from the source (v1.6.0, commit `v1.6.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

What the stages that resume split by split share ([INV-21]).

``growth_time_analysis``, ``growth_depth_analysis``, ``single_cell_analysis``,
``interaction_model``, ``lineage_selection`` and ``growth_significance`` keep a split
whose ``_job.json`` says it would come out the same, and redo the others. Here: the record parameters a split's positions,
levels, names, colours and gate RESOLVE to, the decision on one record, the count
``friendchip plan`` shows, and the warnings a record repeats for a kept split.
Each stage keeps its own input files, its other settings and its
``_OUTPUT_DEFINITION``.

The resolved values, never the files they come from: the sample sheet, the config
and ``growth_data.csv`` describe every split, and a change to another split's must
not redo this one. A key or a value that changes here makes every record of the
stages that use it stale, so a test holds them as they are.

### `_helpers.channel_styles`

```python
def channel_styles(
    palette: Mapping[str, str],
    groups: Iterable[str],
) -> dict[str, list[str]]
```

``{group: [colour, name]}``, as the figures draw each channel or cell type.

**Args:**

- `palette`: The experiment's colours (`channel_color_map`).
- `groups`: The channels and (channel, cell type) groups drawn.

### `_helpers.kept_warnings`

```python
@contextmanager
def kept_warnings(log: logging.Logger) -> Generator[list[str]]
```

Collect the text of every warning ``log`` gives on this thread, for the
record of the split being analysed: a later run that keeps it repeats them.

**Args:**

- `log`: The stage's logger.

### `_helpers.shown_names`

```python
def shown_names(gate: ReplicateGate, numbers: Iterable[int]) -> dict[str, str]
```

``{PosNN: the name a figure shows}`` for the positions that have one of
their own (a chamber's).

**Args:**

- `gate`: The stage's gate, which carries the shown names.
- `numbers`: The positions a figure may name.

### `_helpers.split_rate_tables`

```python
def split_rate_tables(
    entries: Iterable[tuple[int, Path]],
    channels: Iterable[str],
    split_token: str,
) -> dict[tuple[int, str], SplitLineage]
```

One split's fitted lineage tables, by (position number, channel); a pair
without one is absent.

**Args:**

- `entries`: ``(number, Tracking/PosNN)`` of the positions analysed.
- `channels`: The channels analysed.
- `split_token`: The split, or ``ROOT_SPLIT_TOKEN`` for an unsplit run.

### `_helpers.split_record_decision`

```python
def split_record_decision(
    output_dir: Path,
    inputs: Sequence[Path],
    params: Mapping[str, Any],
    *,
    force: bool = False,
    unmade_key: str | None = None,
    unmade_phrase: str = 'not written last time',
) -> ResumeDecision
```

Is the record in one split's directory the one a run would write now?

Settings that cannot be hashed are never a match: their empty fingerprint
compares with nothing, so every later change would pass unseen.

**Args:**

- `output_dir`: The split's output directory.
- `inputs`: The files the split reads.
- `params`: Everything else its outputs depend on, resolved.
- `force`: ``--force`` and test runs: never a match.
- `unmade_key`: The record key that lists the outputs that raised. With any listed, the split is redone although its inputs match. ``None`` skips this check.
- `unmade_phrase`: How the reason words that.

### `_helpers.split_view_params`

```python
def split_view_params(
    config: Mapping[str, Any],
    *,
    entries: Sequence[tuple[int, Path]],
    channels: Sequence[str],
    handles: Mapping[tuple[int, str], SplitLineage],
    sparse: SparseChannelPairs,
    gate: ReplicateGate,
    axis: GroupAxis | None,
    levels: Mapping[int, Any],
    identity: Mapping[str, Any] | None,
    palette: Mapping[str, str],
    more_groups: Iterable[str] = (),
    more_named: Iterable[int] = (),
) -> dict[str, Any]
```

What one split's positions, tables, levels, names, colours, chambers and
gate resolve to: the part of its record a stage that reads the lineage tables
per level shares with its siblings.

**Args:**

- `config`: The experiment config, for the chamber's depth and rectangles.
- `entries`: ``(number, Tracking/PosNN)`` of the positions analysed.
- `channels`: The channels analysed.
- `handles`: The tables the split reads (`split_rate_tables`).
- `sparse`: The gate's verdict on the split (`sparse_channel_pairs`).
- `gate`: The gate it was judged with.
- `axis`: The bound grouping axis, or ``None``.
- `levels`: ``{position number: level}``.
- `identity`: The experiment's cell identity (`member_cell_identity`).
- `palette`: The experiment's colours (`channel_color_map`).
- `more_groups`: Other channels the stage draws (its reporters).
- `more_named`: Other positions its figures name (reporter exclusions).

### `_helpers.splits_preview`

```python
def splits_preview(
    stage: str,
    decisions: Sequence[tuple[str, ResumeDecision]],
    *,
    unknown: int = 0,
) -> ResumePreview
```

The count ``friendchip plan`` shows for a stage that resumes by split.

**Args:**

- `stage`: The stage.
- `decisions`: ``(name, decision)`` of each split: the name a reason gives it (`split_log_phrase`) and the stage's own resume decision on it.
- `unknown`: Splits with nothing on disk to decide from yet.
