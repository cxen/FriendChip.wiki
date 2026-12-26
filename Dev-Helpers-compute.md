# Developer reference: `_helpers.compute`

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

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
    torch_threads: int | None = None,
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
torch_threads: int | None = None  # torch's own threads per job, set by ``_give_torch_the_cores`` alone.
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

Apply a worker's real-VRAM and CPU-thread caps from its plan.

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

How many jobs host RAM admits, as ``_auto_gpu_jobs`` does for VRAM.

``(available_RAM − reserve) × headroom_frac // per_job_bytes``, clamped to
``[1, min(ceiling, n_jobs)]``.

It matters on the GPU path too. Each GPU worker also holds its frames and model in
host RAM, which can run out before VRAM does.

On a shared box ``available_bytes`` already leaves out what other users hold.
``reserve_bytes`` (``compute.ram_reserve_gb``) keeps a fixed amount free for them,
also when the box is idle at the start.

Returns ``min(ceiling, n_jobs)`` when available RAM or the per-job estimate is
unknown.

The count only decides how many jobs start. Nothing enforces it while they run; the
per-worker caps do that.

### `_helpers._cap_worker_cpu_threads`

```python
def _cap_worker_cpu_threads(n: int) -> None
```

Pin the current process to ``n`` CPU threads ([INV-17]).

Several GPU workers run at once, and the CPU work after each model call (Omnipose's
mask reconstruction, numpy in STRACK) is the bottleneck. Every library otherwise
takes all cores, so N workers would start N times too many threads. With ``n = cores // n_jobs`` the workers fill the cores exactly.

It caps torch, OpenCV, OpenMP, BLAS, numba and parlay. Each is independent, and a
missing one is skipped. Omnipose needs the last two: its mask reconstruction is
parallel numba, which ignores ``OMP_NUM_THREADS`` (``NUMBA_NUM_THREADS``), and its
clustering runs on parlay (``PARLAY_NUM_THREADS``).

Call it before importing the compute library: the environment variables it sets
reach only libraries imported later.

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

Host-RAM budget per job, estimated from the data.

A worker holds its frame stack in host RAM, so the footprint grows with
``pixels × frames``. It also carries a fixed cost: the interpreter, the model
weights and the library's buffers. The estimate is therefore an intercept plus a
slope. A single factor cannot fit both short and long movies.

The segmentation slope is set to cover the longest movie measured, so it reserves a
little too much for short ones (`SEGMENTATION_BUDGET`).

Returns ``None`` when either dimension is unknown, and the caller keeps its flat
default.

The estimate only decides how many jobs start. Host RAM has no hard cap per worker,
so the headroom fraction and the reserve are the safety margin.

### `_helpers._give_torch_the_cores`

```python
def _give_torch_the_cores(
    plan: GpuExecutionPlan,
    config: Mapping[str, Any],
    *,
    n_jobs: int,
) -> GpuExecutionPlan
```

``plan`` with the allocated cores shared among its jobs, on a Mac's processor.

Omnipose sets ``OMP_NUM_THREADS`` to 1 on Apple silicon when it is imported, so its
network would run on one core. A plan for the GPU, and any plan on
another machine, is returned as it is.

The number of jobs is fixed here, by RAM too, so that ``run_jobs_parallel`` starts
no more than the cores were shared among.

**Args:**

- `plan`: The stage's plan.
- `config`: The experiment config, with the CPU and RAM limits.
- `n_jobs`: How many jobs there are; 1 when they run one after another.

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
- `over_split_hull`: Count the frames of a stage tracked over the declared split span, from the first split's start to the last's end (`io.splits.tracked_span`).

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

The execution plan of a GPU-capable stage: probe, size, cap.

On the GPU path the concurrency is ``min(VRAM, cores, RAM)``: ``_auto_gpu_jobs``
([INV-16]), ``_cpu_pack`` ([INV-17]) and ``_auto_ram_jobs`` ([INV-18]). The plan
also holds the fractional ``num_gpus``, the hard VRAM cap per worker ([INV-14]) and
the RAM budget that ``run_jobs_parallel`` takes as ``ram_per_job_bytes``.

Off the GPU path it returns ``cpu_fallback_cap`` workers, sized by RAM, on
``cpu_fallback_backend``. Threads, the default, suit work that releases the GIL,
such as torch. A stage whose CPU path is pure Python or numpy passes ``None`` (the
configured backend), or its positions run one after another.

Budgets per job come from the crop's size and frame count. ``budget.default_*`` is
used only when those are unknown. ``compute.gpu_mem_per_job_mb`` above 0 replaces
the VRAM budget; a negative one reads as auto, with a warning.

### `_helpers._ram_admission`

```python
def _ram_admission(config: Mapping[str, Any] | None) -> tuple[float, int]
```

``(ram_headroom_frac, reserve_bytes)`` for host-RAM admission ([INV-18]).

The one read of the two settings, for ``run_jobs_parallel``, ``_plan_gpu_execution``
and bio2tiff.

``ram_headroom_frac``: unset (``None`` or a missing key) takes 0.75. ``0`` is a real
setting and means one job at a time.

``ram_reserve_gb``: unset means no reserve.

A bad value is named in the log and read as follows:

* a reserve that is not a number, is NaN, infinite or negative, or is too large to
  count in bytes: the shipped default reserve, so a typo never removes it;
* a headroom that is NaN, infinite, negative or above 1: 0.75.

### `_helpers.gpu_fft_module`

```python
def gpu_fft_module() -> Any | None
```

``cupy`` when this process can compute on the device, else ``None``.

The one door for an analysis runner's optional GPU path: the answer already
includes the kernel + cuFFT smoke test, so a caller never has to guess whether
the env that imported cupy can also run it.
