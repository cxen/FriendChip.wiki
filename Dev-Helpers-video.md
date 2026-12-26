# Developer reference: `_helpers.video`

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

One door for writing MP4s: NVENC on the GPU, with a graceful CPU fallback.

Fallback chain, best first: ``h264_nvenc`` (GPU) -> ``libx264`` (CPU, ffmpeg) ->
``mp4v`` (CPU, cv2). Every step degrades rather than fails, so a box with no card,
driver, free encoder session or ffmpeg still gets a movie; ``mp4v`` is a floor, not
a choice. cv2's CUDA VideoWriter is not used: conda-forge opencv ships no CUDA
backend, so cv2 only ever encodes on CPU.

### `_helpers.CPU_CODEC`

```python
CPU_CODEC = 'libx264'
```

### `_helpers.FfmpegVideoWriter`

```python
class FfmpegVideoWriter
    # constructor: __init__(
    output_path: Path,
    fps: int,
    width: int,
    height: int,
    quality: int,
    *,
    codec: str = NVENC_CODEC,
) -> None
```

cv2.VideoWriter-compatible writer that pipes BGR frames to ffmpeg.

Exposes the same ``write(frame_bgr)`` / ``release`` / ``abort`` surface as the
cv2 writer so callers are encoder-agnostic. yuv420p needs even dimensions, so odd
width/height are padded up by one black pixel.

ATOMIC: ffmpeg writes ``<stem>.tmp.mp4``; ``release`` publishes it onto
``output_path`` and ``abort`` discards it, so a killed or failed render never
leaves a truncated movie at the final name.

#### `_helpers.FfmpegVideoWriter.write`

```python
def write(frame_bgr: np.ndarray) -> None
```

*No docstring.*

#### `_helpers.FfmpegVideoWriter.release`

```python
def release() -> None
```

Finish the encode and PUBLISH the movie; raises if either failed.

#### `_helpers.FfmpegVideoWriter.abort`

```python
def abort() -> None
```

Stop the encode and discard what it wrote; the final name is untouched.

### `_helpers.MAX_NVENC_SESSIONS`

```python
MAX_NVENC_SESSIONS = 3
```

### `_helpers.NVENC_CODEC`

```python
NVENC_CODEC = 'h264_nvenc'
```

### `_helpers.NVENC_MIN_DIM`

```python
NVENC_MIN_DIM = 160
```

### `_helpers._encode_frames_to_mp4`

```python
def _encode_frames_to_mp4(
    temp_dir: str,
    out_file: str,
    label: str = '',
    *,
    gpu_encode: str = 'auto',
) -> bool
```

Encode the PNG frames in ``temp_dir`` to an MP4 through `encode_pngs_to_mp4`.

Returns whether this attempt wrote the file. That is not the same as whether a file
is there: a failed encode leaves an earlier movie in place. Callers base their
success message and their resume record on the return value, never on the file's
existence.

The frames are ordered here by the number at the end of their names. ffmpeg's own
reader starts at 0 and stops at the first gap, so a movie of frames from the middle
of a stack came out empty.

Pass ``gpu_encode`` through from the config. Left at its default, ``auto``, the
movie is still written, and the user's `movies.gpu_encode` is ignored without a
message.

### `_helpers._gpu_encode_setting`

```python
def _gpu_encode_setting(config: Mapping[str, Any] | None) -> str
```

``movies.gpu_encode`` for this config, defaulting to ``auto``.

One reader, shared by every runner that encodes a movie, rather than several
spellings of the same lookup — which is how `optical_flow` came to read it and
its siblings did not. Resolved through `config_choice`, so a hand-edited typo
warns once and encodes as ``auto``.

**Args:**

- `config`: The experiment config, or `None` (``auto``).

### `_helpers.encode_pngs_to_mp4`

```python
def encode_pngs_to_mp4(
    png_paths: list[Path],
    output_path: Path,
    *,
    fps: int = 5,
    quality: int = 100,
    gpu_encode: str = 'auto',
) -> bool
```

Encode an ordered list of PNGs to an MP4 through :func:`open_video_writer`.

The PNG-sequence counterpart to the streaming writer, for the runners that render
frames to disk first. The writer is atomic, so a killed encode cannot leave a
half-written movie that later looks complete.

A failure after an NVENC writer was chosen (``write`` or ``release`` raised: an
NVENC session lost mid-encode) is retried ONCE on the CPU encoder, here in the
one door, so no caller needs its own fallback. A CPU encode that
fails is not retried and returns False.

**Args:**

- `png_paths`: The frames in movie order. Later ones are resized to the first. An unreadable frame, or an empty list, gives False.
- `output_path`: The ``.mp4`` to publish; its directory is created.
- `fps`: Frames per second.
- `quality`: The 0-100 quality knob (`quality_to_cq`).
- `gpu_encode`: ``"auto"``, ``"gpu"`` or ``"cpu"``, as for `resolve_gpu_encode`.

### `_helpers.ffmpeg_available`

```python
def ffmpeg_available() -> bool
```

Whether an ``ffmpeg`` program is on the path.

### `_helpers.ffmpeg_bin`

```python
def ffmpeg_bin() -> str
```

Absolute path to the ffmpeg binary (falls back to bare name for PATH lookup).

### `_helpers.nvenc_available`

```python
@lru_cache(maxsize=1)
def nvenc_available() -> bool
```

True iff the ffmpeg binary can actually encode with NVENC on this machine.

Cached per process (each worker process probes once). "Listed in
-encoders" is not enough — a missing driver / exhausted sessions / unsupported
card all fail only at encode time — so run a tiny real encode and check the
return code. Any failure ⇒ CPU fallback (never a hard error).

### `_helpers.open_video_writer`

```python
def open_video_writer(
    output_path: Path,
    fps: int,
    width: int,
    height: int,
    quality: int,
    *,
    gpu_encode: str = 'auto',
) -> Any
```

Open a writer: NVENC → libx264 → cv2 mp4v, first one that opens.

All three share the ``write``/``release``/``abort`` surface, so callers never
branch on which one they got. Every one is atomic: ``release`` publishes the
finished movie at ``output_path`` (and raises if there is none), ``abort``
discards it — call ``abort`` on a render that failed, never ``release``.

**Args:**

- `output_path`: Where the finished ``.mp4`` is published on ``release``.
- `fps`: Frames per second of the movie.
- `width`: Frame width in pixels.
- `height`: Frame height in pixels; a frame under 160 px on either side never uses NVENC.
- `quality`: The 0-100 quality knob (`quality_to_cq`).
- `gpu_encode`: ``"auto"``, ``"gpu"`` or ``"cpu"``, as for `resolve_gpu_encode`.

### `_helpers.quality_to_cq`

```python
def quality_to_cq(quality: int) -> int
```

Map the 0–100 quality knob to a constant-quality value (lower = better).

**Args:**

- `quality`: The movie quality knob, clamped to 0-100; 100 maps to 18 and 0 to 51.

### `_helpers.resolve_gpu_encode`

```python
def resolve_gpu_encode(mode: str) -> bool
```

Resolve a ``gpu_encode`` config value to an effective GPU/CPU decision.

``auto`` → GPU when NVENC is usable, else CPU. ``gpu`` → GPU if usable, else warn
and fall back to CPU (degrade, never hard-fail). ``cpu`` → force software.

**Args:**

- `mode`: ``movies.gpu_encode``: ``"auto"``, ``"gpu"`` or ``"cpu"``, in any case. Anything else acts as ``"auto"``; `_gpu_encode_setting` reports an unknown value.
