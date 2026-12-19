# Developer reference: `_helpers.scope`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Config / path / frame-range resolvers, output-dir constants, and the
base logging + progress primitives shared by every runner.

The dependency-free base of the _helpers package: depends only on the stdlib, so
every other submodule (io, compute, imaging, parallel) can import from it without
a cycle.

### `_helpers.ACCESSORY_MASK_TYPES`

```python
ACCESSORY_MASK_TYPES: tuple[str, ...] = ('binary', 'shadow')
```

The mask sets the accessory_masks stage writes; ``optical_flow.mask_types`` naming one of them is what makes the stage needed.

### `_helpers.ANALYSIS_DIR_NAME`

```python
ANALYSIS_DIR_NAME = 'Growth_rates_analysis'
```

### `_helpers.BIOMASS_WEIGHTED_GAP_PER_HOUR`

```python
BIOMASS_WEIGHTED_GAP_PER_HOUR = 0.01
```

|biomass-weighted - reported| above this (h^-1) is the signal that cell size or filamentation is steering a position's reported rate. A starting point, not a calibrated bound: the largest gap in one year's drug-split data was 0.007. Used by the agreement figure's band and data_quality's advisory, one number.

### `_helpers.BIOMASS_WEIGHTED_METRICS`

```python
BIOMASS_WEIGHTED_METRICS: dict[str, str] = ...
```

reported metric column -> its biomass-weighted twin column in growth_data.csv. The column spelling leads with the weighting (``growth_rate_biomass_weighted_ <sign>``) so the two sit together in a sorted header; the FILENAME token is ``<sign>_biomass_weighted`` (sign first, weighting second), which is what ``METRIC_TOKENS`` below yields — ``<descriptor>_<sign>_<weighting>_<split>``.

### `_helpers.BIOMASS_WEIGHTED_TOKEN`

```python
BIOMASS_WEIGHTED_TOKEN = 'biomass_weighted'
```

The WEIGHTING axis, orthogonal to the sign axis above. The reported rate counts every cell-frame once; the BIOMASS-WEIGHTED rate weights each window by the cell's area at the window's middle frame, so a filament holding three cells' biomass counts three times. Positions are still weighted equally afterwards, then dates — only the within-position mean changes. It is a CHECK beside the reported rate, never a replacement: the reported rate keeps its names and labels. Spelled out in full because ``weighted_per_track_*`` (a track-LENGTH-weighted median) and ``bw`` (box-and-whisker) are both taken.

### `_helpers.CELL_NUMBER_COLUMNS`

```python
CELL_NUMBER_COLUMNS: tuple[str, ...] = ...
```

### `_helpers.CELL_NUMBER_METRIC`

```python
CELL_NUMBER_METRIC = 'growth_rate_cell_number_all_windows'
```

The CELL-NUMBER growth rate: d ln N/dt, the rate the NUMBER of cells grows at, measured without a single division call. N = biomass / mean cell size, so d ln N/dt = (biomass-weighted rate) - d ln(mean cell area)/dt. It equals the biomass-weighted rate whenever the mean cell size is steady, exceeds it when cells divide faster than they grow (reductive division after a shift-down) and falls short of it while they elongate. Division COUNTS cannot give it: recorded ones over-count everywhere and validated ones still over-count under the drug. Two choices, both the user's: computed over the WHOLE channel, unfiltered — the mean cell area needs every cell, so the biomass rate it pairs with must be the unfiltered one too, and in a proximity-filtered co-culture it therefore differs from ``growth_rate_biomass_weighted_all_windows``; and all-windows only, because a number rate has no positive-only counterpart. A CHECK beside the reported rate, never a replacement, as the biomass-weighted rate is.

### `_helpers.CELL_PROP_COLUMNS`

```python
CELL_PROP_COLUMNS = ...
```

The per-cell property columns lineage writes: all of them, or none under `SKIP_CELL_PROPS_KEY`. A table holding none of them was built with it on.

### `_helpers.CHAMBER_NUMBER_BASE`

```python
CHAMBER_NUMBER_BASE = _names.CHAMBER_NUMBER_BASE
```

Several chambers on one image: chamber k of acquired position NN is named ``PosNN-kk`` (``Pos02-02``) and numbered CHAMBER_NUMBER_OFFSET + NN x CHAMBER_NUMBER_BASE + k (10202); both convert by arithmetic (`io.names.position_name` / `parse_position_index`). Its ``crop_stabilisation.positions`` entry names the acquired position as ``source``; the raw TIFFs, the frame clock and the export record are the source's. An image with chambers is not itself analysed.

### `_helpers.CHAMBER_NUMBER_OFFSET`

```python
CHAMBER_NUMBER_OFFSET = _names.CHAMBER_NUMBER_OFFSET
```

### `_helpers.CHANNEL_SPLIT_EXCLUDES`

*Defined in `friendchip.io.splits`.*

```python
CHANNEL_SPLIT_EXCLUDES = ...
```

Subdirectories under a channel dir that are NOT split directories — the ONE set every split walker uses (`_discover_midap_dirs` had its own, which disagreed on tracking_output_backup, masks and meta).

### `_helpers.COLOUR_PRESETS`

```python
COLOUR_PRESETS: tuple[str, ...] = ('ProtAux', 'AuxProt', 'AuxAux', 'AuxAuxSwapped')
```

The two-colour presets: Phase there is the whole chamber, both strains together. Every role preset, the ONE list of them: the CLI's ``--expt-config`` choices, the webapp's preset options and the notebooks' colour tables are held to it (`ColourPresetsAreListedOnceTests`) — AuxProt was missing from five copies.

### `_helpers.CONFIG_CHOICES`

```python
CONFIG_CHOICES: dict[str, tuple[str, ...]] = ...
```

The valid values of each enumerated config key a stage reads, stated ONCE: the stage resolves through `config_choice`, and the webapp's save path imports the same set. A hand-edited typo used to reach the runner as a raw string, and two of these ran their NON-default branch on it: `optical_flow.pairing_mode` anything but "paired" ran unpaired, and `growth_of.analysis_type` anything but "multi" ran the single-ROI analysis.

### `_helpers.CULTURE_COLOURS`

```python
CULTURE_COLOURS: dict[str, tuple[str, ...]] = {'prototroph': ('#800080',), 'auxotroph': ('#B3B300', '#4D4DB3')}
```

COLOUR FOLLOWS THE CELL TYPE: the built-in "Culture type -> colour" table, keyed by the sheet's Culture word (folded to `prototroph` / `auxotroph` where it names one). Two cells of one type in a chamber take the colours in order of their strain names. A Culture word with no entry — another lab's vocabulary, a type past the list — falls back to the FLUOROPHORE's colour.

### `_helpers.ChannelPalette`

```python
class ChannelPalette(dict)
```

Fields:

```python
labels: dict[str, str]
```

Channel -> colour (a plain ``dict`` to every reader) that also carries
each channel's LEGEND label, so a figure handed only the colour map can
name the cell type its colour stands for — `channel_legend`.

### `_helpers.ConfigRefusedError`

```python
class ConfigRefusedError(ValueError)
    # constructor: __init__(message: str) -> None
```

A config value every reader refuses, named in the message.

A `ValueError`, so a stage's own refusal catches it as before. Its own class
because a verifier returns the message as one of its verdict's complaints,
where it reads like any other: inside `recorded_config_refusals` each one
raised is noted, so `friendchip verify` can tell "the config is refused"
from "the outputs are wrong".

### `_helpers.DEFAULT_CHAMBER_DEPTH_UM`

```python
DEFAULT_CHAMBER_DEPTH_UM = 60.0
```

Nominal chamber depth (µm) when ``chamber.chamber_depth_microns`` is unset.

### `_helpers.DEFAULT_DISTANCES_MICRONS`

```python
DEFAULT_DISTANCES_MICRONS = (5.0, 10.0, 15.0)
```

The partner distances (µm) the proximity measurements answer for, absent any config. Read by `proximity` (the per-cell-frame table) and the radius sweep's fixed-distance bundles, so the two measure the same radii.

### `_helpers.DEFAULT_FLUOR_CHANNELS`

```python
DEFAULT_FLUOR_CHANNELS: tuple[str, ...] = ('GFP', 'mCherry')
```

The two fluorescence channels every growth analysis defaults to.

### `_helpers.DEFAULT_FLUX_LINE_DEPTH_FRAC`

```python
DEFAULT_FLUX_LINE_DEPTH_FRAC = 0.3
```

### `_helpers.DEFAULT_INTERFACE_THRESHOLDS`

*Defined in `friendchip.config.store`.*

```python
DEFAULT_INTERFACE_THRESHOLDS: dict[float, float] = {5.0: 0.1, 10.0: 0.2, 15.0: 0.3}
```

The share of a cell's disk the partner must cover for the cell to be AT the interface at each distance (µm), absent any config. CHOSEN by the user 2026-10-01: roughly the closest QUARTER of cells at every distance, each value the partner fraction that keeps that quarter, rounded. One cut for every distance would not do: a wider disk holds more of the cell's own colony, so a uniform cut admits cells ever deeper in it as the distance grows, and the interface population would change with the distance it is drawn at.

### `_helpers.DISTANCE_DIR`

```python
DISTANCE_DIR = 'distance'
```

### `_helpers.ExperimentStyle`

```python
class ExperimentStyle(str)
```

Fields:

```python
table: dict[str, dict[str, str]]
figure_colours: dict[str, str]  # Lower-cased channel -> colour that outranks the table and the presets: Phase drawn as the cells, and a reporter in its movie colour (`figure_colour_overrides`). Empty on every co-culture.
groups: dict[str, dict[str, str]]  # On a plate mixing orientations, each (channel, cell type) group's ``{"label", "color"}`` (`factors.cell_group_looks`), keyed as the group is spelled (``GFP-Prototroph``), and the bare mixed channel's; `channel_style` and `channel_color_map` answer for them. Empty on every other.
```

The colour/label vocabulary of one experiment, built from its sheet.

A ``str`` (the derived preset name — one of `COLOUR_PRESETS` when the
identity matches one, else ``"custom"``) so every runner that compares,
logs or records ``expt_config`` keeps working, carrying ``table`` — the
per-channel `identity_table` — which `_get_channel_metadata` reads first.
Built by `factors.resolve_expt_config`; never constructed by a runner.

### `_helpers.FAMILY_COLOURS`

```python
FAMILY_COLOURS: dict[str, str] = ...
```

A spectral family's colour, for a channel whose name spells a family but no fluorophore above: ``Green`` / ``Red`` (the shipped demo's neutral names), ``mScarlet``, ``Cy5``. Without it two such channels with no Culture word drew grey and grey.

### `_helpers.FILE_POSITIONS_KEY`

```python
FILE_POSITIONS_KEY = '_file_positions_selected'
```

Runtime-only config key the CLI sets beside a ``--positions`` override: the ``positions.selected`` list the config FILE holds, which the override replaced for this run. Also listed in ``config.store.RUNTIME_ONLY_KEYS`` (stripped at the write primitive), spelled twice because this submodule is stdlib-only.

### `_helpers.FIT_STATUS_OK`

```python
FIT_STATUS_OK = 'fit ok'
```

--------------------------------------------------------------------------- THE RESULT-USABILITY CONTRACT — defined once here, honoured by every consumer of a Greulich fit: this runner's MIC bar, its MIC markers and its CLI summary, and `growth_database`'s `v_ic50_across_dates`.  `fit_greulich` deliberately keeps finite numbers on a refused fit, because a refusal is a *diagnostic worth reading*, not an error: an interaction between strains can make a dose response non-monotone, which is why the monotonicity guard refuses rather than fits. Those numbers belong in the CSV and NOWHERE in a potency summary; presenting one as an ordinary MIC bar reports a response the model does not describe as a drug potency.  An unconstrained fit is a third state, not a second one: the model may be right and the data merely thin, so its estimate is PROVISIONAL — drawn and reported, marked as such, and never averaged in with well-determined ones.

### `_helpers.FIT_STATUS_UNCONSTRAINED`

```python
FIT_STATUS_UNCONSTRAINED = 'unconstrained:'
```

### `_helpers.FLUOROPHORE_COLOURS`

```python
FLUOROPHORE_COLOURS: dict[str, str] = ...
```

The fluorophore colours a cell falls back to (and a channel with no declared type takes): green GFP, red mCherry; common others by their emission; any other name grey.

### `_helpers.FORCE_KEY`

```python
FORCE_KEY = '_force_recompute'
```

Also listed in `config.store.RUNTIME_ONLY_KEYS`, which strips it at the write primitive so a `--force` run cannot persist it. Spelled twice because this submodule is stdlib-only by contract; a rule in the maintainers' test suite pins the two equal.

### `_helpers.FRAME_REPORTER_BACKGROUNDS`

```python
FRAME_REPORTER_BACKGROUNDS: tuple[str, ...] = ...
```

The backgrounds of `REPORTER_BACKGROUNDS` that are one number per frame, the whole field's: what data_quality's switch detector reads as a frame-wide disturbance. ``local`` and ``band`` vary per cell, so they are not.

### `_helpers.GrowthOfGeometry`

```python
class GrowthOfGeometry(NamedTuple)
```

Fields:

```python
analysis_type: str
roi_config: list[int] | None
h_slices: int
v_slices: int
margin: int
depth_frac: float
```

growth_of's analysis geometry, resolved once.

### `_helpers.LEGACY_CROPPED_TIFF_DIR`

```python
LEGACY_CROPPED_TIFF_DIR = 'Tiff_crop_stab'
```

The output of the legacy crop scripts: frames already cropped and stabilised.

### `_helpers.LEGACY_TRACKING_DIR_NAME`

```python
LEGACY_TRACKING_DIR_NAME = 'segmentation_and_tracking'
```

### `_helpers.LINEAGE_CSV_NAME`

*Defined in `friendchip.runners._helpers.lineage_outputs`.*

```python
LINEAGE_CSV_NAME = 'track_output_strack_updated.csv'
```

The per-channel lineage table every growth analysis reads.

### `_helpers.LINEAGE_DIR_NAME`

*Defined in `friendchip.io.splits`.*

```python
LINEAGE_DIR_NAME = 'lineage'
```

### `_helpers.MAX_CHAMBERS_PER_IMAGE`

```python
MAX_CHAMBERS_PER_IMAGE = _names.MAX_CHAMBERS_PER_IMAGE
```

The most chambers one image can be cut into: k runs 1 to this.

### `_helpers.METRIC_TOKENS`

```python
METRIC_TOKENS: dict[str, str] = ...
```

The two growth trajectories write the SAME base filenames, so they need a discriminator. Spell it the way ``plots/`` always has — ``growth_rates_positive_only_<split>.png`` / ``growth_rates_all_windows_…`` — rather than with the raw column name, which says "growth rate" twice in names that already contain it.

### `_helpers.MIN_CORROBORATED_CELLS`

```python
MIN_CORROBORATED_CELLS = 3
```

Fewer called (or tracked) cells of a colour than this in a frame is not a population — noise, or the last stragglers of a washout. Segmentation's `gfp_derivation.min_corroborated_cells` default and growth_analysis's presence threshold are the SAME number by construction.

### `_helpers.NON_STRAIN_CHANNELS`

```python
NON_STRAIN_CHANNELS: frozenset[str] = ...
```

Channels that hold no strain: the transmitted-light references. They carry no strain identity on a co-culture, so a growth analysis drops them — but they are dropped only when something else is left, because on a label-free experiment the strain channel IS one of these (see ``growth_channels``).

### `_helpers.NOT_ACQUIRED_KEY`

```python
NOT_ACQUIRED_KEY = 'not_acquired'
```

The bio2tiff export record's per-entry key for a channel's frames the microscope did not acquire (a loop a mixed-cadence file skipped), as runs.

### `_helpers.OPTICAL_FLOW_METHOD`

```python
OPTICAL_FLOW_METHOD = 'farneback'
```

### `_helpers.OTHER_CULTURE_COLOURS`

```python
OTHER_CULTURE_COLOURS: tuple[str, ...] = ('#E69F00', '#56B4E9', '#009E73', '#D55E00', '#CC79A7', '#0072B2')
```

A Culture word with no `CULTURE_COLOURS` entry — another lab's vocabulary, a neutral sheet's "Type A + Type B" — takes these, one per (type, copy) in the order the types first appear on the sheet (`other_culture_slots`), so two such types are never drawn in one colour: without it both fall to the same grey when their channels are named Green and Red. Okabe-Ito hues, chosen apart from the role colours (purple, yellow, indigo), the fluorophore green/red that means "role not declared", and Phase's grey. Past the list a type falls back to its fluorophore's colour.

### `_helpers.PHASE_CELLS_COLOUR`

```python
PHASE_CELLS_COLOUR = '#6FA8DC'
```

Phase drawn as the cells themselves on an experiment with no fluorescence: a soft blue, because the chamber-average grey read as "no data" on every plot and growth movie of a single-strain run. The paler #A7C7E7 was tried first and was faint on a white plot. With a fluorescence channel Phase takes that channel's movie colour instead.

### `_helpers.PHASE_CHAMBER_LABEL`

```python
PHASE_CHAMBER_LABEL = 'Chamber average'
```

How a figure names the Phase trace under a two-colour preset.

### `_helpers.PHASE_COLOUR`

```python
PHASE_COLOUR = '#7F7F7F'
```

The colour of a Phase channel drawn as the CHAMBER AVERAGE beside coloured strains (Phase as the cells takes `PHASE_CELLS_COLOUR` or a reporter's movie colour). It was black, which works for a line and not for a box: on the first label-free experiment the growth-rate box plot was a solid black rectangle with its median line invisible. A mid grey reads as a line, shows the median as a fill, and is still no strain's colour.

### `_helpers.PLOTS_DIR_NAME`

```python
PLOTS_DIR_NAME = 'plots'
```

The experiment-level growth-rate summary figures, under Growth_rates_analysis/. `growth_movies` writes the raw-rate family here and `growth_model` the normalised one, so the name is shared and lives here rather than in either runner. The directory stays where it is; what moved is which figures land in it.

### `_helpers.POSITIONS_SELECTED_KEY`

```python
POSITIONS_SELECTED_KEY = 'positions_selected'
```

The record key (and `StageResult` details key) naming the positions a run read when ``positions.selected`` left a tracked position out.

### `_helpers.POSITION_LABEL_COLUMN`

```python
POSITION_LABEL_COLUMN = 'position_label'
```

The display column written beside a table's integer position column, which carries the identity: ``Pos02-02`` for a chamber, ``Pos01`` for a plain position. Never a sort key, never parsed back.

### `_helpers.PRESENCE_SMOOTHING_FRAMES`

```python
PRESENCE_SMOOTHING_FRAMES = 9
```

The presence window is read off a centred rolling MEDIAN of the per-frame count over this many frames. Measured 2026-09-06 on a co-culture experiment of 2026-08-27, Pos02 (the observed washout, median 2 tracked mCherry cells/frame): on the raw count, sporadic frames holding 3-4 stragglers put the last present frame at 598 of 600; over 9 frames it reads 320, which is where the derivation's own per-frame record says the population ended (present at 300, gone by 325). Populated positions are unchanged at 5, 9 and 15; 5 still let one spike through (599).

### `_helpers.PRE_CALIBRATION_INTERFACE_THRESHOLD`

*Defined in `friendchip.config.store`.*

```python
PRE_CALIBRATION_INTERFACE_THRESHOLD = 0.1
```

The uniform cut every interface scope used before the per-distance calibration — a movie colouring default, never calibrated. A config still holding exactly this scalar is converted to the per-distance default (schema 7).

### `_helpers.PositionSelection`

```python
class PositionSelection(NamedTuple)
```

Fields:

```python
entries: list[tuple[int, Path]]  # ``(number, where it is read)`` the run reads, sorted by number, before any test-mode cut: the ``Tracking/PosNN`` dir, or the table itself for a selection over a table's rows (`table_position_selection`).
selected: list[int]  # ``positions.selected`` as numbers; empty when nothing is selected.
narrowed: bool  # True when the selection leaves a tracked position out.
labels: Mapping[int, str] | None = None  # ``{number: shown name}`` for a chamber (``Pos02-02``); a number absent here is shown plain.
```

The tracked positions a whole-experiment analysis reads, and why.

Built only by `analysis_positions`, the one door the stages that read every
tracked position share for run AND verify ([INV-11]).

#### `_helpers.PositionSelection.shown`

```python
def shown(numbers: Iterable[int]) -> str
```

``numbers`` as a reader sees them, joined: ``"Pos01, Pos02-02"``.

**Args:**

- `numbers`: Position numbers, in the order to name them.

#### `_helpers.PositionSelection.numbers`

```python
@property
numbers: list[int]
```

The position numbers read, sorted.

#### `_helpers.PositionSelection.record`

```python
def record() -> dict[str, list[int]]
```

What a job record adds: the positions read, only when narrowed, so an
all-positions selection (which bio2tiff writes into every config) moves
no existing record, and a record from another selection reads stale.

#### `_helpers.PositionSelection.moved_from`

```python
def moved_from(record: Mapping[str, Any]) -> str | None
```

Why a record a run wrote (holding its `record`) was written under
another ``positions.selected`` than this one, else None. A record without
the key was written from every position, as is any record from before it.

**Args:**

- `record`: The run or skip record, as read from its JSON file.

#### `_helpers.PositionSelection.requested`

```python
def requested(*, test: bool, analysed: Iterable[int]) -> list[int]
```

The positions a run was asked for, for `report_positions_without_data`:
the selection plus what was found (a selected position with no
``Tracking/PosNN`` dir counts as asked for), except under ``test``,
whose cut to ``analysed`` is deliberate.

#### `_helpers.PositionSelection.note`

```python
def note() -> str
```

The sentence a narrowed run's message carries; empty otherwise.

#### `_helpers.PositionSelection.refusal`

```python
def refusal(tracking_root: Path, *, noun: str = 'tracked position under') -> str | None
```

Why the run cannot go on: a selection that names no tracked position
(``noun`` says what was looked in: a table's selection names no
``"position of"`` it).

### `_helpers.ProgressCallback`

```python
ProgressCallback = Callable[[str], None]
```

### `_helpers.RADIUS_ANALYSIS_DIR`

```python
RADIUS_ANALYSIS_DIR = 'radius_analysis'
```

growth_radius_analysis output roots under Growth_rates_analysis/.

### `_helpers.RAW_LINEAGE_CSV_NAME`

*Defined in `friendchip.runners._helpers.lineage_outputs`.*

```python
RAW_LINEAGE_CSV_NAME = 'track_output_strack.csv'
```

The per-channel table the lineage stage writes, before growth_analysis adds its rates (`LINEAGE_CSV_NAME` is that table plus the rates).

### `_helpers.RENDERER_SLOTS`

```python
RENDERER_SLOTS = ('A', 'B')
```

The two-panel renderer's slots (growth_movies' movies, growth_analysis's per-position histograms, growth_radius_movies' interface movies): a DRAW ORDER and nothing else — slot A's cells are drawn over slot B's. Which channel fills which slot is `renderer_slots`'s decision, and a slot's colour is the colour of the channel in it (`slot_style`), never the slot's.

### `_helpers.REPORTER_BACKGROUNDS`

```python
REPORTER_BACKGROUNDS: tuple[str, ...] = ('gap', 'outside', 'local', 'band')
```

The backgrounds a reporter's cell reading can be taken against, all measured by lineage and none chosen here: ``gap`` is the median of the in-crop pixels no segmented cell covers, one number per frame (it collects neighbours' light, so it errs high and rises with the signal); ``outside`` is the uncropped frame beyond the crop rectangle, one number per frame (it misses whatever fills the chamber); ``local`` is per cell, the mean of the cell-free pixels in a box around it, so a field that varies across the chamber is not read as expression (it takes in a bright cluster's own light, so it reads a clustered bright cell low); ``band`` is per cell, the median of the cell-free in-chamber pixels in a band of chamber depth centred on the cell, across the chamber, which follows the field without being carried by one cluster. Every reporter view is drawn and tabulated against EACH until a no-cell control settles which is right. The first is the default wherever one is picked (`movies.channels.*.paint_background`), so a new one goes last.

### `_helpers.ROLE_NOT_DECLARED`

```python
ROLE_NOT_DECLARED = '(role not declared)'
```

What a channel the sample sheet does not bind to a role is called on a figure: its fluorophore and this, never a guessed role.

### `_helpers.SEGMENTATION_DIR_NAME`

```python
SEGMENTATION_DIR_NAME = 'Segmentation_masks'
```

### `_helpers.SHARED_DISTURBANCE_SHARE_COLUMN`

```python
SHARED_DISTURBANCE_SHARE_COLUMN = 'shared_disturbance_window_share'
```

growth_data.csv: the share of the row's windows that hold a shared disturbance, a frame where at least `DISTURBANCE_SHARE` of the positions jumped at once (`timeline.shared_disturbances`). 0 does not rule out a jolt in this chamber alone; NaN, nobody could look.

### `_helpers.SKIP_CELL_PROPS_KEY`

```python
SKIP_CELL_PROPS_KEY = 'lineage.skip_cell_props'
```

The lineage setting that leaves the per-cell size, shape and intensity columns out of the lineage tables.

### `_helpers.ScopedTableInAnalysisRoot`

```python
class ScopedTableInAnalysisRoot(ValueError)
```

A table with a ``scope`` column was given by path where its per-scope
output would land in an experiment's ``<scope>/`` directories; nothing was
written or removed.

### `_helpers.TRACKING_DIR_NAME`

```python
TRACKING_DIR_NAME = 'Tracking'
```

### `_helpers.TRACKING_OUTPUT_DIR`

*Defined in `friendchip.io.splits`.*

```python
TRACKING_OUTPUT_DIR = 'tracking_output'
```

Tracking's own output directory under a channel dir (spelled once; scope re-exports).

### `_helpers.UnscopedTableInAnalysisRoot`

```python
class UnscopedTableInAnalysisRoot(ValueError)
```

A scope-less table was given by path where its output would land in an
experiment's analysis directory; nothing was written or removed.

### `_helpers.WHOLE_CHANNEL_BIOMASS_METRIC`

```python
WHOLE_CHANNEL_BIOMASS_METRIC = 'growth_rate_biomass_weighted_whole_channel'
```

growth_data.csv columns the rate is published with: the rate, the drift of the mean cell size that separates it from the biomass rate, and that size at the two ends of the split so a reader sees what the drift was. The biomass-weighted rate the cell-number rate is built on: every window of the channel, NOT the proximity-filtered ``growth_rate_biomass_weighted_all_windows``. Published beside it because the filtered column next to the whole-channel number rate reads as a division gap that is not there — on one auxotroph chamber in a drug split the filter alone moves 0.030 to 0.070.

### `_helpers.WITHOUT_SHARED_DISTURBANCE`

```python
WITHOUT_SHARED_DISTURBANCE: dict[str, str] = ...
```

``{headline rate: the same rate without those windows}``, the sensitivity beside it; like `BIOMASS_WEIGHTED_METRICS`, no stage fits or tests these.

### `_helpers._MASK_PRODUCER`

```python
_MASK_PRODUCER: dict[str, str] = ...
```

### `_helpers._MASK_SUFFIX_MAP`

```python
_MASK_SUFFIX_MAP: dict[str, str] = ...
```

### `_helpers._chamber_depth_um`

```python
def _chamber_depth_um(config: Mapping[str, Any]) -> float
```

Nominal chamber depth (µm). ``is None`` fallback so a set value survives.

### `_helpers._chamber_orientation`

```python
def _chamber_orientation(
    config: Mapping[str, Any],
    pos_name: str,
) -> tuple[str, float] | None
```

Resolve ``(opening_side, crop_height_px)`` for a position, or ``None``.

The chamber is a dead end with ONE opening, and which edge it is varies per
position. The opening is the edge AWAY from the stabilisation rectangle: that
rectangle is drawn over the etched position-label band, which sits at the closed
end, so a stab rect above the crop (smaller y-centre) means the chamber opens
downward. Confirmed on one experiment's chambers of both orientations — one
resolves "bottom" and its neighbour "top", and each agrees with the direction
its tracked cells actually drift. (An earlier version of this docstring said the opening was the side the
stab rect sits toward, which is the opposite of what the code does and of what
the data shows.) Returns ``None`` — the caller skips the position, never guesses
— when either rectangle is missing, degenerate, or the two y-centres coincide.

Callers: the depth door (``_opening_depth_um`` / ``_depth_um``, through which
growth_depth_analysis, partner_effect and single_cell_analysis report depth),
single_cell_analysis's exit test, optical_flow's frame sheets and kymograph,
and ``growth_of`` (which may only count biomass flux across the OPEN side;
the other three are walls where the true flux is zero).

### `_helpers._clear_stale_outputs`

```python
def _clear_stale_outputs(
    out_dir: Path,
    globs: Iterable[str],
    *,
    keep: Callable[[Path], bool] | None = None,
) -> None
```

Remove a runner's own prior output files from *out_dir* (best-effort).

The ONE door for "clear what the last run left". Only files matching the
caller's own ``_OUTPUT_GLOBS`` (widened by :func:`_stale_patterns`) are
removed, so an unrelated file a user placed in the directory is untouched.

Call it after the work has succeeded and before the writes, so a failed run
never wipes a prior good one — and once per output directory, not once per
metric, or the second metric's clear deletes the first metric's files.

``keep`` is the OUT-OF-SCOPE guard, and it exists because a position-scoped
``growth_radius_movies`` run once deleted every other position's movies, having read "did not produce this run" as "stale". For anything the
run was not asked to produce the correct answer is *unknown — leave it
alone*, so a runner whose scope can be narrowed (a metric, a channel, a
position) passes a predicate returning True for a matched file it must not
touch. Omit it when the run always covers the whole family.

### `_helpers._collect_masks`

```python
def _collect_masks(channel_dir: Path, mask_suffix: str) -> list[Path]
```

Return mask files sorted by frame number, deduplicated.

### `_helpers._crop_roi_from_config`

```python
def _crop_roi_from_config(
    config: Mapping[str, Any],
    pos_name: str,
) -> tuple[int, int, int, int] | None
```

Return (x, y, w, h) from config crop_stabilisation rect, or None.

### `_helpers._depth_from_y`

```python
def _depth_from_y(y_px: Any, opening_side: str, crop_height_px: float) -> Any
```

Depth INSIDE THE CROP, in pixels, from the imaged opening edge, given the
raw (crop-relative) centroid-y and the opening side. Not anchored to the true
chamber mouth: a reported depth adds ``depth_offset_um`` through
``_opening_depth_um`` / ``_depth_um``.

### `_helpers._depth_um`

```python
def _depth_um(
    config: Mapping[str, Any],
    pos_name: str,
    y_px: Any,
    pixel_size_um: float,
) -> Any
```

The one door for a reported chamber depth (µm) from raw centroid-y.

Orientation and back-wall buffer from `back_wall.chamber_anchor`, depth
through ``_opening_depth_um``. All-NaN (same shape) when the orientation cannot
be resolved — a wrong depth is worse than a missing one.

### `_helpers._discover_midap_dirs`

*Defined in `friendchip.runners._helpers.lineage_outputs`.*

```python
def _discover_midap_dirs(tracking_root: Path, pos: str, channel: str) -> list[Path]
```

Find lineage/ directories for a pos/channel (root + splits).

The directories of `channel_lineages`, which walks them; kept for callers
that hold paths.

**Args:**

- `tracking_root`: The experiment's ``Tracking/`` directory.
- `pos`: The position directory name (``PosNN``).
- `channel`: The channel directory name.

### `_helpers._discover_positions`

```python
def _discover_positions(
    tracking_root: Path,
    configured_positions: list[str],
    *,
    config: Mapping[str, Any] | None,
) -> list[str]
```

Return positions to process (from config or filesystem scan).

The scan leaves out every image the config cut into chambers, as
`_discover_tracking_positions` does.

### `_helpers._discover_tracking_positions`

```python
def _discover_tracking_positions(
    tracking_root: Path,
    requested: list[int] | None = None,
    *,
    config: Mapping[str, Any] | None,
) -> list[tuple[int, Path]]
```

Discover position directories under a tracking root.

Returns ``(position_number, path)`` pairs for every immediate subdirectory
whose name parses as a position (``Pos03`` → 3, via `_parse_position_index`).
When ``requested`` is given, only those position numbers are returned — in
the requested order — and any missing ones are logged; otherwise all
discovered positions are returned sorted by number, less every image the
config cut into chambers (`chambered_numbers`): its own folder holds the
outputs from before the cut, and read beside its chambers it would count
the same cells twice.

### `_helpers._emit`

```python
def _emit(callback: ProgressCallback | None, message: str) -> None
```

*No docstring.*

### `_helpers._file_positions_int`

```python
def _file_positions_int(config: Mapping[str, Any]) -> list[int]
```

The position numbers the config FILE selects, whatever ``--positions``
narrowed this run to: what a declaration about the experiment (an excluded
position) is checked against. Without the CLI's marker it is
`_resolve_positions_int`; an empty list means the file selects none.

### `_helpers._filter_by_frame_range`

```python
def _filter_by_frame_range(
    files: list[Path],
    frame_range: tuple[int, int],
) -> list[Path]
```

Return only those files whose frame number falls within [start, end].

### `_helpers._first_listed_frame`

```python
def _first_listed_frame(channel_dir: Path, *, default: int = 0) -> int
```

Frame number of the first TIFF in *channel_dir*'s full listing, or *default*.

The frame ``shifts[0]`` (the ECC reference) aligns to when a channel is read
positionally. ONE helper: lineage, data_quality, optical_flow and movies each
had their own (`StabShiftsKeepTheirFramesTests`).

### `_helpers._flux_line_row`

```python
def _flux_line_row(roi: list[int], side: str, depth_frac: float) -> int
```

Row WITHIN the ROI that the control volume is closed by.

Shared by the measurement and by every figure that draws it, so a figure
cannot show a line the number was not taken across — which is the whole
reason the line is drawn at all.

### `_helpers._frame_number_from_name`

```python
def _frame_number_from_name(path: Path) -> int
```

Extract trailing frame number from a TIFF filename (last integer in stem).

### `_helpers._frame_number_strict`

```python
def _frame_number_strict(path: Path) -> int
```

Frame number after stripping a known mask suffix; raise if unparseable.

Used by mask-consuming runners (optical_flow, growth_of) that must fail
loudly on a misnamed file rather than silently sort it last.

### `_helpers._generate_main_roi`

```python
def _generate_main_roi(H: int, W: int, margin: int) -> list[int]
```

*No docstring.*

### `_helpers._get_channel_metadata`

```python
def _get_channel_metadata(expt_config: str | None) -> dict[str, dict[str, str]]
```

Per-channel label/partner/colour metadata, with the style's figure colours.

`_preset_channel_metadata` answers; a channel in the style's
`ExperimentStyle.figure_colours` (a reporter under
`acquisition.fluorescence_is_expression`) takes that colour. ``None``
is the role-not-declared table.

### `_helpers._is_fluor_channel`

```python
def _is_fluor_channel(name: str) -> bool
```

Is *name* a fluorescence channel? Any word of a known spectral family
(`image.channels.raw_channel_family`: a fluorophore — YFP, mScarlet — or a
filter word — FITC, TRITC), not a fixed list of five substrings that never
knew YFP, CFP, BFP or FITC. ``mch`` is the lab's short mCherry.

### `_helpers._level_sort_key`

```python
def _level_sort_key(value: Any) -> tuple[int, float, str]
```

Order levels for display/selection. A SORT key, not a coercion.

The categorical-axis rule bans turning a level into a float where the float is
used as a *datum*; ordering is the one place a numeric level legitimately sorts
numerically. Non-numeric levels sort after the numeric ones, lexically, so a
medium name or strain pairing has a stable order instead of raising.

### `_helpers._list_tiff_files`

```python
def _list_tiff_files(channel_dir: Path) -> list[Path]
```

Source TIFFs in a channel directory, sorted by frame number.

Dot-files are excluded, and it is not cosmetic: macOS/SMB drops AppleDouble
``._<name>.tif`` sidecars that are not readable TIFFs but are paths
``fingerprint_inputs`` stats, so one arriving changes a completed job's input
fingerprint and forces a full redo. Every other listing site already has the guard.

### `_helpers._n_workers`

```python
def _n_workers(n_jobs: int, *, cap: int = 4) -> int
```

Bounded, floored worker count for a thread/process pool.

The floor of 1 is the point: ``min(len(jobs), os.cpu_count, cap)`` collapses
to ``0`` for an empty job list, and ``ThreadPoolExecutor(max_workers=0)`` raises
``ValueError``. [INV-13] — pools size workers through here, never a bare
``max_workers=min(...)``. The core count is the allocation-aware
``_effective_cpu_count`` (SLURM/cgroup ceiling), not raw ``os.cpu_count``
([INV-20]).

### `_helpers._opening_depth_um`

```python
def _opening_depth_um(
    y_px: Any,
    opening_side: str,
    crop_height_px: float,
    pixel_size_um: float,
    chamber_depth_um: float,
    *,
    back_buffer_px: float,
) -> Any
```

Reported chamber depth (µm): within-crop depth plus the crop's offset.

The crop ROI excludes the entrance, so the within-crop depth is short of the
true depth by `depth_offset_um` (a per-position constant). The arithmetic
runs in ``growth_depth_analysis``'s order — px × pixel size, then + offset —
so the two agree to the last bit. ``back_buffer_px`` is how far the crop's
closed edge lies past the back wall (`back_wall.chamber_anchor`),
required so that no caller anchors on the crop edge by leaving it out. Pure:
workers that do not carry the config call this one.

### `_helpers._parse_frame_range`

```python
def _parse_frame_range(raw: Any) -> tuple[int, int] | None
```

Parse a [start, end] frame-range value from config, returning (start, end) or None.

### `_helpers._parse_position_index`

*Defined in `friendchip.io.names` as `parse_position_index`.*

```python
def _parse_position_index(pos_name: object) -> int | None
```

The number of a position name: ``'Pos03'`` → 3, ``'Pos04-02'`` → 10402.

THE position-number parser for a position NAME (a sample-sheet cell is
``factors._position_number``'s job, which reads a chamber's name through
here). Seven inline copies answered with three meanings — first digit run,
trailing run, every digit joined — which agree on ``PosNN`` and disagree on
anything else, twice within one file. ``None`` when the name
carries no trailing number. Lives in this stdlib-only layer so `io.splits`
shares it; re-exported by `_helpers.scope` as
`_parse_position_index`. A chamber's name (``PosNN-kk``) is its number,
`chamber_number`: read as the trailing run it would be chamber k,
as the first run its image, either one a silent merge; a ``-`` tail that no
chamber has (``Pos100-02``) is ``None``, never a number.

A bare decimal number is a position number written out by a float column
(a position column with one blank cell reads back float, and ``str(2.0)`` is
``"2.0"``): ``"2.0"`` is position 2, as the column twin
(`_helpers.scope.position_numbers`) and the sample-sheet cell reader read
the float 2.0. Its trailing digit run, ``0``, named no position.
A fraction other than zero (``"1.5"``) is no position number: ``None``.
``Pos02.2`` is not bare and still reads its trailing run, 2 (a chamber's old
shown name, refused where a user writes one).

**Args:**

- `pos_name`: A position name such as ``"Pos03"``; any value is read through ``str`` and stripped, so an int, a float and its text also parse.

### `_helpers._parse_roi`

```python
def _parse_roi(value: Any) -> list[int] | None
```

*No docstring.*

### `_helpers._position_sort_key`

```python
def _position_sort_key(name: str) -> tuple[int, str]
```

*No docstring.*

### `_helpers._rects_overlap`

```python
def _rects_overlap(left: Sequence[int], right: Sequence[int]) -> bool
```

Whether two ``[x0, y0, x1, y1]`` rectangles share area ([INV-06]).

THE overlap test: the webapp doors and the stages that apply the rects both
ask it here (`CropStabOverlapHasOneDefinitionTests`).

### `_helpers._resolve_channels`

```python
def _resolve_channels(config: Mapping[str, Any], stage: str | None = None) -> list[str]
```

The channels a stage works on: `channels.selected`, narrowed by `<stage>.channels`.

`channels.selected` is the experiment's channel set and every stage before
tracking needs all of it — Phase is the stabilisation reference and the
segmentation source GFP is derived from. But tracking and lineage then run
per channel, and no growth analysis reads Phase, so on a co-culture a third
of both stages is work nothing consumes (measured on one experiment: 60 of 180
jobs each). `<stage>.channels` is the per-stage narrowing. Empty (the default)
inherits `channels.selected`, except for STRAIN_DEFAULT_STAGES (tracking and
lineage), where it means the strain channels: NON_STRAIN_CHANNELS are dropped
unless nothing else is selected (no analysis reads Phase
tracks on a co-culture). Listing Phase there tracks it again.

A name the experiment does not select is dropped with a warning rather than
honoured: the pixels for it do not exist, so passing it through would fail
per position instead of once, here.

### `_helpers._resolve_choice`

```python
def _resolve_choice(
    value: Any,
    valid: Iterable[str],
    default: str,
    *,
    setting: str,
    legacy: Iterable[str] = (),
    aliases: Mapping[str, str] | None = None,
    warn: bool = True,
) -> str
```

Resolve an enumerated config scalar to a canonical member of ``valid``.

Blank/absent and a ``legacy`` spelling return ``default`` silently; anything else
WARNS (naming ``setting`` and the valid set, once) and returns ``default``. Matches
case-insensitively and via ``aliases``; whitespace counts as blank, not wrong.
``setting`` is the config path a user edits.

### `_helpers._resolve_distances_microns`

```python
def _resolve_distances_microns(section: Mapping[str, Any]) -> list[float]
```

The fixed partner distances (µm), from ``growth_radius_analysis.distances_microns``.

Absent from the config entirely -> the defaults, so an experiment whose config
predates the key gains the 5/10/15 µm bundles on its next run rather than
keeping the `auto`-only tree that made the omission invisible. An explicit
empty list is honoured as "none wanted" — that is the only way to turn them off.
A value that is not a list means the defaults, and an entry that is not a
number or is not above 0 is skipped; each WARNS once per process, naming the
value, as an unknown enumerated setting does. The resolved distances
are the same either way.

**Args:**

- `section`: The ``growth_radius_analysis`` config section; only ``distances_microns`` is read.

### `_helpers._resolve_frame_range_for_position`

```python
def _resolve_frame_range_for_position(
    config: Mapping[str, Any],
    pos_name: str,
) -> tuple[int, int] | None
```

The experiment's frame range at *pos_name* — THE frames every stage reads.

1. ``frame_range`` of the Mark-and-Find group in
   ``positions.mark_and_find_groups_selection`` that holds the position
   (what bio2tiff exported; membership as `_group_holds_position` reads it),
   else
2. the top-level ``config["frame_range"]``.

No stage narrows it: the per-stage ``frame_range`` keys (denoising,
segmentation, tracking, optical_flow, growth_time_analysis,
growth_radius_analysis) are retired (user 2026-10-17: "we don't
need per-stage narrowings"). From tracking on, ``splits.split_ranges`` cuts
the frames into analysis windows. The group tier once matched only a
``positions`` list, which bio2tiff and the webapp never write, so every real
config fell through to an absent top-level range and read None.

**Args:**

- `config`: The experiment config; ``positions.mark_and_find_groups_selection``, ``positions.mark_and_find_groups_detected`` and the top-level ``frame_range`` are read.
- `pos_name`: The position folder name, e.g. ``"Pos04"``.

### `_helpers._resolve_pixel_size_um`

```python
def _resolve_pixel_size_um(
    config: Mapping[str, Any],
    channel: str | None = None,
    default: float = _DEFAULT_PIXEL_SIZE_UM,
) -> float
```

The experiment's one µm/px, ``growth_analysis.pixel_size_um`` (schema 12).

*channel* is accepted and ignored: one calibration covers every channel. A
pre-schema-12 per-channel map resolves through the store's one rule,
``legacy_pixel_size_um`` (its first value: what every run read from it),
and says so when the map held other values; *default* only
when the config names no usable value.

### `_helpers._resolve_positions`

```python
def _resolve_positions(config: Mapping[str, Any]) -> list[str]
```

*No docstring.*

### `_helpers._resolve_positions_int`

```python
def _resolve_positions_int(config: Mapping[str, Any]) -> list[int]
```

Return integer position indices of the selected position names.

E.g. "Pos03" → 3, "Pos04-02" → 10402 (`_parse_position_index`). Used by growth analysis runners that key outputs by position number.
An image with chambers gives its chambers' numbers (`with_chambers`).

### `_helpers._resolve_split_ranges`

```python
def _resolve_split_ranges(
    config: Mapping[str, Any],
    *,
    refuse_collisions: bool = True,
) -> list[tuple[str, int, int]]
```

Return [(split_name, start_frame, end_frame), ...] from config splits.

Raises ``ValueError`` when two names would share an output folder, or one would get a reserved folder name such as
``Verifications`` — a hand-edited config bypasses the webapp's
check. ``refuse_collisions=False`` returns the names regardless, for a
reader that only asks which split folders the config declares (a
fingerprint must not fail on a config every stage would refuse).

### `_helpers._resolve_tracking_root`

```python
def _resolve_tracking_root(source_dir: Path) -> Path | None
```

Return the Tracking output root, falling back to the legacy layout
(warned about once per process per root).

### `_helpers._rotation_from_config`

```python
def _rotation_from_config(config: Mapping[str, Any] | None, pos_name: str) -> float
```

The turn, in degrees, a position's frames get before the crop.

Read from ``crop_stabilisation.image_rotation_deg`` under the position's
IMAGE (`source_position`): a chamber turns with its image. Unset is 0, and
0 keeps every stage's arithmetic exactly what it was before rotation
existed. The crop and stabilisation rectangles are in the turned frame.

**Args:**

- `config`: The experiment config; `None` gives 0.
- `pos_name`: The position or chamber as the config keys it.

**Raises:**

- `ValueError`: The value is not an angle `friendchip.image.rotation` accepts (hand-edited): a stage applying it fails that position.

### `_helpers._rotation_record`

```python
def _rotation_record(
    config: Mapping[str, Any] | None,
    pos_name: str,
) -> dict[str, float | str]
```

``{"rotation_deg": angle}`` for a resume record, or ``{}`` at 0.

Merged into each stage's geometry record beside ``crop_roi`` / ``stab_rect``.
Empty at 0, so a record written before rotation existed still matches: a
turn is a change of geometry, the absence of one is not.

Never raises: a record is built on the driver, for a resume decision, a
verification or a plan, and a hand-edited angle that is no angle must refuse
its own position where the turn is applied (`crop_stab_geometry_refusal`),
never stop the stage there. Such an angle gives ``{"rotation_refused": why}``,
which matches no record a run wrote, so the job is dispatched and refused. A valid angle's record is unchanged.

**Args:**

- `config`: The experiment config.
- `pos_name`: The position or chamber.

### `_helpers._section`

```python
def _section(config: Mapping[str, Any], name: str) -> Mapping[str, Any]
```

*No docstring.*

### `_helpers._stab_rect_from_config`

```python
def _stab_rect_from_config(config: Mapping[str, Any], pos_name: str) -> list[int] | None
```

*No docstring.*

### `_helpers._stale_patterns`

```python
def _stale_patterns(pattern: str) -> tuple[str, ...]
```

Widen one DECLARED output name into everything a prior run may have left.

Adds the split suffix (``…_summary_poor.csv`` under ``poor/``) and the grouping-axis
token (the literal ``cm`` or the bound factor's slug, end- or mid-stem). Widening
happens here, never in ``_OUTPUT_GLOBS``: the maintainers' output-tree audit reads
that tuple as precise and gates on ``_vs_<token>.``.

### `_helpers._test_reduce_positions`

```python
def _test_reduce_positions(positions: list, *, test: bool) -> list
```

In test mode, reduce to a single deterministic position (highest index).

Unifies the two historical idioms — ``positions[:1]`` vs
``[max(positions, key=_position_sort_key)]`` — so ``run`` and ``verify_*``
share one definition of "which position(s) test mode touches" ([INV-11]).
Works for string names (``"Pos03"``) and integer indices alike.

### `_helpers._tiff_root`

```python
def _tiff_root(config: Mapping[str, Any], source_dir: Path) -> Path
```

Return the TIFF root directory from config, resolved relative to source_dir.

### `_helpers._validate_roi`

```python
def _validate_roi(roi: list[int], mask_shape: tuple[int, int]) -> bool
```

*No docstring.*

### `_helpers.accessory_masks_not_needed`

```python
def accessory_masks_not_needed(config: Mapping[str, Any]) -> str | None
```

Why no stage needs this run's masks, or `None` when one does.

The accessory_masks stage writes them; optical flow is their only reader. The stage runs when
``optical_flow.enabled`` is on and ``optical_flow.mask_types`` names a set it
writes. The pipeline runs this stage on every experiment, so off it returns
at once (rc=0) instead of writing masks nothing reads. Raises `ValueError`
for a switch that is not a JSON bool, which run and verify return as a
refusal.

**Args:**

- `config`: The experiment config.

### `_helpers.analysis_positions`

```python
def analysis_positions(
    config: Mapping[str, Any],
    tracking_root: Path | None,
) -> PositionSelection
```

The tracked positions an analysis reads: ``positions.selected`` (which
``--positions`` sets for one run) narrows the tracked tree.

**Args:**

- `config`: The experiment config; ``positions.selected`` is read.
- `tracking_root`: The ``Tracking/`` root (`_resolve_tracking_root`); `None` reads nothing.

### `_helpers.biomass_weighted_gaps`

```python
def biomass_weighted_gaps(growth_data: Any, *, min_cells: float | None = None) -> Any
```

Long table of reported vs biomass-weighted per position x channel x split.

One row per (position, channel, split_label, metric) where BOTH numbers are
finite: ``reported``, ``biomass_weighted``, ``gap`` (weighted - reported) and
``over_threshold`` (``|gap| > BIOMASS_WEIGHTED_GAP_PER_HOUR``). ``metric`` is
the REPORTED column (``growth_rate`` / ``growth_rate_all_windows``), the key
every consumer already tags by. ``sparse`` marks a channel below
``min_cells`` tracked cells per frame (the ``drop_sparse_channels`` rule; a
NaN count is kept, ``None``/``<= 0`` is the gate off): its mean is not a
replicate, so a reader names it apart rather than acting on its gap.

The one door for the agreement figure (growth_analysis) and the advisory
(data_quality), so the two cannot disagree about which positions are over.
A table predating the columns yields an empty frame, never an error.

**Args:**

- `growth_data`: A `growth_data.csv` table (a pandas DataFrame); `None` or empty gives an empty frame.
- `min_cells`: The sparse-channel threshold in tracked cells per frame, compared with `cells_per_frame_median`; `None` or a value at or below 0 turns the flag off.

### `_helpers.cell_number_rate`

```python
def cell_number_rate(
    frame_area: Mapping[int, float],
    frame_cells: Mapping[int, float],
    frame_window_sums: Mapping[int, tuple[float, float]],
    *,
    frame_interval_min: float,
    pixel_size_um: float,
    edge_frames: int = 5,
    frame_minutes: Mapping[int, float] | None = None,
) -> dict[str, float]
```

The cell-number growth rate of one channel over one split.

``frame_area`` / ``frame_cells``: the summed mask area (pixels) and the number
of tracked cells on each frame — every cell in the table, filtered by nothing.
``frame_window_sums``: per frame, ``(sum area*rate, sum area)`` over the growth
windows centred on it, every window of the channel (the unfiltered
biomass-weighted numerator and denominator). The slope of ln(mean cell area) is
an OLS fit against hours; the start/end sizes are the median of the first/last
``edge_frames`` frames, in µm².

``frame_minutes`` (``{absolute frame: minutes}``, ``Tiff/_frame_times.json``)
puts the slope on the recorded acquisition times when it times every frame
used, else on ``frame_interval_min`` (``frame_hours``).

Every value is NaN when it cannot be measured (fewer than three frames, no
window with a positive area) — never 0.0, which would read as a measured
steady size.

**Args:**

- `frame_area`: Frame to the summed mask area (pixels) of every tracked cell on it.
- `frame_cells`: Frame to the number of tracked cells on it; frames with no cells or no area are left out.
- `frame_window_sums`: Frame to `(sum area*rate, sum area)` over the growth windows centred on it, every window of the channel.
- `frame_interval_min`: The nominal interval between frames in minutes; zero, negative or empty makes every value NaN.
- `pixel_size_um`: The pixel size in µm, used to report the start and end sizes in µm².
- `edge_frames`: How many frames at each end the start and end sizes are the median of.
- `frame_minutes`: Absolute frame to recorded acquisition time in minutes (`Tiff/_frame_times.json`); `None`, or a record missing any frame used, falls back to `frame_interval_min`.

### `_helpers.cell_number_series`

```python
def cell_number_series(
    frame_area: Mapping[int, float],
    frame_cells: Mapping[int, float],
    frame_window_sums: Mapping[int, tuple[float, float]],
    *,
    frame_interval_min: float,
    window_frames: int,
    frame_minutes: Mapping[int, float] | None = None,
) -> list[dict[str, float]]
```

The cell-number rate frame by frame, for a time course.

On each frame: the biomass-weighted rate of the windows centred on it, minus
the slope of ln(mean cell area) over the same ``window_frames`` frames centred
on it (the growth windows' own length, so both terms see the same stretch of
time). One record per frame that has both: ``frame``, ``cell_number_rate``,
``biomass_rate``, ``mean_cell_area_px``, ``n_cells``. Frames at the ends, where
the centred stretch is incomplete, are omitted rather than fitted short.
``frame_minutes`` as in :func:`cell_number_rate`, decided once for the whole
table so neighbouring frames never mix recorded and assumed time.

**Args:**

- `frame_area`: Frame to the summed mask area (pixels) of every tracked cell on it.
- `frame_cells`: Frame to the number of tracked cells on it; frames with no cells or no area are left out.
- `frame_window_sums`: Frame to `(sum area*rate, sum area)` over the growth windows centred on it, every window of the channel; a frame without a positive sum gets no record.
- `frame_interval_min`: The nominal interval between frames in minutes; zero, negative or empty gives no records.
- `window_frames`: The growth windows' length in frames; the size slope on each frame is fitted over the 2 * (window_frames // 2) + 1 frames centred on it (at least 3).
- `frame_minutes`: Absolute frame to recorded acquisition time in minutes; `None`, or a record missing any frame, falls back to `frame_interval_min` for the whole table.

### `_helpers.chamber_aliases`

```python
def chamber_aliases(config: Mapping[str, Any] | None) -> dict[int, int]
```

``{chamber number: acquired number}`` for the int-keyed readers.

What the frame clock (`frame_minutes_by_position`'s ``aliases``) and any other
record keyed by the acquired position's number take, so a chamber reads its
source's entry.

**Args:**

- `config`: The experiment's config; `None` gives ``{}``.

### `_helpers.chamber_flux_roi`

```python
def chamber_flux_roi(config: Mapping[str, Any], h: int, w: int) -> list[int]
```

growth_of's chamber ROI ``[x, y, w, h]`` in mask coordinates.

The configured ``growth_of.roi`` in single-ROI mode when it fits, else the
field minus ``growth_of.margin`` — exactly what ``_process_channel`` and
``_process_multi_roi`` take as the chamber (multi mode's main ROI).

**Args:**

- `config`: The experiment config; `growth_of`'s geometry keys are read through `growth_of_geometry`.
- `h`: The mask frame's height in pixels.
- `w`: The mask frame's width in pixels.

### `_helpers.chamber_labels`

```python
def chamber_labels(config: Mapping[str, Any] | None) -> dict[int, str]
```

``{chamber number: shown name}`` (``{202: "Pos02-02"}``) over every chamber.

What code that draws without the config carries (a gate, a selection, a
worker); a number absent here is a plain position, shown ``PosNN``.

**Args:**

- `config`: The experiment's config; `None` gives ``{}``.

### `_helpers.chamber_name`

```python
def chamber_name(source: str, k: int) -> str
```

The analysed position name of chamber ``k`` of acquired position ``source``.

``chamber_name("Pos02", 2)`` is ``"Pos02-02"``, number 10202.
Raises `ValueError` for a ``source`` that cannot have chambers (no ``PosNN``
number, a chamber, or a number over `io.names.MAX_CHAMBERED_IMAGE`) or a
``k`` outside 1 to `MAX_CHAMBERS_PER_IMAGE`.

**Args:**

- `source`: The acquired position's name (``PosNN``).
- `k`: The chamber's number on that image.

### `_helpers.chamber_parts`

```python
chamber_parts = _names.chamber_parts
```

### `_helpers.chamber_source`

```python
def chamber_source(config: Mapping[str, Any] | None, pos_name: str) -> str | None
```

The acquired position a chamber is cut from, or ``None`` for a plain one.

A chamber is a ``crop_stabilisation.positions`` entry carrying ``source``
(``"PosNN"``) under the name of one of that image's chambers (``Pos02-02``
for ``source: Pos02``). An entry whose ``source`` or name breaks that is not
a chamber: it is warned about and read as a plain position, so a typo can
never send a position's reads to another position's TIFFs. That includes a
chamber under its first name (``Pos202``): the warning names the
key to write and what to rename by hand.

**Args:**

- `config`: The experiment's config; `None` gives `None`.
- `pos_name`: The analysed position's name (e.g. `Pos02-02`).

### `_helpers.chambered_images`

```python
def chambered_images(config: Mapping[str, Any]) -> dict[str, list[str]]
```

Each acquired position that has chambers, with its chambers' names in order.

**Args:**

- `config`: The experiment's config.

### `_helpers.chambered_numbers`

```python
def chambered_numbers(config: Mapping[str, Any] | None) -> frozenset[int]
```

The numbers of the acquired positions the config cut into chambers.

What a folder scan of ``Tracking/`` (or any per-position output root) leaves
out when nothing is selected: such an image is analysed only as its chambers, and its own folder holds stale outputs.

**Args:**

- `config`: The experiment's config; `None` gives an empty set.

### `_helpers.channel_color_map`

```python
def channel_color_map(expt_config: str | None) -> ChannelPalette
```

Channel -> colour for the growth analyses (`phase` is `PHASE_COLOUR`),
with the matching legend labels (`channel_legend`).

**Args:**

- `expt_config`: The experiment type: a colour preset name (`COLOUR_PRESETS`) or the `ExperimentStyle` that `factors.resolve_expt_config` returns; `None` or empty gives the role-not-declared table.

### `_helpers.channel_colour`

```python
def channel_colour(palette: Mapping[str, Any] | None, channel: Any) -> str
```

The colour ``channel`` (or cell type) is drawn in: the door's palette
entry (`channel_color_map`, `channel_style`'s colours, a cell-type map),
matched case-blind, else Phase's grey for Phase, else the channel's
`fluorophore_colour`.

The ONE fallback for a colour lookup: thirty-odd figure sites
carried their own ``.get(channel, "#5A5A5A")``, and one palette keyed
``GFP`` while another keyed ``gfp``, so a channel the table did not spell
exactly was drawn grey. `AChannelColourHasOneFallbackTests` holds runners
to this.

**Args:**

- `palette`: Channel (or cell type) to colour, e.g. a `channel_color_map` or `channel_style` result; matched exactly, then case-blind. `None`, empty or a falsy entry falls through to the fallbacks.
- `channel`: The channel name or cell type to colour.

### `_helpers.channel_display_order`

```python
def channel_display_order(
    channels: Iterable[Any],
    expt_config: str | None = None,
    *,
    labels: Mapping[str, str] | None = None,
) -> list[Any]
```

*channels* in the order a figure lists them: by the cell type each one
shows, never by channel name.

Alphabetical channel order put ``GFP`` first whatever it carried, so a
two-auxotroph legend read "Auxotroph 2" above "Auxotroph 1" and a swapped
pair listed its auxotroph before its prototroph. Order: prototroph, then
auxotroph (numbered ones by their number), then any other Culture word,
then channels whose role is not declared, Phase / the chamber average last.
``labels`` (channel → label, any case) stands in for *expt_config* when a
caller already holds them.

**Args:**

- `channels`: The channels to order (names in any case); the items are returned as given, only reordered.
- `expt_config`: The experiment type the labels come from (a preset name or an `ExperimentStyle`); ignored when `labels` is given.
- `labels`: Channel to display label (any case), used instead of `expt_config`'s; a channel without an entry is ordered by its own name.

### `_helpers.channel_legend`

```python
def channel_legend(palette: Mapping[str, str] | None, channel: Any) -> str
```

A legend entry for ``channel``: the cell type its colour stands for
("Prototroph (GFP)"; "mCherry (role not declared)" without a binding),
from the labels a `channel_color_map` palette carries. A figure's legend
used to say the bare channel under a role colour — "GFP" beside a purple
prototroph line. A plain dict gives the channel name back.

**Args:**

- `palette`: A `channel_color_map` result, whose `labels` are read; a plain mapping or `None` gives the channel name back.
- `channel`: The channel name, matched case-blind.

### `_helpers.channel_pair`

```python
def channel_pair(config: Mapping[str, Any]) -> tuple[str, str]
```

The two strain channels this stage's statistics are keyed on, IN ORDER.

THE one door for "which pair", so `run`, `verify_*` and every worker agree
([INV-11]). Everything below used to spell `"GFP"`/`"mCherry"` literally —
dict keys, tuple iterations, `chan_a_df`/`chan_b_df`, the two-panel figures — so a
genuine two-channel experiment labelled anything else found both channels at
DISCOVERY, once discovery was widened, and then raised `KeyError` on the first
`ch_res["GFP"]`. Not a regression, an unmoved wall.

Order is `growth_channels`' order and nothing else, which is what makes the
focal/partner assignment reproducible: `pair[0]` is the focal of the first
A3/A5 direction, `pair[1]` its partner. ROLES are not read from this — they
come from the sheet (`channel_roles`), because which strain is the donor is a
fact about the experiment, not about the order two directories are listed in.

Fewer than two strain channels is a declared monoculture and has no partner;
the callers already skip at rc=0 with a stated reason, so this returns the
resolved names padded from the legacy pair rather than raising.

**Args:**

- `config`: The experiment config, read through `growth_channels` (and `configured_growth_channels` for the padding).

### `_helpers.channel_style`

```python
def channel_style(expt_config: str | None) -> tuple[dict[str, str], dict[str, str]]
```

``(label_of, colour_of)`` for a figure, keyed by LOWER-CASED channel name.

The one door for a channel's display label and colour.
Three copies (growth_model, growth_movies' summary figures, the study
significance figure) keyed the pair as spelled plus a lower-case ``phase``
a table's ``Phase`` never matched, said "Chamber avg" in two and
"Chamber average" in one, and left out the ``AuxProt`` preset. Phase is
the whole chamber under every two-colour preset and takes ``PHASE_COLOUR``.
Look a channel up with ``.get(str(ch).lower, …)``.

**Args:**

- `expt_config`: The experiment type: a colour preset name (`COLOUR_PRESETS`) or the `ExperimentStyle` that `factors.resolve_expt_config` returns; `None` or empty gives the role-not-declared table.

### `_helpers.condition_timeline`

```python
def condition_timeline(config: Mapping[str, Any]) -> list[tuple[str | None, int]]
```

The DISPLAY condition timeline: ``[(label, start frame), ...]`` as declared.

``movies.timelapse_labels`` — what medium the cells are in from frame f on, the
lab book's switch times (its pre-rename spelling ``movies.lif_splits`` is carried
into it on load, ``config.store.SUPERSEDED_KEYS``).
Deliberately NOT ``splits.split_ranges`` (the analysis window, which may be
inset past a transient). The ONE reader: movies draws its overlay from it and
single_cell_analysis its post-switch window, which used to be two parsers with
two rules for a duplicate start. Entries without a usable
``start_frame`` are skipped; order and duplicates are the caller's to resolve.

**Args:**

- `config`: The experiment config; only `movies.timelapse_labels` is read (not a list means no timeline).

### `_helpers.config_choice`

```python
def config_choice(
    config: Mapping[str, Any] | None,
    key: str,
    *,
    warn: bool = True,
    name: str | None = None,
) -> str
```

The canonical value of the enumerated config key ``key``.

Reads the dotted path from ``config`` and resolves it through `_resolve_choice`
against ``CONFIG_CHOICES[key]``: blank or absent gives the ``default_config``
value in silence, a pre-migration spelling from ``LEGACY_SCALAR_VALUES`` gives
what it now means in silence, a case variant gives the canonical spelling, and
anything else WARNS once and gives the default.

**Args:**

- `config`: The experiment config, or `None` (the default value).
- `key`: The dotted config path, a key of `CONFIG_CHOICES`, for example ``"optical_flow.pairing_mode"``.
- `warn`: Whether an unrecognised value is reported; `False` only where the same value is resolved, and reported, elsewhere in the same run.
- `name`: For a name-keyed key (a ``*`` segment, e.g. ``"movies.channels.*.paint"``), the entry to read (a channel name); it replaces the ``*`` in the path read and in the setting a warning names.

### `_helpers.config_switch`

```python
def config_switch(
    config: Mapping[str, Any] | None,
    key: str,
    *,
    default: bool | None = None,
    name: str | None = None,
    invalid: bool | None = None,
) -> bool
```

The value of the true/false config key ``key``, or a refusal.

``bool`` reads the string ``"false"`` as on, so a hand-edited quoted switch
ran the branch it names as off while the webapp drew its box unticked. Here a
JSON ``true`` or ``false`` passes, an absent or null key gives the default, and
anything else (a string, a number, a list) raises `ConfigRefusedError`, a
`ValueError`, naming the key and the value, which a stage returns as rc=1
before any work.

**Args:**

- `config`: The experiment config, or `None` (the default value).
- `key`: The dotted config path, for example ``"growth_analysis.calculate_growth"``.
- `default`: The value for an absent or null key; `None` takes the key's ``default_config`` value, and a key with none there raises `KeyError`.
- `name`: For a name-keyed key (a ``*`` segment, e.g. ``"movies.channels.*.natural"``), the entry to read (a channel name); it replaces the ``*`` in the path read and in the setting a refusal names.
- `invalid`: For a reader that must never raise (the notification senders): the value to use for anything but a JSON bool, after one warning naming the key and the value; `None` (a stage) refuses.

### `_helpers.configured_growth_channels`

```python
def configured_growth_channels(
    config: Mapping[str, Any],
    stage: str | None = None,
) -> tuple[str, ...]
```

`growth_channels` from the CONFIG alone, before the sample sheet narrows it.

Everything below is the config half of that door. It exists separately for
one caller: `factors.experiment_fluor_channels` falls back to it when the
sheet cannot say, and asking the sheet-narrowed door from there would ask the
sheet twice (and recurse). Every analysis calls `growth_channels`.

Every growth stage discovers its work per channel: it opens
``Tracking/PosNN/<channel>/`` and, through ``determine_split_run_order``, uses
the same set to find which splits exist. Ten runners answered that question
with the literal ``("GFP", "mCherry")`` — as ``DEFAULT_FLUOR_CHANNELS``, as a
bare tuple, or as ``pos_dir / "GFP"`` — so on an experiment labelled any other
way nothing was ever opened. That is not a scope bug, it is DATA LOSS: measured
on one label-free experiment (``channels.selected = ["Phase"]``),
where lineage had written 95929 tracks over 2020 frames and ``data_quality``
still returned rc=1 "No lineage tables found … Run lineage first". The tables
were on disk the whole time; nothing looked in ``Phase/``.

Resolution, in order:

1. ``channels.selected``, narrowed by ``<stage>.channels`` where that stage has
   one — i.e. ``_resolve_channels``, so a per-stage narrowing keeps working.
2. Drop ``NON_STRAIN_CHANNELS``. On a co-culture this removes Phase, which has
   no growth table.
3. If step 2 left nothing, keep what step 1 gave. A label-free experiment's
   strain channel is Phase, and returning nothing is the defect above.
4. If step 1 gave nothing either — an empty or absent selection declares
   nothing — fall back to ``DEFAULT_FLUOR_CHANNELS``.

Order is the pair first, in ``DEFAULT_FLUOR_CHANNELS`` order, then anything
else in config order. Consumers that take the first two entries as the pair
and the per-channel figure palette depend on that order. Sorting here means a
config that happens to list mCherry first cannot silently swap either one.

**A configured GFP+mCherry experiment therefore resolves to exactly the pair it
resolved to before this helper existed**, whatever else it selects, so no
already-analysed experiment moves. What changes is that an experiment labelled
otherwise resolves to the channels it actually has instead of to nothing.

This widens DISCOVERY only. It does not decide ROLES: a channel's role comes
from the sample sheet (``channel_roles``), never from its position in this
tuple.

**Args:**

- `config`: The experiment config; `channels.selected`, `acquisition.fluorescence_is_expression` and the stage's own `channels` key are read.
- `stage`: The stage whose `<stage>.channels` narrows the selection (`_resolve_channels`); `None` applies no narrowing.

### `_helpers.crop_stab_geometry_refusal`

```python
def crop_stab_geometry_refusal(
    config: Mapping[str, Any],
    pos_name: str,
    *,
    listed_frames: Callable[[], Iterable[int]] | None = None,
    frame_shape: Callable[[], tuple[int, int] | None] | None = None,
) -> str | None
```

Check a position's crop/stab rectangles where a stage APPLIES them.

Returns a message when the crop and stabilisation rectangles overlap, or
either lies outside the frame ([INV-06]: the webapp refuses to save such a
rect, but a hand-edited or imported config reaches a stage unchecked, and
slicing past the frame would silently truncate), else ``None``. A turned
image with no crop is refused too: the turn fills the frame's empty corners
by reflection, and only a crop inside the turned picture keeps them out.
``frame_shape`` is the ``(height, width)`` of the raw frame the rects are
drawn on, called lazily, at most once, and only when a rect exists; ``None``
from it (no frame to measure) means unknown: no bounds check, no noise. The
caller passes the frame the rect REFERS TO, so it is never given a
pre-cropped tree's frames. The caller fails
THAT position with the message; its siblings proceed. A stage that only reads
the geometry (a depth axis) does not call this.

A chamber's crop is also refused when it overlaps the crop of another chamber
of the same image: the cells there would be counted in both. The webapp's
save refuses it too, but a hand-edited config reached the stages unchecked. Each chamber of such a pair is refused, naming the other; crops on
different images never compare.

Also warns, once for this call and never refusing, when
``crop_stabilisation.positions.<pos>.cropping_rect_frame`` (the absolute frame
the webapp showed when the rect was drawn) is not among the frames
``listed_frames`` returns: a re-export that moved the first frame leaves the
rect where it was. A missing key is silent (every older config lacks it) and
``listed_frames`` is only called when the key is present, so the listing costs
nothing otherwise.

**Args:**

- `config`: The experiment config; the position's rectangles and `cropping_rect_frame` are read from `crop_stabilisation.positions.<pos_name>`.
- `pos_name`: The position's name as the config keys it (e.g. `"Pos03"`).
- `listed_frames`: Returns the absolute frame numbers the current export holds for the position; called only when `cropping_rect_frame` is recorded. `None` skips the check.
- `frame_shape`: Returns the raw frame's `(height, width)` in pixels, or `None` when unknown; `None` itself skips the bounds check.

### `_helpers.declared_interval_min`

```python
def declared_interval_min(
    config: Mapping[str, Any],
    section: str = 'growth_analysis',
) -> float | None
```

``<section>.time_between_images_min`` in minutes, or None when it is unset.

**Args:**

- `config`: The experiment config.
- `section`: The config section holding the key: ``growth_analysis``, or ``lineage_selection`` with its own copy.

**Raises:**

- `ConfigRefusedError`: (a ValueError) when it is set to anything but a number above zero, so a verify says the config is refused and judges nothing.

### `_helpers.depth_axis_label`

```python
def depth_axis_label(chamber_depth_um: float) -> str
```

The one wording for a depth axis or column: zero is the true opening, and
the offset that places it there assumes the nominal chamber depth.

**Args:**

- `chamber_depth_um`: The nominal chamber depth in µm (`chamber.chamber_depth_microns`), named in the label.

### `_helpers.depth_offset_um`

```python
def depth_offset_um(
    crop_height_px: float,
    pixel_size_um: float,
    chamber_depth_um: float,
    *,
    back_buffer_px: float,
) -> float
```

How far the imaged opening edge sits inside the true chamber mouth (µm):
``chamber_depth_um − (crop_height_px − back_buffer_px) × pixel_size_um``, the
crop measured from the chamber's back WALL, not its own closed edge. The one spelling of the N4 anchor, for a caller that places
depths on an axis rather than per cell (optical_flow's kymograph rows).

**Args:**

- `crop_height_px`: The crop rectangle's height along the chamber axis, in pixels.
- `pixel_size_um`: The pixel size in µm.
- `chamber_depth_um`: The nominal chamber depth in µm (`chamber.chamber_depth_microns`).
- `back_buffer_px`: How far the crop's closed edge lies past the back wall, in pixels (`back_wall.chamber_anchor`; 0 = on the wall).

### `_helpers.display_position`

```python
def display_position(config: Mapping[str, Any] | None, pos_name: str) -> str
```

How a position is shown: its name (``Pos02-02`` for a chamber).

A chamber's shown name is its folder name, so what a reader sees is what
they type (``--positions Pos02-02``). Kept as the door the display sites go
through.

**Args:**

- `config`: The experiment's config (unused: the name is the name).
- `pos_name`: The analysed position's name.

### `_helpers.display_position_list`

```python
def display_position_list(
    config: Mapping[str, Any] | None,
    numbers: Iterable[Any],
    sep: str = ', ',
) -> str
```

Position numbers shown for a reader, joined: ``"Pos01, Pos02-02"``.

**Args:**

- `config`: The experiment's config, or `None`.
- `numbers`: The analysed positions' numbers, in the order to show them.
- `sep`: What goes between two names.

### `_helpers.display_position_names`

```python
def display_position_names(text: str, labels: Mapping[int, str] | None) -> str
```

``text`` with each ``PosNNN`` name in it shown through ``labels``.

For a label a record already holds (``"Pos02-02/GFP"`` → ``"Pos02-02/GFP"``):
the raw name is parsed, never the shown one. A name inside a path
(``Tracking/Pos02-02``) is left alone: that folder is real.

**Args:**

- `text`: A label holding raw position names.
- `labels`: `chamber_labels`; empty or `None` returns ``text`` unchanged.

### `_helpers.display_position_number`

```python
def display_position_number(config: Mapping[str, Any] | None, number: Any) -> str
```

`position_name`, for a reader: ``10202`` → ``"Pos02-02"``.

A chamber's shown name is its name, so this is
`io.names.position_name`; kept as the display door the figures and messages
go through.

**Args:**

- `config`: The experiment's config, or `None` (unused).
- `number`: The analysed position's number (anything ``int`` accepts).

### `_helpers.expand_roots`

```python
def expand_roots(
    roots: Iterable[str] | None,
    registry: Path | None = None,
    *,
    exclude: Iterable[str] = (),
) -> list[Path]
```

Expand root globs (+ an optional registry file) into concrete directories.

The ONE door for "which experiment directories does this cross-experiment
command read": ``growth-database``, ``aggregate`` and the study registry all
resolve through it, so a glob, a literal path and an exclusion mean the same
thing everywhere. Patterns are ``~``-expanded and may be globs (``**``
allowed); a literal path is kept as-is. Results are deduplicated on their
physical path and returned sorted per pattern, so a registry's order is the
output's order.

``exclude`` holds literal paths (or globs) that are dropped even when an
include pattern matches them — that is how a study keeps a broad include glob
and still leaves out the one unusable date, with the reason recorded beside
it in the registry rather than in someone's memory.

Never auto-globs the cwd (the config-path foot-gun class): an empty result is
returned rather than silently ingesting the working tree.

**Args:**

- `roots`: Include patterns: literal paths or globs (`~` expanded, `**` allowed); `None` means none. Only matches that are directories are kept.
- `registry`: An optional registry file (`read_registry`) whose entries are appended after `roots`.
- `exclude`: Literal paths or globs dropped even when an include pattern matches them, compared by physical path.

### `_helpers.export_settings`

```python
def export_settings(config: Mapping[str, Any]) -> tuple[str, bool]
```

``(digitizer_bits, apply_contrast)``: the two settings bio2tiff turns a raw
frame's counts into a TIFF's with, read once for the run and its preview.

The one door for both, so a reader of the TIFFs (the movies' display range in
raw counts) cannot disagree with the writer about whether the counts moved.

**Args:**

- `config`: The experiment config; `acquisition.digitizer_bits` (default ``"16"``) and `acquisition.contrast_adjustment` (default off) are read, and contrast is never applied with `fluorescence_is_expression` on.

**Raises:**

- `ValueError`: when `acquisition.contrast_adjustment` or `acquisition.fluorescence_is_expression` is not a JSON true or false (`config_switch`): `bool` read a quoted ``"false"`` as on and stretched every frame. Its callers, bio2tiff's run and preview and the movies run, answer it as a refusal.

### `_helpers.export_was_raw`

```python
def export_was_raw(tiff_root: Path | str | None, position: str, channel: str) -> bool
```

Whether ``position``/``channel``'s TIFFs were exported WITHOUT the contrast
stretch, by the export's own record.

The one reader of that fact. Read from `Tiff/_bio2tiff_export.json`, never from
the config: turning `acquisition.contrast_adjustment` on or off does nothing to
TIFFs already on disk. Raw only when every record entry for the directory says
``contrast_adjustment: false``; no record, no entry, or an entry with no recorded
params is a stretched (legacy) export, so an old tree is never transformed twice.

**Args:**

- `tiff_root`: The experiment's TIFF root (`Tiff/`); `None` reads as stretched.
- `position`: The position directory name (`PosNN`).
- `channel`: The channel directory name.

**Raises:**

- `ValueError`: The directory's entries disagree (one source exported raw, another stretched), so its frames are not one kind; re-export it.

### `_helpers.expression_column`

```python
def expression_column(channel: str, background: str) -> str
```

The per-cell-frame column name of ``channel`` minus one background.

**Args:**

- `channel`: The reporter channel's name.
- `background`: The background subtracted, one of `REPORTER_BACKGROUNDS`.

### `_helpers.expression_columns`

```python
def expression_columns(df: Any, channel: str) -> Any
```

``DataFrame[expression_minus_<bg> for each background]`` for one reporter.

The cell's mean minus each of `REPORTER_BACKGROUNDS`, per cell-frame, from a
lineage table, in that order (`expression_value_column` names each). A NaN
anywhere (an unmeasured frame, a cell with too few cell-free pixels around it)
stays NaN: never zero, never another background. There is no bleed-through
correction in any column.

**Args:**

- `df`: A lineage per-cell table (a pandas DataFrame) holding the reporter's columns (`reporter_columns`); not modified. A missing column raises `KeyError`.
- `channel`: The reporter channel's name.

### `_helpers.expression_value_column`

```python
def expression_value_column(background: str) -> str
```

``expression_minus_<background>``: a column of `expression_columns`' frame.

**Args:**

- `background`: One of `REPORTER_BACKGROUNDS`.

### `_helpers.figure_colour_overrides`

```python
def figure_colour_overrides(config: Mapping[str, Any]) -> dict[str, str]
```

Lower-cased channel -> colour that figures and growth movies draw it in,
where the generic tables would not match the movie.

- When Phase is the only growth channel (`growth_channels`), it is the cells:
  it takes the movie colour of the first selected fluorescence channel (on a
  reporter experiment, the first reporter), else `PHASE_CELLS_COLOUR`.
- Under `acquisition.fluorescence_is_expression` each reporter takes its
  movie colour (`movie_channel_colour`), not the sheet's role colour.

Empty on a co-culture, so its role colours and chamber-average grey stand.

**Args:**

- `config`: The experiment config, read as `growth_channels`, `reporter_channels` and `movie_channel_colour` read it.

### `_helpers.fit_usability`

```python
def fit_usability(status: Any) -> str
```

``"ok"`` | ``"provisional"`` | ``"refused"`` for a fit row's ``status``.

A blank/absent status is a pre-contract vintage: it made no verdict, so it
reads as ``"ok"`` rather than having a refusal invented for it (the mirror of
the defect this contract closes).

**Args:**

- `status`: A dose-response fit row's `status` text (`"fit ok"`, `"unconstrained: ..."` or a refusal reason); blank, NaN or `None` reads as ok.

### `_helpers.flow_mask_types`

```python
def flow_mask_types(config: Mapping[str, Any]) -> list[str]
```

``optical_flow.mask_types``: the mask sets optical flow reads, one door.

A list, or a comma-separated string; blank or absent is ``["binary"]``.

**Args:**

- `config`: The experiment config.

### `_helpers.fluorescence_is_expression`

```python
def fluorescence_is_expression(
    config: Mapping[str, Any],
    *,
    invalid: bool | None = None,
) -> bool
```

``acquisition.fluorescence_is_expression``: fluorescence measures, not labels.

Read through `config_switch`: ``bool`` read a quoted
``"false"`` as on, which ran a labelled co-culture as one strain with
reporters. Every stage refuses such a value by name before its runner starts
(`stages.registry.validate_stage`), so a runner never reaches the raise.

**Args:**

- `config`: The experiment config; only `acquisition.fluorescence_is_expression` is read (absent or null means False).
- `invalid`: For a reader that must never raise (`friendchip status`, the webapp's hints): the value for anything but a JSON true or false, after one warning naming it; `None` (a stage) refuses.

**Raises:**

- `ValueError`: when the key holds anything but a JSON true or false and ``invalid`` is `None`.

### `_helpers.fluorophore_colour`

```python
def fluorophore_colour(channel: Any) -> str
```

A channel's own colour — the fallback when its cell type has none: its
fluorophore's (`FLUOROPHORE_COLOURS`), else its name's spectral family's
(`FAMILY_COLOURS`), else grey.

**Args:**

- `channel`: A channel name, matched case-blind: a known fluorophore anywhere in it wins, then its spectral family; `None` or empty gives grey.

### `_helpers.flux_line_depth_frac`

```python
def flux_line_depth_frac(config: Mapping[str, Any]) -> float
```

``growth_of.flux_line_depth_frac``, clamped to [0, 0.45]; THE resolver.

``is not None``, never ``or``: 0 selects the legacy ROI-edge form (the
opening edge; all four edges only where the orientation is unresolved)
and must not become 0.30, which is what optical_flow's ``or 0.30`` did.

**Args:**

- `config`: The experiment config; only `growth_of.flux_line_depth_frac` is read. Absent or unparseable gives the default 0.30.

### `_helpers.flux_line_image_row`

```python
def flux_line_image_row(
    config: Mapping[str, Any],
    h: int,
    w: int,
    side: str | None,
) -> int | None
```

The image row growth_of's flux line sits on, or None when there is none
to draw: no resolved opening, or a fraction of 0 (the ROI-edge form).

**Args:**

- `config`: The experiment config; `growth_of`'s geometry keys and `growth_of.flux_line_depth_frac` are read (a fraction of 0 gives `None`).
- `h`: The mask frame's height in pixels.
- `w`: The mask frame's width in pixels.
- `side`: The chamber's opening edge, `"top"` or `"bottom"` (from the crop/stab rectangles); anything else, `None` included, gives `None`.

### `_helpers.force_recompute`

```python
def force_recompute(config: Mapping[str, Any]) -> bool
```

True when the user asked for a full recompute (``--force``).

Several stages skip expensive work when its output is already on disk —
growth_radius_analysis reuses a 2.6 GB raw measurement CSV, for instance.
That is right by default, but it also means a FIX to how those files are
produced never reaches disk: a re-run reports rc=0 having reused the old
output. Before this flag the only lever was deleting the file by hand.

**Args:**

- `config`: The run's config; only the runtime-only `_force_recompute` key that `--force` sets is read.

### `_helpers.forget_sheet_narrowing`

```python
def forget_sheet_narrowing() -> None
```

Let the next stage state its sheet-declared channel skip again.

### `_helpers.frame_interval_min`

```python
def frame_interval_min(config: Mapping[str, Any]) -> float
```

The nominal minutes between frames: ``growth_analysis.time_between_images_min``,
or its default when unset (`declared_interval_min`, which refuses a bad value).

**Args:**

- `config`: The experiment config.

### `_helpers.frame_pair_stride`

```python
def frame_pair_stride(frame_numbers: list[int]) -> int | None
```

The frame step one flow pair spans: the DOMINANT step of a frame list.

The one definition of "a pair" shared by the producer (``optical_flow``) and the
consumer (``growth_of``). A frame pair is a measurement over ONE step of the mask set;
every rate conversion downstream assumes a single interval per pair (the
acquisition interval, or ``growth_of.frame_interval_seconds`` for an
intentionally strided set). So the step is the most common difference between
consecutive absolute frame numbers — 1 for a full export, whatever the start
frame, 10 for a uniformly strided one — with ties resolved to the finer step.
``None`` when there is no pair at all.

**Args:**

- `frame_numbers`: The absolute frame numbers of the mask set, in any order; duplicates count once.

### `_helpers.frame_runs`

```python
def frame_runs(frames: Iterable[int]) -> list[list[int]]
```

Sorted frame numbers folded into inclusive ``[first, last]`` runs, the shape
the export record and the identity records store frame sets in.

**Args:**

- `frames`: Frame numbers, in any order, repeats allowed.

### `_helpers.growth_channels`

```python
def growth_channels(
    config: Mapping[str, Any],
    stage: str | None = None,
) -> tuple[str, ...]
```

The ONE door for "which channels does a growth analysis read tables under".

`configured_growth_channels` (the config), narrowed by the sample sheet: a
channel the sheet declares absent at EVERY selected position is dropped, with
ONE log line saying so. A campaign that writes one config template names
mCherry in `channels.selected` on its GFP-only experiments too; without this,
every growth stage discovers mCherry's absence per position and logs ~200
"Channel folder missing" / "Missing lineage directory" warnings a run — the
reason is in the log, but as noise, not a statement. Segmentation and tracking already skip such
a channel by declaration; this is the same fact reaching the growth
stages.

The sheet is read through `experiment_fluor_channels`, so its rules hold here:
absence of a declaration is not a declaration of absence (no species column,
or any selected position the sheet names no channel for, leaves the config's
answer untouched), and a mixed experiment (say 15 co-culture + 5
monoculture positions) keeps both channels. The narrowing never empties the
set — a label-free experiment's only strain channel is Phase, which no sheet
names, and returning nothing is the data loss `configured_growth_channels`
describes — and never reorders it.

**Args:**

- `config`: The experiment config; read as `configured_growth_channels` reads it, plus the sample sheet in its source directory (none set: no narrowing).
- `stage`: The stage whose `<stage>.channels` narrows the selection; `None` applies no narrowing.

### `_helpers.growth_of_geometry`

```python
def growth_of_geometry(
    config: Mapping[str, Any],
    *,
    warn: bool = True,
) -> GrowthOfGeometry
```

THE reading of ``growth_of``'s geometry keys, for run, verify and figures.

`run` and `_verification_provenance` each parsed them, with inline fallbacks
that disagreed with ``default_config`` (``analysis_type`` "single" vs
"multi", ``h_slices`` 4 vs 1, ``v_slices`` 3 vs 5); a key changed on one side
only reads "stage parameters changed" forever. Fallbacks now come from the
store; every config on the share carries all four keys, so no run changes.

**Args:**

- `config`: The experiment config; the `growth_of` section is read, an absent `analysis_type`, `h_slices`, `v_slices` or `margin` taking its `default_config` value and an absent or unparseable `roi` giving `None`. `analysis_type` resolves through `config_choice`, so an unrecognised value warns and runs the default `multi`. Slice counts are clamped to 1-10 and the margin to 0-200 px.
- `warn`: Whether an unrecognised `analysis_type` is reported; `False` where the stage that owns the key reports it on its own driver.

### `_helpers.identity_table`

```python
def identity_table(
    cells: Mapping[str, Mapping[str, Any]],
    other_slots: Iterable[tuple[str, int]] | None = None,
) -> dict[str, dict[str, str]]
```

``{channel: {label, partner_label, color}}`` for one chamber's cells.

``cells`` is ``{channel: {"culture": &lt;the sheet's word>, "role": &lt;folded
type or "">, "strain": &lt;verbatim>}}`` — one position's identity
(`factors.cell_identity`). The colour comes from `CULTURE_COLOURS` by type,
in strain-name order within a type; a Culture word it has no entry for
takes `OTHER_CULTURE_COLOURS` by its slot in ``other_slots`` (the
experiment's `other_culture_slots`; without it, this chamber's own order),
so two such types never share a colour; past either list, the
`fluorophore_colour`. The label is the Culture word (numbered when a type
repeats), else "&lt;channel> (role not declared)" in the fluorophore's colour.
The same shape as a preset table, so every figure reads it through the one
door (`_get_channel_metadata`).

**Args:**

- `cells`: One position's identity, `{channel: {"culture", "role", "strain"}}`, as described above.
- `other_slots`: The experiment's `other_culture_slots`, so a type keeps its colour across positions; `None` uses this chamber's own order.

### `_helpers.interface_scope_gaps`

```python
def interface_scope_gaps(
    config: Mapping[str, Any] | None,
    analysis_dir: Path,
    positions: Iterable[int],
) -> str
```

What a stage's interface scopes lack because of how ``growth_analysis`` last
ran, as one sentence per gap for its message; empty when nothing is missing.

**Args:**

- `config`: The experiment's config, or `None`.
- `analysis_dir`: The ``Growth_rates_analysis/`` directory holding ``growth_scopes.json``.
- `positions`: The position numbers the stage reads.

### `_helpers.interface_thresholds`

```python
def interface_thresholds(
    config: Mapping[str, Any],
    distances_um: Sequence[float],
) -> dict[float, float]
```

``{distance µm: cut}`` — ``partner_fraction_<R>um >= cut`` puts a cell-frame in
``interface_<R>um``. The ONE resolver; every runner reads its cut from here.

``growth_radius_analysis.interface_threshold`` is a mapping keyed by distance
(``{"5": 0.1, "10": 0.2, "15": 0.3}``; keys are µm, as JSON strings or
numbers) or one number meaning the same cut at every distance. Absent ->
``DEFAULT_INTERFACE_THRESHOLDS``. A configured distance with no cut RAISES,
naming it: a silent fallback is how an uncalibrated 0.1 reached every scope.
The pre-schema-6 ``growth_radius_movies.partner_fraction_threshold`` is
carried into this key by ``config.store.load_stage_config``,
not read here. `is None`, not `or`: 0.0 is a legitimate (every-cell) cut.

**Args:**

- `config`: The experiment config; `growth_radius_analysis.interface_threshold` is read (a legacy uncalibrated value is converted to the calibrated default first).
- `distances_um`: The partner distances (µm) to give a cut for, normally `growth_radius_analysis.distances_microns`; each must match a key of a per-distance mapping to within 1e-6 µm.

### `_helpers.is_analysis_root`

```python
def is_analysis_root(directory: Path) -> bool
```

Is ``directory`` one experiment's analysis directory: named as one,
holding growth_analysis's scope record, or holding a scope's growth table.
A study directory is none of these: its scope directories hold results,
never a growth table.

**Args:**

- `directory`: The directory a path-driven command would write its scope directories (or its own output directory) into; it need not exist.

### `_helpers.kept_split_tokens`

```python
def kept_split_tokens(config: Any, section: str) -> tuple[frozenset[str], bool] | None
```

``(tokens, root_kept)``: the split folders a reader takes one stage's
per-split outputs from, and whether it takes the unsplit run's flat files;
``None`` when ``splits.split_ranges`` declares no split, so every folder is
read.

The tokens (`sanitize_split_label`) are the declared splits, an entry
without a valid range left out as every runner leaves it
(`_resolve_split_ranges`), plus the splits ``<section>.selected_splits``
names. ``root_kept`` is always false: once a split is declared the unsplit
run's flat files are an earlier run's, even when the selection names the
root (`ROOT_SPLIT_LABEL` / `ROOT_SPLIT_TOKEN`), since every stage refuses
the root in a selection then; the readers name them as left
out, as they name an undeclared split's folder. Judged by name
against the config, never by walking the tracking tree: a study member may
have none.
The one rule for the aggregate's CSV (its rows, `undeclared_split_rows`)
and time course (`growth_time_files`) and the warehouse.

**Args:**

- `config`: The experiment config (a mapping; anything else declares nothing).
- `section`: The config section whose ``selected_splits`` the stage that wrote the outputs follows (``growth_time_analysis``); a section the config lacks selects nothing.

### `_helpers.logger`

```python
logger = logging.getLogger('friendchip.runners')
```

### `_helpers.member_config`

```python
def member_config(exp_dir: Path) -> dict[str, Any] | None
```

A member experiment's own ``friendchip_config.json``, as stored.

``None`` when the experiment has no config file; ``{}`` (with a warning) when
it cannot be read — a cross-experiment build reads labels and declarations
from members, and one unreadable file must not fail it. The one reader:
growth_aggregate, growth_database and growth_model each opened the literal
filename themselves, one of them with a bare ``json.loads``.
Not default-merged, like ``config.store.load_config``: a reader asks
for the keys it needs and supplies its own fallback.

**Args:**

- `exp_dir`: The member experiment's directory, where its `friendchip_config.json` would be.

### `_helpers.member_tiff_root`

```python
def member_tiff_root(exp_dir: Path, config: Mapping[str, Any] | None = None) -> Path
```

A member experiment's TIFF root, as `_tiff_root` resolves it for that member.

For a cross-experiment reader (the aggregate's and the warehouse's frame
clock, the study and warehouse fingerprints), which holds an experiment
directory rather than a stage config: `paths.tiff_directory` from the
member's own config, relative to ``exp_dir`` or absolute, else ``Tiff``.
A reader and the fingerprint of what it read must name the same file, so
both come through here.

**Args:**

- `exp_dir`: The member experiment's directory (where its config lives).
- `config`: The member's config when the caller already holds it; ``None`` reads it with `member_config`. A missing or unreadable config takes the default root.

### `_helpers.metric_owner`

```python
def metric_owner(name: str, metrics: Iterable[str] = ()) -> str | None
```

The metric a filename is tagged with, or None — by WHOLE token, longest first.

Ownership used to be a substring test, so ``growth_rate`` claimed
``…_growth_rate_all_windows_normalised.csv`` and a positive-only run deleted
the signed analysis. Every spelling is considered: the current
token (``positive_only``), the legacy metric prefix (``growth_rate_…``) and
the normalised re-run's ``<metric>_normalised``.

**Args:**

- `name`: A filename; its extension is ignored.
- `metrics`: Further metric column names to recognise beside those in `METRIC_TOKENS`.

### `_helpers.metric_token`

```python
def metric_token(metric: str | None) -> str | None
```

Short, self-explaining discriminator for a growth-trajectory metric.

**Args:**

- `metric`: A metric column name; `None` or empty gives `None`, and a column without a token is returned as is.

### `_helpers.missing_reporter_columns`

```python
def missing_reporter_columns(
    columns: Iterable[str],
    reporters: Iterable[str],
) -> list[str]
```

The reporter columns a lineage table's header lacks, in a stable order.

A table written before the reporter measurement (or before one of its
backgrounds) lacks some; the analyses refuse it rather than fall back to the
Phase ``intensity_mean``.

**Args:**

- `columns`: A lineage table's column names (its header).
- `reporters`: The reporter channel names (`reporter_channels`); their columns are checked in this order.

### `_helpers.movie_channel_colour`

```python
def movie_channel_colour(config: Mapping[str, Any], channel: str) -> str
```

``#RRGGBB``: the colour the Movies tab draws ``channel`` in, globally.

``movies.channels.<channel>.colour`` when the user set a readable one (alpha
dropped: a figure line is opaque), else ``movies.colour_preset``'s colour for
it, else its `fluorophore_colour`. The sheet's per-position styles are not
read: this answers for a reporter experiment, where the movie leaves them out.

**Args:**

- `config`: The experiment config; ``movies.channels`` and ``movies.colour_preset`` are read.
- `channel`: The channel name, matched case-blind.

### `_helpers.name_list`

*Defined in `friendchip.io.names`.*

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

- `raw`: The configured value, e.g. ``positions.selected``. A list or tuple is read item by item; any other value (``None``, a string, a dict) gives an empty list.

### `_helpers.name_with_metric`

```python
def name_with_metric(base: str, metric: str | None) -> str
```

``<base>_<metric-token>`` — the qualifier FOLLOWS what the file shows.

ORDER IS THE POINT. Leading with the metric
(``growth_rate_all_windows_anova_results_starveddrug.csv``) sorts a directory by
trajectory instead of by subject and buries the descriptor; ``plots/`` has
always done it the other way. Enforced by a rule in the maintainers' test
suite.

Callers append the split suffix afterwards, so the full form is
``<base>_<metric-token>_<split>.ext`` — split always last.

**Args:**

- `base`: The filename's descriptor, without split suffix or extension.
- `metric`: The metric column the file shows; `None` or empty leaves `base` unchanged, and a column without a token is appended as spelled.

### `_helpers.not_acquired_by_dir`

```python
def not_acquired_by_dir(
    tiff_root: Path | str | None,
) -> dict[tuple[str, str], frozenset[int]]
```

``{(PosNN, channel): frames}`` the export recorded as not acquired, for every
channel that has any. The one parser of the record's ``not_acquired`` runs.

Read from `Tiff/_bio2tiff_export.json`, never inferred from a missing TIFF: a
TIFF lost after the export is a gap, not a skipped loop. Empty when
there is no record or nothing skipped.

**Args:**

- `tiff_root`: The experiment's TIFF root (`Tiff/`); `None` gives an empty map.

### `_helpers.not_acquired_frames`

```python
def not_acquired_frames(
    tiff_root: Path | str | None,
    position: str,
    channel: str,
) -> frozenset[int]
```

The frames of ``position``/``channel`` the export recorded as not acquired
(`not_acquired_by_dir`); empty when none are.

**Args:**

- `tiff_root`: The experiment's TIFF root (`Tiff/`); `None` gives an empty set.
- `position`: The position directory name (`PosNN`).
- `channel`: The channel directory name.

### `_helpers.optical_flow_channel_dirs`

```python
def optical_flow_channel_dirs(analysis_dir: Path) -> list[tuple[str, Path]]
```

Return ``(channel, channel_dir)`` under one ``<mask>_<pairing>`` directory.

The discovery counterpart to :func:`optical_flow_job_dir`: it accepts both
layouts, so a tree written before 2026-08-23 — whose channel directories sit
one level down under ``farneback/`` — is still discovered.

**Args:**

- `analysis_dir`: One `<mask>_<pairing>` directory of a flow tree; it must exist.

### `_helpers.optical_flow_job_dir`

```python
def optical_flow_job_dir(
    root: Path,
    pos: str,
    analysis_dir: str,
    channel: str,
    *,
    prefer_existing: bool = False,
) -> Path
```

The ONE door for an optical-flow job directory, in either flow tree.

The current layout is ``<root>/<pos>/<mask>_<pairing>/<channel>/``. A WRITER
always gets that. A READER passes ``prefer_existing=True`` and gets the
pre-2026-08-23 ``…/<mask>_<pairing>/farneback/<channel>/`` back when that is
the shape actually on disk.

Both runners must ask here rather than build the path themselves:
``growth_of`` READS what ``optical_flow`` WROTE, so a layout the two disagree
on makes the second stage silently find nothing — and both stages are
``enabled: false`` by default, so nobody would notice until someone turned
them on.

**Args:**

- `root`: The flow tree's root: `Optical_flow_analysis/` for optical_flow, `Optical_flow_GR/` for growth_of.
- `pos`: The position directory name (e.g. `"Pos03"`).
- `analysis_dir`: The `<mask>_<pairing>` directory name (e.g. `cp_masks_paired`).
- `channel`: The channel directory name.
- `prefer_existing`: True for a reader: when the current directory does not exist and the pre-2026-08-23 `farneback/` one does, return that instead. A writer leaves it False.

### `_helpers.other_culture_slots`

```python
def other_culture_slots(
    cells_by_position: Mapping[Any, Mapping[str, Mapping[str, Any]]],
) -> list[tuple[str, int]]
```

The ``(type key, copy)`` slots of every Culture word with no
`CULTURE_COLOURS` entry, in the order they first appear on the sheet
(positions ascending, each row's cells in sheet order) — the index into
`OTHER_CULTURE_COLOURS`. Experiment-wide, so a type keeps one colour at
every position (a monoculture of the second type is not recoloured first).

**Args:**

- `cells_by_position`: Position to that position's identity map (the `cells` that `identity_table` takes), for every position on the sheet; positions are taken in ascending order.

### `_helpers.position_labels`

```python
def position_labels(
    config: Mapping[str, Any] | None,
    numbers: Iterable[Any],
) -> dict[int, str]
```

``{number: shown name}`` for code that draws without the config (a worker).

**Args:**

- `config`: The experiment's config, or `None`.
- `numbers`: The analysed positions' numbers.

### `_helpers.position_name`

```python
position_name = _names.position_name
```

### `_helpers.position_numbers`

```python
def position_numbers(values: Any) -> Any
```

``_parse_position_index`` over a pandas Series, vectorised: float, NaN
where a name carries no trailing number.

The door for a whole column. Four inline ``.str.extract`` digit-run
copies (growth_model, growth_movies' summary path, the output sort) skipped
the strip, so ``"Pos03 "`` was NaN there and 3 here, and the sort took the
FIRST digit run.

A value that is already a number is taken as one: a position column with a
blank cell reads back float, and the text of ``3.0`` ends in the digit 0.

**Args:**

- `values`: A pandas Series of positions: numbers (``3``, ``3.0``) or names (``"Pos03"``, surrounding whitespace ignored).

### `_helpers.position_selection_record`

```python
def position_selection_record(config: Mapping[str, Any]) -> dict[str, list[int]]
```

`PositionSelection.record` for ``config``'s own tracking tree: what a job
record's parameters add, so run and verify compute it alike.

**Args:**

- `config`: The experiment config; its source directory locates ``Tracking/``.

### `_helpers.positions_without_rois`

```python
def positions_without_rois(config: Mapping[str, Any]) -> list[str]
```

Selected positions lacking a usable cropping OR stabilisation rectangle.

Such a position is segmented on the full, unstabilised frame and skipped by
every depth reader, and nothing said so. Read through the same
resolvers the runners use, so a malformed rectangle counts as missing.

**Args:**

- `config`: The experiment config; `positions.selected` and each position's rectangles under `crop_stabilisation.positions` are read.

### `_helpers.presence_window`

```python
def presence_window(
    counts_by_frame: Mapping[int, float],
    min_cells: float = MIN_CORROBORATED_CELLS,
    smoothing: int = PRESENCE_SMOOTHING_FRAMES,
    *,
    missing_is_zero: bool,
) -> dict[str, Any]
```

``{"first", "last", "n_frames"}`` of the frames where the smoothed count of a
channel's cells is at least *min_cells* — the direct reading of "this strain
lasted until frame N". The median is centred and shrinks at the edges.

``missing_is_zero`` says what a frame ABSENT from *counts_by_frame* means, and the
two callers differ: a tracked table has no row for a frame with no cells, so
there it is 0 and the span is filled; the derivation's per-frame record lists
only the frames that were derived (a frame range, test mode), so there a gap is
"not measured" and the median runs over the recorded frames in order — filling
it with zeros read a sampled record as an empty channel. Pure Python on purpose:
this module is the stdlib-only base every other helper imports from.

**Args:**

- `counts_by_frame`: Absolute frame number to that frame's count of the channel's cells.
- `min_cells`: The smallest smoothed count that counts as present (default 3).
- `smoothing`: The rolling median's width in frames (default 9), centred on each frame: 2 * (smoothing // 2) + 1 frames, so an even value is rounded up; the window shrinks at the ends.
- `missing_is_zero`: What a frame absent from `counts_by_frame` means: True counts it as 0 cells over the whole span, False leaves it out (not measured).

### `_helpers.read_lineage_csv`

```python
def read_lineage_csv(
    csv: Path,
    *,
    wanted: Iterable[str],
    required: Iterable[str] = (),
    raise_unreadable: bool = False,
) -> Any | None
```

Read the columns of a lineage CSV that exist, or ``None`` when it cannot serve.

``None`` covers: unreadable header, a ``required`` column absent, unreadable
body, empty body — each runner maps it to its own empty value. Columns come
back in FILE order (pandas ignores ``usecols`` order), so callers must not
rely on the order of ``wanted``.

With *raise_unreadable*, a table that cannot be read (the header or body
read raised: not text, not a table, not openable, or zero bytes, since a
lineage table always has a header) raises that error instead, so the caller
can count it as a failed read rather than as a table with nothing to give. A ``required`` column absent and an empty body still give
``None``.

**Args:**

- `csv`: The lineage per-cell table to read.
- `wanted`: The columns to read, where present; absent ones are skipped silently.
- `required`: Columns the header must hold, else `None` is returned without reading the body.
- `raise_unreadable`: Raise the `OSError` of a read that failed, or a `ValueError` naming the file for a decode or parse error, after logging it, instead of returning `None`.

### `_helpers.read_registry`

```python
def read_registry(registry: Path) -> list[str]
```

A registry is a JSON array of paths, or a newline-delimited list (# comments).

**Args:**

- `registry`: Path to the registry file (`~` is expanded); an unreadable file raises `FileNotFoundError`.

### `_helpers.renderer_slots`

```python
def renderer_slots(
    config: Mapping[str, Any],
    expt_config: str | None = None,
) -> dict[str, str]
```

``{channel name (lower) → renderer slot}``, from `growth_channels`.

The slots used to be assigned by substring — ``"gfp" in ch.lower`` took
the first, ``mcherry``/``mch``/``tritc`` the second, and any other name was
``continue``d past. On a label-free experiment the strain channel IS Phase
(`growth_channels`), so every position was skipped and the stage reported
rc=0 "10 position(s) processed" over an empty ``movies/`` and ``plots/``. The slots were then still NAMED GFP and
mCherry and coloured by that name, so a YFP strain took the GFP slot's
colour and a label-free Phase was drawn in the first slot's.

The channels take the slots in `channel_display_order` — the order a legend
lists their cell types, prototroph first — so the slot is only a draw order
and the same for any fluorophore. Without *expt_config* that order falls back
to the channel names. Phase on a co-culture is not a strain channel and is
not in the map. A third strain channel has no slot: the renderer is
two-channel, and it is skipped with a warning rather than silently dropped.

**Args:**

- `config`: The experiment config, read through `growth_channels`.
- `expt_config`: The experiment type the cell-type order comes from (a preset name or an `ExperimentStyle`); `None` declares no role: channels go by name, except that GFP and mCherry follow any other channel.

### `_helpers.report_positions_without_data`

```python
def report_positions_without_data(
    requested: Iterable[int],
    produced: Iterable[int],
    *,
    callback: ProgressCallback | None = None,
    config: Mapping[str, Any] | None = None,
) -> list[int]
```

Name the positions that were asked for but contributed nothing, and warn.

A per-split "this split doesn't cover this position" skip is expected in a
multi-split experiment, so it can't fail a job on its own — but a position that
produced no data under *any* split has silently vanished from the outputs. Both
growth runners aggregate over splits and would otherwise report only their
successes ("N position(s) OK"), which is true and misleading. Returns the sorted
missing list for the caller's ``details``.

**Args:**

- `requested`: The position numbers the stage was asked to run.
- `produced`: The position numbers that produced data under at least one split.
- `callback`: Progress callback the warning is sent to; `None` logs it at INFO instead. It is also logged as a warning either way.
- `config`: The experiment's config, so a chamber is named ``PosNN-kk`` (`display_position_number`); `None` names every position plain.

### `_helpers.reporter_background_column`

```python
def reporter_background_column(channel: str, background: str) -> str
```

The lineage-table column of one reporter background, e.g. ``background_gap_GFP``.

**Args:**

- `channel`: The reporter channel's name, spelled as in the lineage table's columns (e.g. `GFP`).
- `background`: One of `REPORTER_BACKGROUNDS`.

### `_helpers.reporter_channels`

```python
def reporter_channels(config: Mapping[str, Any]) -> list[str]
```

The selected channels that are reporters to MEASURE, never strains to track.

Empty unless `fluorescence_is_expression` is on; then every selected channel
that is not a transmitted-light one. One strain carrying PptsG-mCherry
and ParaE-GFP has both in every cell, so sorting its cells by colour would make
two false strains and turn a promoter switching on into a cell leaving a track.

**Args:**

- `config`: The experiment config; `acquisition.fluorescence_is_expression` and `channels.selected` are read.

### `_helpers.reporter_columns`

```python
def reporter_columns(channel: str) -> tuple[str, ...]
```

``(mean, *backgrounds)``: the lineage-table columns of one reporter.

The cell's mean first, then one background column per `REPORTER_BACKGROUNDS`
entry, in that order. The ONE spelling: ``lineage`` writes them and every reader
looks them up through here, so a rename cannot leave a reader on the old name.

**Args:**

- `channel`: The reporter channel's name, spelled as in the lineage table's columns (e.g. `GFP`).

### `_helpers.reporter_export_refusal`

```python
def reporter_export_refusal(
    config: Mapping[str, Any],
    tiff_root: Path | None,
) -> str | None
```

Why this export cannot be measured as expression, or None when it can.

Checked against the export's own record, not the config: `contrast_adjustment`
stretches every frame to the full range on its own percentiles, which erases
the frame-to-frame and cell-to-cell levels, and turning the setting on or off
does nothing to TIFFs already on disk. An entry with no recorded params could
be either, so it refuses too.

**Args:**

- `config`: The experiment config; its reporter channels come from `reporter_channels`, and none gives `None`.
- `tiff_root`: The experiment's TIFF root (`Tiff/`), whose `_bio2tiff_export.json` is read; `None` (no TIFF directory) refuses.

### `_helpers.reporter_table_refusal`

```python
def reporter_table_refusal(
    pos_dirs: Iterable[Path],
    channels: Iterable[str],
    split_tokens: Iterable[str],
    reporters: Iterable[str],
) -> str | None
```

Why a reporter analysis cannot run on these lineage tables, or ``None``.

Reads each table's HEADER in the analysis's scope and names the first one that
lacks a reporter column: it was written before the reporter measurement (or
before one of its backgrounds), and the analysis refuses it rather than fall back
to the Phase ``intensity_mean``. It runs on the DRIVER, before any
output: both loaders swallow a worker's exception into a warning and rc=0.

**Args:**

- `pos_dirs`: The analysis's `Tracking/PosNN/` position directories.
- `channels`: The channels whose lineage tables are checked under each position.
- `split_tokens`: The split tokens to check each channel under (`ROOT_SPLIT_TOKEN` for an unsplit experiment).
- `reporters`: The reporter channel names whose columns every table must hold; empty gives `None` without reading anything.

### `_helpers.resolve_growth_metrics`

```python
def resolve_growth_metrics(value: Any) -> list[str]
```

Resolve a configured growth ``metric`` value to the list of metrics to run.

A blank value or ``"both"`` expands to both trajectories
(``GROWTH_TRAJECTORY_METRICS``); any specific column name restricts to it.

**Args:**

- `value`: The configured `metric` value of a growth stage: blank, `None` or `"both"` (any case) runs both trajectories; anything else is taken as one column name.

### `_helpers.restore_export_contrast`

```python
def restore_export_contrast(
    config: Mapping[str, Any],
    tiff_root: Path | str | None,
    position: str,
    channel: str,
) -> bool
```

Whether a stage that computes on ``position``/``channel``'s TIFF pixels applies
the export's contrast transform to each frame itself.

Segmentation, stabilisation, denoising, optical flow and the webapp's ROI seeding
were built and tuned on stretched TIFFs, and the Phase transform is not linear
(gamma 0.6), so it survives Omnipose's own normalisation. On a raw export
(`export_was_raw`) they apply `adjust_contrast` to the full frame as read, before
any crop or shift, and so receive the bytes a stretched export writes: one
segmentation method across old and new experiments. Never with
`fluorescence_is_expression` on: those experiments are always exported raw and
have always been segmented raw.

**Args:**

- `config`: The experiment config; only `acquisition.fluorescence_is_expression` is read.
- `tiff_root`: The experiment's TIFF root (`Tiff/`) whose record is read.
- `position`: The position's name; a chamber reads its source's record entry (`source_position`).
- `channel`: The channel directory name.

### `_helpers.scoped_analysis_root`

```python
def scoped_analysis_root(
    data_path: Path,
    out_root: Path | None = None,
    *,
    has_scope_column: bool,
) -> Path | None
```

The experiment analysis directory that makes a table with a ``scope``
column given by path a refusal, or ``None`` when it is not one.

Such a table (an aggregate) is analysed per scope into
``<root>/<scope>/<analysis>/``, and each scope it does not carry has its
earlier results removed there. When ``<root>`` is an experiment's analysis
directory those are the experiment's own results under the same names, so
the path-driven study commands (``growth-model``,
``growth-significance-multi``) refuse it before anything is written or
removed, each naming its own hazard; so is a
``<root>`` anywhere below one, and the directory returned is that analysis
directory.

**Args:**

- `data_path`: The growth table given by path.
- `out_root`: The directory each scope's output directory would go under (``--output-dir``); ``None`` is the table's analysis root.
- `has_scope_column`: Whether the table carries a ``scope`` column; a table that does not is never refused here.

### `_helpers.shown_chamber_refusal`

```python
def shown_chamber_refusal(name: Any) -> str | None
```

Why ``name`` cannot name a position: it is a chamber's old shown name.

``Pos02.2`` parses as position 2 (`_parse_position_index` reads the last
digit run), which would silently name the image's other chamber or the image
itself, so where a user writes a position it is refused with the name to
write instead (``Pos02-02``). `None` for anything else.

**Args:**

- `name`: What the user wrote for a position.

### `_helpers.skipped_cell_props_refusal`

```python
def skipped_cell_props_refusal(tables: Iterable[Path]) -> str | None
```

Why a stage cannot read these lineage tables, or ``None``.

A table lineage built with `lineage.skip_cell_props` on carries none of the
`CELL_PROP_COLUMNS` (no area, centroid, axes or intensity), which the growth
analyses read and the growth rates the movies draw are fitted from, so the
stage refuses it by name rather than fail on a missing column or
measure nothing. The text names no stage, as the movies and the Tracking Viewer
show it too. A table holding any of them is passed: the
setting drops them all together, and a table lacking only some is not its
work. It reads
what is ON DISK, not the current setting: the table lineage wrote
(`RAW_LINEAGE_CSV_NAME`) when it sits beside the one given, since an older
growth-rate table there can still carry the columns lineage has since dropped.
A table with no rows is passed over. Runs on the driver, before any output.

**Args:**

- `tables`: Lineage tables (either name) or their `lineage/` directories.

### `_helpers.slot_style`

```python
def slot_style(
    expt_config: str | None,
    slot_channels: Mapping[str, str],
) -> ExperimentStyle
```

*expt_config* re-keyed by renderer slot: ``table[slot]`` is the label and
colour of the CHANNEL in that slot (``slot_channels``: slot → channel).

The renderer looks its colours up by slot (`_get_channel_metadata(style)[slot]`),
so this is how a slot is coloured by the cell it holds — any fluorophore, any
Culture word — rather than by a fixed fluorophore name. A
channel the style does not describe takes `channel_style`'s colour (Phase:
`PHASE_COLOUR`), else its `fluorophore_colour`. The name stays
*expt_config*'s, so a record or comparison of it is unchanged.

**Args:**

- `expt_config`: The experiment type (a preset name or an `ExperimentStyle`); `None` or empty gives the role-not-declared table, and the returned style keeps this name.
- `slot_channels`: Renderer slot (`"A"`, `"B"`) to the channel drawn in it, e.g. the inverse of `renderer_slots`.

### `_helpers.sort_for_output`

```python
def sort_for_output(df: Any) -> Any
```

Return *df* ordered for a human reading the file, position first.

Sorts by whichever of the canonical keys are present, in priority order.
Position is compared NUMERICALLY (so ``Pos10`` follows ``Pos9``, not
``Pos1``) via a temporary column that never reaches the file. A frame with
none of the keys is returned untouched, so this is safe to apply at every
write site.

**Args:**

- `df`: The table about to be written (a pandas DataFrame); `None` or an empty one is returned as is, and it is never modified in place.

### `_helpers.source_position`

```python
def source_position(config: Mapping[str, Any] | None, pos_name: str) -> str
```

The acquired position whose raw TIFFs and records ``pos_name`` reads.

A chamber's source (`chamber_source`), else ``pos_name`` itself. The ONE door
between an analysed position and ``Tiff/<PosNN>/``.

**Args:**

- `config`: The experiment's config; `None` gives ``pos_name``.
- `pos_name`: The analysed position's name.

### `_helpers.source_position_number`

```python
def source_position_number(config: Mapping[str, Any], number: int) -> int
```

`source_position` for a position number: a chamber's acquired number.

**Args:**

- `config`: The experiment's config.
- `number`: The analysed position's number.

### `_helpers.split_left_uncut`

```python
def split_left_uncut(config: Mapping[str, Any], split: str) -> bool
```

Whether ``growth_analysis.selected_splits`` leaves ``split`` out.

growth_analysis cuts every declared split of a whole-movie tree unless its
selection names others; a split it leaves out is never cut, so a reader
skips it, named (`LEFT_UNCUT`), as on a per-split tree. Names
are compared with separators and case ignored.

**Args:**

- `config`: The experiment config.
- `split`: The split's name or token.

### `_helpers.split_range_for_token`

```python
def split_range_for_token(
    config: Mapping[str, Any],
    split_token: str | None,
) -> tuple[int, int] | None
```

The configured ``(start, end)`` frames of one split token, or ``None``.

The token is the sanitised spelling and the config keeps the user's, so each
configured name is compared through `sanitize_split_label` (``starved Drug`` is
``starved-drug``), and case-insensitively as written, the comparison three
runners were making inline. The root token names the whole timelapse and has
no range.

**Args:**

- `config`: The experiment config; only `splits.split_ranges` is read.
- `split_token`: The sanitised split token (as in a split's output directory), matched against each configured name's sanitised spelling, or its spelling as written ignoring case; `None`, empty or the root token gives `None`.

### `_helpers.stale_cut_refusal`

```python
def stale_cut_refusal(
    config: Mapping[str, Any],
    handles: Iterable[SplitLineage],
    *,
    rates: bool = True,
) -> str | None
```

Why a stage cannot read these splits' growth tables, or ``None``: every
stale one named, a split's cut and, on a channel that is not cut, a fitted table.

A split cut out of a whole-movie lineage table is read only while it is the
cut of the current movie table over the window the config declares now
(`stale_cut_reason`): after lineage rebuilds the table, or a split is moved,
the cut on disk is an earlier one's until growth_analysis cuts it again. A declared split growth_analysis has not cut yet is named
too (`NOT_CUT_YET`), so a stage run before it names growth_analysis, never
lineage; one declared outside the span the movie was tracked over names
tracking and lineage, which growth_analysis would refuse it for
(`RETRACK_ADVICE`). A split with no cut folder that
``growth_analysis.selected_splits`` leaves out, which growth_analysis will
never cut, is skipped, named in one warning (`LEFT_UNCUT`), as on a
per-split tree; a stale cut of such a split
is refused, saying that no stage cuts it again. Runs
on the driver, before any output, beside the cell properties
refusal; the cut of a split the config no longer declares passes (no stage
reads it; growth_analysis removes it).

An unsplit tree, or one tracked per split, has no cut: there growth_analysis's
fitted table beside a lineage table rebuilt since holds another tracking's
cells, and is refused the same way, naming growth_analysis
(`SplitLineage.stale_fit_reason`, which keeps a table no record speaks of).

**Args:**

- `config`: The experiment config, for each split's declared window.
- `handles`: The lineage handles the stage reads, resolved with ``unfinished=True`` so a stale cut is among them.
- `rates`: ``False`` for a stage that can do without growth_analysis's rates and reads the table lineage wrote beside a stale fit (`SplitLineage.updated_or_raw`): only cuts are judged.

### `_helpers.study_type_colours`

```python
def study_type_colours(given: Mapping[str, Sequence[str]]) -> dict[str, str]
```

Cell type -> colour for a figure that pools several experiments.

``given`` holds, per type, the colours its members' identity records drew
it in. A member numbers its Culture words with no role colour
(`OTHER_CULTURE_COLOURS`) in ITS sheet's order, so the first member's colour
for "Type A" can be another's for "Type B", and a study figure that took the
first row's colour drew one type in different colours from run to run, or two
types in one. Where the members agree — each neutral type
in one colour, no two types sharing one — those colours are kept, so the
study draws what each member drew. Otherwise every type drawn only in those
neutral colours is renumbered over the study, in sorted type order, skipping
any colour another type already holds. Every other type keeps the colour
its members drew it in most often (a role's colour is the same in every
member). A type no member coloured is left out — the caller's fallback.

**Args:**

- `given`: Cell type to the colours its member experiments' identity records drew it in (one entry per record; blanks are ignored).

### `_helpers.style_or_blank`

```python
def style_or_blank(expt_config: str | None) -> str
```

*expt_config* itself, or ``""`` when nothing resolved.

For a field that is recorded or compared as a string: ``x or ""`` would also
replace an empty-named style that still carries figure colours.

**Args:**

- `expt_config`: What `factors.resolve_expt_config` returned.

### `_helpers.table_position_selection`

```python
def table_position_selection(
    config: Mapping[str, Any],
    table: Path,
    positions: Iterable[Any] | None = None,
) -> PositionSelection
```

`analysis_positions`' twin for a stage that reads a table's rows (a scope's
``growth_data.csv``) instead of the tracked tree: ``positions.selected``
(which ``--positions`` sets for one run) narrows the positions the table
holds, and "narrowed" means a position of the TABLE is left out. The one
derivation such a stage's run and verify share ([INV-11]).

**Args:**

- `config`: The experiment config; ``positions.selected`` is read.
- `table`: The table the rows are read from, named as each entry's source and in `PositionSelection.refusal`.
- `positions`: The table's position numbers (`position_numbers` of its ``position`` column; a NaN or a repeat is ignored); `None` reads them from ``table``. A table that cannot be read, or has no ``position`` column, holds no position, so nothing is narrowed.

### `_helpers.test_frame_window`

```python
def test_frame_window(
    start_frame: int,
    end_frame: int,
    split_range: tuple[int, int] | None,
    *,
    max_frames: int,
) -> tuple[int, int]
```

The frames ``--test`` analyses **within one split**.

A single window computed once for the whole run is the defect this exists to
stop: ``start_frame + max_frames`` is frames 0-60, which lies outside every
split but the first, so a later drug split reported "No valid results" on every
test run and the drug split — the only one the dose conclusions live in — was
never exercised. The window is therefore clamped INTO the
split before it is truncated.

**Args:**

- `start_frame`: The run's first frame.
- `end_frame`: The run's last frame; negative means open-ended.
- `split_range`: The split's configured `(start, end)` frames (`split_range_for_token`), a negative end being open-ended; `None` applies no clamp.
- `max_frames`: How far past the clamped start the window reaches: the returned end is at most start + max_frames and is inclusive, so up to max_frames + 1 frames.

### `_helpers.test_scope_positions`

```python
def test_scope_positions(
    positions: list,
    *,
    test: bool,
    level_of: Mapping[Any, Any] | None = None,
    key: Callable[[Any], Any] | None = None,
    max_levels: int = 2,
) -> list
```

Which positions ``--test`` touches — the ONE door for every growth stage.

Without a level map this is :func:`_test_reduce_positions`: the single
highest-index position, unchanged.

With one, it keeps the highest-index position at each of up to ``max_levels``
distinct levels, **lowest level first**. That is the whole point of the
helper: reducing to one position leaves one level and no control, so a
dose-response stage reading a test-mode table can never fit anything, and a
per-level view has nothing to compare. A single-level
experiment still reduces to one position, exactly as before.

``key`` maps an entry to the identifier ``level_of`` is keyed by — the
runners hold positions as ``(number, path)`` pairs as often as bare numbers.

**Args:**

- `positions`: The stage's positions, as names, numbers or `(number, path)` pairs; returned unchanged outside test mode or when there is at most one.
- `test`: Whether this is a `--test` run; False returns `positions` as is.
- `level_of`: Identifier to grouping level (e.g. a `build_group_map` result); `None` or empty reduces to the single highest-index position, as do fewer than two distinct levels. Otherwise a position with no level is not picked.
- `key`: Maps an entry to the identifier `level_of` is keyed by; `None` uses the entry itself.
- `max_levels`: How many distinct levels to keep a position at: the lowest and the highest for 2 (the default), evenly spaced in between for more.

### `_helpers.undeclared_split_rows`

```python
def undeclared_split_rows(
    frame: Any,
    config: Any,
    section: str,
    column: str,
) -> tuple[Any, list[str]]
```

``(frame, left_out)``: a table holding every split in its body, less the
rows of a split the config no longer declares, and those splits' labels.

The folder rule (`kept_split_tokens` on ``section``) applied to the split
column a body table carries (a growth table's ``split_label``, the partner
effect's ``split``), so the aggregate's CSV and the warehouse leave out the
same rows. A row with no split is not an undeclared split's and stays; with
no split declared, or no such column, every row stays.

**Args:**

- `frame`: The table (a pandas DataFrame), every split in its body.
- `config`: The experiment config (a mapping; ``{}`` declares nothing).
- `section`: The config section whose ``selected_splits`` the stage that wrote the table follows (``growth_analysis``).
- `column`: The column naming each row's split (``split_label``).

### `_helpers.unscoped_analysis_root`

```python
def unscoped_analysis_root(
    data_path: Path,
    out_root: Path | None = None,
    *,
    has_scope_column: bool,
) -> Path | None
```

The experiment analysis directory that makes a growth table given by path
a refusal, or ``None`` when it is not one.

A table with no scope (no ``scope`` column, and a directory that is not a
scope directory) carries no scope into its output names. Written into an
experiment's analysis directory those names collide with the results of the
scope tables given by path, so the path-driven study commands
(``growth-model``, ``growth-significance-multi``) refuse it before anything
is written or removed, each naming its own hazard. An
output anywhere below an analysis directory is refused too, and the
directory returned is that analysis directory. Only where the
output goes counts: a table sitting in an analysis directory and written
elsewhere is not refused.

**Args:**

- `data_path`: The growth table given by path.
- `out_root`: The directory the command writes under (``--output-dir``); ``None`` is the table's own directory.
- `has_scope_column`: Whether the table carries a ``scope`` column; a table that does is analysed per scope and is never refused here.

### `_helpers.uses_legacy_cropped_tree`

```python
def uses_legacy_cropped_tree(config: Mapping[str, Any], source_dir: Path) -> bool
```

Whether the experiment's frames come from the legacy pre-cropped tree.

True when the TIFF root is absent and ``Tiff_crop_stab/`` is present: the
frames are cropped and stabilised already, so no rectangle is applied (and
none is needed). The one predicate segmentation and `validate` share.

**Args:**

- `config`: The experiment config; `paths.tiff_directory` names the TIFF root (default `Tiff`).
- `source_dir`: The experiment's source directory, against which a relative TIFF root and `Tiff_crop_stab/` are resolved.

### `_helpers.with_chambers`

```python
def with_chambers(config: Mapping[str, Any], names: Iterable[str]) -> list[str]
```

``names`` with each image that has chambers replaced by its chambers.

An acquired position cut into chambers is not itself analysed:
selecting ``Pos02`` selects ``Pos02-01`` and ``Pos02-02`` (its chambers, in
order), so a selection rebuilt from the acquisition (bio2tiff, the webapp's
position range, ``--positions Pos02``) still reaches them. Order kept, no
duplicates.

**Args:**

- `config`: The experiment's config.
- `names`: Position names, as ``positions.selected`` holds them.

### `_helpers.with_figure_colours`

```python
def with_figure_colours(style: str | None, source: str | None) -> str | None
```

*style* carrying *source*'s figure colours (`ExperimentStyle.figure_colours`).

A position's own style (`factors.position_styles`) is read from the sheet
alone; the experiment's resolved style knows which channel is the cells and
in what colour the movie draws it. A renderer colouring each position by its
row passes both through here, or Phase as the cells falls back to grey. Without figure colours on *source*, *style* comes back unchanged.

**Args:**

- `style`: A position's style (an `ExperimentStyle`, a preset name, or `None`).
- `source`: The experiment's style from `factors.resolve_expt_config`.

### `_helpers.with_position_label`

```python
def with_position_label(
    df: Any,
    config: Mapping[str, Any] | None,
    column: str = 'position',
) -> Any
```

``df`` with `POSITION_LABEL_COLUMN` right after its integer ``column``.

Raises `KeyError` on a frame without ``column``: the label never stands in
for the number. A frame that already has the label is relabelled.

**Args:**

- `df`: The table (a pandas DataFrame); an empty one is returned as is.
- `config`: The experiment's config, or `None` (every label plain).
- `column`: The integer position column the label is read from.

### `_helpers.without_position_prefix`

```python
def without_position_prefix(text: str, pos_name: str) -> str
```

``text`` without the position a refusal begins with, for a line that names it.

A refusal names its position itself, as ``"<pos>: ..."`` (the crop/stab door)
or ``"<pos>/<channel>: ..."`` (a denoised set's), and a run, plan or verify
line that puts the position first would name it twice. The first form loses
``"<pos>: "``, the second ``"<pos>/"``, keeping the channel, whose name may
hold spaces (the user declares it); anything else (a
sibling chamber's name, an error that begins with a file path) is returned
as it is.

**Args:**

- `text`: The refusal or error text the line quotes.
- `pos_name`: The position the line already names.
