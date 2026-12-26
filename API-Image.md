# API: Image

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.image.channels`](#friendchipimagechannels)
- [`friendchip.image.contrast`](#friendchipimagecontrast)
- [`friendchip.image.rotation`](#friendchipimagerotation)

## `friendchip.image.channels`

### `image.channels.CHANNEL_KEYWORDS`

```python
CHANNEL_KEYWORDS: dict[str, list[str]] = ...
```

### `image.channels.is_phase_channel`

```python
def is_phase_channel(name: str) -> bool
```

THE answer to "is this channel phase?".

One rule for stabilisation (which directory ECC reads), segmentation (the
Omnipose model and the GFP-derivation reference), bio2tiff (phase contrast
adjustment), movies (phase normalisation) and the webapp (the Crop/Stab
sample). Five rules used to answer it and agreed only on the canonical
``Phase``/``GFP``/``mCherry``; the share holds only those (and
``mCherry_omnipose``), so this changes nothing there.

It reads OUTPUT names — the labels ``normalize_channel_names`` produced, or a
directory/file name — not raw acquisition metadata, which is
``CHANNEL_KEYWORDS``' job.

**Args:**

- `name`: A stored channel label, directory or file name (``Phase``, ``Phase_raw``, ``Pos01/Phase``); matched token by token, ignoring case and separators.

### `image.channels.get_scene_channel_names`

```python
def get_scene_channel_names(img: Any) -> list[str]
```

Return channel names for the current scene of a BioImage-like object.

**Args:**

- `img`: An open reader with a ``channel_names`` attribute or method (a list, or a mapping by scene). A form that cannot be read gives ``[]``.

### `image.channels.normalize_channel_names`

```python
def normalize_channel_names(
    raw_names: Iterable[str],
    keywords: Mapping[str, list[str]] | None = None,
) -> list[str]
```

Produce stable output channel labels from acquisition metadata.

**Args:**

- `raw_names`: The raw channel names from the acquisition file, in order.
- `keywords`: ``{canonical label: [keyword, …]}``; the best-scoring label wins. A tie, no match or a label already used keeps the sanitised raw name. ``None`` uses ``CHANNEL_KEYWORDS``.

### `image.channels.FLUOROPHORE_FAMILIES`

```python
FLUOROPHORE_FAMILIES: dict[str, str] = ...
```

Fluorophore words → family. Read in sample-sheet strain names AND raw names.

### `image.channels.MICROSCOPE_FAMILY_WORDS`

```python
MICROSCOPE_FAMILY_WORDS: dict[str, str] = ...
```

Microscope words (filters, dyes the filter sets are named after, laser lines, colour words) → family. Read in RAW channel names only: a filter word is evidence of a channel's colour, never of the protein it holds.

### `image.channels.fluorophore_words`

```python
def fluorophore_words(text: str) -> list[tuple[str, str]]
```

``(family, word as written)`` for each known fluorophore in ``text`` — a
sample-sheet strain name
(``E. coli StrainB-mTomato`` → ``[("red", "mTomato")]``).

A name written with a separator (``TagRFP-T``, ``mScarlet I``) is ONE
fluorophore: where two adjacent words joined are a known name, the joined
word is returned and its parts are not, so a strain is never two candidates
of one family.

**Args:**

- `text`: Free text to scan word by word, case-insensitively; each ``(family, word)`` pair is returned once, in order of appearance.

### `image.channels.raw_channel_family`

```python
def raw_channel_family(raw_name: str) -> str | None
```

The ONE family a raw channel name's words point to, else None (no word
known, or words of two families — never resolved by a guess).

**Args:**

- `raw_name`: A raw acquisition channel name; both microscope filter words (``FITC``) and fluorophore words (``mCherry``) are recognised.

### `image.channels.ChannelNaming`

```python
@dataclass(frozen=True)
class ChannelNaming
    # constructor: __init__(
    raw_names: tuple[str, ...],
    labels: tuple[str | None, ...],
    notes: tuple[str, ...],
    unresolved: tuple[str, ...],
    sources: tuple[str | None, ...] = (),
    reasons: tuple[str, ...] = (),
) -> None
```

Fields:

```python
raw_names: tuple[str, ...]
labels: tuple[str | None, ...]
notes: tuple[str, ...]
unresolved: tuple[str, ...]
sources: tuple[str | None, ...] = ()
reasons: tuple[str, ...] = ()
```

What `name_channels` decided, per raw channel, in the file's order.

``labels[i]`` is the stored name of raw channel ``i`` or None when it is
unresolved; ``notes`` say how each was named (printed at stage start);
``unresolved`` names each raw channel nobody named, with the reason.
``sources`` and ``reasons`` say the same per raw channel, aligned with
``raw_names``, for a table that shows a row per channel: which rule named it
(``declared``/``phase``/``sheet``/``folder``, None = nobody) and, for one
nobody named, why not.

#### `image.channels.ChannelNaming.mapping`

```python
def mapping() -> dict[str, str]
```

*No docstring.*

### `image.channels.name_channels`

```python
def name_channels(
    raw_names: Sequence[str],
    *,
    declared: Mapping[str, str] | None = None,
    sheet_fluorophores: Iterable[tuple[str, str]] = (),
    existing_folders: Iterable[str] = (),
) -> ChannelNaming
```

THE naming of acquired channels. Per raw name, in order:

1. The user's declaration, ``acquisition.channel_names`` (overrides all).
2. Phase (brightfield is not a fluorophore; the legacy keyword rule).
3. The raw name's spectral family matched to EXACTLY ONE fluorophore of that
   family on the sample sheet → the sheet's word (``TRITC → mTomato``).
4. Back-compat: the legacy keyword name, only when the experiment already
   holds an exported folder of that name (``existing_folders``) — an
   experiment exported before this rule keeps its folders, and is told to
   declare the name.
5. Otherwise unresolved: the caller refuses the channel and says how to
   declare it. No filter word ever becomes a fluorophore name.

**Args:**

- `raw_names`: The raw channel names from the acquisition file, in order.
- `declared`: ``acquisition.channel_names`` as ``{raw: name}`` (:func:`declared_channel_names`); blank names are ignored, ``None`` declares nothing.
- `sheet_fluorophores`: ``(family, word)`` pairs from the sample sheet's strain names (:func:`fluorophore_words`), for rule 3.
- `existing_folders`: The channel folders an earlier export already wrote, for the back-compat rule 4.

### `image.channels.NamingInputs`

```python
@dataclass(frozen=True)
class NamingInputs
    # constructor: __init__(
    declared: tuple[tuple[str, str], ...] = (),
    sheet_fluorophores: tuple[tuple[str, str], ...] = (),
    existing_folders: tuple[str, ...] = (),
) -> None
```

Fields:

```python
declared: tuple[tuple[str, str], ...] = ()
sheet_fluorophores: tuple[tuple[str, str], ...] = ()
existing_folders: tuple[str, ...] = ()
```

Everything `name_channels` needs besides the raw names — built once per run
from the config and the experiment (`factors.channel_naming_inputs`), plain
tuples so a worker process can receive it.

#### `image.channels.NamingInputs.name`

```python
def name(raw_names: Sequence[str]) -> ChannelNaming
```

*No docstring.*

### `image.channels.declared_channel_names`

```python
def declared_channel_names(config: Mapping[str, Any]) -> dict[str, str]
```

``acquisition.channel_names`` as ``{raw: name}``. Stored as a LIST of
``{"raw", "name"}`` because the settings patch deep-merges maps, so a map
could never lose an entry from the UI (the `excluded_positions` reason).

**Args:**

- `config`: The experiment config; ``acquisition.channel_names`` is read, and a row with a blank raw name or name is skipped.

### `image.channels.select_declared_channels`

```python
def select_declared_channels(config: dict[str, Any]) -> list[str]
```

Select, in place, each channel the scan could not name and the user has
since declared. Returns ``"<raw> → <name>"`` per channel added.

A scan (``friendchip configure``, the webapp's Scan) selects only the channels
it can name, and records the raw channels it could not in
``bio2tiff.unnamed_raw_channels``: those were never OFFERED for selection, so
leaving one out of ``channels.selected`` is not a choice anyone made. Once
``acquisition.channel_names`` declares one, its name is selected and the raw
channel leaves the record — so a later deselection of it (in the webapp, or by
hand) is the user's and sticks. A channel the scan named and the user
deselected is never in the record and is never touched. Without the record
(a config scanned before it existed) nothing is selected here; bio2tiff then
says which named channel is not exported.

**Args:**

- `config`: The experiment config, MUTATED: ``channels.selected``, ``bio2tiff.unnamed_raw_channels`` and ``bio2tiff.detected_channels`` are updated in place; ``acquisition.channel_names`` is read. The caller saves it.

### `image.channels.newly_named_channels`

```python
def newly_named_channels(
    config: Mapping[str, Any],
    named: ChannelNaming,
) -> list[tuple[str, str]]
```

``(raw, name)`` for each raw channel the scan could not name
(``bio2tiff.unnamed_raw_channels``) that ``named`` — a run's naming, with the
sample sheet as it is NOW — does name, and whose name is not selected yet.

`select_declared_channels` covers a channel declared in
``acquisition.channel_names``; this covers one a later SAMPLE-SHEET edit made
nameable (the sheet now names the one fluorophore of its family), which
bio2tiff would otherwise report as "NOT exported". Same contract:
only a channel never offered for selection; a deselection the user made
sticks. Without the record (an experiment scanned before the scan recorded
its unnamed channels) nothing is returned.

**Args:**

- `config`: The experiment config; ``bio2tiff.unnamed_raw_channels`` and ``channels.selected`` are read, nothing is changed.
- `named`: This run's :func:`name_channels` result.

### `image.channels.NONFLUOR_CHANNEL`

```python
NONFLUOR_CHANNEL = 'NonFluor'
```

The stored channel of a co-culture strain with no fluorescence (``acquisition.nonfluorescent_strain``): its masks are the Phase cells the labelled strain's marker does not call. The ONE spelling: it names folders and fills the tables' ``channel`` column. It has no images of its own (`image_folder`).

### `image.channels.is_nonfluor_channel`

```python
def is_nonfluor_channel(name: str) -> bool
```

Is *name* the non-fluorescent strain's stored channel, whatever its case?

**Args:**

- `name`: A stored channel name.

### `image.channels.strain_channel`

```python
def strain_channel(strain: str, channels: Iterable[str]) -> list[str]
```

The channels a sheet's strain name spells, among *channels*.

A name that spells none is the non-fluorescent strain's when *channels* holds
`NONFLUOR_CHANNEL`: the one rule every reader of the sheet asks.

**Args:**

- `strain`: One strain of the sheet's species cell.
- `channels`: The experiment's channel names.

### `image.channels.image_folder`

```python
def image_folder(pos_dir: Path, channel: str) -> Path
```

The folder of *pos_dir* that holds *channel*'s images: its own, or Phase's for
the non-fluorescent strain, which is imaged in Phase alone.

**Args:**

- `pos_dir`: One position's export directory.
- `channel`: The stored channel name.

### `image.channels.DERIVATION_TARGET_FAMILY`

```python
DERIVATION_TARGET_FAMILY = 'green'
```

The Phase-geometry identity derivation's two roles, by spectral family: the TARGET is derived from Phase (it was "the GFP channel"), the SOURCE is Omnipose-segmented and decides which Phase cells are its strain (it was "the mCherry channel"). Keyed on the family, never on the word the user chose for the channel.

### `image.channels.DERIVATION_SOURCE_FAMILY`

```python
DERIVATION_SOURCE_FAMILY = 'red'
```

### `image.channels.without_channel_number`

```python
def without_channel_number(text: str) -> str
```

``text`` with each word's closing number dropped (``GFP2`` → ``GFP``,
``mCh1_raw`` → ``mCh_raw``): a numbered channel is its fluorophore's.

The ONE spelling of that rule, read by `_name_family` and
`_helpers.scope._is_fluor_channel`. Both try the name as written first, so a
dye whose number is its name (``Cy5``) is still found.

**Args:**

- `text`: A channel name; a digit run is dropped where it directly follows a letter and is followed by neither a letter nor a digit.

### `image.channels.stored_channel_family`

```python
def stored_channel_family(name: str, config: Mapping[str, Any]) -> str | None
```

The spectral family of a STORED channel name (a folder under ``Tiff/PosNN/``).

The family its own name spells (``GFP`` → green, ``mTomato`` → red, ``Green`` →
green), else the family of the raw acquisition name the user declared it
from in ``acquisition.channel_names`` (``Strain1`` ← ``FITC`` → green). None
for Phase, and for a name neither of them places — never a guess.

**Args:**

- `name`: The stored channel name (a ``Tiff/PosNN/`` folder).
- `config`: The experiment config; ``acquisition.channel_names`` is read.

### `image.channels.DerivationChannels`

```python
@dataclass(frozen=True)
class DerivationChannels
    # constructor: __init__(target: str | None, source: str | None, problems: tuple[str, ...]) -> None
```

Fields:

```python
target: str | None
source: str | None
problems: tuple[str, ...]
```

Which channel plays each role of the Phase derivation.

``target`` is the one green-family channel, ``source`` the one red-family
channel; each is None when no channel, or more than one, resolves to its
family — the halves are independent, so a run that has the target but no
source still says "cannot derive" for it, as before. ``problems`` names, per
missing role, why (an unplaced channel included), for the run's warning.

#### `image.channels.DerivationChannels.complete`

```python
@property
complete: bool
```

*No docstring.*

### `image.channels.derivation_channels`

```python
def derivation_channels(
    config: Mapping[str, Any],
    channels: Iterable[str],
) -> DerivationChannels
```

THE door for the derivation's channels, shared by segmentation
(what it derives, what it reads, where Omnipose's masks go) and lineage (which
channels carry the identity confidence).

``channels`` is the experiment's channel set — the caller passes
``channels.selected``, or the channels at hand when nothing is selected. Each
non-Phase channel is placed by `stored_channel_family`; a role takes the ONE
channel of its family. A channel of no known family takes no part.

**Args:**

- `config`: The experiment config; ``acquisition.channel_names`` is read, to place a channel by the raw name it was declared from.
- `channels`: The experiment's channel names (see above); Phase and blank names are ignored.

### `image.channels.declared_for_position`

```python
def declared_for_position(
    declared: Mapping[int, tuple[str, ...]],
    pos: str,
) -> tuple[str, ...] | None
```

The channels the sheet says hold a strain at this position, or ``None`` when
it says nothing at all (no sheet, no Species column, a position the sheet does
not cover).

``declared`` is `runners._helpers.sheet_channel_declaration` of the config — the
one reader, read once per run, preview or verification by the caller rather than
once per question (it loads the sheet). One reader, so "declared absent" and "declared
present" cannot disagree — they are the two halves of the same answer and both
are False when it is ``None``.

**Args:**

- `declared`: `runners._helpers.sheet_channel_declaration` of the config: ``{position number: channels holding a strain}``; empty when there is no sheet or no Species column.
- `pos`: The position name (``Pos03``); one the sheet does not cover counts as undeclared.

### `image.channels.channel_has_no_strain`

```python
def channel_has_no_strain(
    declared: Mapping[int, tuple[str, ...]],
    pos: str,
    channel: str,
) -> bool
```

Does the sheet say this position holds NO strain in this channel?

True only for a positive declaration that names other channels and not this
one. Everything else — no sheet, no species column, a position the sheet does
not cover, a Phase-like channel — is False, so a run with no metadata behaves
exactly as before. Absence of a declaration is not a declaration of absence.

**Args:**

- `declared`: `runners._helpers.sheet_channel_declaration` of the config: ``{position number: channels holding a strain}``; empty when there is no sheet or no Species column.
- `pos`: The position name (``Pos03``); one the sheet does not cover counts as undeclared.
- `channel`: The stored channel name to ask about.

### `image.channels.position_pair`

```python
def position_pair(
    pair: DerivationChannels,
    declared: Mapping[int, tuple[str, ...]],
    pos: str,
) -> DerivationChannels
```

``pair`` as it applies at ``pos``: the experiment's derivation pair, minus a
target the sheet declares absent HERE.

A derivation with no target derives nothing, so the source (red) channel is
segmented directly into its own directory and cleaned like any tracked mask,
instead of going to ``<channel>_omnipose`` as evidence for a derivation that
never runs at this position — which left a mCherry-only position on a mixed
plate with no tracked masks at all. The mirror of ``mch_absent``. Lives here, with
`derivation_channels`, so lineage asks the same question. The ONE per-position decision: run, preview and verify all call
it ([INV-11]). A position with its target present, or undeclared, gets ``pair``
itself, so its directories and resume params do not move.

**Args:**

- `pair`: The experiment's derivation pair (:func:`derivation_channels`).
- `declared`: `runners._helpers.sheet_channel_declaration` of the config: ``{position number: channels holding a strain}``; empty when there is no sheet or no Species column.
- `pos`: The position name (``Pos03``); one the sheet does not cover counts as undeclared.

### `image.channels.legacy_channel_declarations`

```python
def legacy_channel_declarations(
    config: Mapping[str, Any],
) -> list[dict[str, str]] | None
```

The declaration an experiment exported before channels were named by the
user's word stands for — None when it already declares names,
or nothing can be recovered.

The raw acquisition names survive in a pre-schema-12 per-channel
``growth_analysis.pixel_size_um`` map (Detect keyed it by them). Each raw
name the LEGACY keyword rule turned into a selected channel is that
channel's declaration: exactly what its folders are called, so nothing is
renamed. Applied by `carry_legacy_values` (migrate, webapp startup and every
stage run), before the schema-12 collapse drops the map.

**Args:**

- `config`: The experiment config; ``acquisition.channel_names``, ``growth_analysis.pixel_size_um`` and ``channels.selected`` are read, nothing is changed.

## `friendchip.image.contrast`

### `image.contrast.convert_digitizer_bits`

```python
def convert_digitizer_bits(image: np.ndarray, source_bits: str) -> np.ndarray
```

Convert 8/12/16-bit source image data to uint16.

**Args:**

- `image`: The raw pixel array; not mutated.
- `source_bits`: The digitizer depth as a string. ``"8"`` and ``"12"`` are scaled up to the 16-bit range; ``"16"`` or any other value is cast unscaled.

### `image.contrast.scale_contrast_f`

```python
def scale_contrast_f(image: np.ndarray, low: float, high: float) -> np.ndarray
```

Contrast scaling for fluorescence channels.

Stretches the whole frame between two intensity percentiles onto uint16; a
frame whose two percentiles are equal comes back all zero.

**Args:**

- `image`: The frame to scale; not mutated (a float32 copy is used).
- `low`: Lower percentile as a fraction in [0, 1] (0.001 = the 0.1th percentile), mapped to 0.
- `high`: Upper percentile as a fraction in [0, 1], mapped to 65535; values outside the window are clipped.

### `image.contrast.scale_contrast_p`

```python
def scale_contrast_p(image: np.ndarray, low: float, high: float) -> np.ndarray
```

Contrast scaling for phase/transmitted-light channels.

Like :func:`scale_contrast_f`, but the percentiles are taken over the centre
third of the frame on each axis, then applied to the whole frame.

**Args:**

- `image`: The frame to scale; not mutated (a float32 copy is used).
- `low`: Lower percentile as a fraction in [0, 1] of the centre region, mapped to 0.
- `high`: Upper percentile as a fraction in [0, 1] of the centre region, mapped to 65535; values outside the window are clipped.

### `image.contrast.adjust_contrast`

```python
def adjust_contrast(image: np.ndarray, *, is_phase: bool = False) -> np.ndarray
```

Apply the legacy export contrast transform.

**Args:**

- `image`: The frame to transform; not mutated.
- `is_phase`: ``True`` for a phase/transmitted-light channel (centre-region 0.1-99.9 percentile stretch, then gamma 0.6); ``False`` for fluorescence (whole-frame 0.1-99.9 percentile stretch).

## `friendchip.image.rotation`

The one rotation that straightens a chip imaged off-axis.

### `image.rotation.MAX_ROTATION_DEG`

```python
MAX_ROTATION_DEG = 10.0
```

The largest turn accepted, in degrees either way. Straightening a chip needs a few degrees; a quarter turn is a different acquisition, not a misalignment.

### `image.rotation.ROTATION_KEY`

```python
ROTATION_KEY = 'image_rotation_deg'
```

Config key: ``crop_stabilisation.<ROTATION_KEY>`` maps an exported image's name (``PosNN``) to its angle. Keyed by IMAGE, never by chamber: the chambers of an image share its frame, and their crops are compared in it.

### `image.rotation.rotation_refusal`

```python
def rotation_refusal(value: object) -> str | None
```

Why ``value`` is not an angle this module accepts, or ``None``.

A number (never a bool), finite, within ``MAX_ROTATION_DEG`` either way.

**Args:**

- `value`: The angle as written in the config or sent by the webapp.

### `image.rotation.rotation_matrix`

```python
def rotation_matrix(angle_deg: float, shape: Sequence[int]) -> np.ndarray
```

The 2x3 affine matrix turning a frame of ``shape`` by ``angle_deg``.

About the frame's centre pixel ``((w - 1) / 2, (h - 1) / 2)``; a positive
angle turns the image counter-clockwise as displayed (y down), as
``cv2.getRotationMatrix2D`` does. Maps a source pixel to its turned place:
``turned = M[:, :2] @ source + M[:, 2]``. The canvas keeps the frame's size.

**Args:**

- `angle_deg`: The turn in degrees.
- `shape`: The frame's shape, ``(height, width, ...)``.

### `image.rotation.source_points`

```python
def source_points(
    points: np.ndarray,
    angle_deg: float,
    shape: Sequence[int],
) -> np.ndarray
```

Where turned-frame ``points`` (N x 2, ``x, y``) come from in the source frame.

**Args:**

- `points`: Pixel positions in the turned frame, one ``(x, y)`` per row.
- `angle_deg`: The turn in degrees.
- `shape`: The source frame's shape, ``(height, width, ...)``.

### `image.rotation.rect_leaves_source`

```python
def rect_leaves_source(
    rect: Sequence[int],
    angle_deg: float,
    shape: Sequence[int],
) -> bool
```

True when a turned-frame rect covers pixels the source frame never held.

Turning a frame leaves its corners empty; a crop or stabilisation rectangle
reaching into them would read pixels made up at the border, not imaged. The
rect's four corner pixel centres are mapped back to the source frame (the
rect and the frame are convex, so the corners decide). At 0 degrees this
is the plain bounds test.

**Args:**

- `rect`: ``[left, top, right, bottom]`` in the turned frame, right and bottom exclusive.
- `angle_deg`: The turn in degrees.
- `shape`: The source frame's shape, ``(height, width, ...)``.

### `image.rotation.fit_columns`

```python
def fit_columns(
    rect: Sequence[int],
    angle_deg: float,
    shape: Sequence[int],
) -> list[int] | None
```

``rect`` with its left and right edges pulled in to the imaged columns.

A stabilisation rectangle is a full-width strip over the label band; on a
turned frame its ends reach the empty corners. Only the x-extent changes, the
band (what the registration reads) stays. The imaged region is convex, so its
columns over the rect's rows are the intersection of its first and last row's.
``None`` when no column is imaged on every row. Unchanged at 0 degrees, or
when it already fits.

**Args:**

- `rect`: ``[left, top, right, bottom]`` in the turned frame, right and bottom exclusive.
- `angle_deg`: The turn in degrees.
- `shape`: The source frame's shape, ``(height, width, ...)``.
