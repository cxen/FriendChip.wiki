# Developer reference: `_helpers.allocation`

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Resource ceilings of this job's allocation (SLURM or cgroup).

FriendChip sizes its work to the hardware it finds at run time. On a cluster node the
system reports the whole machine, while the job holds only a slice of it. Sized to the
machine, the job would overload its cores or be killed for memory. The sizers
(``_n_workers``, ``_cpu_pack``, ``_host_available_bytes``, ``_plan_gpu_execution``,
``run_jobs_parallel``) therefore read their ceilings from here.

Precedence: the config's override, then the SLURM environment and cgroup limits, then
the physical node. A signal that cannot be read is skipped. With none, the node's value
is used, as on a workstation or a Mac.

Imports only the standard library, so ``scope`` can import it without a cycle. Overrides
come from a plain ``compute`` dict (``max_cpus`` / ``max_ram_gb`` / ``max_gpus``, ``0``
= auto).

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

This job's host-RAM ceiling in bytes, or ``None`` when no limit can be read.

The smallest of those present: the cgroup v2 headroom, the cgroup v1 headroom and
the SLURM grant. All three are bytes the job may still use, so they can be compared.

Each cgroup reader takes the smallest headroom across every enclosing limit, not the
nearest one. Both find this process's own cgroup through
``/proc/self/cgroup``, which works under a plain ``sbatch``.

On ``None`` the caller keeps the free RAM psutil reports. Under SLURM with no signal
at all it warns once, because the stage is then sized to the whole node ([INV-20]).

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
