# Developer reference: `_helpers.factors`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Experiment factors — the generic per-position treatment axes.

Phase F1 of the experiment-factors plan. Every growth analysis groups
positions by one per-position quantity, and that quantity used to be hardwired
to be *numeric* and *named* ``Cm``::

    mapping[str(int(row.Pos))] = float(row.Cm)     # non-numeric → silently dropped

That collapses any experiment whose variable is not a dose of the drug into
a single degenerate group, without saying so. This module replaces the four
near-duplicate loaders with one resolver over a generic factor model:

    a position carries an arbitrary set of named FACTORS; an analysis asks for a
    ROLE (``group_by`` / ``dose``) and config binds a factor to
    it.

``Cm`` stops being special — it is one numeric factor that happens to be bound
to ``dose`` in most experiments.

**Resolving factors reads files and writes none**: the module's two writers,
`write_profile` and `write_cell_identity`, are called by a stage.

Inputs, in precedence order
---------------------------
``Metadata.txt``          the sample sheet; ``;`` or ``,`` delimited
``samples.csv``           accepted alias, same format, read only when
                          ``Metadata.txt`` is absent

There is no fallback to ``cm_concentrations.csv`` (decision 2026-08-01): it is
an output of this pipeline, so an experiment with no sample sheet gets a
warning, never factors read from that file.

``Metadata.txt`` carries **two schemas**, told apart by their header row
(``_looks_legacy``): the legacy one (``Position;Sample;Treatment;Carbon``, with
``Cm``/``Condition`` parsed out of ``Treatment``) and the current one
(``Position;Species;Culture;Medium;Carbon;Antibiotic;Antibiotic_uM;Replicate``,
every column a factor under its own name). They need separate readers, not just
separate names: a legacy ``Treatment`` reads ``"Prot + Aux | Cm 0 μM"``, which
the current parser would split on ``" + "`` into two bogus per-channel values.

plus ``strains.csv`` (strain properties, joined by opaque label) and the config's
``positions.mark_and_find_groups_detected`` (→ the ``Group`` factor).

Sheet conventions
-----------------
* one row per position, always — a ``(position, channel)`` fact is packed into a
  single row and expanded in memory, never onto extra rows
* packed values separate on ``" + "`` (space-plus-space), NOT bare ``+``:
  ``ICH-M9+2XGlu+2XTE+2XVit`` and ``StrainA+StrainB`` are real values here
* the chamber's shared environment (``SHARED_ENVIRONMENT_COLUMNS``: medium, carbon,
  drug and its dose, replicate, …) is never packed — ``" + "`` there is part of
  the name (``ICH [Difco]-M9 + 0.01XTE + 0.01XVit``)
* ``<Quantity>`` / ``<Quantity>_<unit>`` name a quantity and its magnitude;
  a bare-unit header takes its quantity from the preceding column

### `_helpers.ANY_CHANNEL`

```python
ANY_CHANNEL = '*'
```

Channel wildcard in an :class:`ExcludedPairs` set: a declared exclusion is the WHOLE position, both strains, whatever a table calls its channels.

### `_helpers.AXIS_FACTOR_COLUMN`

```python
AXIS_FACTOR_COLUMN = 'axis_factor'
```

Column naming the factor each row's level came from — ``Antibiotic_uM``, ``Medium``, ``Cm``. Written by ``growth_aggregate`` beside the level itself, because the level column's NAME is not invertible: ``medium`` could equally be a data column. Absent from any aggregate written before 2026-08-18; readers fall back to the legacy Cm spelling, which is what those all are.

### `_helpers.CELL_IDENTITY_RECORD`

```python
CELL_IDENTITY_RECORD = 'cell_identity.json'
```

The identity record: what the sample sheet says each (position, channel) IS — strain, Culture word, folded role, and the colour/label the pipeline draws it with — written once beside `factors.json` so readers that cannot import FriendChip (the notebooks, the warehouse) read the door's answer instead of re-parsing the sheet.

### `_helpers.CELL_TYPE_COLOUR_COLUMN`

```python
CELL_TYPE_COLOUR_COLUMN = 'cell_type_colour'
```

Its colour, carried through the replicate collapse (which drops the channel).

### `_helpers.CELL_TYPE_COLUMN`

```python
CELL_TYPE_COLUMN = 'cell_type'
```

The column a STUDY's level statistics group by: the cell type.

### `_helpers.COUPLED_NOTE_PREFIX`

```python
COUPLED_NOTE_PREFIX = 'coupled gate '
```

How each gate's entry in ``details["sparse_gate_notes"]`` starts, so a reader printing one split's notes can tell which gate could not run.

### `_helpers.DECLARED_FLAG_COLUMN`

```python
DECLARED_FLAG_COLUMN = 'declared_excluded'
```

The two ``growth_data.csv`` columns ``growth_analysis`` stamps on every row from ``growth_analysis.excluded_positions``: the row's position was declared out of every level statistic by the user, and why. A study aggregate re-stamps them from each member's CURRENT config.

### `_helpers.DECLARED_REASON_COLUMN`

```python
DECLARED_REASON_COLUMN = 'declared_exclusion_reason'
```

### `_helpers.DOSE_FACTOR_COLUMN`

```python
DOSE_FACTOR_COLUMN = 'dose_factor'
```

### `_helpers.DOSE_LEVEL_COLUMN`

```python
DOSE_LEVEL_COLUMN = 'dose'
```

Each row's level of the factor its experiment binds to the ``dose`` role, and that factor's NAME: written by ``growth_aggregate`` beside ``level`` / ``axis_factor``, which carry the ``group_by`` role. A study's dose-response fit reads these, never the grouping level: the two roles may bind different factors (``group_by: Medium``, ``dose: Antibiotic_uM``). Both blank on a member that binds no dose. Absent from an aggregate written before 2026-11-22.

### `_helpers.DOSE_SPLIT_COLUMN`

```python
DOSE_SPLIT_COLUMN = 'dose_split'
```

The ``growth_data.csv`` / aggregate column a STUDY row carries when its own experiment declared the row's split a dose split (``analysis.factors.dose_splits``); ``growth_aggregate`` re-stamps it from each member's CURRENT config, as it does the declared exclusions.

### `_helpers.DeclaredExclusionError`

```python
class DeclaredExclusionError(ConfigRefusedError)
```

``growth_analysis.excluded_positions`` cannot be read as written. Raised,
never defaulted: a declaration the code half-understands is the silent
partial metadata the repo refuses (fail fast).

### `_helpers.DqGateVerdict`

```python
class DqGateVerdict(NamedTuple)
```

Fields:

```python
kept: Any
dropped: list[str]
applied: bool
```

What :func:`drop_untrustworthy_acquisitions` decided: ``kept`` is the rows
that may enter a study statistic; ``dropped`` names each acquisition
(``date`` or ``date/microscope``) whose data_quality verdict is False;
``applied`` is False when the frame has no such column (an aggregate built
before the verdict was stamped).

### `_helpers.ExcludedPairs`

```python
class ExcludedPairs(frozenset)
```

Fields:

```python
coupled: frozenset = frozenset()
```

:func:`sparse_channel_pairs`' ``(position, channel)`` set. A declared
position is held as ``(position, ANY_CHANNEL)`` — the whole chamber — and
``in`` matches it for every channel, so each ``(pos, ch) in pairs`` test and
:func:`sparse_row_mask` honour it without knowing it exists.

``coupled`` rides on the same object (set by :func:`sparse_channel_pairs`): the
subset of pairs left out ONLY because the partner is below the gate, so a stage threading one ``pairs`` argument through many
functions can still flag ``coupled_excluded`` apart from ``sparse_excluded``
(:func:`coupled_pairs_of`). A set built from this one (a union) has none.

### `_helpers.Factor`

```python
@dataclass(frozen=True)
class Factor
    # constructor: __init__(
    name: str,
    values: dict[int, Any],
    numeric: bool = False,
    unit: str | None = None,
    per_channel: dict[tuple[int, str], Any] = dict(),
    source: str = 'sheet',
) -> None
```

Fields:

```python
name: str
values: dict[int, Any]
numeric: bool = False
unit: str | None = None
per_channel: dict[tuple[int, str], Any] = field(default_factory=dict)
source: str = 'sheet'
```

One named experimental axis.

``values`` is keyed by position number. ``per_channel`` is populated only
when the sheet packed a per-channel fact into one row; it is keyed by
``(position, channel)`` and takes precedence for a channel-aware consumer.

#### `_helpers.Factor.levels`

```python
@property
levels: list[Any]
```

Distinct values, ascending for numeric and alphabetical otherwise.

#### `_helpers.Factor.varies`

```python
@property
varies: bool
```

*No docstring.*

#### `_helpers.Factor.quantity`

```python
@property
quantity: str
```

The name without its unit suffix — ``Antibiotic_uM`` → ``Antibiotic``.

Axis labels and filename slugs come from the quantity, never the unit
(§3.4): labelling off the unit would give ``growth_rates_vs_um.png``.

#### `_helpers.Factor.slug`

```python
@property
slug: str
```

Filename token. ``Cm`` → ``cm`` keeps existing filenames identical.

#### `_helpers.Factor.label`

```python
@property
label: str
```

*No docstring.*

#### `_helpers.Factor.get`

```python
def get(position: int, channel: str | None = None) -> Any
```

*No docstring.*

#### `_helpers.Factor.profile`

```python
def profile() -> dict[str, Any]
```

*No docstring.*

### `_helpers.FactorTable`

```python
@dataclass(frozen=True)
class FactorTable
    # constructor: __init__(
    factors: dict[str, Factor] = dict(),
    roles: dict[str, str | None] = dict(),
    positions: list[int] = list(),
    source: str = '',
    warnings: list[str] = list(),
    unresolved: dict[str, str] = dict(),
) -> None
```

Fields:

```python
factors: dict[str, Factor] = field(default_factory=dict)
roles: dict[str, str | None] = field(default_factory=dict)
positions: list[int] = field(default_factory=list)
source: str = ''
warnings: list[str] = field(default_factory=list)
unresolved: dict[str, str] = field(default_factory=dict)  # ``{role: reason}`` for a role that could not be resolved and was NOT deliberately pooled. Empty is the normal case, including for a genuinely ungrouped experiment. Gate on this, never on a warning's text.
```

Every factor an experiment carries, plus the role bindings.

#### `_helpers.FactorTable.get`

```python
def get(name: str) -> Factor | None
```

Case-insensitive lookup — sheets vary on capitalisation.

#### `_helpers.FactorTable.role`

```python
def role(role: str) -> Factor | None
```

The factor bound to a role, or None when the role is unbound.

#### `_helpers.FactorTable.varying`

```python
def varying() -> list[Factor]
```

*No docstring.*

#### `_helpers.FactorTable.profile`

```python
def profile() -> dict[str, Any]
```

*No docstring.*

### `_helpers.GroupAxis`

```python
@dataclass(frozen=True)
class GroupAxis
    # constructor: __init__(
    name: str = 'Cm',
    values: dict[int, Any] = dict(),
    numeric: bool = True,
    unit: str | None = None,
    slug: str = 'cm',
    label: str = 'Cm',
) -> None
```

Fields:

```python
name: str = 'Cm'
values: dict[int, Any] = field(default_factory=dict)
numeric: bool = True
unit: str | None = None
slug: str = 'cm'
label: str = 'Cm'
```

The factor an analysis groups across, resolved once for every consumer.

Replaces the four near-duplicate loaders that each read
``cm_concentrations.csv`` and did ``float(row.Cm)`` — silently dropping any
value that was not a number, which is how a categorical experiment came to
collapse into one group without saying so.

#### `_helpers.GroupAxis.get`

```python
def get(position: int | None) -> Any
```

*No docstring.*

### `_helpers.GroupingUnavailable`

```python
class GroupingUnavailable(ValueError)
    # constructor: __init__(reason: str, message: str) -> None
```

The grouping axis cannot be resolved; ``reason`` says which way.

``"no_sheet"``: no sample sheet at all. ``"unresolved"``: a sheet is there
and `auto` could not pick a factor (ambiguous) — the message carries the
candidates. A caller that keeps a legacy fallback for the first (the
derived `cm_concentrations.csv` a pre-F2 experiment still has) gates on the
field, not on the text.

### `_helpers.IDENTITY_COLUMNS`

```python
IDENTITY_COLUMNS: tuple[str, ...] = ...
```

The per-row identity columns a cross-experiment table carries, read from each member's `CELL_IDENTITY_RECORD`: what the cells on that (position, channel) ARE, so a reader labels, colours and groups by the cell, never by the channel name. ``""`` where the member's sheet does not bind it.

### `_helpers.LEGACY_LEVEL_COLUMNS`

```python
LEGACY_LEVEL_COLUMNS = ('cm_concentration', 'chloramphenicol_concentration')
```

Names the grouping level has been written under on disk. ``cm_concentration`` is what every pre-factor-model experiment carries; ``chloramphenicol_concentration`` is the cross-experiment aggregate's spelling.

### `_helpers.LEVEL_COLUMN`

```python
LEVEL_COLUMN = 'level'
```

The factor-neutral name a runner uses for the grouping level in its OWN in-memory frames. It used to be ``cm_concentration`` everywhere, which is how a column holding medium names came to be called a drug concentration — the name asserted a fact about the data that the factor model had already made untrue. Internal frames say ``level``; only the emitted artifact carries the factor's real name (see :func:`axis_column`).

### `_helpers.LevelCoverage`

```python
@dataclass(frozen=True)
class LevelCoverage
    # constructor: __init__(status: str, missing: tuple[str, ...] = ()) -> None
```

Fields:

```python
status: str
missing: tuple[str, ...] = ()
```

How completely the sample sheet names a level for these positions.

``status``: ``"ungrouped"`` (no position has a level; run pooled silently), ``"grouped"`` (every position has one), or ``"partial"`` (a data
error; ``missing`` names the uncovered positions, sorted, and is empty otherwise).
A verdict, not a raise: each caller keeps its own error convention.

### `_helpers.MIN_CELLS_PER_FRAME`

```python
MIN_CELLS_PER_FRAME = 20.0
```

Default for ``growth_analysis.min_cells_per_frame`` (mirrors ``config/store.py``): a position x channel whose median cells per frame is below this is not a replicate of the condition. 20 sits in the empty gap measured on one experiment: the one near-monoculture chamber held 2 cells per frame, every real one 114-700.

### `_helpers.PACK_SEP`

```python
PACK_SEP = ' + '
```

Packed multi-channel values separate on this, and only this. A bare "+" is a legitimate character inside medium and strain-pair names in this project.

### `_helpers.POOLED`

```python
POOLED = 'none'
```

### `_helpers.POOLED_AXIS`

```python
POOLED_AXIS = ...
```

The axis a pooled run is grouped by: one factor, one level. Named so that a figure's x-axis and a table's level column say what happened ("all"), and `axis_slug` is not `cm` — a pooled monoculture must not write `…_vs_cm.png`.

### `_helpers.POOLED_LEVEL`

```python
POOLED_LEVEL = 'all'
```

The one level every position carries when the grouping axis is POOLED.

### `_helpers.PartialLevelCoverage`

```python
class PartialLevelCoverage(ValueError)
    # constructor: __init__(
    missing: Iterable[Any],
    axis: GroupAxis | None = None,
    *,
    extra: str = '',
) -> None
```

The sample sheet names a level for SOME analysed positions but not all.

For a runner that decides coverage inside a loader and turns it into a named
``rc=1`` at the stage: raise this, catch it by type, return its message. A
``ValueError`` subclass, so a caller that already handles a loader's
``ValueError`` keeps doing so, while a stage can tell this data error from any
other ``ValueError`` without matching on text. An exception, not a
``None`` return, where ``None`` already means "no level dimension at all":
collapsing the two let a partly covered sheet be analysed as one pooled group
at rc=0. The message is `coverage_message`'s, the one wording.

**Args:**

- `missing`: The uncovered positions, as a ``partial`` `level_coverage` verdict names them.
- `axis`: The bound grouping axis, whose name the message uses; ``None`` says "level".
- `extra`: Text appended to the message; ``""`` adds nothing.

### `_helpers.REPORTER_FLAG_COLUMN`

```python
REPORTER_FLAG_COLUMN = 'reporter_excluded'
```

The column a per-position reporter table (the depth x time map, its edge and steady-state tables) carries: the row's position is declared out of every pooled REPORTER statistic (``acquisition.reporter_excluded_positions``); its growth rows are untouched.

### `_helpers.ROLE_NONE_MEANS`

```python
ROLE_NONE_MEANS = ...
```

What setting a role to `POOLED` does, per role, worded for a user: on `group_by` it pools every level into one group, on `dose` it pools nothing and only switches the dose-response views off. The resolver's warnings and the reanalyse pre-flight both read this, so the two cannot drift.

### `_helpers.ReplicateGate`

```python
class ReplicateGate(NamedTuple)
```

Fields:

```python
min_cells: float
excluded: Mapping[int, str] | None = None
roles: Mapping[int, Mapping[str, str]] | None = None
dose_splits: tuple[str, ...] | None = None
labels: Mapping[int, str] | None = None  # ``{chamber number: shown name}`` (`chamber_labels`): how a figure caption names a chamber the gate or its verdict left out.
```

Which position x channel rows may enter a LEVEL statistic: the sparse
threshold, the user's declared exclusions AND the coupling of a
prototroph + auxotroph pair, carried together so no consumer can apply one
and not the others. Build it with
:func:`replicate_gate` (one experiment) or :func:`study_replicate_gate`; no
other module constructs one (``ACoupledPairLeavesTogetherTests``).

``excluded`` is ``{position number: reason}``; ``None`` means the rows carry
their own declaration (``DECLARED_FLAG_COLUMN`` / ``DECLARED_REASON_COLUMN``,
stamped per member by ``growth_aggregate``), the study case.

``roles`` is ``{position: {channel: role}}`` from the sample sheet and
``dose_splits`` the declared dose split tokens (:func:`dose_splits`). For an
experiment both are resolved here and EMPTY means unknown (no coupling).
``None`` is the study case again: the rows carry ``identity_role`` and
``DOSE_SPLIT_COLUMN``.

### `_helpers.ReporterExclusionError`

```python
class ReporterExclusionError(DeclaredExclusionError)
```

``acquisition.reporter_excluded_positions`` cannot be read as written.
A :class:`DeclaredExclusionError`, so a stage that already refuses an
unreadable declaration refuses this one too.

### `_helpers.SAMPLE_SHEET_NAMES`

```python
SAMPLE_SHEET_NAMES = ('Metadata.txt', 'samples.csv')
```

### `_helpers.SENSITIVITY_MIN_CELLS`

```python
SENSITIVITY_MIN_CELLS = 40.0
```

The second threshold the baseline-relative outputs are also read at, beside ``min_cells_per_frame`` (user 2026-11-05: "keep 20 and report the gain at 40 beside it"). Runner-internal on purpose, with NO config key: it is a sensitivity row, not a setting. A user-chosen gate stricter than this keeps its own threshold (:func:`sensitivity_gate`). No chamber leaves any estimate, fit or figure statistic because of it; the rows it makes are tagged ``min_cells_gate``.

### `_helpers.SPARSE_CHANNEL_COLUMN`

```python
SPARSE_CHANNEL_COLUMN = 'cells_per_frame_median'
```

Column ``growth_analysis`` writes on every ``growth_data.csv`` row: the median number of tracked cells per frame in that position × channel × split.

### `_helpers.SPARSE_NOTE_PREFIX`

```python
SPARSE_NOTE_PREFIX = 'sparse-channel gate: '
```

### `_helpers.SparseChannelPairs`

```python
class SparseChannelPairs(NamedTuple)
```

Fields:

```python
pairs: frozenset[tuple[int, str]]
verdict: SparseChannelVerdict
coupled_pairs: frozenset[tuple[int, str]] = frozenset()  # The subset of ``pairs`` that is there ONLY because the partner is below the gate; explicit ``(position, channel)``, never ``ANY_CHANNEL``.
```

:func:`sparse_channel_pairs`' answer for one split: ``pairs`` are the
``(position number, channel)`` that may not enter a level statistic — the
sparse ones, the ones whose partner is (``coupled_pairs``, a subset: both
channels of a coupled position are explicit pairs) and every declared
position (as ``(pos, ANY_CHANNEL)``, an :class:`ExcludedPairs`) — and
``verdict`` is :func:`drop_sparse_channels`' own (``dropped`` names the
sparse, ``coupled`` the coupled, ``declared`` the declared;
``applied=False`` + ``reason`` when the count could not run).

### `_helpers.SparseChannelVerdict`

```python
class SparseChannelVerdict(NamedTuple)
```

Fields:

```python
kept: Any
dropped: list[str]
reason: str
applied: bool
declared: tuple[str, ...] = ()
coupled: tuple[str, ...] = ()
coupling: str = ''
coupled_rows: Any = None
partner_unjudged_rows: Any = None
left_out: tuple[tuple[str, str, str], ...] = ()  # ``((label, kind, split token), ...)`` per chamber (one entry per ``<acquisition/>PosNN`` and split, never per channel): ``kind`` is ``"sparse"`` (a channel of it is below the gate) or ``"coupled"`` (a channel left only because its partner is). What a per-level figure's caption names (:func:`left_out_items`); the declared positions are not here, they have ``declared``.
```

What :func:`drop_sparse_channels` decided. ``kept`` is the row set that may
enter a level statistic; ``dropped`` names the SPARSE rows it removed (an
automatic count), ``declared`` the positions the user declared out, each
with its reason, and ``coupled`` the rows removed ONLY because
their prototroph / auxotroph partner is below the gate — kept
apart because they are different facts; ``applied`` is False when the sparse
count could not run at all (a declaration applies regardless).

``coupling`` says what became of the pairing: ``""`` (no pair was bound, or
nothing to say), ``"applied"`` (a pair in a dose split was judged), or
``"not applied: <why>"`` — a pair is bound but no dose split is known, so
the partner is judged by nothing. Never silent. ``coupled_rows`` is the
index of the coupled rows in the frame the gate read; ``partner_unjudged_rows``
the index of the rows the coupled gate could not judge - inside a dose split, a
bound pair whose partner has no count (NaN) or no row, and no other member is
measurably below the gate. They are KEPT (no count is not an empty chamber) and
a flag over them is NULL, never FALSE, as the sparse flag is NULL on a missing
count.

### `_helpers._read_experiment_type_from_metadata`

```python
def _read_experiment_type_from_metadata(
    source_dir: Path,
    config: Mapping[str, Any] | None = None,
) -> str | None
```

Back-compatible name for `experiment_colour_preset` (same contract).

``config`` is optional but should be passed: without it `load_factors` has no
channel list, so a PACKED column ("StrainA-GFP + StrainB-mCherry") cannot be split
per channel and no role binding is visible. Every caller then logged one
`N packed values but 0 channel(s)` per position and a flat `role 'group_by'
unbound — analyses will run pooled` — on an experiment whose `factors.json`
records the axis bound with NO warnings. 31 such lines opened every
`reanalyse` on one experiment, which is both noise that buries a real warning
and, read literally, a false statement about what the run is about to do.

### `_helpers.applicable_channel_jobs`

```python
def applicable_channel_jobs(
    tiff_root: Path,
    positions: list[str],
    channels: list[str],
    multi_strain: set[int] | None = None,
    declared: dict[int, tuple[str, ...]] | None = None,
    config: Mapping[str, Any] | None = None,
) -> tuple[list[tuple[str, str]], list[str], list[str]]
```

Split positions × channels into jobs, not-acquired skips, and real losses.

Returns ``(jobs, not_acquired, missing_but_declared)``. The third list is the
honest half of the guard: a position the metadata declares multi-strain but
whose images are absent is a **dropped acquisition**, and must fail rather
than be waved through as a monoculture.

``declared`` is the other half, and it is checked FIRST: a channel the sheet says
holds no strain here is not applicable however many images it has.

**Args:**

- `tiff_root`: The experiment's Tiff tree root, read by `position_has_channel`.
- `positions`: The position directory names to consider (``Pos03``).
- `channels`: The channel names to consider at each position.
- `multi_strain`: Position numbers the sheet declares two-strain (`declared_multi_strain`), where a channel with no images is a loss; ``None`` counts every such channel as not acquired.
- `declared`: The sheet's per-position channel declaration (`sheet_channel_declaration`); ``None`` skips that check.
- `config`: The experiment config, so a chamber's TIFFs are looked for under its source image (`source_position`); `None` reads each position's own.

### `_helpers.auxotroph_channel`

```python
def auxotroph_channel(expt_config: str | None) -> str | None
```

The partner channel of `prototroph_channel` — the auxotroph's — or None.

**Args:**

- `expt_config`: A colour/label preset name (``ProtAux``, ``AuxProt``, ...), as `resolve_expt_config` gives it; ``None`` or any other name gives None.

### `_helpers.axis_column`

```python
def axis_column(axis: GroupAxis | None) -> str
```

Column name for the grouping level in an emitted table.

Same discipline as :func:`axis_slug`: ``cm_concentration`` when the axis IS
Cm or nothing is bound, so every existing experiment's tables and
``growth_database``'s normaliser are unchanged; the factor's own slug
otherwise.

F4 moved FILENAMES onto the factor slug but left the emitted COLUMN
hardcoded, so a Medium-grouped run wrote a column called
``cm_concentration`` whose values were medium names — measured on one
experiment, 16 CSVs across four analyses, e.g.
``cm_concentration = "ICH [Difco]-M9 + 0.5XTE + 0.5XVit"``. Worse than
confusing: ``growth_database._normalise`` coerces ``cm_concentration`` into a
column named ``cm``, filing a medium as a drug dose.

**Args:**

- `axis`: The grouping axis, or ``None`` (unbound, giving ``cm_concentration``).

### `_helpers.axis_from_factor_name`

```python
def axis_from_factor_name(name: str | None, *, numeric: bool = True) -> GroupAxis
```

Rebuild the grouping axis from a factor NAME alone.

:func:`group_axis` reads one experiment directory. A CROSS-EXPERIMENT reader
has no single directory to read: ``growth_significance_multi`` is handed a
frame pooled from several roots. ``growth_aggregate`` therefore records the
bound factor's name on every row it writes (``axis_factor``), and this turns
that one string back into the same ``GroupAxis`` every label / slug / title
helper already accepts — so a cross-date figure names the factor its inputs
actually varied instead of asserting Cm.

Quantity, unit, slug and label are derived exactly as :class:`Factor` derives
them, so an axis rebuilt here is indistinguishable from one ``group_axis``
resolved; a Cm (or empty) name returns the plain ``GroupAxis`` defaults, so
every legacy aggregate keeps its existing labels and filenames byte for byte.

``values`` stays EMPTY by construction. A pooled frame is keyed by
``(date, position)``, so a ``position → level`` map would silently collide
across dates. Nothing that takes a ``GroupAxis`` for LABELLING reads
``values``; anything that needs the levels must read them from the frame.

**Args:**

- `name`: The factor name a row records (``axis_factor``); ``None``, blank, or a legacy dose name (``cm`` or its long form, any case) gives the default ``GroupAxis``.
- `numeric`: Whether the rebuilt axis is numeric; ignored when the default axis is returned.

### `_helpers.axis_is_numeric`

```python
def axis_is_numeric(df: Any) -> bool
```

Is the `level` column a usable continuous (dose) axis?

A numeric DTYPE alone is not enough: on a categorical experiment the level
lives in the label column and `level` is float64 and entirely NaN.

**Args:**

- `df`: A pandas DataFrame carrying the internal ``level`` column; without it the answer is False.

### `_helpers.axis_label`

```python
def axis_label(axis: GroupAxis | None) -> str
```

X-axis label for the bound grouping factor.

The Cm wording (with its µM unit) when the axis IS Cm or nothing is bound, so
every existing dose plot is unchanged; the factor's own label otherwise.
F4 moved FILENAMES onto the factor slug but left the on-plot text hardcoded,
so a Medium-grouped run drew five medium names under an x-axis reading
the default Cm label (``CM_AXIS_LABEL``) — the plot contradicting its own data.

``axis.label`` ALREADY carries the unit — :attr:`Factor.label` is defined as
``"<quantity> (<unit>)"`` — so appending ``(unit)`` here was appending it a
second time: every figure on a ``<Quantity>_<unit>`` factor read
``"Antibiotic (µM) (µM)"``. Invisible on a Cm axis (short-circuited above) and
on Medium/Species (no unit), so it hit exactly the current-schema dose
experiments, on every figure any runner draws. It was found by LOOKING at a
figure a factor rename had just produced; [INV-22] cannot see it,
because the label names the right factor, just twice.

**Args:**

- `axis`: The bound grouping axis, or ``None`` (the default dose label).

### `_helpers.axis_slug`

```python
def axis_slug(axis: GroupAxis | None) -> str
```

Filename token for the grouping axis itself.

``cm`` when the axis IS Cm or nothing is bound, so every existing
experiment's filenames are byte-identical; the factor's own slug otherwise,
so a Medium-grouped run does not write ``…_vs_cm.png`` about media.

**Args:**

- `axis`: The grouping axis (`group_axis`), or ``None`` (unbound).

### `_helpers.axis_title_suffix`

```python
def axis_title_suffix(axis: GroupAxis | None) -> str
```

``"Cm"`` or the factor's label — the trailing word in a "… vs X" title.

DELIBERATELY the label, unit included ("… vs Antibiotic (µM)"), not the bare
quantity. A title is read away from its axes — in a report, a slide, a
filename listing — and the unit is the part that makes the number it
describes meaningful there. Revisit only with a reason; it is a style call,
not a defect, and changing it moves the title of every figure on a
unit-carrying factor.

**Args:**

- `axis`: The bound grouping axis, or ``None`` (``"Cm"``).

### `_helpers.axis_vs_phrase`

```python
def axis_vs_phrase(axis: GroupAxis | None) -> str
```

``" vs <axis>"`` to append to a title, ``""`` when the run is POOLED.

A pooled run has one level, so "growth rate vs All positions" compares
nothing; the title just drops the phrase. Only for the "… vs X" shape —
"per X" and legend-title uses of `axis_title_suffix` need their own wording.

**Args:**

- `axis`: The bound grouping axis, or ``None``; the pooled axis (`POOLED_AXIS`) gives ``""``.

### `_helpers.build_group_map`

```python
def build_group_map(source_dir: Path, config: dict | None = None) -> dict[int, Any]
```

``{position: value}`` for the bound ``group_by`` factor.

The single replacement for the four identical ``_build_cm_map`` copies in
single_cell_analysis / growth_depth_analysis / interaction_model /
lineage_selection (growth_time_analysis imported a fifth). Each parsed
``cm_concentrations.csv`` and did ``float(row.Cm)``, so a categorical axis
came back empty and the runner grouped everything together in silence.

Values may be numeric OR categorical — they are group KEYS. A caller that
needs numbers (a dose-response plot) must check ``is_numeric_map`` first;
grouping, counting and per-level statistics work either way.

It reads the experiment's sample sheet under ``source_dir`` and nothing else.
It takes no ``cm_concentrations.csv`` path: the argument that once carried
``source_dir`` while ignoring the file is gone.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``; ``analysis.factors.group_by`` picks the factor.

### `_helpers.cell_group_looks`

```python
def cell_group_looks(record: Mapping[str, Any] | None) -> dict[str, dict[str, str]]
```

``{group: {"label", "color"}}`` of an experiment whose plate mixes
orientations; empty on every other, whose figures keep the channel's own look.

Such a plate's figures draw one series per (channel, cell type)
(`experiment_cell_groups`), so one figure holds a prototroph on GFP beside one
on mCherry. Each is named ``<cell type> (<channel>)`` and takes its cell type's
colour from the identity record, as everywhere; the second channel carrying the
same cell type takes a darker shade of it, or two boxes would look the same. A
channel bound to one cell type throughout is named the same way. The bare name of
a mixed channel is a position the sheet does not bind: it says so, since the
experiment's own style names the cell type most positions hold.
The experiment's style carries the groups (`resolve_expt_config`), so every
figure that looks a group up through `channel_style` or `channel_color_map`
draws it so.

**Args:**

- `record`: The experiment's identity record (`member_cell_identity`, `cell_identity_record`), or ``None``.

### `_helpers.cell_identity`

```python
def cell_identity(
    source_dir: Path,
    config: dict | None = None,
    *,
    quiet: bool = False,
) -> dict[int, dict[str, dict[str, str]]]
```

``{position: {channel: {"strain", "culture", "role"}}}`` — THE identity
door.

Storage is keyed by channel (what was acquired); meaning is keyed by the
cell (what the sample sheet says it is). This joins the two, once, from
Metadata.txt alone:

- ``Species`` names each strain, ``Culture`` its type, in the SAME order
  (``E. coli StrainA-GFP + E. coli StrainB-mCherry`` / ``Prototroph +
  Auxotroph``).
- A ``Channel`` column, when the sheet has one, binds the parts to channels
  in that order; otherwise each strain is bound to the ONE acquired channel
  its name spells (``…-GFP``). Never by the config's channel order: a sheet
  that lists the mCherry strain first would bind it to GFP.
- ``culture`` is the sheet's word verbatim (any lab's vocabulary);
  ``role`` folds it to ``prototroph`` / ``auxotroph`` where it names one,
  else ``""``. ``strain`` is verbatim and never parsed.

A position the sheet cannot bind (counts disagree, a strain naming no or two
acquired channels, two strains on one channel) is LEFT OUT, never guessed —
`friendchip validate` names it. Empty when the sheet has no Species/Culture.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet. The answer is cached per directory, acquired channels and sheet size and mtime.
- `config`: The experiment config, or ``None``; ``channels.selected`` (less Phase) are the acquired channels strains are bound to, GFP and mCherry when it names none.
- `quiet`: True reads the sheet without logging its warnings (`load_factors`), for a verifier whose stage logged them. The answer is the same; a quiet read is not cached, so a later read in the process still says what is wrong with the sheet.

### `_helpers.cell_identity_record`

```python
def cell_identity_record(source_dir: Path, config: dict | None) -> dict[str, Any] | None
```

The `CELL_IDENTITY_RECORD` content, computed from the sheet now.

``experiment`` is the style every experiment-wide figure uses (the most
common across positions, `experiment_colour_preset`); ``positions`` holds
each position's cells with their own colour and label; ``unbound`` names
the positions the sheet does not let the door bind (never guessed), and
``unbound_reasons`` why. None when the sheet declares no cells.

**Args:**

- `source_dir`: The experiment's source directory, whose sample sheet is read.
- `config`: The experiment config, or ``None``; ``channels.selected`` (less Phase) names the acquired channels the strains are bound to, GFP and mCherry when it names none.

### `_helpers.cell_type_of`

```python
def cell_type_of(frame: Any) -> Any
```

Each row's cell type, the group a STUDY pools by: a swapped
member's mCherry prototroph pools with the usual
members' GFP prototrophs, because both are the prototroph.

Read from ``identity_label`` (`stamp_cell_identity`, one door for what a
(position, channel) holds). A row the record does not bind is
``"<channel> (role not declared)"`` and a label-free channel (Phase) keeps
its name, so neither pools with a declared type — never a guess from the
fluorophore. A frame with no identity column at all (an aggregate written
before the identity columns existed) is grouped by channel;
`has_cell_identity` lets the caller say so.

**Args:**

- `frame`: A pandas DataFrame of study rows, read for its ``channel`` and ``identity_label`` columns.

### `_helpers.cell_type_token`

```python
def cell_type_token(cell_type: Any) -> str
```

A cell type as it appears in a file name: ``Prototroph``,
``Auxotroph_1``, ``GFP_role_not_declared`` — readable, case kept, like the
channel tokens it replaces (``tukey_GFP``). Not `factor_token`, whose hash
suffix guards free-text treatment levels; cell types are a short vocabulary.

**Args:**

- `cell_type`: A cell type as `cell_type_of` gives it (any value, taken as text). Each run of characters other than ASCII letters and digits becomes ``_`` (``Δ`` included), a run at either end is dropped, and an empty result reads ``unnamed``.

### `_helpers.channel_groups`

```python
def channel_groups(frame: Any, channels: Iterable[str]) -> list[str]
```

*channels* as the groups `experiment_cell_groups` left in *frame*: each
channel itself, or — where it was split by cell type — its groups, in the
channel's place. For a runner that loops a configured channel list.

**Args:**

- `frame`: The table `experiment_cell_groups` returned; without a ``fluor_channel`` column the channels come back unchanged.
- `channels`: The configured channel names, in the order the runner loops them.

### `_helpers.channel_naming_inputs`

```python
def channel_naming_inputs(
    config: Mapping[str, Any],
    source_dir: Path | None = None,
) -> Any
```

The `NamingInputs` for this experiment: the user's
``acquisition.channel_names``, every fluorophore the sample sheet's strain
names spell (with its spectral family), and the channel folders an earlier
export already wrote. Built once per run; `NamingInputs.name` applies it.

**Args:**

- `config`: The experiment config; ``acquisition.channel_names`` gives the declared names, and its paths locate the sample sheet and the Tiff tree.
- `source_dir`: The experiment's source directory; ``None`` takes it from *config*. When neither gives one, only the declared names are returned.

### `_helpers.channel_roles`

```python
def channel_roles(
    source_dir: Path,
    config: dict | None = None,
) -> dict[int, dict[str, str]]
```

``{position: {channel: trophic role}}`` — the fluorophore&lt;->role binding, from
the sheet and nothing else (identity assignment v2).

The sheet already says which is which: the species cell spells the fluorophore
into each strain name (``E. coli StrainA-GFP + E. coli StrainB-mCherry``) and the
culture cell spells the roles IN THE SAME ORDER (``Prototroph + Auxotroph``).
The i-th fluorophore found in the species text, in order of appearance, pairs
with the i-th role. A position whose counts disagree (two strains, one role)
is left out rather than guessed; a position with one strain and one role pairs
them. Empty when either column is missing — absence of a declaration is not a
declaration, and every caller keeps its previous behaviour.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet. The answer is cached per directory, fluorophore list and sheet size and mtime.
- `config`: The experiment config, or ``None``. ``channels.selected`` limits the fluorophores looked for to the GFP / mCherry among it (both when it names neither).

### `_helpers.channel_strains`

```python
def channel_strains(
    source_dir: Path,
    config: dict | None = None,
) -> dict[int, dict[str, str]]
```

``{position: {channel: strain label}}`` — which ORGANISM is on which channel.

The sibling of `channel_roles`: that one answers "prototroph or auxotroph",
this one "which strain". Both read the sheet's species cell, which spells the
fluorophore into each strain name
(``E. coli StrainA-GFP + E. coli StrainB-mCherry``), so the binding is DECLARED.
The alternative — reading it off the pairing folder's ``<GFP>+<mCherry>``
name — assumes an order the folder does not promise, and is the same
hardcoded role&lt;->fluorophore assumption `channel_roles` refuses; a
reversed pair or a folder that is not a pairing then names the wrong organism.

The label is the sheet's text for that strain VERBATIM, for the reason
`load_strains` keeps its keys opaque: trimming ``E. coli`` off the front and
``-GFP`` off the back needs vocabularies of binomials and fluorophores, and a
mis-trim is a silently wrong organism.

Each packed part is asked which fluorophore it names, rather than pairing by
order: a part naming none, or two parts naming the same channel, is left out
rather than guessed. Empty when the sheet has no species column — absence of
a declaration is not a declaration of absence.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet. The answer is cached per directory, fluorophore list and sheet size and mtime.
- `config`: The experiment config, or ``None``. ``channels.selected`` limits the fluorophores looked for to the GFP / mCherry among it (both when it names neither).

### `_helpers.colour_preset_for_roles`

```python
def colour_preset_for_roles(
    roles: tuple[str, ...],
    by_channel: Mapping[str, str] | None = None,
    strains: Mapping[str, str] | None = None,
) -> str | None
```

Channel colour/label preset for one position's trophic roles.

COLOUR FOLLOWS IDENTITY: the preset
is chosen from which channel carries which ROLE, never assumed from the
fluorophore.

``by_channel`` (from `channel_roles`) binds roles to channels:
- a prototroph on GFP → ``ProtAux``, on mCherry → ``AuxProt``;
- a lone auxotroph → the table that makes ITS channel yellow (``ProtAux``
  on mCherry, ``AuxProt`` on GFP) — it used to be ``AuxAux`` whatever the
  channel, so a GFP auxotroph was indigo;
- two auxotrophs → the first by strain name (``strains``, from
  `channel_strains`) is yellow: ``AuxAux`` when it is on mCherry,
  ``AuxAuxSwapped`` on GFP (without strain names, ``AuxAux``).

No binding → ``None``, the generic table, whose labels say the role is not
declared. It never returns ``ProtAux`` there — that would assume the
prototroph is on GFP, a guess the colour rule forbids. The preset is a colour
choice, not a claim about composition — ask `is_coculture` for that.

**Args:**

- `roles`: The position's trophic roles (`culture_roles`); empty gives None.
- `by_channel`: The position's ``{channel: role}`` (`channel_roles`); ``None`` or empty gives None.
- `strains`: The position's ``{channel: strain}`` (`channel_strains`), read only to order two auxotrophs; without it two auxotrophs give ``AuxAux``.

### `_helpers.count_only_gate`

```python
def count_only_gate(min_cells: float | None) -> ReplicateGate
```

A gate that judges the COUNT alone: no declaration, no pairing. For a
reader that reports each effect on its own (the warehouse's
``below_min_cells`` flag; ``growth_significance``'s ``gate=None`` off switch,
``min_cells`` 0).

**Args:**

- `min_cells`: The cells-per-frame threshold; ``None`` gives 0, which turns the count off.

### `_helpers.coupled_pairs_of`

```python
def coupled_pairs_of(pairs: Any) -> frozenset[tuple[int, str]]
```

The coupled subset a :func:`sparse_channel_pairs` ``pairs`` carries (empty
for any other set).

**Args:**

- `pairs`: Normally the ``pairs`` of a `SparseChannelPairs` (an `ExcludedPairs`); any other set has no coupled subset.

### `_helpers.coupled_partners`

```python
def coupled_partners(
    cells: Mapping[str, Any],
    channels: Iterable[str] | None = None,
) -> frozenset[str]
```

The channels of ONE position that are a prototroph + auxotroph pair, or
nothing: exactly one prototroph and at least one auxotroph,
each by the SAMPLE SHEET's ``Culture`` (``cells`` is one position's
``{channel: role or {"role": ...}}``), never by the fluorophore. Auxotroph +
auxotroph and a monoculture return the empty set.

``channels`` restricts to the channels the run selected: a sheet may name a
strain whose channel was never acquired.

**Args:**

- `cells`: One position's channels and roles, ``{channel: role}`` or ``{channel: {"role": role}}`` (the identity record's shape). Roles other than ``prototroph`` and ``auxotroph`` are ignored.
- `channels`: The channels the run selected; ``None`` considers every channel in *cells*.

### `_helpers.coupled_row_mask`

```python
def coupled_row_mask(frame: Any, coupled_pairs: frozenset[tuple[int, str]]) -> Any
```

Per row of ``frame``: does it belong to a ``(position, channel)`` in
``coupled_pairs`` (:attr:`SparseChannelPairs.coupled_pairs`) — a row left out
of level statistics only because its partner is below the gate? For a
per-position table that flags its rows (``coupled_excluded``), so a coupled
chamber is not mislabelled sparse: ``sparse_row_mask & ~declared & ~coupled``
is the sparse flag.

**Args:**

- `frame`: A pandas DataFrame, read as by `sparse_row_mask` (its ``channel`` column).
- `coupled_pairs`: The coupled subset (``SparseChannelPairs.coupled_pairs``, or `coupled_pairs_of`).

### `_helpers.coupling_armed`

```python
def coupling_armed(gate: ReplicateGate) -> bool
```

Can this gate couple anything: a prototroph + auxotroph pair is bound AND
a dose split is declared. A study gate is armed (its rows decide).

**Args:**

- `gate`: A gate built in this module; a study gate (``roles`` or ``dose_splits`` is ``None``) is always armed.

### `_helpers.coverage_message`

```python
def coverage_message(
    coverage: LevelCoverage,
    axis: GroupAxis | None = None,
    *,
    extra: str = '',
) -> str
```

The one wording for a PARTIAL level coverage (see `level_coverage`).

Names the BOUND FACTOR and the sheet that actually supplies it. The message
used to say "Missing Cm concentration … add them to cm_concentrations.csv",
which was wrong twice over on a non-Cm axis: it called a missing medium a
missing drug dose, and it pointed at a DERIVED file the resolver no longer
reads as an authority — so following the instruction could not change the
outcome. Only `Metadata.txt` / `samples.csv` are read.

**Args:**

- `coverage`: A ``partial`` `level_coverage` verdict; its ``missing`` positions are named.
- `axis`: The bound grouping axis, whose name the message uses; ``None`` (or an unnamed axis) says "level".
- `extra`: Text appended to the end of the message; ``""`` adds nothing.

### `_helpers.culture_roles`

```python
def culture_roles(
    source_dir: Path,
    config: dict | None = None,
) -> dict[int, tuple[str, ...]]
```

``{position: trophic roles}`` from whichever culture column the sheet has.

A Culture word naming neither prototroph nor auxotroph is kept as its own
type (``_troph_roles(keep_unknown=True)``), so a co-culture in another lab's
vocabulary is still a co-culture and names its composition.

Empty when no culture column is present — the caller then has no basis to
claim anything about composition, which is the honest answer.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet. The answer is cached per directory, channel list and sheet size and mtime.
- `config`: The experiment config, or ``None``; its ``channels.selected`` goes to the sheet reader and into the cache key.

### `_helpers.declared_channels`

```python
def declared_channels(
    source_dir: Path,
    config: dict | None = None,
    *,
    quiet: bool = False,
) -> dict[int, tuple[str, ...]]
```

``{position: fluorescence channels that hold a strain}``, from the sheet.

The ONE door for "is there anything to segment in this channel at this
position?". A monoculture position names one fluorophore
("E. coli StrainA-GFP"), a co-culture names two
("E. coli StrainA-GFP + E. coli StrainB-mCherry"), and some experiments mix
the two WITHIN one experiment (e.g. 15 co-culture positions and 5
monoculture, or the other way round), which is why this is per POSITION and
not per experiment.

EMPTY when the sheet has no species column, or when a position's cell names
none of the selected channels — the caller then has no basis to claim a
channel is absent, and must behave exactly as it did before. Absence of a
declaration is not a declaration of absence.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``. ``channels.selected`` names the channels looked for in the species text (case-insensitive); with none selected the answer is empty.
- `quiet`: Passed to `load_factors`: True keeps the sheet's warnings out of the log.

### `_helpers.declared_exclusion_details`

```python
def declared_exclusion_details(gate: ReplicateGate) -> dict[str, str]
```

``{"Pos02": reason}`` for a stage's ``details["declared_excluded"]`` —
the declaration, whether or not the stage's rows held that position.

**Args:**

- `gate`: The stage's gate; its ``excluded`` map is read (``None`` gives ``{}``).

### `_helpers.declared_exclusions`

```python
def declared_exclusions(
    config: Mapping[str, Any] | None,
    *,
    quiet: bool = False,
) -> dict[int, str]
```

THE resolver for ``growth_analysis.excluded_positions``:
``{position number: reason}``.

A position the user excludes, with a reason, leaves every pooled / per-level
statistic, fit and summary figure, exactly as a sparse chamber does, and
nothing else: its per-position analysis stays, as the proof of the reason.
The whole position — both strains.

Raises :class:`DeclaredExclusionError` on anything it cannot read exactly:
a non-list, an entry without a position number, a blank reason (a reason is
REQUIRED — an exclusion nobody can explain is not reproducible), the same
position twice, or a position the experiment does not select
(``positions.selected`` as the config file holds it, when it lists any; a
typo must not exclude nothing silently). A run's ``--positions`` narrows the
run, not the experiment, so it is not what the entry is checked against.
When the file selects none, a position the tree on disk does not hold is
WARNED about, never refused (`unknown_declared_positions`). An
entry naming an image cut into chambers excludes each of its SELECTED
chambers that has no entry of its own, one selected later included, and the
log says so; with none of them selected it is refused by the image's name.

**Args:**

- `config`: The experiment config, or ``None`` (nothing excluded); ``growth_analysis.excluded_positions`` is read and checked against the file's ``positions.selected`` when that list is not empty, else against the positions on disk (a warning; no tree, no check).
- `quiet`: True logs neither note (an image's entry handed to its chambers, a position not on disk), for a VERIFIER whose stage logged them when it ran; a later read in the same process still logs them. What is refused is refused either way.

### `_helpers.declared_multi_strain`

```python
def declared_multi_strain(source_dir: Path, config: Mapping[str, Any]) -> set[int]
```

Position numbers whose metadata declares MORE THAN ONE strain.

Keying "not acquired" on the TIFFs alone means a silently-dropped acquisition
skips quietly instead of failing loudly. The metadata is the independent
statement of intent: a position whose ``Culture``/``Species`` is a packed
value ("Prototroph + Auxotroph") was meant to have two fluorescence channels,
so a missing one there is a real failure, not a monoculture.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, passed to `load_factors`; a sheet that cannot be read gives the empty set.

### `_helpers.declared_pair_mask`

```python
def declared_pair_mask(frame: Any, pairs: frozenset[tuple[int, str]]) -> Any
```

Per row of ``frame``: is its position DECLARED excluded in ``pairs``
(held as ``(position, ANY_CHANNEL)``)? For a per-position table
that flags its rows, so a declared chamber is not mislabelled sparse:
``sparse_row_mask & ~declared_pair_mask`` is the sparse flag.

**Args:**

- `frame`: A pandas DataFrame with ``position_numeric`` or ``position``; ``None`` or empty matches nothing.
- `pairs`: The excluded pairs (`sparse_channel_pairs`); only the declared ``(position, "*")`` entries count.

### `_helpers.declared_positions`

```python
def declared_positions(frame: Any, gate: ReplicateGate) -> dict[str, str]
```

``{"<acquisition/>PosNN": reason}`` for the rows of ``frame`` the gate's
declaration excludes — what a study stage names (and footnotes) when the
declaration comes from each row (``gate.excluded is None``).

**Args:**

- `frame`: A pandas DataFrame of rows (a study aggregate's carry ``date`` and ``microscope``, which name the acquisition); ``None`` or empty gives ``{}``.
- `gate`: A `ReplicateGate` (anything else raises ``TypeError``); its ``excluded`` map, or each row's own flag when that is ``None``.

### `_helpers.declared_row_mask`

```python
def declared_row_mask(frame: Any, excluded: Mapping[int, str] | None) -> Any
```

Per row of ``frame``: is its position declared excluded? ``excluded``
``None`` reads the rows' own ``DECLARED_FLAG_COLUMN`` (a study aggregate).
A boolean Series on ``frame``'s index; a frame without a position column
(or without the flag, in the study case) matches nothing.

**Args:**

- `frame`: A pandas DataFrame; the position is read from ``position_numeric`` when present, else ``position`` (a number or ``PosNN``).
- `excluded`: ``{position number: reason}`` from the gate. ``None`` reads each row's own ``declared_excluded`` flag instead (a study aggregate); an empty map matches nothing.

### `_helpers.default_replicate_gate`

```python
def default_replicate_gate() -> ReplicateGate
```

The placeholder a settings dataclass holds before ``_build_settings`` fills
in the real gate: the default threshold, nothing declared, no pairing.

### `_helpers.describe_axes`

```python
def describe_axes(table: FactorTable) -> str
```

A human-readable candidate list — the text of the degenerate-axis warning.

Names the fix rather than only reporting the problem: an experiment whose
bound axis is constant currently collapses to one group *silently*, which is
the half of this bug that is not about a missing feature.

**Args:**

- `table`: The resolved factors (`load_factors`). Every factor is listed, varying ones first, with up to six of its levels.

### `_helpers.detect_numeric`

```python
def detect_numeric(raw: list[Any]) -> tuple[bool, list[float] | None, str | None]
```

Is this column numeric, and what unit does it carry?

Values parse directly, or parse after stripping the column's longest common
prefix and suffix — the latter turns ``["Cm 0 μM", "Cm 12 μM"]`` into
``[0, 12]`` with unit ``µM``, so a legacy sheet needs no hand edit. Stripping
is deterministic (no hunting for a ``cm\s*\d+`` pattern in arbitrary text,
which is what the old parser did and why renaming a column poisoned ``Cm``).

**Args:**

- `raw`: One column's values, of any type. Missing ones (None, NaN, blank text) are ignored, and a column with nothing present is not numeric.

### `_helpers.display_label`

```python
def display_label(factor: Factor, table: FactorTable) -> str
```

The factor's label naming the SUBSTANCE, when the sheet names one.

``Antibiotic_uM`` alone gives "Antibiotic (µM)"; a sibling ``Antibiotic`` column
constant at ``Cm`` gives "Cm (µM)". Two gates: the sibling must be constant (a
varied drug is a second factor) and must not be the factor itself (else a constant
``Medium`` would read "M9"). Filenames keep :attr:`Factor.slug`.

**Args:**

- `factor`: The factor to label (usually the one bound to a role).
- `table`: The experiment's full factor table, searched for a sibling column named after the factor's quantity (``Antibiotic`` beside ``Antibiotic_uM``).

### `_helpers.dose_axis`

```python
def dose_axis(
    source_dir: Path,
    config: dict | None = None,
    *,
    quiet: bool = False,
) -> GroupAxis | None
```

The bound ``dose`` factor, or None when dose-response does not apply.

None means *refuse*, not *guess*: an IC50 fitted against five medium names is
not a weaker measurement, it is a meaningless one. Same discipline as the
non-identifiable-fit guards already in the repo.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``; ``analysis.factors.dose`` picks the factor.
- `quiet`: True logs nothing: neither the sheet's warnings (`load_factors`) nor the line saying a constant dose factor does not apply. For a VERIFIER, whose stage logged them when it ran.

### `_helpers.dose_splits`

```python
def dose_splits(config: Mapping[str, Any] | None) -> tuple[str, ...]
```

THE resolver for ``analysis.factors.dose_splits``: the split
tokens the dose applies in, spelled as every analysis spells a split
(``sanitize_split_label``: ``starvedDrug`` -> ``starveddrug``), sorted,
de-duplicated.

EMPTY MEANS UNKNOWN, not "no dose": an experiment that has declared nothing
has not said which of its splits carry the treatment, and a name is no
declaration. Callers that need the difference say so (``growth_model`` fits
every split then; the coupled gate applies to none).

**Args:**

- `config`: The experiment config, or ``None`` (nothing declared); ``analysis.factors.dose_splits`` is read, blank entries dropped.

### `_helpers.dose_unit`

```python
def dose_unit(axis: GroupAxis | None) -> str
```

The bound dose axis's unit, for a label that states a dose itself (an MIC).

µM when the axis is Cm or nothing is bound — the legacy convention
``axis_label`` keeps too — and the declared unit otherwise (``Cm_mM`` →
``mM``), normalised the same way; ``""`` when a non-Cm axis declares none.
Without it growth_model's MIC bar would print µM whatever the axis said.

**Args:**

- `axis`: The bound dose axis (`dose_axis`), or ``None`` (µM).

### `_helpers.dq_verdict_of`

```python
def dq_verdict_of(value: Any) -> bool | None
```

One ``dq_trustworthy`` cell as the three-valued verdict: True, False, or
None (the stage never ran, or the cell says nothing).

A CSV round trip changes the spelling, which is the trap: ``False`` comes
back as the string ``"False"`` in an object column (beside NaN where a
member had no verdict), as ``0.0`` in a float one, or as a real bool. A test
of ``value is False`` passes every one of the first two. Anything that is
not recognisably true or false is None, and None PASSES (like the
warehouse's ``IS NOT FALSE``).

**Args:**

- `value`: One ``dq_trustworthy`` cell: a bool, a number, a string, NaN or None.

### `_helpers.drop_sparse_channels`

```python
def drop_sparse_channels(
    df: Any,
    gate: ReplicateGate,
    *,
    column: str = SPARSE_CHANNEL_COLUMN,
) -> SparseChannelVerdict
```

The ONE door for "may this position × channel enter a LEVEL statistic?".

Two reasons a row may not, kept apart in what is reported:

**Declared**: the user excluded the position, with a reason
(``growth_analysis.excluded_positions``, read by :func:`replicate_gate`;
on a study aggregate each row's own ``DECLARED_FLAG_COLUMN``). The whole
position, every channel, whatever its count. Its per-position outputs stay
— they are the proof of the reason; only level statistics leave it.

**Sparse**: a chamber holding a handful of cells of one strain is not a
replicate of the co-culture condition, but its growth rate is a perfectly
ordinary number and nothing downstream could tell. Measured on one drug
split: one position held 2 cells of a strain per frame against 114-700 in
the other 19 positions, and those few cells — re-tracked over 400 frames —
carried the dose-0 level mean to 0.126 h^-1, against 0.057 h^-1 with that
position left out, and entered the ANOVA as a replicate. Hence a gate on
CELLS, which `n_tracks` cannot substitute for: one cell makes hundreds of
track segments.

Returns a VERDICT and never raises on data, like :func:`level_coverage` —
each caller keeps its own error convention (a bare threshold in place of
the gate is a programming error and raises ``TypeError``). Three rules the
obvious implementation of the count gets wrong:

* ``min_cells <= 0`` means the gate is OFF, not "drop everything" (the repo's
  numeric-config rule: a legitimate 0 must survive).
* An ABSENT column is not an empty chamber. Every ``growth_data.csv`` written
  before this column existed lacks it, so the gate reports that it could not
  run (``applied=False``) rather than passing silently — the caller says so.
* A NaN count is KEPT. "Unmeasurable" is not "empty"; excluding on a missing
  measurement is the same fabrication as a 0.0 standing in for no data.

A declared row is named in ``declared`` only, never also as sparse.

**Args:**

- `df`: A pandas DataFrame of growth rows (a ``growth_data.csv``, or a study aggregate), read for ``position``, ``channel``, ``split_label`` and the count column. ``None`` or empty gives a verdict with ``applied=False``.
- `gate`: The `ReplicateGate` to apply (`replicate_gate`, `study_replicate_gate`, ...); a bare number raises ``TypeError``.
- `column`: The per-row cell count, median tracked cells per frame; defaults to ``cells_per_frame_median``.

### `_helpers.drop_untrustworthy_acquisitions`

```python
def drop_untrustworthy_acquisitions(
    df: Any,
    *,
    column: str = DQ_TRUSTWORTHY_COLUMN,
) -> DqGateVerdict
```

The ONE door for "may this acquisition enter a STUDY statistic?" by its
data_quality verdict, the warehouse's rule: a row whose verdict
is False leaves, True and None (never ran) stay, and an aggregate without
the column is an old table that passes silently.

Reads the verdict through :func:`dq_verdict_of`, so it holds for a bool
column, the strings ``"True"``/``"False"`` and NaN alike. Returns a verdict
and never raises on data.

**Args:**

- `df`: A study aggregate as a pandas DataFrame. ``None``, an empty frame, or one without *column* passes whole, with ``applied=False``.
- `column`: The data_quality verdict column; defaults to ``dq_trustworthy``.

### `_helpers.experiment_cell_group`

```python
def experiment_cell_group(
    record: Mapping[str, Any] | None,
    position: Any,
    channel: str,
    mixed: Mapping[str, Any] | None = None,
) -> str
```

One (position, channel)'s level-statistic group within an experiment:
the channel, or ``<channel>-<cell type token>`` where the channel carries
two cell types (`experiment_cell_groups`, the frame form). Pass *mixed*
(`mixed_channels`) when calling in a loop.

**Args:**

- `record`: The experiment's identity record (`read_cell_identity`), or ``None``.
- `position`: The position, as a number or a label such as ``Pos03``.
- `channel`: The channel name as the table spells it.
- `mixed`: The `mixed_channels` of *record*, computed once by the caller; ``None`` computes it here.

### `_helpers.experiment_cell_groups`

```python
def experiment_cell_groups(frame: Any, record: Mapping[str, Any] | None) -> Any
```

*frame* with each row's ``channel`` replaced by its level-statistic GROUP
within one experiment: (channel, cell type).

That is the channel itself wherever the channel carries one cell type at
every position — the usual plate — and then *frame* is returned unchanged,
so outputs and file names keep their channel token. A channel that carries
two (a plate mixing orientations, which validation warns about)
is split: its rows become ``<channel>-<cell type token>``
(``GFP-Prototroph``, ``GFP-Auxotroph``), so the two cell types never pool
into one statistic, and every name built from the group stays a token. A
row the record does not bind keeps the bare channel. The fluorophore stays
in ``fluor_channel``, which `sparse_row_mask` matches the gate's
(position, channel) pairs on.

**Args:**

- `frame`: A pandas DataFrame with ``position`` and ``channel`` columns. Returned as is when no channel is mixed or either column is absent; otherwise a copy with ``channel`` rewritten and ``fluor_channel`` added.
- `record`: The experiment's identity record (`read_cell_identity`), or ``None`` (no channel is mixed).

### `_helpers.experiment_colour_preset`

```python
def experiment_colour_preset(source_dir: Path, config: dict | None = None) -> str | None
```

One preset for the whole experiment: every position's, which must agree.

A figure colours a CHANNEL once for the whole run, so a plate whose
positions disagree about which channel carries which role cannot be
coloured by role — it is warned about, naming the positions, and the most
common preset is used (ties: the first position's). It used to take the
first position's silently. Pooling such a plate's channel is itself an
analysis defect, not a colour one.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet; its name also starts the disagreement warning.
- `config`: The experiment config, or ``None``, passed to `position_styles`.

### `_helpers.experiment_fluor_channels`

```python
def experiment_fluor_channels(
    source_dir: Path,
    config: dict | None = None,
    *,
    quiet: bool = False,
) -> set[str]
```

The fluorescence channels this experiment actually holds a strain in.

The ONE door for a two-channel stage's "does this experiment have a partner
at all?" gate. The sheet decides when it can: the union of `declared_channels`
over every selected position. When the sheet cannot say — no species column,
or any selected position it does not name a channel for — the answer is the
CONFIGURED fluorescence channels, exactly as before, because absence of a
declaration is not a declaration of absence.

Why the sheet and not the config: one config template may serve many
experiments, so `channels.selected` can name all three channels on an
experiment whose 20 positions all hold one GFP strain. Segmentation and
tracking read the sheet per position for the same reason; a gate
reading the config fails the batch.

The config fallback is `configured_growth_channels`, not a fluorophore allow-list
(`growth_channels` itself narrows by this door). A fluorophore
allow-list would answer EMPTY on a label-free experiment
(`channels.selected = ["Phase"]`) — and empty is the one answer this gate reads
as "cannot tell", so `growth_radius_analysis` failed rc=1 on a perfectly good
single-strain experiment instead of skipping. One strain channel is a declared
monoculture whatever it is called; an EMPTY selection still declares nothing,
and the door returns the pair for it, so that case keeps its rc=1.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``. It supplies the configured strain channels (the fallback), ``positions.selected``, and the reporter mode (``acquisition.fluorescence_is_expression``), in which the configured channels are returned unread.
- `quiet`: Passed to `load_factors`: True keeps the sheet's warnings out of the log.

### `_helpers.experiment_group`

```python
def experiment_group(
    source_dir: Path | str,
    config: Mapping[str, Any] | None = None,
    strain_condition: str | None = None,
) -> str
```

The NAMED group an experiment belongs to, for cross-experiment views.

Twelve strain-pair folders and one question folder is what the corpus looks
like, and a reader comparing across it needs a level ABOVE the pair: "every
Prototroph + Auxotroph pairing", or the question folder's own name. The ONE door, three sources in precedence order:

1. ``general.experiment_group`` in the config — an explicit name wins, verbatim.
2. A strain-PAIRING folder (``StrainA+StrainB_Glu_Dose0-20``: the ``A+B``
   folder convention, the same one ``strain_condition`` already leans on) is one of
   many asking the same question, so its group is the culture COMPOSITION
   the sample sheet declares — ``Prototroph + Auxotroph``, ``Auxotroph +
   Auxotroph``, ``Prototroph + Prototroph``. Co-culture positions decide
   when there are any: an experiment may mix monoculture and co-culture
   chambers, and a mono chamber must not rename the experiment. Among those, the most common composition; ties resolve
   alphabetically so the answer is deterministic.
3. Any other folder name IS the question: ``Repeat-study`` →
   ``Repeat study``.

``""`` when nothing can say — a pairing folder with no sheet. Blank means
UNKNOWN, and a consumer must not read it as a group of its own.

**Args:**

- `source_dir`: The experiment's source directory. Its parent folder's name is the folder judged by default, and its sample sheet gives the culture composition.
- `config`: The experiment config, or ``None``; ``general.experiment_group``, when set, is returned verbatim.
- `strain_condition`: The folder name to judge in place of the source directory's parent; ``None`` uses the parent.

### `_helpers.factor_token`

```python
def factor_token(value: Any) -> str
```

A filesystem-safe token for one level of a factor.

**A token names exactly one level.** Numeric levels keep their compact form
(``0``, ``12``, ``2.5``) so a Cm experiment's filenames are byte-identical to
before. A categorical level is slugified, because ``ICH [MKDB9859]-M9`` cannot
go in a filename as-is — and slugification is LOSSY, so the slug alone cannot
be the identity: ``M9+TE`` and ``M9-TE`` are distinct levels, distinct
grouping keys and distinct treatments, and both slugify to ``m9_te``. Each
then wrote its per-level figure to one path, the second `os.replace`-ing the
first, and a complete table silently lost a treatment's artifact with no
collision warning.

So a categorical token carries a 4-char digest of the FULL value unless the
value IS its own slug, in which case nothing was lost and the bare slug is
already unique. ``E. coli SA1-GFP + E. coli SB2-mCherry`` additionally has
its head shortened, to ``sa1_sb2_9e4b`` rather than 36 characters of path.

The digest is of the value alone, never of the set of levels present, so a
token is stable: adding or removing a position cannot rename another level's
files. That is why a collision is resolved by ENCODING rather than by
numbering the duplicates — numbering would depend on who else is present.

**Args:**

- `value`: One level. A number, or text that reads as one, keeps its compact numeric form; anything else is slugged.

### `_helpers.find_level_column`

```python
def find_level_column(df: Any, axis: GroupAxis | None = None) -> str | None
```

The column holding the grouping level, whatever it is called on disk.

Readers must not hardcode a name: an emitted table calls the column after the
bound factor (``medium``), older tables call it ``cm_concentration``, the
cross-experiment aggregate calls it ``chloramphenicol_concentration``, and a
frame still in flight calls it ``level``. Every consumer resolves through
here so a rename is a one-line change rather than a hunt.

Returns ``None`` when the frame carries no level column at all — an ungrouped
analysis, which is legitimate and must not be confused with a missing one.

**Args:**

- `df`: A table with ``columns`` (a pandas DataFrame).
- `axis`: The bound grouping axis; when given, its emitted column name (`axis_column`) is tried first. ``None`` tries only ``level`` and the legacy names.

### `_helpers.format_position`

```python
def format_position(position: int) -> str
```

``2`` → ``"Pos02"``, ``10402`` → ``"Pos04-02"``: `io.names.position_name`.

How a declared position is named in every report.

**Args:**

- `position`: A position number (anything ``int`` accepts).

### `_helpers.group_axis`

```python
def group_axis(source_dir: Path, config: dict | None = None) -> GroupAxis
```

The bound ``group_by`` factor, or an empty axis when nothing is bound.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``; ``analysis.factors.group_by`` (``auto``, a factor name or ``none``) picks the factor.

### `_helpers.group_map_or_pooled`

```python
def group_map_or_pooled(
    source_dir: Path,
    config: dict | None,
    positions: Iterable[int | str],
) -> tuple[GroupAxis, dict[int, Any]]
```

``(axis, {position: level})`` for a grouped OR a deliberately pooled run.

`build_group_map` returns ``{}`` for three different situations, and five
runners treated all three as "Metadata.txt is missing or has no usable
rows" at rc=1: no sample sheet (a real error), a role `auto` could not
resolve (a real error, with a different cause), and a POOLED axis —
``group_by: "none"``, or a sheet whose only varying column is a blocking
factor — which is the documented, correct outcome for a single-condition
experiment (wiki/Experiment-Factors.md). On one experiment with
`group_by: "none"`, `growth_depth_analysis` returned rc=1 with that message
against a complete 20-row sheet, and `reanalyse` stopped there.

Pooled means ONE level for every position analysed — `POOLED_LEVEL` under
`POOLED_AXIS` — so every per-level table, figure and statistic runs
unchanged with a single group; dose-response views stay gated on
`is_numeric_map` and skip with their stated reason. The two real errors
raise `GroupingUnavailable` naming which one, so a runner reports the
cause rather than a guess.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``; ``analysis.factors.group_by`` picks the factor.
- `positions`: The positions the run analyses (``3``, ``"03"`` or ``"Pos03"``). Read only for a pooled axis, where each gets `POOLED_LEVEL`; a value carrying no digits then raises ``ValueError``.

### `_helpers.has_cell_identity`

```python
def has_cell_identity(frame: Any) -> bool
```

Does *frame* carry the per-row identity `friendchip aggregate` stamps? An aggregate built before that has none.

**Args:**

- `frame`: Any table with ``columns`` (a pandas DataFrame); the answer is whether ``identity_label`` is among them.

### `_helpers.identity_rows`

```python
def identity_rows(record: Mapping[str, Any] | None) -> list[dict[str, Any]]
```

One dict per (position, channel) in *record*: ``position`` (int),
``channel`` and every `IDENTITY_COLUMNS` entry.

**Args:**

- `record`: A parsed identity record (`read_cell_identity`, `cell_identity_record`); ``None``, or a record without ``positions``, gives no rows. Rows come out in position-number order, channels alphabetical within a position.

### `_helpers.is_coculture`

```python
def is_coculture(roles: tuple[str, ...]) -> bool
```

Does this position hold two strains? The question presets cannot answer.

**Args:**

- `roles`: One position's trophic roles (`culture_roles`).

### `_helpers.is_numeric_map`

```python
def is_numeric_map(values: dict[int, Any]) -> bool
```

Can this group map be used as a dose axis (plotted, fitted, ordered)?

**Args:**

- `values`: ``{position: level}`` (`build_group_map`). Missing levels are ignored, and a map with none present is not numeric.

### `_helpers.left_out_items`

```python
def left_out_items(
    source: Any,
    gate: ReplicateGate | None = None,
    *,
    split: str | None = None,
) -> tuple[tuple[str, str], ...]
```

``(("Pos02", "below 20 cells per frame"), ...)``: the chambers a split's
verdict took out of the level statistics, for ``active_exclusions(gate,
left_out_items(verdict, gate))``. ``source``: a
:class:`SparseChannelVerdict`, a :class:`SparseChannelPairs` or any iterable
of them (one split each). One entry per chamber, not per channel: a position
whose both channels left for one reason is one entry, and a position with a
sparse channel whose partner left with it says so. ``split`` keeps only that
split's chambers, for a verdict read over a table of several splits (the
coupled gate judges per split). Declared positions are
not here (``active_exclusions`` names them from the gate). Sorted;
empty when nothing left, so a figure then carries no new text.

**Args:**

- `source`: A `SparseChannelVerdict`, a `SparseChannelPairs`, or an iterable of them (one per split); ``None`` gives nothing.
- `gate`: The gate that made them, whose threshold each reason states; ``None`` (or anything that is not a `ReplicateGate`) writes "the minimum" instead.
- `split`: A split label (sanitised here) whose chambers alone are kept; ``None`` keeps every split, and ``""`` only the unsplit table's.

### `_helpers.level_coverage`

```python
def level_coverage(
    positions: Iterable[Any],
    level_map: Mapping[Any, Any],
) -> LevelCoverage
```

The ONE door for "does the sheet cover every position?".

``positions`` is what the caller is about to analyse; ``level_map`` is
``build_group_map``'s output. A position counts as covered when the map holds
a NON-MISSING value for it — an explicitly blank cell is not coverage, which
is the case a bare ``in`` test gets wrong.

Pass the set you will actually ANALYSE, not everything on disk: a runner that
reduces positions under ``--test`` must judge the reduced set, or it fails
over positions the run never opens.

**Args:**

- `positions`: The positions about to be analysed (the reduced set under ``--test``), keyed as *level_map* is.
- `level_map`: ``{position: level}`` from `build_group_map` (int keys); a blank or NaN value is not coverage.

### `_helpers.level_group_label`

```python
def level_group_label(value: Any) -> str
```

The text a level is GROUPED by — and the tick that names that group.

Every significance test groups rows by this string, so it must be
INJECTIVE over the levels present: two distinct numeric levels never share
a label (0.0001 and 0.0002 once both rendered ``0`` and merged into one
group). Hence the rule:

* missing (``None`` or a float NaN) → ``NA``;
* not convertible to a number (a medium, a strain pairing) → ``str(value)``
  verbatim, unstripped;
* an integral number → its integer digits (``0``, ``20``, ``1234567``; no
  exponent, and ``-0.0`` is ``0``);
* otherwise the 3-decimal form with trailing zeros removed, but ONLY when it
  reads back as exactly the same number (``2.5``, ``0.125``);
* otherwise the shortest round-trip text (``0.0001``, ``0.3333333333333333``).

Not :func:`level_label`, whose ``%g`` is a DISPLAY rule and is not injective
(12 and 12.0000001 both read ``12``); the two agree on every integer and
every exactly-representable ≤ 3-decimal level, which is every level the
corpus uses. Reconciling them is a separate change.

**Args:**

- `value`: One level: None, a number of any numeric type, numeric text, or other text.

### `_helpers.level_key`

```python
def level_key(value: Any) -> Any
```

Normalise one level for use as a DICT KEY (missing → None).

The single door for level-keyed lookups. A numeric level rounds to 6 places
so 12 and 12.000000001 land in the same bucket; a **categorical** level (a
medium name, a strain pairing) keeps its own string key.

Returning None for a non-numeric level — which a `float`-based normaliser
does — collapses *every* level into one bucket, and nothing raises: the
lookup simply serves the last-seen level's value for all of them. That is the
"no error, every level silently sharing one result" case of the categorical-axis
bug class. It shipped twice, because `growth_radius_analysis` and
`growth_radius_movies` each kept their own copy and only one was fixed — so
the movies rendered every strain pairing at one radius while the manifest
beside them listed six (measured on one experiment).

**Args:**

- `value`: One level, number or text; None, NaN and blank text give None.

### `_helpers.level_label`

```python
def level_label(value: Any, prefix: str = 'Cm') -> str
```

Human-readable label for one level of the grouping axis.

``f"Cm {v:g}"`` crashes with *Unknown format code 'g' for object of type
'str'* once the axis is categorical, which is how a Medium-grouped run died
in `growth_depth_analysis`. A numeric level keeps the old rendering exactly
(``Cm 12``); a categorical one is already self-describing, so it drops the
prefix rather than reading ``Cm brandX-M9``.

**Args:**

- `value`: One level of the grouping axis, number or text; blank text reads ``(unset)``.
- `prefix`: The word put before a numeric level (default ``"Cm"``); ``""`` gives the bare number. A text level never gets it.

### `_helpers.level_text`

```python
def level_text(value: Any, axis: GroupAxis | None) -> str
```

Display text for one level, named by the axis it is a level of.

``Cm 12`` on the Cm axis and when nothing is bound (every experiment from
before the factor model), so those read as they always have; the bare level
on any other axis (``37`` on a temperature, a medium's own name), because
:func:`level_label`'s default prefix would call a temperature a Cm dose. The one rule for a legend, tick, panel key or log line
that shows a level beside its axis.

**Args:**

- `value`: One level of the grouping axis, number or text.
- `axis`: The bound grouping axis (`group_axis`), or ``None`` (unbound).

### `_helpers.levels_are_dose`

```python
def levels_are_dose(values: Any) -> bool
```

Are these levels usable as an ordered numeric DOSE with a zero?

Grouping, counting, ANOVA, Tukey, CLD and box plots work on ANY axis and must
never be gated on this — named levels are exactly what those instruments are
for. What genuinely needs a dose is anything that normalises to the zero level
or places levels on a numeric x: a Greulich inhibition fit, an IC50, a
normalise-to-Cm0, a correlation-vs-dose line. Those skip with a stated reason.

A zero is required, not merely numeric: normalising to the zero-dose mean is
undefined without one, and a "dose axis" of 5/10/20 µM has no baseline. Pure
Python so this module keeps its stdlib-only import surface.

**Args:**

- `values`: The levels present, any iterable. One None, NaN or non-number makes the answer False, and so does an empty iterable.

### `_helpers.load_factors`

```python
def load_factors(
    source_dir: Path,
    config: dict | None = None,
    *,
    strains_path: Path | None = None,
    quiet: bool = False,
) -> FactorTable
```

Resolve every factor an experiment carries, plus its role bindings.

Read-only. Never raises for a malformed or absent sheet — an experiment with
no metadata resolves to an empty table, which callers treat as "group
ungrouped", the documented behaviour when a dimension is *wholly* absent.

``quiet`` keeps the sheet's warnings on ``table.warnings`` without logging
them: for a SECONDARY read (`growth_channels` asking which channels exist)
whose stage reports the sheet through its own read, so one stage does not log
the same per-position warning once per call. The strain registry's
lines are not logged either (`load_strains`).

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet (``Metadata.txt`` or ``samples.csv``) and, optionally, ``strains.csv``.
- `config`: The experiment config, or ``None``. ``channels.selected`` (less Phase) is what packed per-channel values are split onto, ``positions.mark_and_find_groups_detected`` adds a ``Group`` factor, and ``analysis.factors`` binds the roles (``group_by``, ``dose``).
- `strains_path`: A strain registry tried before ``strains.csv`` (see `load_strains`); ``None`` uses the default locations.
- `quiet`: True keeps the warnings on ``table.warnings`` without logging them, as described above; False logs each one.

### `_helpers.load_strains`

```python
def load_strains(
    source_dir: Path,
    extra_path: Path | None = None,
    *,
    quiet: bool = False,
) -> dict[str, dict[str, str]]
```

Strain properties keyed by the sheet's value **verbatim**.

The label is opaque on purpose: ``E. coli StrainA-GFP-resistant`` packs organism,
strain, fluorophore and resistance marker, and splitting it would need
vocabularies of known fluorophores and resistance markers plus a rule for the
remainder. Whole-string matching cannot mis-parse and costs one registry row
per variant.

**Args:**

- `source_dir`: The experiment's source directory; ``strains.csv`` is looked for there, then under its ``Growth_rates_analysis/``.
- `extra_path`: A strain registry file tried before those two; ``None`` uses only the default locations. The first file that exists wins, and an unreadable one gives an empty registry.
- `quiet`: True logs neither the number of strains loaded nor that the file could not be read: for a secondary read, whose stage logs both through its own (`load_factors`).

### `_helpers.log_declared_exclusions`

```python
def log_declared_exclusions(gate: ReplicateGate, stage: str) -> dict[str, str]
```

Name each declared exclusion WITH its reason in the run log, once per
stage, and return :func:`declared_exclusion_details` for ``details``.

**Args:**

- `gate`: The stage's gate; its ``excluded`` map is read.
- `stage`: The stage name that starts each warning.

### `_helpers.log_reporter_exclusions`

```python
def log_reporter_exclusions(
    excluded: Mapping[int, str] | None,
    stage: str,
) -> dict[str, str]
```

Name each reporter-only exclusion WITH its reason in the run log, once per
stage, and return :func:`reporter_exclusion_details` for ``details``.

**Args:**

- `excluded`: ``{position number: reason}`` (:func:`reporter_exclusions`).
- `stage`: The stage name that starts each warning.

### `_helpers.member_cell_identity`

```python
def member_cell_identity(
    exp_dir: Path,
    config: dict | None,
    analysis_dir: Path,
) -> tuple[dict[str, Any] | None, str]
```

A member experiment's identity for a cross-experiment reader:
``(record, source)``. The record its analyses wrote (``"record"``) when
present — what its figures were coloured and labelled by — else the door's
answer from its sheet now (``"sheet"``), else ``(None, "")``.

**Args:**

- `exp_dir`: The member experiment's source directory; its sample sheet is read only when no record is on disk.
- `config`: The member's experiment config, or ``None``, for that sheet read.
- `analysis_dir`: The member's ``Growth_rates_analysis/`` directory, where its ``cell_identity.json`` is looked for first.

### `_helpers.merged_style`

```python
def merged_style(styles: Iterable[Any]) -> Any | None
```

One style for a picture showing several positions, or ``None``.

What an image cut into chambers is drawn in when it is drawn whole: every
chamber's channel -> colour and label together. ``None`` when two of them
give one channel different looks (one colour cannot be true of both), or when
any has no style.

**Args:**

- `styles`: The positions' styles (`position_styles` values), ``None`` for a position the sheet does not bind.

### `_helpers.min_cells_per_frame`

```python
def min_cells_per_frame(config: Mapping[str, Any] | None) -> float
```

THE resolver for ``growth_analysis.min_cells_per_frame``, the threshold
every caller of :func:`drop_sparse_channels` passes.

``is None``, not ``or``: a user's 0 turns the gate off and must survive. No
config (a study aggregate, which has no single experiment's settings) gates
at the default; no corpus config overrides it (57 read).

**Args:**

- `config`: The experiment config, or ``None`` (the default, 20); ``growth_analysis.min_cells_per_frame`` is read.

### `_helpers.mixed_channels`

```python
def mixed_channels(record: Mapping[str, Any] | None) -> dict[str, list[str]]
```

``{channel: [cell types]}`` for each channel the record binds to MORE
than one cell type across the experiment's positions (a plate mixing
orientations). Empty on every corpus plate.

**Args:**

- `record`: A parsed identity record (`read_cell_identity`), or ``None`` (no channel is mixed). Rows with a blank label are not counted.

### `_helpers.name_axis_columns`

```python
def name_axis_columns(df: Any, axis: GroupAxis | None) -> Any
```

Rename the internal ``level`` columns to the bound factor's column name.

Applied at the WRITE boundary only. The runners carry ``level`` (with
``level_label`` and ``level_numeric``) as the internal working name; the name is
corrected once, where it becomes a durable artifact. On a Cm or unbound axis the
written name is ``cm_concentration``, as tables have always been written.

A no-op when none of the columns is present, so it is safe to apply to every
table a runner writes.

**Args:**

- `df`: The table about to be written (a pandas DataFrame); its ``level``, ``level_label`` and ``level_numeric`` columns are renamed in a returned copy. ``None`` is returned as is.
- `axis`: The bound grouping axis; ``None`` or a ``cm`` axis names the column ``cm_concentration``.

### `_helpers.no_strain_declared`

```python
def no_strain_declared(
    declared: dict[int, tuple[str, ...]] | None,
    pos_num: int | None,
    channel: str,
) -> bool
```

Does the sheet say this position holds NO strain in this channel?

The same question segmentation asks before it refuses to segment a channel, and
it has to be asked here too: the fluorescence images ARE acquired at a monoculture
position, so "the channel was never acquired" cannot see this case, and once
segmentation stopped writing masks there tracking read the pair as "images but no
masks" — its definition of a real failure.

**Args:**

- `declared`: ``{position: channels holding a strain}`` (`declared_channels`, `sheet_channel_declaration`); ``None`` or empty declares nothing, so the answer is False.
- `pos_num`: The position number; ``None``, or a position the sheet does not list, gives False.
- `channel`: The channel name; Phase is never declared strain-free.

### `_helpers.note_coupling`

```python
def note_coupling(
    log: Any,
    where: str,
    key: str,
    verdict: SparseChannelVerdict,
    notes: dict[str, str],
) -> None
```

The coupled gate's "not applied" reason for one split: a pair
is bound but no dose split is declared, so the partner is judged by nothing.
Said once per split, in the log and in ``notes[key]`` beside the sparse
gate's own note (`note_sparse`), under the one key every gating stage
reports, ``details["sparse_gate_notes"]``; the entry starts with
``COUPLED_NOTE_PREFIX`` so it names its gate. A second call for
the same key and reason adds nothing, so a stage that gates once per metric
or per figure says it once. `report_coupled` calls it; a stage that names
its coupled rows its own way calls it directly.

**Args:**

- `log`: The runner's logger, or ``None`` to record the note without a log line (a caller that logs once per key itself).
- `where`: The log-line prefix naming the stage and split.
- `key`: The split label the note is recorded under (``"root"`` for an unsplit run).
- `verdict`: A `drop_sparse_channels` verdict (``coupling`` is read).
- `notes`: The stage's per-split gate notes; mutated, the reason appended to ``notes[key]``.

### `_helpers.note_coupling_by_split`

```python
def note_coupling_by_split(
    log: Any,
    where: str,
    frame: Any,
    verdict: SparseChannelVerdict,
    notes: dict[str, str],
) -> None
```

`note_coupling` for each split ``frame`` holds, for a verdict drawn over
a table that spans splits: the key is the row's ``split_label`` as
written, ``"root"`` for a row with none (and for a table without the column).

**Args:**

- `log`: The runner's logger, or ``None`` to record without a log line.
- `where`: The log-line prefix naming the stage; the split is appended.
- `frame`: The pandas DataFrame the verdict was drawn over; its ``split_label`` column is read.
- `verdict`: That frame's `drop_sparse_channels` verdict.
- `notes`: The stage's per-split gate notes; mutated.

### `_helpers.note_sparse`

```python
def note_sparse(
    log: Any,
    where: str,
    key: str,
    verdict: SparseChannelVerdict,
    notes: dict[str, str],
) -> None
```

The sparse gate's own "could not run" reason for one split: no
count table, or a table without the cell-count column, so no position was
judged sparse. Said once per split, in the log and in ``notes[key]`` beside
the coupled gate's note (`note_coupling`), under the one key every gating
stage reports, ``details["sparse_gate_notes"]``; the entry starts with
``SPARSE_NOTE_PREFIX`` so it names its gate. A gate switched off
(``min_cells_per_frame`` 0) has no reason and adds nothing, as does a second
call for the same key and reason (a stage that gates once per metric).

**Args:**

- `log`: The runner's logger, or ``None`` to record the note without a log line (a caller that logs once per key itself).
- `where`: The log-line prefix naming the stage and split.
- `key`: The split label the note is recorded under (``"root"`` for an unsplit run).
- `verdict`: A `drop_sparse_channels` verdict (``applied`` and ``reason`` are read).
- `notes`: The stage's per-split gate notes; mutated, the reason appended to ``notes[key]``.

### `_helpers.note_sparse_by_split`

```python
def note_sparse_by_split(
    log: Any,
    where: str,
    frame: Any,
    verdict: SparseChannelVerdict,
    notes: dict[str, str],
) -> None
```

`note_sparse` for each split ``frame`` holds, for a verdict drawn over a
table that spans splits: keyed as `note_coupling_by_split` keys.

**Args:**

- `log`: The runner's logger, or ``None`` to record without a log line.
- `where`: The log-line prefix naming the stage; the split is appended.
- `frame`: The pandas DataFrame the verdict was drawn over; its ``split_label`` column is read.
- `verdict`: That frame's `drop_sparse_channels` verdict.
- `notes`: The stage's per-split gate notes; mutated.

### `_helpers.pair_gate`

```python
def pair_gate(
    min_cells: float | None,
    roles: Mapping[int, Mapping[str, str]],
    splits: Iterable[str],
    excluded: Mapping[int, str] | None = None,
) -> ReplicateGate
```

The count AND the pairing for a reader that holds an experiment's roles and
dose splits as data, not as a config (the warehouse's ``partner_below_min_cells``
column). ``excluded`` is the member's declared positions: a declared
chamber leaves before the pairing is judged, as in every runner, so it is never
also reported as a partner's casualty (the warehouse flag).

**Args:**

- `min_cells`: The cells-per-frame threshold; ``None`` gives 0, which turns the count off.
- `roles`: The experiment's ``{position: {channel: role}}`` (for example from `roles_of_identity_rows`).
- `splits`: The experiment's declared dose split tokens; empty means unknown, so no pair is judged.
- `excluded`: The member's declared ``{position number: reason}``; ``None`` declares nothing.

### `_helpers.position_has_channel`

```python
def position_has_channel(tiff_root: Path, pos: str, channel: str) -> bool
```

Was this channel ACQUIRED at this position?

A co-culture experiment can contain monoculture positions: on one
experiment, Pos01-15 are ``Prototroph + Auxotroph`` while Pos16-20 are ``Prototroph``
alone and carry no mCherry TIFFs at all. Tracking built a full
positions × channels cross product, so those five demanded mCherry masks
that could never exist and the stage returned rc=1 — aborting the chain on
an experiment where nothing was actually wrong.

The source TIFFs are the ground truth, and they separate the two cases the
guard must keep apart:

* no TIFFs  → the channel was never acquired here → **not applicable**, skip.
* TIFFs but no masks → segmentation did not run or failed → **a real
  failure**, and it must stay rc=1.

Absent a Tiff tree entirely (an imported/relocated experiment) every channel
is assumed present, so behaviour is unchanged rather than silently skipped.

**Args:**

- `tiff_root`: The experiment's Tiff tree root (``Tiff/``).
- `pos`: The position directory name (``Pos03``).
- `channel`: The channel directory name.

### `_helpers.position_number_of`

```python
def position_number_of(value: Any) -> int | None
```

One position cell as a number: ``2``, ``2.0``, ``"Pos02"`` — the scalar
twin of the column parser the declared-exclusion masks use.

**Args:**

- `value`: One position cell: an int, a float (``2.0``; NaN gives None) or a label such as ``"Pos02"``. A bool, or anything that does not parse, gives None.

### `_helpers.position_strains`

```python
def position_strains(
    source_dir: Path,
    config: dict | None = None,
) -> dict[int, list[str]]
```

``{position: [strain, ...]}``: the sheet's Species cell, split on
``" + "`` and otherwise verbatim (``E. coli StrainA-GFP-resistant``), in sheet
order.

What a viewer is told the cells ARE. Unlike `cell_identity` it binds nothing
to channels, so a position that door refuses still has its strains named.
Empty when the sheet has no Species column.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``, passed to the sheet reader (`load_factors`).

### `_helpers.position_styles`

```python
def position_styles(source_dir: Path, config: dict | None = None) -> dict[int, Any]
```

``{position: ExperimentStyle}`` — each position's colour/label vocabulary
from `cell_identity`, named by the preset it matches (else ``"custom"``).

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet (read through `cell_identity`).
- `config`: The experiment config, or ``None``, passed to `cell_identity`.

### `_helpers.prototroph_channel`

```python
def prototroph_channel(expt_config: str | None) -> str | None
```

Which fluorescence channel carries the prototroph under *expt_config*.

``None`` when the preset names no prototroph (``AuxAux``, the generic table,
unset) — a caller that needs one then REFUSES with the reason, never assumes.

**Args:**

- `expt_config`: A colour/label preset name (``ProtAux``, ``AuxProt``, ...), as `resolve_expt_config` gives it; ``None`` or any other name gives None.

### `_helpers.read_cell_identity`

```python
def read_cell_identity(analysis_dir: Path) -> dict[str, Any] | None
```

The `CELL_IDENTITY_RECORD` in *analysis_dir*, or None (absent/unreadable).

The cross-experiment readers (aggregate, warehouse) take a member's identity
from this record rather than re-deriving it from the member's sheet: the
record is what that member's analyses were coloured and labelled by.

**Args:**

- `analysis_dir`: The directory holding ``cell_identity.json`` (an experiment's ``Growth_rates_analysis/``). A missing or unreadable file, or one that is not a JSON object, gives None.

### `_helpers.replicate_gate`

```python
def replicate_gate(
    config: Mapping[str, Any] | None,
    *,
    read_sheet: bool = True,
    quiet: bool = False,
) -> ReplicateGate
```

The gate one experiment's runners pass to :func:`drop_sparse_channels` /
:func:`sparse_channel_pairs`. Raises :class:`DeclaredExclusionError` on an
unreadable declaration.

The roles come from the identity record the analyses were drawn by, else the
live sheet when a dose split is declared and ``read_sheet`` is True. A STATUS
read passes ``read_sheet=False``: it judges "armed" from what the analyses
were drawn with ([INV-21]: it reads, it decides no work), and the sheet reader
warns on the console, which `friendchip status --json` must not carry.

**Args:**

- `config`: The experiment config, or ``None``. It supplies the threshold (``growth_analysis.min_cells_per_frame``), the declared exclusions, the dose splits, and the source directory whose identity record (or sample sheet) gives the roles.
- `read_sheet`: False reads only the identity record, never the live sample sheet (the status read); True also reads the sheet when there is no record and a dose split is declared.
- `quiet`: True reads the sheet, where ``read_sheet`` lets it, and the declared exclusions without logging their warnings: the same roles and exclusions, so the same gate, for a VERIFIER whose stage logged them when it ran. ``read_sheet=False`` is not that: with no identity record it leaves the roles empty, a different gate from the one the run recorded.

### `_helpers.replicate_gate_record`

```python
def replicate_gate_record(gate: ReplicateGate) -> dict[str, Any]
```

What a resume / verification record fingerprints of the gate. The
declaration sits beside the threshold: a record that carried only the
threshold would call a stage "already done" after the user declared an
exclusion, and the declaration would never be honoured.

A key is present only when it applies, so every record written before it
existed still matches an experiment where it does not — adding a key
unconditionally would have called each one stale and re-measured, e.g., every
radius sweep in the corpus. ``excluded_positions`` is there when something is
declared; ``partner_gate`` (+ the splits it covers, and the sensitivity
threshold the baseline-relative outputs add) when the coupling is ARMED, i.e.
a pair is bound and a dose split declared.

**Args:**

- `gate`: The gate the stage ran with.

### `_helpers.report_coupled`

```python
def report_coupled(
    log: Any,
    where: str,
    key: str,
    verdict: SparseChannelVerdict,
    coupled_excluded: dict[str, list[str]],
    notes: dict[str, str],
) -> None
```

Name what the coupled gate did for one split, once, in the
run log and in the stage's ``details``: the rows a partner took out go to
``coupled_excluded[key]``; a pair that was bound but could not be judged (no
dose split known) goes to ``notes[key]`` beside the sparse gate's own note,
never silent. ``log`` is the runner's logger, ``where`` its log prefix.

**Args:**

- `log`: The runner's logger; both warnings go to it.
- `where`: The log-line prefix naming the stage and split, the split worded by `split_log_phrase` (e.g. ``"Depth analysis, split 'starved'"``).
- `key`: The entry this split is recorded under in *coupled_excluded* and *notes* (the split label, ``"root"`` for an unsplit run).
- `verdict`: The split's `drop_sparse_channels` verdict (``coupled`` and ``coupling`` are read).
- `coupled_excluded`: The stage's per-split ``coupled_excluded`` details; mutated, ``coupled_excluded[key]`` set when any row was coupled.
- `notes`: The stage's per-split gate notes; mutated, the "not applied" reason appended to ``notes[key]``.

### `_helpers.reporter_exclusion_details`

```python
def reporter_exclusion_details(excluded: Mapping[int, str] | None) -> dict[str, str]
```

``{"Pos10": reason}`` for a stage's ``details["reporter_excluded"]``: the
declaration, whether or not the stage's rows held that position.

**Args:**

- `excluded`: ``{position number: reason}`` (:func:`reporter_exclusions`); ``None`` gives ``{}``.

### `_helpers.reporter_exclusions`

```python
def reporter_exclusions(config: Mapping[str, Any] | None) -> dict[int, str]
```

THE resolver for ``acquisition.reporter_excluded_positions``:
``{position number: reason}``.

A position listed here keeps its growth, its tracks and every non-reporter
output; only its REPORTER readout (each reporter minus either background, and
the promoter activity built on it) leaves every pooled reporter statistic,
level summary and per-level reporter figure, which name it with the reason.
Its per-position reporter outputs stay, flagged. For a field-wide glow over
one position's fluorescence that leaves its Phase, and so its growth, fine.
Read whether or not ``acquisition.fluorescence_is_expression`` is on (a bad
entry is refused either way); a stage applies it only when there are
reporters.

Raises :class:`ReporterExclusionError` on exactly what
:func:`declared_exclusions` refuses: a non-list, an entry naming no
position, a blank reason, a position twice, or one not selected.

**Args:**

- `config`: The experiment config, or ``None`` (nothing excluded); ``acquisition.reporter_excluded_positions`` is read and checked against the file's ``positions.selected`` when that list is not empty, else against the positions on disk (a warning).

### `_helpers.reporter_row_mask`

```python
def reporter_row_mask(frame: Any, excluded: Mapping[int, str] | None) -> Any
```

Per row of ``frame``: is its position's reporter readout declared out
(:func:`reporter_exclusions`)? A boolean Series on ``frame``'s index; the
position is read as :func:`declared_row_mask` reads it.

**Args:**

- `frame`: A pandas DataFrame with a ``position_numeric`` or ``position`` column.
- `excluded`: ``{position number: reason}``; empty or ``None`` matches nothing.

### `_helpers.resolve_channel_scope`

```python
def resolve_channel_scope(
    config: Mapping[str, Any],
    positions: list[str],
    channels: list[str],
) -> tuple[list[tuple[str, str]], list[str], list[str]]
```

The ONE door for which channels apply at which position ([INV-11]).

Moved from ``tracking`` so ``lineage`` asks the same question: its
verifier counted a channel tracking had correctly skipped (a monoculture
position's never-acquired mCherry) as a lost job, and reported ``partial``.

Returns the same ``(jobs, not_acquired, missing_but_declared)`` triple to all
three, because the third element is the one a verifier must not re-derive
without: ``run`` fails on a declared-but-absent acquisition, and for a while
verification and the preview called ``applicable_channel_jobs`` WITHOUT
``multi_strain`` and threw the loss away. A position the sheet declares
two-strain but whose mCherry TIFFs are gone then failed the run and verified
``complete=True`` over the surviving GFP — and selecting only the lost channel
verified an empty scope as complete. A loss is reported, never certified.

**Args:**

- `config`: The experiment config; its source directory locates the Tiff tree and the sample sheet. With no source directory every position and channel is a job; with no Tiff tree every channel counts as acquired, except one the sheet declares absent at that position.
- `positions`: The position directory names (``Pos03``) the stage runs.
- `channels`: The channel names the stage runs.

### `_helpers.resolve_expt_config`

```python
def resolve_expt_config(
    config: Mapping[str, Any],
    source_dir: Path | str,
    section: str,
) -> str | None
```

The experiment type for ``section``: stage key → global → metadata sheet.

The single door for a four-line ``or`` chain that had been copied into eight
runners. Three of those copies dropped the ``config`` argument on the final
call, so on an experiment with no ``general.experiment_type`` they reported a
BOUND grouping axis as unbound (see `_read_experiment_type_from_metadata`) and
fell back to the generic channel colour table. The copies could not be kept in
step by review — they are identical bar the section name, which is exactly the
shape that drifts. Enforced by a rule in the maintainers' test suite.

**Args:**

- `config`: The experiment config; ``<section>.expt_config`` is read first, then ``general.experiment_type``.
- `source_dir`: The experiment's source directory. Its sample sheet gives the type when the config names none, and is always read, so a contradiction is warned about.
- `section`: The stage's config section name (for example ``growth_movies``), also the warning's prefix.

### `_helpers.resolve_pooled_axis`

```python
def resolve_pooled_axis(df: Any) -> tuple[GroupAxis, str | None]
```

The grouping axis a POOLED, cross-experiment frame varies, and its column.

The counterpart of :func:`group_axis`, which needs one experiment directory
and so cannot answer for a frame concatenated from several. Precedence:

1. :data:`AXIS_FACTOR_COLUMN` — recorded per row by ``growth_aggregate``.
   Authoritative, and the only source that names the FACTOR rather than
   inferring it from a column spelling.
2. the legacy ``chloramphenicol_concentration`` / ``cm_concentration``
   column via :func:`find_level_column` — every aggregate written before
   that column existed, all of which are Cm by construction.

Raises when the pooled roots disagree about what they varied: two different
treatments on one axis is not a comparison, and the failure is otherwise
silent (each root contributes its own level column, so every row is blank in
the other's and a reader that picks one analyses half the data).

Returns ``(axis, level_column)``. ``level_column`` is ``None`` when the frame
carries no level at all — the caller's cue to skip with a stated reason
rather than invent one.

**Args:**

- `df`: A frame concatenated from several experiments (a study aggregate), read for ``axis_factor`` and the level columns.

### `_helpers.resolve_pooled_dose`

```python
def resolve_pooled_dose(df: Any) -> tuple[GroupAxis | None, list[str]]
```

The dose axis a pooled frame's members bind, from :data:`DOSE_FACTOR_COLUMN`.

The dose counterpart of :func:`resolve_pooled_axis`, which answers for the
``group_by`` role. Returns ``(axis, unbound)``: ``unbound`` names the
acquisitions (``date[/microscope]``) whose rows bind no dose factor, and
``axis`` is the one factor the others bind, or ``None`` when none binds one.
The levels are the frame's :data:`DOSE_LEVEL_COLUMN`; the axis's ``values``
stay empty, as :func:`axis_from_factor_name` explains.

Raises ``ValueError`` when the members bind DIFFERENT dose factors (one
dose-response through two treatments is not a comparison), and when a row of
a member that binds one carries no level (partial metadata: a fit would
silently drop those rows).

**Args:**

- `df`: A frame concatenated from several experiments (a study aggregate), carrying :data:`DOSE_FACTOR_COLUMN` and :data:`DOSE_LEVEL_COLUMN`; its ``date`` and ``microscope`` columns name each member.

### `_helpers.roles_of_identity_rows`

```python
def roles_of_identity_rows(
    rows: Iterable[Mapping[str, Any]],
) -> dict[int, dict[str, str]]
```

``{position: {channel: role}}`` from :func:`identity_rows` (the warehouse's
``cell_identity`` rows, ``identity_role`` per position x channel).

**Args:**

- `rows`: Mappings with ``position``, ``channel`` and ``identity_role`` (a missing role reads ``""``), such as the warehouse's ``cell_identity`` rows.

### `_helpers.sample_sheet_is_legacy`

```python
def sample_sheet_is_legacy(source_dir: Path) -> bool | None
```

Is this experiment's sample sheet the LEGACY schema? ``None`` = no sheet.

The public form of :func:`_looks_legacy`, for callers that must not apply a
legacy-schema parser to a current-schema sheet. ``growth_analysis`` did
exactly that when deriving ``cm_concentrations.csv``: with no ``Sample`` or
``Treatment`` column to read it fell through to ``Carbon``, so on one
experiment the ``Cm`` column came out holding ``"Glucose"`` — a carbon
source filed as a drug dose.

**Args:**

- `source_dir`: The experiment's source directory, where ``Metadata.txt`` (else ``samples.csv``) is read; the first one present decides, and an unreadable one gives ``None``.

### `_helpers.sensitivity_gate`

```python
def sensitivity_gate(gate: ReplicateGate) -> ReplicateGate
```

``gate`` with the sensitivity threshold: the SAME door, so the coupling
comes with it by construction. Never looser than the user's own.

**Args:**

- `gate`: The run's gate (`replicate_gate` or `study_replicate_gate`); only its threshold changes, raised to 40 unless it is already higher.

### `_helpers.sheet_channel_declaration`

```python
def sheet_channel_declaration(config: Mapping[str, Any]) -> dict[int, tuple[str, ...]]
```

The sheet's per-position channel declaration, or empty when it cannot say.

Empty is the important half: absence of a declaration is not a declaration of
absence, so an experiment with no metadata behaves exactly as it did.

**Args:**

- `config`: The experiment config; its source directory locates the sample sheet and ``channels.selected`` names the channels looked for. No source directory, or a sheet that cannot be read, gives ``{}``.

### `_helpers.slug_for_factor_name`

```python
def slug_for_factor_name(name: str) -> str
```

The filename token for a factor, from its NAME alone.

The one door for the token: it slugs the QUANTITY (the name minus its unit
suffix, so ``Antibiotic_uM`` gives ``antibiotic``, not ``antibiotic_um``), and
the audit script once slugged the raw name and reported present files missing. A name, not a ``Factor``, so a ``factors.json`` reader can ask too.

**Args:**

- `name`: A factor name as the sheet spells it (``Antibiotic_uM``, ``Medium``); a recognised unit suffix is dropped before slugging.

### `_helpers.sparse_channel_pairs`

```python
def sparse_channel_pairs(
    analysis_dir: Path,
    split_token: str | None,
    gate: ReplicateGate,
) -> SparseChannelPairs
```

:func:`drop_sparse_channels` for a stage that pools LINEAGE tables per
level (``growth_time_analysis``, ``growth_depth_analysis``).

Those stages read per-position lineage tables, which carry no cell count;
the count is ``growth_analysis``'s, on the whole chamber's
``growth_data.csv`` under ``analysis_dir`` (read through the scope door,
``io.scopes.growth_data_csv``). It describes the whole channel, so one
answer serves every scope — the interface rows carry the same count on
purpose. ``split_token`` selects that split's rows (the root token, or
None, an unsplit table's).

A (position, channel) with no row here is KEPT, like a NaN count: no count
is not an empty chamber. A missing table is the count not running, said in
``verdict.reason``, never a pass — but a DECLARED position (the gate's) is in ``pairs`` whatever the table holds: the declaration is
config, not data. Measured on one drug split: a 2-cell chamber drew the
dose-0 depth profile at ~0.12 h⁻¹ near the mouth where the other four
chambers read ~0.002 (22 bins, 1,564 cell-frames).

**Args:**

- `analysis_dir`: The experiment's ``Growth_rates_analysis/`` directory; the whole-chamber ``growth_data.csv`` under it supplies the counts.
- `split_token`: The split's token; rows whose sanitised ``split_label`` matches it are read. ``None`` (or the root token ``__root__``) selects the rows with no split label, and a table without a ``split_label`` column is read whole.
- `gate`: The `ReplicateGate` to apply (`replicate_gate`); a bare number raises ``TypeError``.

### `_helpers.sparse_row_mask`

```python
def sparse_row_mask(
    frame: Any,
    pairs: frozenset[tuple[int, str]],
    *,
    channel_col: str = 'channel',
    only_channel: str | None = None,
) -> Any
```

Per row of ``frame``: does it belong to a sparse ``(position, channel)``
in ``pairs`` (:func:`sparse_channel_pairs`)? A boolean Series on
``frame``'s index.

The ONE row filter for the lineage-table gate, shared by depth, radius,
interaction_model and single_cell. The position is
read from ``position_numeric`` when present (the zero-padded ``position``
column of a radius table is a string), else ``position``, a number or a
``PosNN`` name either way; the channel from
``channel_col`` (``focal_channel`` for a radius matrix row). An unparseable
position is never sparse. ``only_channel`` restricts the match to that
channel's rows — interaction_model drops a sparse pair as RECEIVERS while
the other channel's rows at that position stay donors. A frame without the
columns, or no pairs, matches nothing.

**Args:**

- `frame`: A pandas DataFrame; ``None`` or empty matches nothing.
- `pairs`: The excluded ``(position number, channel)`` pairs (`sparse_channel_pairs`); an `ExcludedPairs` also matches its declared ``(position, "*")`` entries on every channel. Empty matches nothing.
- `channel_col`: The column holding the channel. When it is ``channel`` and a ``fluor_channel`` column exists, the pair is matched on ``fluor_channel``.
- `only_channel`: Match only rows whose *channel_col* is this channel; ``None`` matches every channel.

### `_helpers.split_skipped_channels`

```python
def split_skipped_channels(
    config: Mapping[str, Any],
    skipped: list[str],
) -> tuple[list[str], list[str]]
```

``(declared_absent, not_acquired)`` for the skips ``resolve_channel_scope`` returns.

``applicable_channel_jobs`` lumps both into one list (a caller unpacks three
values and the verifier must not drift, [INV-11]). A log that says "not
acquired" for a channel the sheet declares absent, while its Tiff exists, is
wrong, so the two are told apart here by the same rule, with
the declaration checked first as there. ``skipped`` entries are
``"PosNN/<channel>"``.

**Args:**

- `config`: The experiment config, whose sample sheet's channel declaration is read (`sheet_channel_declaration`).
- `skipped`: The skipped ``"PosNN/<channel>"`` entries (the ``not_acquired`` list of `resolve_channel_scope`).

### `_helpers.stamp_cell_identity`

```python
def stamp_cell_identity(frame: Any, record: Mapping[str, Any] | None) -> Any
```

*frame* with `IDENTITY_COLUMNS` filled per row from *record*, joined on
(position number, channel). Columns already present are replaced, so a
re-stamp always reflects the record; a row the record does not bind (or no
record) gets ``""`` — never a guess from the channel name.

**Args:**

- `frame`: A pandas DataFrame with ``position`` (a number or ``PosNN``) and ``channel`` columns. It is not modified; a new frame is returned. Without either column every identity column is ``""``.
- `record`: The identity record to join (`read_cell_identity`), or ``None`` (every identity column ``""``).

### `_helpers.stamp_declared_exclusions`

```python
def stamp_declared_exclusions(frame: Any, excluded: Mapping[int, str]) -> Any
```

``frame`` with ``DECLARED_FLAG_COLUMN`` (bool) and
``DECLARED_REASON_COLUMN`` (the reason, ``""`` when not declared) from
``excluded`` (``{position number: reason}``) — the flag + reason every
``growth_data.csv`` row carries, re-stamped by a study aggregate from each
member's current config. Overwrites any earlier stamp: the declaration is
config, and the current config is the truth.

**Args:**

- `frame`: A pandas DataFrame of growth rows with a ``position`` column; copied, not modified. ``None`` is returned as is.
- `excluded`: ``{position number: reason}``, the experiment's current declaration (`declared_exclusions`).

### `_helpers.stamp_dose_splits`

```python
def stamp_dose_splits(frame: Any, splits: Iterable[str]) -> Any
```

``frame`` with ``DOSE_SPLIT_COLUMN`` (bool): is the row's split one of
``splits`` (:func:`dose_splits`, sanitised tokens)? Re-stamped by a study
aggregate from each member's CURRENT config, like the declared exclusions, so
the coupled gate reads each row's own experiment.

**Args:**

- `frame`: A pandas DataFrame of growth rows; copied, not modified. Each row's split is read from ``split_label``. A row with no split, or a frame without that column, is stamped True when *splits* is non-empty and False otherwise.
- `splits`: The experiment's declared dose split tokens (`dose_splits`, already sanitised); empty means none declared.

### `_helpers.study_replicate_gate`

```python
def study_replicate_gate(min_cells: float | None = None) -> ReplicateGate
```

The gate for a study aggregate: the default threshold (no single
experiment's settings apply) and each row's own declaration, role and dose
split columns. ``min_cells`` overrides the threshold (the CLI's).

**Args:**

- `min_cells`: The cells-per-frame threshold; ``None`` uses the default, 20.

### `_helpers.unbound_identity`

```python
def unbound_identity(source_dir: Path, config: dict | None = None) -> dict[int, str]
```

``{position: why the sheet cannot bind it}`` — what `cell_identity` left out.

Only positions that DECLARE something (a Species or Culture value) and still
cannot be bound; a blank row declares nothing and is not listed. Each reason
names the fix. Read by `friendchip validate` (an error) and growth_analysis's
log, and recorded as ``unbound_reasons`` in `CELL_IDENTITY_RECORD`.

**Args:**

- `source_dir`: The experiment's source directory holding the sample sheet.
- `config`: The experiment config, or ``None``; ``channels.selected`` (less Phase) are the acquired channels strains are bound to, GFP and mCherry when it names none.

### `_helpers.unknown_declared_positions`

```python
def unknown_declared_positions(
    declared: Iterable[int],
    known: Iterable[int],
) -> list[int]
```

The declared positions *known* does not hold, sorted: THE test of "is
each position a declared exclusion names a real one?".

One rule for every place that checks a declared position list
(``growth_analysis.excluded_positions``,
``acquisition.reporter_excluded_positions``): the runners against the
positions the config file selects, the webapp against the positions the
same save selects, and, when the file selects none, the runners against the
positions on disk. An empty *known* holds nothing to check against, so
nothing is unknown.

**Args:**

- `declared`: The position numbers the declaration names.
- `known`: The position numbers they are checked against.

### `_helpers.without_sparse_pairs`

```python
def without_sparse_pairs(
    frame: Any,
    pairs: frozenset[tuple[int, str]],
    *,
    channel_col: str = 'channel',
    only_channel: str | None = None,
) -> Any
```

``frame`` minus the rows :func:`sparse_row_mask` matches — for a LEVEL
statistic only; per-position tables keep every row.

**Args:**

- `frame`: A pandas DataFrame; returned unchanged when ``None``, empty, or *pairs* is empty.
- `pairs`: The excluded ``(position number, channel)`` pairs (`sparse_channel_pairs`).
- `channel_col`: The column holding the channel, as in `sparse_row_mask`.
- `only_channel`: Drop only this channel's rows; ``None`` drops every matching channel.

### `_helpers.write_cell_identity`

```python
def write_cell_identity(
    source_dir: Path,
    config: dict | None,
    analysis_dir: Path,
) -> Path | None
```

Write `CELL_IDENTITY_RECORD`: the door's per-(position, channel) answer
(`cell_identity_record`). None when the sheet declares no cells.

**Args:**

- `source_dir`: The experiment's source directory, whose sample sheet is read.
- `config`: The experiment config, or ``None``; ``channels.selected`` (less Phase) names the acquired channels the strains are bound to, GFP and mCherry when it names none.
- `analysis_dir`: The directory ``cell_identity.json`` is written into, atomically (normally the experiment's ``Growth_rates_analysis/``).

### `_helpers.write_profile`

```python
def write_profile(table: FactorTable, analysis_dir: Path) -> Path
```

Record the resolved factors and role bindings beside the outputs.

Co-located on purpose: a result has to be traceable to the axis that produced
it, and a record kept only in config can drift from the outputs it describes.

**Args:**

- `table`: The resolved factors and role bindings (`load_factors`), written as its ``profile``.
- `analysis_dir`: The directory ``factors.json`` is written into, atomically (normally the experiment's ``Growth_rates_analysis/``).
