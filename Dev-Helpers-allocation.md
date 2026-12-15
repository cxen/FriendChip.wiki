# Developer reference: `_helpers.allocation`

*Generated from the source (v1.3.0, commit `v1.3.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Allocation-aware resource ceilings (SLURM / cgroup) for the sizing paradigm.

FriendChip sizes concurrency by *probing real hardware at runtime* (probe → size →
cap). On a SLURM/cgroup-confined node the
kernel and ``/proc`` still report the **physical** box, but the job is allocated only
a slice — so an unmodified probe over-sizes and the task thrashes its shared cores or
gets cgroup-OOM-killed. This module is the single home for "what did this job actually
get allocated", so the existing sizers (``_n_workers``, ``_cpu_pack``,
``_host_available_bytes``, ``_plan_gpu_execution``, ``run_jobs_parallel``) consume a
*ceiling* rather than the raw node number — the probe now reads the allocation.

Precedence, highest first: **explicit config override → SLURM env / cgroup limit →
physical node**. Every function is best-effort: an unreadable signal is skipped, and
with no signal at all the result degrades to the physical-node value — so this is a
no-op on an unconfined workstation and on macOS (the self-hosted Mac runner).

Stdlib-only and importing nothing from the package, so it sits *below* ``scope.py`` in
the dependency order and ``scope`` can import ``_effective_cpu_count`` from here
without a cycle. Overrides are read from a plain ``compute`` dict (``max_cpus`` /
``max_ram_gb`` / ``max_gpus``, ``0`` = auto) rather than via ``_section`` for the same
reason.

### `_helpers._allocated_cpus`

```python
def _allocated_cpus() -> int
```

Auto-detected CPU ceiling for this job — ``min`` of every signal present:
the physical node, the affinity/cpuset mask, and ``SLURM_CPUS_PER_TASK`` /
``SLURM_CPUS_ON_NODE``. Floored at 1. No config override here (see
``_effective_cpu_count``).

### `_helpers._allocated_gpus`

```python
def _allocated_gpus() -> int | None
```

Auto-detected GPU **device** count for this job, or ``None`` when
undeterminable. SLURM sets ``CUDA_VISIBLE_DEVICES`` per GRES, so its length is
the allocation; falls back to ``SLURM_GPUS_ON_NODE`` / ``SLURM_GPUS``.

``0`` is a real answer ("explicitly no GPU"), distinct from ``None`` ("no signal
— assume the whole box"). Callers must test ``is None``, never truthiness.

### `_helpers._allocated_memory_bytes`

```python
def _allocated_memory_bytes() -> int | None
```

Auto-detected host-RAM ceiling for this job in bytes, or ``None`` when no
confinement signal is readable (unconfined box → caller keeps the psutil value).

``min`` of whichever are present: the cgroup v2 headroom, the cgroup v1
headroom, and the SLURM grant. Each cgroup reader takes the minimum headroom
across EVERY enclosing limit, not the nearest one — the limits are
hierarchical, so a parent squeezed by a sibling binds us however roomy our own
level looks. Both readers resolve this process's OWN cgroup via
``/proc/self/cgroup`` rather than reading the absolute root path, which is what
makes them work under a plain ``sbatch``.

All three candidates are "bytes we may still use", which is why they can be
min-ed against each other. The v1 reader used to return the LIMIT instead, so
the same allocation read roomier under v1 than v2 by whatever was already in
use; it now subtracts ``memory.usage_in_bytes`` like its v2 counterpart.

Warns once when running under SLURM with **no** signal at all: that is the case
where [INV-20] silently degrades to node-wide sizing, and the whole point of the
invariant is that it must not do so unnoticed.

### `_helpers._effective_available_bytes`

```python
def _effective_available_bytes(
    node_available: int | None,
    config: Mapping[str, Any] | None = None,
) -> int | None
```

Final host-RAM ceiling: the measured ``node_available`` clamped by the
allocation (``_allocated_memory_bytes``) and the ``compute.max_ram_gb`` override
(``>0``). ``None`` only when *both* the measurement and every ceiling are unknown,
in which case the caller keeps its fixed-``cap`` fallback.

### `_helpers._effective_cpu_count`

```python
def _effective_cpu_count(config: Mapping[str, Any] | None = None) -> int
```

Final CPU ceiling: ``_allocated_cpus`` further clamped by the
``compute.max_cpus`` override (``>0``). Floored at 1. The single value every CPU
sizer should read instead of ``os.cpu_count`` ([INV-13]/[INV-20]).

### `_helpers._effective_gpu_ceiling`

```python
def _effective_gpu_ceiling(
    config_ceiling: int,
    config: Mapping[str, Any] | None = None,
) -> int
```

A stage's GPU-job ceiling (``compute.max_gpu_jobs``), or ``0`` when this job
was allocated no GPU at all.

**``max_gpu_jobs`` counts jobs PER DEVICE, not devices.** Several positions
sharing one card is the whole basis of ``_plan_gpu_execution``'s
probe → size → cap — each worker caps its own VRAM ([INV-14]) so the card holds
them all. So the *device count* must not clamp it: doing so collapsed
segmentation and tracking to one position at a time under a normal
``--gres=gpu:1``, which is every single-GPU SLURM job — i.e. the V100 deploy.
The device-count ceiling lives in ``_effective_gpu_count``, which is where a
device count belongs.

``0`` (no GPU allocated) is returned as ``0`` rather than floored to 1, so the
caller can fall back to its CPU path instead of planning GPU work it cannot run.

### `_helpers._effective_gpu_count`

```python
def _effective_gpu_count(config: Mapping[str, Any] | None = None) -> int | None
```

Final GPU **device** count: ``_allocated_gpus`` clamped by the
``compute.max_gpus`` override (``>0``). ``None`` when no signal exists.

This is the allocation-ceiling sibling of ``_effective_cpu_count`` /
``_effective_available_bytes``, and it is what ``max_gpus`` is documented to
mean (an allocation-ceiling override). It is NOT a
concurrency ceiling — see ``_effective_gpu_ceiling``.

### `_helpers._under_slurm`

```python
def _under_slurm() -> bool
```

True when running inside a SLURM allocation (``SLURM_JOB_ID`` set).
