# Developer reference: `_helpers.compute`

*Generated from the source (v1.3.0, commit `v1.3.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Adaptive hardware sizing for compute-heavy stages: GPU/RAM probing, the
probe→size→cap execution planner, per-worker VRAM/CPU caps, and the per-stage
budget calibration table. Probe → size → cap; INV-14/16/17/18.

### `_helpers.GpuExecutionPlan`

```python
@dataclass(frozen=True)
class GpuExecutionPlan
    # constructor: __init__(
    on_gpu: bool,
    backend: str | None,
    cap: int,
    num_gpus: float,
    vram_fraction: float | None,
    cpu_threads: int | None,
    ram_per_job_bytes: int | None,
    init_gpu_in_worker: bool,
) -> None
```

Fields:

```python
on_gpu: bool
backend: str | None
cap: int
num_gpus: float
vram_fraction: float | None
cpu_threads: int | None
ram_per_job_bytes: int | None
init_gpu_in_worker: bool
```

Resolved execution plan for a GPU-capable stage.

Produced by ``_plan_gpu_execution`` and consumed by ``run_jobs_parallel`` (cap /
``num_gpus`` / ``ram_per_job_bytes`` / backend) + the worker's
``_apply_worker_caps`` (``vram_fraction`` / ``cpu_threads``). Single source of
truth so segmentation and tracking cannot drift. Frozen + plain fields → picklable
into a worker.

### `_helpers.LINEAGE_BUDGET`

```python
LINEAGE_BUDGET = ...
```

lineage's GPU use is cuCIM regionprops over one (mask, intensity) plane pair at a time, so its device footprint is a few planes plus per-frame property tables. Its RAM is the whole span's stacks, measured per worker on the corpus's longest movie and densest position (164,866 px): 2.03 / 3.34 / 4.48 GiB at 300 / 600 / 865 frames, affine at 0.73 GiB + 28.2 bytes/px/frame. The flat 2,560 MiB it replaces under-admitted a job from ~420 frames on. Pinned by `LineageRamBudgetIsCalibratedTests`.

### `_helpers.SEGMENTATION_BUDGET`

```python
SEGMENTATION_BUDGET = ...
```

### `_helpers.TRACKING_BUDGET`

```python
TRACKING_BUDGET = ...
```

### `_helpers._apply_worker_caps`

```python
def _apply_worker_caps(plan: GpuExecutionPlan) -> None
```

Apply a GPU worker's real-VRAM + CPU-thread caps from its plan.

Call once at the top of every ``num_gpus>0`` ``*_job`` adapter — [INV-14] (VRAM)
and [INV-17] (CPU threads) in a single call, so a runner can't apply one and
forget the other. No-op fields (CPU fallback) are skipped.

### `_helpers._auto_gpu_jobs`

```python
def _auto_gpu_jobs(
    per_job_bytes: int | float | None,
    *,
    ceiling: int,
    n_jobs: int,
    headroom: float = 0.15,
    free_bytes: int | None = None,
) -> int
```

How many GPU jobs to co-schedule on one device.

``usable_free // per_job_bytes``, clamped to ``[1, min(ceiling, n_jobs)]``.
This is what makes the *same* config scale with the card — a 24 GB GPU admits
more positions than an 8 GB one without retuning. ``ceiling`` is the user's
``compute.max_gpu_jobs`` safety bound; ``per_job_bytes`` is the per-position
VRAM budget (auto-estimate or ``compute.gpu_mem_per_job_mb``). Falls back to
``min(ceiling, n_jobs)`` — the previous fixed behaviour — when free VRAM or
the per-job estimate is unknown, so nothing regresses on an unprobeable card.

The returned count only governs *admission*; the per-worker VRAM cap
(``_cap_worker_vram``, [INV-14]) is the hard ceiling that keeps an optimistic
estimate from OOM-ing the whole device.

### `_helpers._auto_ram_jobs`

```python
def _auto_ram_jobs(
    per_job_bytes: int | float | None,
    *,
    ceiling: int,
    n_jobs: int,
    headroom_frac: float = _RAM_HEADROOM_FALLBACK,
    reserve_bytes: int = 0,
    available_bytes: int | None = None,
) -> int
```

How many jobs host RAM admits — the RAM analogue of ``_auto_gpu_jobs``.

``(available_RAM − reserve) × headroom_frac // per_job_bytes`` clamped to
``[1, min(ceiling, n_jobs)]``. This stops a stage — GPU *or* CPU — from sizing
past the box's real free memory. It matters most on the **GPU path**, which was
otherwise sized by VRAM alone: a 12 GB card admits several positions, but each
worker also holds its frame stack + model in *host* RAM (~GiB-scale), so on a
memory-constrained or shared node host RAM binds first. On a shared box
``available_bytes`` already excludes what other tenants hold, and
``reserve_bytes`` (``compute.ram_reserve_gb``) carves out an absolute floor so
FriendChip leaves room for them even when it starts on an otherwise-idle box.

Falls back to ``min(ceiling, n_jobs)`` — the previous fixed behaviour — when
available RAM or the per-job estimate is unknown (psutil absent), so nothing
regresses where the probe is impossible. The count governs *admission* only;
nothing enforces it at run time — the per-worker caps are what bind.

### `_helpers._cap_worker_cpu_threads`

```python
def _cap_worker_cpu_threads(n: int) -> None
```

Pin the current process to ``n`` CPU threads — the CPU analogue of
``_cap_worker_vram`` ([INV-17]).

On the out-of-process GPU path several positions share the card, and their CPU
postprocessing (Omnipose mask reconstruction, numpy/BLAS in STRACK) is the real
bottleneck. Each framework otherwise grabs *all* cores, so N co-scheduled
workers oversubscribe the box. Sizing ``n = cores // n_jobs`` and capping every
worker to it packs the cores tightly with no oversubscription — there is no
safety-margin knob, the goal is to *fill* the cores. Best-effort across the
thread pools a worker might spin up (torch / OpenCV / OpenMP / BLAS / **numba** /
**parlay**); each guard is independent so a missing framework is silently
skipped. The env vars are set too, so pools created by libraries imported
*after* this call inherit the cap — which is why callers must invoke this
**before** importing the compute library (the Omnipose worker imports
cellpose_omni only after this runs, so the numba/parlay env caps land at import).

``NUMBA_NUM_THREADS`` and ``PARLAY_NUM_THREADS`` cover Omnipose's actual CPU hot
path: its mask reconstruction / flow-following is ``@njit(parallel=True)`` numba
(which ignores ``OMP_NUM_THREADS`` and defaults to *all* cores), and its
``cluster=True`` DBSCAN runs on parlay (pinned to 1 only on ARM upstream, else
uncapped). Without these two, N GPU workers each spun up ~``cpu_count`` numba
threads → ``N × cores`` oversubscription (load ~96 on a 24-core box) despite the
OMP/BLAS caps — the [INV-17] gap this closes.

### `_helpers._cap_worker_vram`

```python
def _cap_worker_vram(fraction: float) -> None
```

Cap real VRAM use of the current process to ``fraction`` of the device.

[INV-14] — a ``num_gpus`` request is *admission*, never enforcement: nothing
stops a worker allocating the whole device. Any runner that submits
GPU jobs must call this **inside the worker** so two co-scheduled jobs can't
both grab the whole device. Caps both the torch caching allocator and the
CuPy default mempool; each guard is best-effort (the other framework may be
absent in a given env). Pass a value already reduced by headroom.

### `_helpers._compute_number`

```python
def _compute_number(
    compute: Mapping[str, Any],
    key: str,
    default: float,
    *,
    section: str = 'compute',
    unreadable_default: float | None = None,
) -> float
```

``compute[key]`` as a float, ``default`` only when it is unset.

Unset is a missing key, ``None`` or a blank string. The ``is None`` read the
runner rules ask for: ``value or default`` rewrites a user's ``0`` to the
default. A value that is not a number (a word such as ``"abc"``, a
list, a mapping) is named in the log and read as unset: ``float`` raised on
it, stopping the stage at sizing with no setting named. A number
spelt as a string is read as that number; a NaN or infinite one is returned
as it is, for the caller to name. A caller whose unset fallback is not the
shipped default (the RAM reserve's, no reserve) passes
``unreadable_default``, so a typo reads as the shipped value instead.

**Args:**

- `compute`: The config section the key is read from.
- `key`: The setting's name within that section.
- `default`: What an unset value reads as, and an unreadable one unless ``unreadable_default`` is given.
- `section`: The section's name, for the log line naming an unreadable value.
- `unreadable_default`: The shipped default an unreadable value reads as, when it differs from ``default``; the log line then says so.

### `_helpers._cpu_pack`

```python
def _cpu_pack(n_gpu_jobs: int, *, cores: int | None = None) -> tuple[int, int]
```

Clamp GPU concurrency to CPU cores and return ``(n_jobs, threads_per_worker)``.

The CPU sizing half of the GPU path ([INV-17]): co-scheduled GPU positions are
really bottlenecked on CPU postprocessing, so never admit more jobs than there
are cores (each worker needs ≥1 thread), then divide the cores evenly across the
admitted jobs. ``threads_per_worker`` is fed to ``_cap_worker_cpu_threads`` in
each worker so N workers fill the cores with no oversubscription — no
safety-margin knob, the goal is to *pack* the cores. Single home for the CPU-count
math so the runners keep [INV-13] clean; the count is the allocation-aware
``_effective_cpu_count`` (SLURM/cgroup ceiling), not raw ``os.cpu_count``
([INV-20]). ``cores`` lets the GPU planner pass a config-clamped count
(``compute.max_cpus``); ``None`` auto-detects.

### `_helpers._estimate_gpu_job_bytes`

```python
def _estimate_gpu_job_bytes(
    pixels: int | None,
    bytes_per_pixel: float,
    *,
    floor_bytes: int,
) -> int | None
```

Data-derived per-job VRAM budget, mirroring bio2tiff's ``_per_position_bytes``.

A blind flat constant under-fills a big card when the real footprint is small
(and over-admits when it is large). Instead scale the budget by the *actual*
per-position frame area — ``pixels × bytes_per_pixel`` — floored at
``floor_bytes`` (the model's resident footprint even on a tiny crop). This is
the GPU analogue of bio2tiff sizing from measured dimensions rather than a
guess: a small crop fills the card, a large crop throttles itself, with no
retuning. Returns ``None`` when ``pixels`` is unknown so the caller falls back
to its flat default. ``bytes_per_pixel`` is an empirical per-stage constant
calibrated from a real run; the hard per-worker cap ([INV-14]) remains the OOM
backstop, so this estimate governs *admission* only and can be realistic rather
than inflated.

### `_helpers._estimate_ram_job_bytes`

```python
def _estimate_ram_job_bytes(
    pixels: int | None,
    frames: int | None,
    bytes_per_pixel: float,
    *,
    baseline_bytes: int,
) -> int | None
```

Data-derived per-job *host-RAM* budget — the RAM analogue of
``_estimate_gpu_job_bytes``.

**Affine, not a product through the origin**. A worker holds its
frame stack in host RAM, so the footprint scales with ``pixels × frames`` — but
it also carries a fixed cost that does not: the interpreter, the model weights,
the framework's own buffers. Three direct per-worker RSS measurements of a
segmentation run put that at **1.31 GiB + 6.34 MiB/frame** (40 → 1.56 GiB,
120 → 2.06, 363 → 3.56; linear to three figures). An 811-frame movie's worker
peaked above that line (7.39 GiB), so the segmentation slope is set to cover it
and over-reserves the short clips a little (`SEGMENTATION_BUDGET`).

The old form was ``max(floor, pixels × frames × bpp)``, and no constant fixes
it: fit ``bpp`` at full length and the middle of the range is under-reserved;
fit the middle and every short job over-reserves. The ``floor`` was the
intercept standing in the wrong place in the expression — covering short jobs
by accident while contributing nothing to long ones — so it is now the
intercept itself, and there is one number for one thing.

Returns ``None`` when either dimension is unknown so the caller keeps its
conservative flat default. Governs admission only — unlike VRAM there is no
hard per-worker RAM cap, so the headroom fraction + reserve remain the safety
net.

### `_helpers._gpu_free_bytes`

```python
def _gpu_free_bytes() -> tuple[int, int] | None
```

Return ``(free, total)`` VRAM bytes on the current CUDA device, else None.

Prefers CuPy's ``mem_info`` (the device 0 the workers will share); falls back
to torch's ``mem_get_info``. ``None`` when neither reports a device, so callers
keep their fixed-``max_gpu_jobs`` behaviour rather than guessing.

### `_helpers._gpu_mem_fraction`

```python
def _gpu_mem_fraction(n_gpu_jobs: int) -> float
```

Per-job share of one device, ``1/n`` rounded DOWN to 2 decimals.

Post-Ray (v0.18.0) this is NOT a scheduler request: ``num_gpus > 0`` only
marks a job as GPU-bound, and the value survives as the fallback
``vram_fraction`` when the card cannot be probed. The rounding is
kept because the historical ladder — n=2..5 → {0.5, 0.33, 0.25, 0.2} — is
what measurements and tests were recorded against; that ladder stopped at
0.2 and silently capped every GPU stage at 5 jobs, which is why this is a
formula now. ``n<=1`` returns the whole device; the 0.01 floor is inert.

### `_helpers._host_available_bytes`

```python
def _host_available_bytes(config: Mapping[str, Any] | None = None) -> int | None
```

Currently-available host RAM in bytes, clamped to the job allocation, or
``None`` if unknown.

The RAM analogue of ``_gpu_free_bytes``: lets ``run_jobs_parallel`` size CPU
concurrency to *measured* free memory rather than a fixed worker count. Uses
psutil ``available`` (reclaimable cache included), not ``free``, then clamps it
by ``_effective_available_bytes`` so a SLURM/cgroup memory grant (and the
``compute.max_ram_gb`` override) bounds it — the physical node's free RAM is not
usable past the cgroup limit ([INV-20]). ``None`` when psutil is absent *and* no
allocation ceiling is readable, so callers keep their fixed-``cap`` behaviour
rather than guessing.

### `_helpers._max_frame_count`

```python
def _max_frame_count(
    config: Mapping[str, Any],
    positions: list[str],
    *,
    over_split_hull: bool = False,
) -> int | None
```

Largest per-position frame count from config frame ranges, or ``None``.

The longest position bounds host RAM. Reads the resolved range via
``_resolve_frame_range_for_position`` (on a bio2tiff-exported experiment, its
Mark-and-Find group's export range); returns ``None`` only when no selected
position has a range at all, so the RAM estimate falls back to its flat default
rather than guessing a clip length. The resolver once missed every group
range, so this was ``None`` on every real config and the flat default
governed every run.

**Args:**

- `config`: The experiment config; the position frame ranges and, with ``over_split_hull``, ``splits.split_ranges`` are read.
- `positions`: The position names whose longest count is wanted.
- `over_split_hull`: Count the frames a stage tracked over the declared split span reads (tracking and lineage): the first split's start to the last split's end within the export range (`io.splits.tracked_span`), the export range when no split is declared.

### `_helpers._max_frame_pixels`

```python
def _max_frame_pixels(config: Mapping[str, Any], positions: list[str]) -> int | None
```

Largest per-position frame area (pixels) from the crop rects in config.

The busiest position bounds GPU VRAM, so sizing uses the max area across the
run. Reads ``crop_stabilisation`` rects via ``_crop_roi_from_config``; returns
``None`` when no selected position has a crop rect (uncropped experiment) so the
caller falls back to its flat default rather than guessing a frame size.

### `_helpers._plan_gpu_execution`

```python
def _plan_gpu_execution(
    config: Mapping[str, Any],
    *,
    on_gpu: bool,
    n_jobs: int,
    positions: list[str],
    budget: StageBudget,
    cpu_fallback_cap: int,
    cpu_fallback_backend: str | None = 'thread',
) -> GpuExecutionPlan
```

Centralised **probe → size → cap** for a GPU-capable stage.

The single home for the GPU execution plan — it was copy-pasted between
segmentation and tracking, so a fix (the RAM-admission change) had to be written
twice and could drift. On the GPU path it sizes concurrency to
``min(VRAM, cores, RAM)`` — VRAM via ``_auto_gpu_jobs`` ([INV-16]), RAM via
``_auto_ram_jobs`` ([INV-18]), cores via ``_cpu_pack`` ([INV-17]) — derives the
clean fractional ``num_gpus`` and the hard per-worker VRAM cap ([INV-14], from
*free* VRAM ÷ N), and passes the RAM budget through as ``run_jobs_parallel``'s
``ram_per_job_bytes``, where it sizes the worker count by ``_auto_ram_jobs``.
Off the GPU path it returns the CPU fallback: ``cpu_fallback_cap`` workers,
RAM-sized, on ``cpu_fallback_backend``. That is a thread pool by default, right
for work that releases the GIL (Omnipose's torch keeps ~16 cores busy from
threads); a stage whose CPU path is pure Python/numpy passes
``None`` — the configured backend, ``native`` by default — or its positions
serialise on the GIL (4 tracking positions took 3.8x one). Per-job
budgets are **data-derived** from the real crop dims (``_estimate_gpu_job_bytes`` /
``_estimate_ram_job_bytes``); ``budget.default_*`` is the flat fallback only when
dims/frames are unknown. ``compute.gpu_mem_per_job_mb`` (>0) overrides the VRAM
budget; a negative one reads as auto, with a warning.

### `_helpers._ram_admission`

```python
def _ram_admission(config: Mapping[str, Any] | None) -> tuple[float, int]
```

``(ram_headroom_frac, reserve_bytes)`` for host-RAM admission ([INV-18]).

The one read of the two shared-box knobs, for ``run_jobs_parallel``,
``_plan_gpu_execution`` and bio2tiff. ``ram_headroom_frac: 0`` is a real
setting, not "unset": no share of free RAM, so ``_auto_ram_jobs`` admits its
one-job floor alone — one job at a time. Only ``None`` or a missing key takes
the fallback (0.75, and no reserve). A reserve that is not a number reads as
the shipped reserve, never as none: a typo must not turn the shared-box
courtesy off. So does a NaN or infinite one, named: ``int``
raised on it, stopping every stage that sizes by RAM. A NaN or
infinite headroom is named and read as the fallback: a NaN one took the one-job
floor unnamed, an infinite one raised in ``_auto_ram_jobs``. A
reserve too large to count in bytes reads as an infinite one does.
A finite value out of range reads as its infinite neighbour does, named: a
headroom above 1 admitted more than the free RAM, a negative one took the
one-job floor, and a negative reserve was no reserve.

### `_helpers.gpu_fft_module`

```python
def gpu_fft_module() -> Any | None
```

``cupy`` when this process can compute on the device, else ``None``.

The one door for an analysis runner's optional GPU path: the answer already
includes the kernel + cuFFT smoke test, so a caller never has to guess whether
the env that imported cupy can also run it.
