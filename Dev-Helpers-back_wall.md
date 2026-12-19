# Developer reference: `_helpers.back_wall`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Where a chamber's back wall sits inside its crop.

Depth is measured from the true chamber opening (`scope._opening_depth_um`):
the depth inside the crop plus ``chamber_depth − crop_height``, which assumed the
crop's closed edge IS the back wall. A crop drawn with a background buffer past
the wall, to keep the cells against it, put every depth that buffer too close to
the opening. This module measures the buffer from the images and records it.

The measurement: stabilised Phase frames spread over the movie, the crop widened
along the chamber axis, the per-row texture (mean absolute pixel difference over
the crop's central half of columns) taken as its median over the frames. Inside
the chamber the cells make texture; past the wall the substrate is flat. Walking
in from the substrate, the wall is the first row where the texture rises through
the midpoint between the substrate's level and the chamber interior's, to a
fraction of a pixel.

A chamber whose texture does not stand above the substrate's by
`BACK_WALL_MIN_CONTRAST` (an empty chamber), or whose reading falls outside the
window or past `BACK_WALL_MAX_PX`, is UNMEASURED: its buffer is 0, the crop's
closed edge taken as the wall as before, and the record says why.

The two side walls are read the same way across the columns, over the back half
of the crop's rows (a chamber empties from the mouth), and recorded beside the back
wall. A crop drawn with a margin past a wall holds background there, which
a density disk would count as empty chamber; `chamber_window` gives the whole pixels
of the crop past the back and side walls that the density disks leave out. Only a
measured margin past the wall clips: a crop that stops inside the cell layer
(a negative reading) clips nothing, as before. The opening side is never clipped.

`measure_back_walls` measures, on a stage's run path, and records the reading in
``Tiff/<PosNN>/meta/back_wall.json`` (a chamber's under its own name, as the
stabilisation shifts are), keyed by the crop and stabilisation rectangles, the turn
and the method: a redrawn crop re-measures. `chamber_anchor` and `chamber_window`
only read it.

### `_helpers.BACK_WALL_MAX_PX`

```python
BACK_WALL_MAX_PX = 20
```

The largest buffer, either way, read as a wall: drawn crops measure -8 to +13 px; past this a reading is a cell front or a feature in the substrate, not the wall.

### `_helpers.BACK_WALL_METHOD`

```python
BACK_WALL_METHOD = 'texture-midpoint/v2'
```

The method's name, in every record: a changed method re-measures.

### `_helpers.BackWall`

```python
class BackWall(NamedTuple)
```

Fields:

```python
buffer_px: float
measured: bool
contrast: float | None
reason: str | None
stabilised: bool = True
left: SideWall | None = None
right: SideWall | None = None
```

One chamber's reading. ``buffer_px`` is how far the crop's closed edge
lies past the back wall (negative: the crop stops short of it); 0 when
``measured`` is false, with ``reason`` saying why. ``left`` and ``right``
are the side walls' readings.

### `_helpers.ChamberAnchor`

```python
class ChamberAnchor(NamedTuple)
```

Fields:

```python
opening_side: str
crop_height_px: float
back_buffer_px: float
wall_measured: bool
```

Everything a depth needs from the crop: which edge opens, the crop's height
and the back-wall buffer, all in pixels of the turned frame.

### `_helpers.ChamberWindow`

```python
class ChamberWindow(NamedTuple)
```

Fields:

```python
top: int
bottom: int
left: int
right: int
```

Whole pixels of the crop past each wall, which the density disks leave
out: ``top`` / ``bottom`` rows and ``left`` / ``right`` columns.
All 0 is the whole crop, the rule before the walls were measured.

#### `_helpers.ChamberWindow.clips`

```python
def clips() -> bool
```

Whether any edge is cut.

### `_helpers.SideWall`

```python
class SideWall(NamedTuple)
```

Fields:

```python
buffer_px: float
measured: bool
contrast: float | None
reason: str | None
```

One side wall's reading: how far the crop's side edge lies past the wall
(negative: the crop stops inside the chamber), 0 when unmeasured.

### `_helpers.anchor_record`

```python
def anchor_record(anchor: ChamberAnchor | None) -> list[Any]
```

An anchor as a stage's record holds it: ``[side, crop height]`` while the
wall is unmeasured, exactly what a record held before the wall was measured,
and ``[side, crop height, buffer]`` once it is, so a measured buffer (0
included) reads every earlier record as stale and an unmeasured one does not.

**Args:**

- `anchor`: The position's anchor (`chamber_anchor`); ``None`` = ``[]``.

### `_helpers.back_wall_record_path`

```python
def back_wall_record_path(
    tiff_root: Path,
    config: Mapping[str, Any],
    pos_name: str,
) -> Path
```

Where *pos_name*'s reading is cached: its image's ``meta/``, a chamber's
file named for the chamber (two chambers of one image have their own crops).

**Args:**

- `tiff_root`: The experiment's TIFF root (`_tiff_root`).
- `config`: The experiment's config.
- `pos_name`: The analysed position (a chamber's ``PosNN-kk`` too).

### `_helpers.chamber_anchor`

```python
def chamber_anchor(config: Mapping[str, Any], pos_name: str) -> ChamberAnchor | None
```

`_chamber_orientation` with the back-wall buffer: everything a reported
depth needs (`scope._opening_depth_um`). ``None`` when the orientation is
undecidable. Reads the record `measure_back_walls` wrote and never measures:
without a current record the buffer is 0 and ``wall_measured`` false, which
every record holding an anchor tells apart from a measured one.

**Args:**

- `config`: The experiment's config.
- `pos_name`: The analysed position.

### `_helpers.chamber_anchors_record`

```python
def chamber_anchors_record(config: Mapping[str, Any]) -> dict[str, list[Any]]
```

Every cropped position's MEASURED anchor (`anchor_record`), for a stage
whose depths pool positions it does not list (partner_effect); empty while
no wall is measured.

**Args:**

- `config`: The experiment's config.

### `_helpers.chamber_frames`

```python
def chamber_frames(
    config: Mapping[str, Any],
    positions: Iterable[int],
) -> dict[int, ChamberFrame]
```

``{position: (chamber bounds, frame shape)}`` where the crop runs past a wall.

The window is the walls' record (`chamber_window`; never measured here), the
frame the crop's size, which is the frame every mask and centroid of the
position is in. A position with no measured margin, or no crop, is left out:
every reader keeps all its rows (`rows_outside_chamber`).

**Args:**

- `config`: The experiment's config.
- `positions`: Position numbers (a chamber's too, `position_name`).

### `_helpers.chamber_window`

```python
def chamber_window(config: Mapping[str, Any], pos_name: str) -> ChamberWindow
```

The pixels of *pos_name*'s crop past its back and side walls, which the
density disks leave out. Reads the record `measure_back_walls`
wrote and never measures; with no current record, an undecidable
orientation or no measured margin, the whole crop (all 0). The opening side
is never clipped.

**Args:**

- `config`: The experiment's config.
- `pos_name`: The analysed position (a chamber's ``PosNN-kk`` too).

### `_helpers.cropped_positions`

```python
def cropped_positions(config: Mapping[str, Any]) -> list[str]
```

Every position the config draws a crop for, sorted by name.

**Args:**

- `config`: The experiment's config.

### `_helpers.measure_back_walls`

```python
def measure_back_walls(
    config: Mapping[str, Any],
    pos_names: Iterable[str] | None = None,
) -> dict[str, BackWall]
```

Measure each position's back wall where its record is missing or stale, and
write the record. The RUN path's call, on the driver, before any depth is
computed; every other reader (`chamber_anchor`) only reads the record. A
``--test`` run does not call it: a test writes only under ``Verifications/``.
A reading taken before the stabilisation shifts existed is taken again once
they do.

**Args:**

- `config`: The experiment's config.
- `pos_names`: The analysed positions (a chamber's ``PosNN-kk`` too); ``None`` measures every position with a crop (`cropped_positions`).

### `_helpers.side_from_profile`

```python
def side_from_profile(
    texture: np.ndarray,
    *,
    side: str,
    crop_width_px: int,
    before: int,
    after: int,
) -> SideWall
```

Read one side wall's buffer from a per-column texture profile, as
`wall_from_profile` reads the back wall: walking in from the substrate, the
first column through the midpoint between the outside's level and the
chamber's (its central half of columns), bounded by `BACK_WALL_MAX_PX`.

**Args:**

- `texture`: The texture per column of the crop widened by *before* columns to its left and *after* to its right.
- `side`: ``"left"`` or ``"right"``.
- `crop_width_px`: The crop's width in columns.
- `before`: Columns read left of the crop.
- `after`: Columns read right of the crop.

### `_helpers.wall_from_profile`

```python
def wall_from_profile(
    texture: np.ndarray,
    *,
    opening_side: str,
    crop_height_px: int,
    before: int,
    after: int,
) -> BackWall
```

Read the back-wall buffer from a per-row texture profile.

The walk starts in the substrate past the crop and moves toward the chamber,
so the wall is the OUTERMOST row the cells reach: a hole in the cell layer
further in cannot end it early. A reading past `BACK_WALL_MAX_UM`
is not a wall (a chamber whose back has emptied reads its cell front) and is
left unmeasured.

**Args:**

- `texture`: The texture per row of the crop widened by *before* rows above and *after* rows below it.
- `opening_side`: ``"top"`` (the back wall is at the crop's bottom) or ``"bottom"`` (at its top).
- `crop_height_px`: The crop's height in rows.
- `before`: Rows read above the crop.
- `after`: Rows read below the crop.

### `_helpers.walls_recorded`

```python
def walls_recorded(config: Mapping[str, Any], pos_name: str) -> bool
```

Whether *pos_name* has a current walls' record, which `chamber_window`
reads: without one its window is the whole crop because nobody measured,
not because the crop holds no margin.

**Args:**

- `config`: The experiment's config.
- `pos_name`: The analysed position (a chamber's ``PosNN-kk`` too).
