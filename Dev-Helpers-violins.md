# Developer reference: `_helpers.violins`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Violin figures that compare one measurement over many chambers.

A violin here is the mean of its chambers' own histograms, so a chamber counts
once however many observations it holds, and each chamber's median is drawn on it
as a dot. Every violin of a figure is drawn to the same greatest width: its shape
is read, never its area. `growth_significance` draws the growth rates with it.

### `_helpers.BinnedValues`

```python
class BinnedValues(NamedTuple)
```

Fields:

```python
first: int  # The grid index of ``counts[0]``: that bin is centred on ``first * width``.
counts: np.ndarray
median: float
mean: float
```

One chamber's values of one group, counted on a fixed grid.

#### `_helpers.BinnedValues.n`

```python
@property
n: int
```

*No docstring.*

### `_helpers.VIOLIN_MIN_OBSERVATIONS`

```python
VIOLIN_MIN_OBSERVATIONS = 200
```

A chamber with fewer observations than this in a group is not drawn there: its histogram is mostly noise and would count as much as a full chamber's.

### `_helpers.Violin`

```python
class Violin(NamedTuple)
```

Fields:

```python
at: np.ndarray
density: np.ndarray
```

One violin's outline: bin centres and the density there.

### `_helpers.ViolinPanel`

```python
class ViolinPanel(NamedTuple)
```

Fields:

```python
title: str
xlabel: str
levels: Sequence[str]
cells: Sequence[Sequence[Mapping[int, BinnedValues]]]
limits: tuple[float, float]
```

One panel: per level, each group's chambers (``{chamber: its values}``).

### `_helpers.bin_values`

```python
def bin_values(values: Any, width: float) -> BinnedValues | None
```

Count values on the grid of multiples of *width*; None when none is finite.

**Args:**

- `values`: One chamber's values of one group; anything not finite is dropped.
- `width`: The bin width, in the values' unit. The bins are centred on its multiples, so values rounded to it lose nothing.

### `_helpers.chamber_violin`

```python
def chamber_violin(chambers: Mapping[int, BinnedValues], width: float) -> Violin | None
```

The violin of one group at one level, each chamber counting once; None when
no chamber has enough observations.

**Args:**

- `chambers`: ``{chamber: its values}``; `drawn_chambers` picks those used.
- `width`: The bin width the values were counted with.

### `_helpers.draw_violins`

```python
def draw_violins(
    path: Path,
    *,
    title: str,
    ylabel: str,
    groups: Sequence[tuple[str, Any]],
    panels: Sequence[ViolinPanel],
    width: float,
    join_levels: bool,
) -> None
```

Draw one figure: the panels side by side, per level one violin per group.

With several groups a line joins one chamber's dots across them. With one
group the dots of a level are other chambers than the next level's, so no line
joins two of them; ``join_levels`` joins the median of each level's dots.

**Args:**

- `path`: The PNG to write (atomically).
- `title`: The figure's title.
- `ylabel`: The y label, on the first panel.
- `groups`: ``(legend name, colour)`` of each group, in drawing order.
- `panels`: The panels, left to right.
- `width`: The bin width the values were counted with.
- `join_levels`: Whether the levels are ordered numbers, so that a line over them means something. Read only with one group.

### `_helpers.tint`

```python
def tint(colour: str, strength: float) -> tuple[float, float, float]
```

*colour* mixed with white.

**Args:**

- `colour`: Any matplotlib colour.
- `strength`: 1 is the colour itself, 0 is white.

### `_helpers.violin_limits`

```python
def violin_limits(violins: Sequence[Violin]) -> tuple[float, float]
```

The y range that holds every one of these violins whole.

**Args:**

- `violins`: The violins that share the range; at least one.
