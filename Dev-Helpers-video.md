# Developer reference: `_helpers.video`

*Generated from the source (v1.0.3, commit `v1.0.3`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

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

Encode PNG frames in temp_dir to an MP4 via the shared encoder.

**Returns whether THIS attempt wrote the file**, which is not the same
question as whether a file is there afterwards. `encode_pngs_to_mp4` writes
atomically and so deliberately leaves a good previous movie in place when it
fails — correct for the artifact, and a trap for the caller that then asks
`out.is_file`, because a failed re-encode of a movie that already existed
answers yes. The wrapper used to return `None` on BOTH paths, so no caller
could tell the two apart: `single_track_movie` reported "Wrote single-track
movie" at rc=0 over last week's file, and
`growth_radius_movies` recorded the new fingerprint against the old movie —
the half of a stale-movie defect that an existence check structurally cannot
detect. Callers gate their success message and their resume record
on this, never on existence alone.

Was a pair of hand-built ffmpeg command lines (NVENC, then libx264) — the same
job `movies` and `optical_flow` each solved differently. `_helpers/video.py` is
now the one door: NVENC -> libx264 -> mp4v, each step degrading rather than
failing. Frames are ordered by their numeric suffix here rather than handed to
ffmpeg's image2 demuxer, which defaults to start_number 0 and stops at the first
gap — a movie covering a mid-stack frame range used to come out empty.

**``gpu_encode`` must be threaded through, not defaulted.** Reaching the one
door is not the same as using it: this function called it without the
argument, so `movies.gpu_encode` reached nothing and three runners encoded on
CPU whatever the config said — this one, plus `growth_radius_movies` and
`single_track_movie`, which both import it. The parameter default stays
``auto`` so the helper's own degradation ladder still applies, which is
exactly why the omission was invisible: the movies came out, just slowly.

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

- `png_paths`: The frames in movie order. The first sets the movie's size (an unreadable first frame, or an empty list, gives False); a later frame of another size is resized, and an unreadable later frame fails the encode (False, nothing published, no CPU retry): a movie that lost a frame is not written.
- `output_path`: The ``.mp4`` to publish; its directory is created.
- `fps`: Frames per second.
- `quality`: The 0-100 quality knob (`quality_to_cq`).
- `gpu_encode`: ``"auto"``, ``"gpu"`` or ``"cpu"``, as for `resolve_gpu_encode`.

### `_helpers.ffmpeg_available`

```python
def ffmpeg_available() -> bool
```

*No docstring.*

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

- `mode`: ``movies.gpu_encode``: ``"auto"``, ``"gpu"`` or ``"cpu"`` (case-insensitive); blank is ``"auto"``, and any other value acts as ``"auto"``. Read it with `_gpu_encode_setting`, which reports an unrecognised value before it reaches here.

### `_helpers.shrink_mp4`

```python
def shrink_mp4(src: Path, dst: Path, *, max_bytes: int) -> bool
```

Re-encode *src* into *dst* so it fits *max_bytes*; True when it does.

For a movie over the Bot API's upload limit: the shrunk copy is what goes to
the phone, the full file stays on disk. libx264 at a bitrate computed from the
duration (no audio track to budget), width capped at 1280, always on the CPU
with ``SHRINK_THREADS`` threads: never NVENC, whose few sessions belong to the
pipeline's renders. A copy that still does not fit is deleted and False
returned, as is a box without ffmpeg; the caller then sends the path instead.

**Args:**

- `src`: The movie to shrink; never modified.
- `dst`: Where the shrunk copy goes (written atomically).
- `max_bytes`: The size the copy must not exceed.

### `_helpers.still_frame`

```python
def still_frame(movie: Path, out_jpg: Path, *, max_side: int = 1280) -> bool
```

Write the middle frame of *movie* as a JPEG; True when one was written.

The album placeholder the notification sender posts before the movie itself
is uploaded. The middle frame, because a movie's first frame is often the
emptiest one. Shrunk to *max_side* so it stays far under Telegram's 10 MB
photo limit. Written atomically (encoded in memory, then renamed).

**Args:**

- `movie`: The MP4 to read.
- `out_jpg`: Where the JPEG goes; its directory is created.
- `max_side`: The longest side of the still, in pixels.

### `_helpers.video_geometry`

```python
def video_geometry(movie: Path) -> tuple[float, int, int] | None
```

The duration in seconds, width and height of *movie*; None if unreadable.

What an MTProto upload must declare itself: without ``hachoir`` Telethon
labels an MP4 as a 1x1 video of 0 s, which a phone shows as a broken tile.

**Args:**

- `movie`: The MP4 to read.
