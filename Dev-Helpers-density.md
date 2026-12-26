# Developer reference: `_helpers.density`

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Partner and own-channel density around a cell: the one implementation.

Every proximity number is the share of a disk of radius R, centred on a cell, that a
mask covers: the partner channel's (``partner``), or the cell's own channel without the
cell itself (``own``). The definition:

* **Centre**: the table's ``x``/``y``, rounded with ``np.rint``
  (:func:`centroid_pixels`).
* **Denominator**: the disk's pixels inside the frame and the chamber, never πR². Pixels
  past a measured wall are left out (`back_wall.chamber_window`).
* **Own density leaves the cell out**, by label. The own mask must therefore be a label
  image whose ids the caller passes: ``tracking_strack.h5``'s ``labels`` carry
  ``track_output_strack.csv``'s ``trackID``. A table from after the jump gate passes
  ``label_stack_ids``.

:class:`DiskSampler` gives exact integer counts, and :func:`density_fractions` divides
them.

``DENSITY_DEFINITION`` names this definition. Anything that stores a density records it,
so a change here makes every stored value out of date.

### `_helpers.ChamberFrame`

```python
ChamberFrame = tuple[tuple[int, int, int, int], tuple[int, int]]
```

``(chamber bounds, frame shape)``: what `chamber_frames` gives a position.

### `_helpers.DENSITY_DEFINITION`

```python
DENSITY_DEFINITION = 'rint-centroid/in-frame-disk/own-excludes-focal-label/v1'
```

Bump when any rule above changes; resume records fingerprint it.

### `_helpers.DiskSampler`

```python
class DiskSampler
    # constructor: __init__(radii: Sequence[float]) -> None
```

Disk-occupancy counts at CELL CENTROIDS from row prefix sums — no field.

The proximity measurements (`neighbourhood_counts` below, for every stage)
used to convolve a dense H×W occupancy map per (frame, radius, channel) by
FFT and read it at the cells — ~1800× more field than sample on one experiment,
and 31 % of the radius stage after its FFT hoist. Here
each frame pays one ``np.cumsum`` per row, and each radius is one
``(n_cells, rows)`` gather of segment sums. Exact int64 integers, where the
FFT path was ``np.rint`` of a float that matched them in every tested case;
the caller casts to the dtype its downstream arithmetic always used.

#### `_helpers.DiskSampler.frame`

```python
def frame(mask: np.ndarray, *, window: tuple[int, int, int, int]) -> FrameDiskSampler
```

A handle that prefix-sums *mask* once and serves every radius from it.

**Args:**

- `mask`: The frame's mask or label image (non-zero = occupied).
- `window`: Pixels past the chamber's walls to leave out, ``(top, bottom, left, right)`` (`back_wall.chamber_window`). All 0 is the whole frame. Required.

### `_helpers.FrameDiskSampler`

```python
class FrameDiskSampler
    # constructor: __init__(
    rowcum: np.ndarray,
    shape: tuple[int, int],
    spans: dict[float, tuple[np.ndarray, np.ndarray]],
    bounds: tuple[int, int, int, int] | None = None,
) -> None
```

One frame's row prefix sums, sampled per radius at cell coordinates.

#### `_helpers.FrameDiskSampler.counts_at`

```python
def counts_at(radius: float, ys: np.ndarray, xs: np.ndarray) -> np.ndarray
```

Occupied pixels within *radius* of each ``(ys, xs)``, int64.

#### `_helpers.FrameDiskSampler.area_at`

```python
def area_at(radius: float, ys: np.ndarray, xs: np.ndarray) -> np.ndarray
```

In-frame pixels of the disk at each ``(ys, xs)`` (the border-clipped
divisor a dense convolution of a ones-frame gave), int64.

### `_helpers.NeighbourhoodCounts`

```python
@dataclass(frozen=True)
class NeighbourhoodCounts
    # constructor: __init__(
    inside: np.ndarray,
    area: dict[float, np.ndarray],
    own: dict[float, np.ndarray],
    partner: dict[float, np.ndarray],
) -> None
```

Fields:

```python
inside: np.ndarray
area: dict[float, np.ndarray]
own: dict[float, np.ndarray]
partner: dict[float, np.ndarray]
```

Exact per-cell counts at each radius, aligned with the cells passed in.

``inside`` marks cells whose rounded centroid lies in the frame; for the rest
every count and ``area`` is 0 and :func:`density_fractions` returns NaN — a density
that could not be MEASURED, never a real 0.0.

### `_helpers.OUTSIDE_CHAMBER_RULE`

```python
OUTSIDE_CHAMBER_RULE = 'rint-centroid-outside-chamber-window/v1'
```

The rule a lineage row is left out of every analysis by: its rounded centroid (`centroid_pixels`) lies past a measured wall, outside the pixels `chamber_bounds` keeps. The density disks clip to the same pixels.

### `_helpers.PERIMETER_DEFINITION`

```python
PERIMETER_DEFINITION = 'perimeter-edt/within-a-distance/both-strain-denominator/v1'
```

How `perimeter_profile` measures a neighbourhood, for a record that stores one.

### `_helpers.PROXIMITY_CSV_NAME`

*Defined in `friendchip.runners._helpers.lineage_outputs`.*

```python
PROXIMITY_CSV_NAME = 'proximity_strack.csv'
```

Written by the ``proximity`` stage beside each channel's lineage outputs.

### `_helpers.centroid_pixels`

```python
def centroid_pixels(x: np.ndarray, y: np.ndarray) -> tuple[np.ndarray, np.ndarray]
```

``(ys, xs)`` as int64 pixel indices — the one rounding rule (``np.rint``).

**Args:**

- `x`: Centroid column coordinates in pixels (array-like).
- `y`: Centroid row coordinates in pixels (array-like, same length as ``x``).

### `_helpers.chamber_bounds`

```python
def chamber_bounds(
    window: Sequence[int],
    shape: tuple[int, int],
) -> tuple[int, int, int, int]
```

The chamber's pixels in a frame, ``(row0, row1, col0, col1)`` half-open.

The ONE reading of a chamber window: the density disks clip to it and
`outside_chamber` judges a centroid by it.

**Args:**

- `window`: Pixels past the chamber's walls, ``(top, bottom, left, right)`` (`back_wall.chamber_window`); all 0 is the whole frame.
- `shape`: The frame's ``(height, width)`` in pixels.

### `_helpers.density_fractions`

```python
def density_fractions(
    counts: NeighbourhoodCounts,
    radius: float,
) -> tuple[np.ndarray, np.ndarray]
```

``(own_fraction, partner_fraction)`` at *radius*, float64, NaN = unmeasured.

**Args:**

- `counts`: The `neighbourhood_counts` result; each count is divided by the in-frame disk area. A cell outside the frame or with zero area is NaN.
- `radius`: One of the pixel radii ``counts`` was computed at.

### `_helpers.disk_row_spans`

```python
def disk_row_spans(radius: float) -> tuple[np.ndarray, np.ndarray]
```

The disk ``x² + y² <= radius²`` on a ``(2r+1)²`` grid, ``r = round(radius)``,
as per-row half-widths ``(dys, half_widths)``.

Row ``dy`` of that kernel is the contiguous run ``[-hw, hw]`` (the disk is
convex and symmetric), so a disk count is a sum of row-segment sums. Rows
the kernel leaves empty are dropped. The kernel never truncates the disk
(``round(radius) >= floor(radius)``), so this is the whole disk; the tests pin
it against a brute-force walk over every pixel of the frame.

**Args:**

- `radius`: The disk radius in pixels (not rounded for the membership test, only for the grid size).

### `_helpers.distance_radius_px`

```python
def distance_radius_px(radius_um: float, pixel_size_um: float) -> float
```

A µm distance as the pixel radius the disk is drawn at (6 d.p., unrounded).

**Args:**

- `radius_um`: The distance in µm.
- `pixel_size_um`: The image's pixel size in µm/px; ``<= 0`` raises ``ValueError``.

### `_helpers.distance_token`

*Defined in `friendchip.io.scopes`.*

```python
def distance_token(radius_um: float) -> str
```

``5um``, ``7p5um`` — the token for a distance in µm, in a column or a path.

Whole micrometres print without a decimal; anything finer keeps it with the
point spelled ``p`` so the token is a safe path and column component. The
``proximity`` columns and the interface scope names share it.

**Args:**

- `radius_um`: The distance in µm, finite and positive (else ``ValueError``). At most 6 significant digits are spelled (7.123456 gives ``7p12346um``).

### `_helpers.interface_verdicts`

```python
def interface_verdicts(
    lineage_dir: Path | SplitLineage,
    distances_um: Sequence[float],
    threshold: float | Mapping[float, float],
) -> dict[float, dict[tuple[int, int], bool]] | None
```

``{distance: {(trackID, frame): at the interface}}`` from the proximity table.

The one interface definition: a cell-frame is at the interface at R when
``partner_fraction_<R>um >= threshold``. One that could not be measured (NaN) is
not.

The keys are the label stack's ids, as in ``track_output_strack.csv`` before the
jump gate. A table from after the gate looks a segment up through
``rekey_by_source_track``.

None when the ``proximity`` stage has not written this directory's table. A distance
that the table lacks is absent from the result.

On a split cut out of a whole-movie tree the table is the movie's. Only the
cell-frames inside the cut's window are judged, so counts of the verdicts are the
split's own.

**Args:**

- `lineage_dir`: One channel's (and split's) ``lineage/`` directory, where ``proximity_strack.csv`` lives, or its `SplitLineage`.
- `distances_um`: The distances in µm to judge, as in ``growth_radius_analysis.distances_microns``.
- `threshold`: The partner-fraction cut (0-1), one number for every distance or ``{distance µm: cut}``; a mapping must hold every requested distance the table carries (``KeyError`` otherwise).

**Raises:**

- `ValueError`: ``lineage_dir`` is a split cut with no recorded window.

### `_helpers.neighbourhood_counts`

```python
def neighbourhood_counts(
    own_labels: np.ndarray,
    own_frame: FrameDiskSampler,
    partner_frame: FrameDiskSampler,
    cell_labels: np.ndarray,
    x: np.ndarray,
    y: np.ndarray,
    radii: Sequence[float],
) -> NeighbourhoodCounts
```

Own (focal cell excluded) and partner counts plus disk area, per radius.

*own_labels* is the focal cells' channel label image for this frame and
*own_frame* / *partner_frame* its and the partner channel's
:meth:`DiskSampler.frame` handles (prefix-summed once per frame by the caller,
which may query each from both sides). *cell_labels*, *x*, *y* describe the
focal cells: their ids in *own_labels* and their centroids. Bounds and area
follow the PARTNER frame's shape.

**Args:**

- `own_labels`: The focal channel's label image for this frame (2-D ints).
- `own_frame`: The focal channel's per-frame disk sampler; its counts are reduced by the focal cell's own pixels inside the disk.
- `partner_frame`: The partner channel's per-frame disk sampler.
- `cell_labels`: The focal cells' label ids in ``own_labels``.
- `x`: The focal cells' centroid columns, in pixels.
- `y`: The focal cells' centroid rows, in pixels. A centroid that rounds outside the frame is ``inside=False`` with zero counts.
- `radii`: The disk radii in pixels (`distance_radius_px`), one result per radius, keyed by ``float(radius)``.

### `_helpers.outside_chamber`

```python
def outside_chamber(
    x: np.ndarray,
    y: np.ndarray,
    bounds: tuple[int, int, int, int],
) -> np.ndarray
```

Whether each centroid lies outside the chamber (`OUTSIDE_CHAMBER_RULE`).

A crop drawn with a margin past a wall holds background there, and what
segmentation finds in it (wall texture, debris) is no cell of the chamber.
A cell straddling the wall line keeps its row while its centre is inside.

**Args:**

- `x`: Centroid columns in pixels.
- `y`: Centroid rows in pixels, same length as ``x``.
- `bounds`: The chamber's pixels (`chamber_bounds`).

### `_helpers.own_fraction_column`

```python
def own_fraction_column(radius_um: float) -> str
```

The proximity table's column for the share of a cell's surroundings its own strain
covers.

**Args:**

- `radius_um`: The radius of the surroundings, in µm.

### `_helpers.partner_fraction_column`

```python
def partner_fraction_column(radius_um: float) -> str
```

The proximity table's column for the share of a cell's surroundings the other
strain covers.

**Args:**

- `radius_um`: The radius of the surroundings, in µm.

### `_helpers.perimeter_profile`

```python
def perimeter_profile(
    own_labels: np.ndarray,
    partner_labels: np.ndarray,
    cell_labels: np.ndarray,
    *,
    step_px: float,
    n_steps: int,
    bounds: tuple[int, int, int, int] | None = None,
) -> tuple[np.ndarray, np.ndarray]
```

``(partner, both)`` pixels WITHIN each distance of each cell's own outline.

Dal Co et al. (2020) measure a neighbourhood from the cell's perimeter, so this
counts outward from the cell's own pixels rather than from its centroid
(`neighbourhood_counts`). Both arrays are cumulative and aligned with
``cell_labels``: step ``k`` holds every pixel whose distance to the nearest pixel of
the cell is in ``(0, (k + 1) · step_px]``. The cell's own pixels sit at distance 0
and are never counted, as in the authors' deposited data. Distances are exact
pixel-centre ones, so a pixel touching the cell lies at 1. Pixels past ``bounds``
are left out, and a label absent from the frame gets zeros.

**Args:**

- `own_labels`: The focal cells' channel label image for this frame (2-D ints).
- `partner_labels`: The other channel's label (or mask) image for this frame.
- `cell_labels`: The focal cells' label ids in ``own_labels``.
- `step_px`: The width of one distance step, in pixels (> 0).
- `n_steps`: How many steps to measure; the reach is ``step_px · n_steps``.
- `bounds`: The chamber's pixels (`chamber_bounds`); ``None`` is the whole frame.

**Raises:**

- `ValueError`: ``step_px`` is not positive, or ``n_steps`` is not positive.

### `_helpers.rows_outside_chamber`

```python
def rows_outside_chamber(
    table: Any,
    chamber_frame: ChamberFrame | None,
) -> tuple[np.ndarray, str | None]
```

``(left out, reason not applied)``: which rows of a lineage table lie past a
measured wall (`outside_chamber`), the one row rule every reader shares.

No row is left out with no ``chamber_frame`` or no ``x``/``y`` columns. With a
centroid outside the frame itself none is either, and the reason says why:
the crop changed since the cells were measured.

**Args:**

- `table`: A lineage per-cell table (a pandas DataFrame).
- `chamber_frame`: The position's `chamber_frames` entry, or None.
