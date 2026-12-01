# Developer reference: `_helpers.imaging`

*Generated from the source (v1.0.3, commit `v1.0.3`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Per-frame image utilities: TIFF reading, shift-and-crop, ECC stabilisation
shift computation, and the denoising method dispatch (CPU only).

### `_helpers.DEFAULT_DENOISING_METHOD`

```python
DEFAULT_DENOISING_METHOD = 'wavelet'
```

### `_helpers.DENOISED_DIR_NAME`

```python
DENOISED_DIR_NAME = 'Denoised_images'
```

Where denoising writes, under the experiment: ``Denoised_images/<method dir>/PosNN/<Channel>/``.

### `_helpers.DENOISED_NOT_QUANTITATIVE`

```python
DENOISED_NOT_QUANTITATIVE = ...
```

Denoised frames are for SEGMENTATION, never for measuring fluorescence. Said by the denoising stage when it denoises a fluorescence channel, by segmentation when ``use_denoised`` reads one, and on the webapp.

### `_helpers.DENOISING_METHODS`

```python
DENOISING_METHODS: dict[str, dict[str, Any]] = ...
```

### `_helpers.DENOISING_METHOD_ALIASES`

```python
DENOISING_METHOD_ALIASES: dict[str, str] = ...
```

Accepted spellings for a denoising method, mapped to the canonical key. THE table — three copies of it existed (``denoising._METHOD_ALIASES``, an inline dict in ``movies._run_lif_direct``, ``settings_patches._DENOISING_METHOD_ALIASES``) and they had already drifted in what they accepted. Deleted so a fourth cannot be written by copying one.

### `_helpers.DenoisedSourceMissing`

```python
class DenoisedSourceMissing(ValueError)
```

A configured denoising's output is not there, but another method's is.

### `_helpers.WAVELET_MODES`

```python
WAVELET_MODES: tuple[str, ...] = ('hard', 'soft')
```

The thresholding modes the wavelet method runs with: skimage's ``denoise_wavelet`` modes, stated once. The stage resolves ``denoising.params.wavelet_mode`` against it through `_resolve_choice` and the webapp's save imports it, so a value saved is a value the stage can run; an unknown one raised on every frame.

### `_helpers._MAX_SHIFT`

```python
_MAX_SHIFT = 50
```

### `_helpers._apply_shift_and_crop`

```python
def _apply_shift_and_crop(
    image: np.ndarray,
    tx: float,
    ty: float,
    roi: tuple[int, int, int, int] | None,
) -> np.ndarray
```

Translate *image* by (tx, ty) then crop to *roi* (x, y, w, h).

### `_helpers._apply_wavelet`

```python
def _apply_wavelet(normalized: np.ndarray, *, strength: int, mode: str) -> np.ndarray
```

*No docstring.*

### `_helpers._as_exported`

```python
def _as_exported(
    img: np.ndarray | None,
    channel: str,
    *,
    restore_contrast: bool,
) -> np.ndarray | None
```

A channel TIFF frame as a stretched export would have written it.

With ``restore_contrast`` (`restore_export_contrast`, resolved once per position
and channel by the caller), the export's own `adjust_contrast` on the FULL frame
as read: its percentiles come from the uncropped frame, so it must run before
any shift or crop. Same function on the same uint16 frame, so the result is the
stretched export's TIFF bit for bit. Otherwise (and for an unreadable frame,
`None`) the frame is returned as it is.

**Args:**

- `img`: The frame as `_load_image` returned it.
- `channel`: The channel directory name (`is_phase_channel` picks the form).
- `restore_contrast`: Whether this frame comes from a raw export that the reading stage must stretch itself.

### `_helpers._compute_shift_ecc`

```python
def _compute_shift_ecc(
    ref_prepared: np.ndarray | None,
    target_region: np.ndarray,
) -> tuple[float, float] | None
```

*No docstring.*

### `_helpers._compute_shift_template`

```python
def _compute_shift_template(
    ref_u8: np.ndarray,
    gray: np.ndarray,
    sx0: int,
    sy0: int,
    sx1: int,
    sy1: int,
    max_shift: int,
) -> tuple[float, float]
```

*No docstring.*

### `_helpers._denoise_image`

```python
def _denoise_image(
    image: np.ndarray,
    *,
    method: str,
    params: Mapping[str, Any],
) -> np.ndarray
```

*No docstring.*

### `_helpers._find_phase_channel_dir`

```python
def _find_phase_channel_dir(pos_dir: Path) -> Path | None
```

The position's phase channel directory (``is_phase_channel``).

With none, the first channel directory — the long-standing fallback, so a
stabilisation rect over a fluorescence-only export still registers — but it
is now SAID: ECC on a fluorescence channel is a different registration.

### `_helpers._find_sample_image_in_tiff_root`

```python
def _find_sample_image_in_tiff_root(tiff_root: Path, pos_name: str) -> Path | None
```

*No docstring.*

### `_helpers._load_image`

```python
def _load_image(path: Path, *, mode: str = 'keep') -> np.ndarray | None
```

Read a TIFF via tifffile, preserving the native dtype.

``mode="keep"`` returns the array as stored (used by denoising and
segmentation). ``mode="gray"`` collapses a 3-channel RGB image to 2D by
averaging the colour axis (used by optical flow); 2-D inputs such as masks
pass through unchanged. tifffile yields true RGB order for colour TIFFs, so
no BGR↔RGB swap is needed. Returns None on an unreadable or empty file.

### `_helpers._load_stab_shifts`

```python
def _load_stab_shifts(
    config: Mapping[str, Any],
    pos_name: str,
    tiff_root: Path,
) -> list[tuple[float, float]] | None
```

Return per-frame stabilisation shifts, computing them when the cache misses.

The compute-capable door. What counts as a valid cache lives in
``_read_stab_shifts_cached``, which the read-only callers share, so the two
cannot drift into disagreeing about it; this one adds the halves a read-only
QC stage must not have — the ECC recompute and the sidecar write.

### `_helpers._normalize99`

```python
def _normalize99(img: np.ndarray) -> np.ndarray
```

*No docstring.*

### `_helpers._normalize_for_denoise`

```python
def _normalize_for_denoise(image: np.ndarray) -> np.ndarray
```

*No docstring.*

### `_helpers._phase_first_frame`

```python
def _phase_first_frame(pos_dir: Path) -> int
```

First frame of the position's phase listing (`_first_listed_frame`), or 0.

### `_helpers._position_frame_shape`

```python
def _position_frame_shape(tiff_root: Path, pos_name: str) -> tuple[int, int] | None
```

``(height, width)`` of one position's Phase frame, or ``None``.

Read from the image rather than assumed constant: the hand-labelled set that
validated the seeder spans frame heights of 1024 and 2048 (two
magnifications), so a shape borrowed from another position would place the
rect at the wrong scale.

### `_helpers._prepare_ecc_input`

```python
def _prepare_ecc_input(region: np.ndarray) -> np.ndarray | None
```

*No docstring.*

### `_helpers._read_stab_shifts_cached`

```python
def _read_stab_shifts_cached(
    config: Mapping[str, Any],
    pos_name: str,
    tiff_root: Path,
) -> StabCacheRead
```

Read the stabilisation sidecar. Never runs ECC, never writes.

Sidecar: ``tiff_root / pos_name / "meta" / "stabilisation_shifts.json"``.
It is accepted only while it still describes the inputs it was computed
from: the configured ``stabilization_rect``, the Phase frame numbers, and
the Phase input fingerprint (see ``_phase_listing``). The rect used to be the
only check, so a re-export from frames 1-100 to 200-300 left the old shifts
in place — ``_remove_stale_bio2tiff_files`` replaces the TIFFs and leaves the
sidecar — and every caller then read them as the NEW frames'.

A sidecar written before either key is **not** thrown away: discarding one
costs a full ECC pass per position on every experiment already on disk. It
is validated as far as it can be — a legacy record's shifts were computed
over the sorted Phase listing, so that listing names them while it still has
the same length — and returned with ``restamp=True`` so a compute-capable
caller can record the missing keys. The blind spot that leaves is a legacy
record whose replacement listing happens to have the same LENGTH, the one
case no absent key can rule out; it closes the first time a caller restamps.

Returns ``(None, reason)`` when the cache cannot be used at all, including
when the position has no ``stabilization_rect``.

### `_helpers._shift_for_frame`

```python
def _shift_for_frame(
    shifts: list[tuple[float, float]] | None,
    frame_number: int,
    first_frame_number: int,
    *,
    warn_context: str | None = None,
) -> tuple[float, float]
```

Resolve the (tx, ty) stabilisation shift for one frame.

When ``shifts`` is a :class:`StabShifts` (what ``_load_stab_shifts`` returns
for a numbered Phase listing) the shift is looked up by ABSOLUTE frame
number and ``first_frame_number`` is ignored — so a gap in the Phase listing
or a target channel whose first frame differs from Phase's cannot shift the
lookup. A frame Phase does not have has no shift: it is written unstabilised,
with a warning when ``warn_context`` is given.

A plain list is the legacy **positional** form (an unnumbered listing, or an
in-memory list), indexed ``frame_number - first_frame_number`` — *not*
``frame_number - 1``, which mis-registers every frame of a range that does
not start at 1. ``first_frame_number`` must then come from the
**unfiltered** sorted listing so index 0 still lines up with ``shifts[0]``.

Returns ``(0.0, 0.0)`` when there is no shift list or the frame has no
entry. Callers with legitimately partial coverage pass ``warn_context=None``
to stay quiet (segmentation silently falls back to no shift).

### `_helpers._stab_shifts_from_config`

```python
def _stab_shifts_from_config(
    config: Mapping[str, Any],
    pos_name: str,
    tiff_root: Path,
    *,
    unreadable: list[Path] | None = None,
) -> list[tuple[float, float]] | None
```

Compute per-frame (tx, ty) stabilisation shifts from config, or None.

Reads stabilization_rect from config, runs ECC on the Phase channel.
Returns None when no stabilization_rect is configured for this position.

A frame that cannot be read gets ``(0, 0)`` — this run cannot do better —
and is appended to *unreadable* when the caller passes a list, so a caller
that caches can decline to persist a failure as a value.

### `_helpers._stab_shifts_with_frames`

```python
def _stab_shifts_with_frames(
    shifts: list[tuple[float, float]],
    frames: list[int],
) -> list[tuple[float, float]]
```

Attach *frames* to *shifts*, or leave them positional when they cannot key.

An unnumbered filename parses to ``-1`` and two files can parse to one
number; neither is an identity, so those listings keep the positional form.
That form is NOT right for them, and the loss is logged rather than hidden:
every caller looks a frame up by its parsed number, so on an unnumbered
listing every frame resolves to index 0 — ``shifts[0]``, the reference's
zero shift — and the position is effectively unstabilised; two files sharing
a number share one shift. FriendChip's own exports are
always numbered, so this is a hand-made tree.

### `_helpers._stab_sidecar_path`

```python
def _stab_sidecar_path(
    tiff_root: Path,
    pos_name: str,
    config: Mapping[str, Any] | None = None,
) -> Path
```

Where ``pos_name``'s stabilisation shifts are cached.

``Tiff/<PosNN>/meta/stabilisation_shifts.json``; a chamber's sits
in its source image's ``meta/`` under its own name, since two chambers of one
image have their own stab rects and would overwrite one shared file.

### `_helpers._to_gray`

```python
def _to_gray(img: np.ndarray) -> np.ndarray
```

THE gray rule: 2-D passes through; colour is the mean of R, G, B.

The colour axis is cut to three channels so an alpha plane is never
averaged into the intensity.

### `_helpers._to_uint8_norm`

```python
def _to_uint8_norm(a: np.ndarray) -> np.ndarray
```

*No docstring.*

### `_helpers.configured_denoised_dir`

```python
def configured_denoised_dir(
    config: Mapping[str, Any],
    source_dir: Path,
    *,
    method: Any = None,
) -> Path
```

Where the configured denoising writes (``method`` default ``denoising.method``,
with `denoising_params`). A path only — no I/O, so a per-redraw preview can key
on it; whether it exists is `find_denoised_root`'s question.

**Args:**

- `config`: The experiment config (the loaded ``friendchip_config.json``); only the ``denoising`` section is read.
- `source_dir`: The experiment's source directory; the path is under its ``Denoised_images/``.
- `method`: A method to ask about instead of the configured one; ``None`` or ``""`` uses ``denoising.method``.

### `_helpers.denoised_fluorescence_channels`

```python
def denoised_fluorescence_channels(config: Mapping[str, Any]) -> list[str]
```

The selected non-Phase channels ``denoising.channels`` denoises (``"*"`` or
absent = every selected channel). An untargeted channel is only mirrored
(cropped, unremapped), so it is not listed.

**Args:**

- `config`: The experiment config; ``denoising.channels`` (read through ``resolve_denoise_channels``) and the selected channels are read, the reporter channels left out when ``acquisition.fluorescence_is_expression`` is on.

### `_helpers.denoising_param_refusal`

```python
def denoising_param_refusal(method: str, params: Mapping[str, Any]) -> str | None
```

Why the denoising stage cannot use ``params`` for ``method``, or ``None``.

The one rule for a usable denoising parameter: the stage
refuses the run with it before reading a frame, `_denoise_image` refuses
the frame, and the webapp's save refuses the value, so a value hand-edited
into the config is held to what a value saved from the page is. Each of the
method's own parameters (a missing one at its default) is read as
`_denoise_image` reads it: a whole number through ``int``, a number
through ``float``. Refused: a value that does not read as one, a NaN or
infinite number, and a value under its floor in `_DENOISING_PARAM_FLOORS`.
A whole-number parameter (the wavelet ``strength``, NL-means' patch size
and distance) with a fraction is refused too: ``int`` truncated a 5.7 to
5 while the output directory was named for 5.7; a 5.0 is 5.
A switch (a parameter whose default is ``True`` or ``False``, as NL-means'
``fast_mode``) must be a JSON ``true`` or ``false``: ``bool`` read the
string ``"false"`` as on, so a string, a number or a null is refused. A key the method does not use is not looked at.

**Args:**

- `method`: A key of `DENOISING_METHODS`; an unknown one has no parameters and gives ``None``.
- `params`: The parameters the method would run with (``denoising.params``).

**Returns:** One sentence naming ``denoising.params.<name>``, the value as given and why the stage cannot use it; ``None`` when every parameter is usable.

### `_helpers.denoising_params`

```python
def denoising_params(config: Mapping[str, Any], method: str) -> dict[str, Any]
```

The parameters ``method`` runs with: ``denoising.params`` for the configured
method, else that method's defaults — never another method's tuned values.

**Args:**

- `config`: The experiment config (the loaded ``friendchip_config.json``); only the ``denoising`` section is read.
- `method`: The canonical method key asked about; an unknown one gives ``{}``.

### `_helpers.find_denoised_root`

```python
def find_denoised_root(
    config: Mapping[str, Any],
    source_dir: Path,
    *,
    method: Any = None,
    strict: bool = True,
) -> Path | None
```

THE answer to "which denoised tree do I read?".

The tree the CONFIGURED denoising writes — ``method`` (default
``denoising.method``) with `denoising_params` — or nothing in its place. With
that directory absent and another denoising present, ``strict`` raises
`DenoisedSourceMissing` (segmentation: never segment a different method's
frames) and otherwise warns and returns None (movies, a side
tool, falls back to raw). Three readers used to give three answers: segmentation
the newest directory, movies the alphabetically first, optical_flow the bare
method name, which matches nothing the writer names. No ``Denoised_images/``,
or nothing in it, is None (the raw frames) — said when ``strict`` (the caller
asked for denoised frames), silent otherwise (a preference, not a request).

**Args:**

- `config`: The experiment config (the loaded ``friendchip_config.json``); only the ``denoising`` section is read.
- `source_dir`: The experiment's source directory, holding ``Denoised_images/``.
- `method`: A method to look for instead of the configured one; ``None`` or ``""`` uses ``denoising.method``.
- `strict`: ``True`` (default) raises `DenoisedSourceMissing` when the configured set is absent but another exists; ``False`` warns and returns ``None``.

### `_helpers.method_directory_name`

```python
def method_directory_name(method: str, params: Mapping[str, Any]) -> str
```

The directory one denoising method + its parameters writes under.

Moved from `runners/denoising.py` (re-exported there) so every READER of the
denoised tree builds the same name the writer does.

**Args:**

- `method`: A canonical key of `DENOISING_METHODS`; an unknown one gives the bare method name.
- `params`: The method's parameters; only the method's own parameter names appear in the name, in their declared order, a missing one at its default.

### `_helpers.paint_labels`

```python
def paint_labels(
    labels: np.ndarray,
    value_of: Callable[[int], Any],
    *,
    depth: int | None = None,
    dtype: Any = float,
) -> np.ndarray
```

An image of ``labels`` with every label id (0 included) replaced by its value.

One lookup table and one gather: ``value_of`` is asked once per distinct id,
never per pixel, where a boolean mask per label cost O(cells x H x W) per
frame. A label stack with a negative id falls back to the per-label masks.
The one door for painting a mask by a per-cell value: the growth-rate movies
paint RGB colours, the movie renderer a reporter reading.

**Args:**

- `labels`: A 2-D integer label image.
- `value_of`: The value for one label id (an ``int``); for ``depth`` set, a sequence of that many numbers (an RGB triple).
- `depth`: The length of each value; `None` (the default) paints scalars, so the result has the shape of ``labels``, else ``labels.shape + (depth)``.
- `dtype`: The result's dtype (default ``float``).

### `_helpers.phase_frame_numbers`

```python
def phase_frame_numbers(pos_dir: Path) -> list[int]
```

The absolute frame numbers of *pos_dir*'s Phase listing (``[]`` if none).

What `scope.crop_stab_geometry_refusal` is handed lazily, to say a crop
rectangle was drawn on a frame the export no longer holds.

**Args:**

- `pos_dir`: One position's export directory, ``Tiff/PosNN/``; its Phase channel's TIFF names give the numbers.

### `_helpers.resolve_denoise_channels`

```python
def resolve_denoise_channels(config: Mapping[str, Any]) -> list[str] | str
```

The one door for ``denoising.channels``: ``"*"`` or a list of channel names.

``"*"``, absent, ``None`` or a blank string mean every selected channel,
silently; a list (or tuple) is read through ``name_list``, so ``[]`` stays
empty (the stage's off switch); a bare channel name such as ``"GFP"`` is a
one-item list. Any other value (a number, a mapping, a boolean) still means
every channel, but WARNS once, naming the value, as an unknown
``denoising.method`` does. The runner, its verifier and
``denoised_fluorescence_channels`` all read it here, so the channels the
stage denoises and the channels the quantification warning names agree.

**Args:**

- `config`: The experiment config; only ``denoising.channels`` is read.

### `_helpers.resolve_denoising_method`

```python
def resolve_denoising_method(value: Any, *, setting: str = 'denoising.method') -> str
```

The one door for ``denoising.method`` -> a key of :data:`DENOISING_METHODS`.

Wraps :func:`_resolve_choice` with this scalar's alias table and default, so
every reader accepts the same spellings and an unrecognised one is REPORTED
rather than silently substituted.

Why this scalar earns a named door rather than a bare ``_resolve_choice`` call:
it is read from four places (the denoising runner, ``movies``' LIF-direct mode,
``segmentation``'s denoised-root lookup, and the webapp's settings patch), and
a wrong answer changes the PIXELS every downstream stage segments, tracks and
measures. The knock-on is the part that is easy to miss — ``denoising.params``
are per-method, so a value that falls back also carries the user's tuned
parameters onto a method whose parameter names do not match, and they are
dropped by the per-method filter without a word.

**Args:**

- `value`: The configured method (any accepted spelling, case-insensitive); blank gives the default, ``"wavelet"``, silently, and an unknown value warns and gives the default.
- `setting`: The config key named in that warning.

### `_helpers.resolve_wavelet_mode`

```python
def resolve_wavelet_mode(params: Mapping[str, Any]) -> str
```

The wavelet mode ``params`` runs with, a member of `WAVELET_MODES`.

Read through `_resolve_choice`: a case variant gives its
canonical spelling, blank or absent gives `DEFAULT_WAVELET_MODE` in silence,
and an unknown value warns once and gives the default.

**Args:**

- `params`: The wavelet method's parameters (``denoising.params``).
