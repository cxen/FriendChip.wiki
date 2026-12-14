# Developer reference: `_helpers.colour`

*Generated from the source (v1.2.0, commit `v1.2.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

CSS colour parsing — the ONE door for reading a colour string.

Stdlib-only (`colorsys`, `math`, `re`), so it imports as cheaply as `scope` and
costs nothing to reach from either side of the app.

It lives here rather than in `movies.py` because it has two callers that must
agree: the runner that RENDERS a colour and the webapp that VALIDATES one on the
way into the config. When those two disagreed the webapp's check was
`colour.startswith("#")` — so a typed `rgba(255,0,0,0.5)` was rewritten to
`#ffffff` on save, and the value the user chose was gone before the renderer ever
saw it. A single parser is what makes "the UI accepts exactly what the renderer
understands" a fact rather than a convention.

### `_helpers.colour_rgba`

```python
def colour_rgba(
    colour: Any,
    *,
    where: str = 'colour',
) -> tuple[float, float, float, float]
```

`parse_colour` with a fallback to opaque white, said out loud.

The white fallback is kept because a movie that renders is worth more than a
movie that raises, but it is now announced. See `parse_colour`.

**Args:**

- `colour`: Any value `parse_colour` accepts.
- `where`: What the colour belongs to, named in the warning (once per distinct value and place).

### `_helpers.format_colour_hex`

```python
def format_colour_hex(r: float, g: float, b: float, a: float = 1.0) -> str
```

``#RRGGBB``, or ``#RRGGBBAA`` when the colour is not fully opaque.

The alpha digits are omitted at full opacity so a round-trip through here
leaves an ordinary six-digit colour exactly as long as it was.

**Args:**

- `r`: Red, 0-1 (clipped).
- `g`: Green, 0-1 (clipped).
- `b`: Blue, 0-1 (clipped).
- `a`: Alpha, 0-1 (clipped); 1 writes no alpha digits.

### `_helpers.parse_colour`

```python
def parse_colour(value: Any) -> tuple[float, float, float, float] | None
```

``(r, g, b, a)`` in 0-1 from any CSS colour form, ``None`` if unreadable.

The ONE door for reading a colour in this module. It accepts what a person
can reasonably type and what a browser can emit: 3-, 4-, 6- and 8-digit hex
with an optional `#`, `rgb`/`rgba`, `hsl`/`hsla` and `hwb` in both
the legacy comma syntax and the modern space-plus-slashed-alpha syntax, the
CSS named colours, and `transparent`.

It answers ``None`` — never a colour — for anything it cannot read, because
what an unreadable colour MEANS is the caller's decision, not the parser's.
`movies._hex_to_rgb` used to answer WHITE for any string that was not exactly six
hex digits, so an `#RRGGBBAA` value did not merely lose its alpha: it turned
the channel white, which is the loudest possible wrong answer and silent.
Nothing may reach that fallback again without saying so.

**Args:**

- `value`: The colour as typed or emitted; anything that is not a string reads as unreadable.
