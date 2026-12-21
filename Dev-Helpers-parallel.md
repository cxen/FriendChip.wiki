# Developer reference: `_helpers.parallel`

*Generated from the source (v1.5.1, commit `v1.5.1`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

The parallel execution layer: ``run_jobs_parallel`` and its backend
implementations (native / process / thread / serial), plus CPU-path thread pinning.
The single canonical entry for every per-position/per-job stage loop.

``native`` is the default and the one that matters: spawned worker processes, one
job in flight each, handed out by the driver so a worker death is attributable to
the job that caused it. See the section comment above ``_run_jobs_native``.
``process`` (``ProcessPoolExecutor``) is kept as a second opinion and for the
callers that want the stdlib's semantics; ``thread`` is for genuinely I/O-bound
work; ``serial`` is in-process and is what tests pin when they need to patch.

### `_helpers.WorkerDied`

```python
class WorkerDied(RuntimeError)
```

A job's worker process died without returning a result.

### `_helpers._VALID_BACKENDS`

```python
_VALID_BACKENDS = {'native', 'thread', 'process', 'serial'}
```

### `_helpers._child_thread_env`

```python
@contextmanager
def _child_thread_env(n: int) -> Generator[None, None, None]
```

Hold the thread-cap environment variables at ``n`` while worker processes are
spawned.

``_cap_worker_cpu_threads`` sets the same variables inside the worker, which is too
late for OpenBLAS. A spawned child imports ``friendchip``, and with it numpy, before
the worker's code runs, and OpenBLAS reads ``OPENBLAS_NUM_THREADS`` when it loads.
Its pool would then have one thread per core in every worker, which made a batch of
matrix products eight times slower on a 24-core machine ([INV-19]).

A spawned child inherits the parent's environment, so the variables are set here
around the spawn and restored afterwards.

The call inside the worker stays. It caps torch, OpenCV and numba, and it is the
only cap on the GPU path, where the worker sizes itself.

### `_helpers._describe_exit`

```python
def _describe_exit(code: int | None) -> str
```

*No docstring.*

### `_helpers._pinned_call`

```python
def _pinned_call(job: Any, *, _fn: Callable[[Any], Any], _cpu_threads: int) -> Any
```

Pin the worker's CPU thread pools to a fair core-share, then run ``_fn``.

The CPU-path analogue of the GPU stages' ``_apply_worker_caps`` ([INV-19]). A
multi-process CPU stage runs N workers, each a separate process whose
numpy/BLAS/numba pools would otherwise each grab *all* cores → ``N × cores``
oversubscription that thrashes the box and starves other users.
``run_jobs_parallel`` wraps every native/process CPU job in this so N workers
pack the cores with no oversubscription. GPU jobs pin inside their own worker
(``_apply_worker_caps``) and are not wrapped. Note this is only HALF the lever:
it cannot bind BLAS, which read its thread count when numpy loaded — see
``_child_thread_env``. Module-level so the partial that binds
``_fn``/``_cpu_threads`` stays picklable for the spawn path.

### `_helpers._resolve_backend`

```python
def _resolve_backend(explicit: str | None, compute: Mapping[str, Any]) -> str
```

Backend precedence: explicit arg -> env -> ``compute.backend`` -> the default.

Blank or absent falls through silently; a legacy spelling (``_LEGACY_BACKENDS``,
``"ray"``) resolves to the default silently as a completed migration; anything else
WARNS and runs the default. The three must stay distinct: blurring them is a
known bug class.

### `_helpers._run_jobs_native`

```python
def _run_jobs_native(
    jobs: list,
    fn: Callable[[Any], Any],
    *,
    cap: int,
    max_retries: int,
    backoff_s: float,
    cpu_threads: int = 1,
    accumulate_results: bool = True,
    on_result: Callable[[Any, Any], None] | None,
    progress_callback: ProgressCallback | None,
    relay: WorkerLogRelay | None = None,
    output_sink: str | None = None,
) -> tuple[list, list]
```

*No docstring.*

### `_helpers.run_jobs_parallel`

```python
def run_jobs_parallel(
    jobs: list | tuple,
    fn: Callable[[Any], Any],
    *,
    config: Mapping[str, Any] | None = None,
    num_gpus: float = 0.0,
    ram_per_job_bytes: int | None = None,
    max_retries: int | None = None,
    backend: str | None = None,
    cap: int | None = None,
    on_result: Callable[[Any, Any], None] | None = None,
    progress_callback: ProgressCallback | None = None,
    dashboard_title: str | None = None,
    accumulate_results: bool = True,
    result_failure: Callable[[Any], str | None] | None = None,
) -> tuple[list, list]
```

Run ``fn`` over ``jobs`` in parallel; return ``(results, failures)``.

``results`` holds the successful return values in job order (:func:`_in_job_order`).
``failures`` holds ``(job, exception)`` tuples in the same order. The comment at the
top of this section describes the backends and what ``fn`` must satisfy.

``ram_per_job_bytes`` sizes the concurrency to the free RAM:
``available_RAM × compute.ram_headroom_frac ÷ ram_per_job_bytes``, never above
``cap``. Without it, only ``cap`` and the allocation's cores limit the workers.

``num_gpus`` declares that the jobs run on the GPU. The worker then applies its own
caps (``_apply_worker_caps``, [INV-14], [INV-17]).

``result_failure`` is for a job that returns its failure and does not raise it, as
bio2tiff does for a position with one bad channel. It changes the dashboard only:
the result is still in ``results``.

**Args:**

- `jobs`: The work items, one call of ``fn`` each; each must pickle for the multi-process backends. Empty returns ``([], [])`` at once.
- `fn`: The job callable, ``fn(job) -> result``. It must be module-level (or a ``functools.partial`` of one) and idempotent: a job whose worker died runs again.
- `config`: The experiment config; its ``compute`` section is read. ``None`` or a missing key takes this function's fallback, not ``default_config``'s: for example, no RAM reserve.
- `num_gpus`: Non-zero declares a GPU dispatch: the worker applies its own caps. The thread variables set at the spawn still apply.
- `ram_per_job_bytes`: The estimated peak host RAM of one job, in bytes; sizes concurrency to the free RAM. ``None`` or ``<= 0`` sizes by ``cap`` alone.
- `max_retries`: How often a job whose worker died runs again; on ``process``, how often a broken pool is retried. ``None`` reads ``compute.max_retries``.
- `backend`: ``"native"`` (default), ``"process"``, ``"thread"`` or ``"serial"``; ``None`` or blank falls back to the ``FRIENDCHIP_PARALLEL_BACKEND`` environment variable, then ``compute.backend``. An unknown value warns and runs ``"native"``.
- `cap`: The most workers at once, clamped to the allocation's cores. ``None`` is 4, or the RAM-derived count when ``ram_per_job_bytes`` is given.
- `on_result`: ``on_result(job, result)``, called on the driver's main thread as each job succeeds.
- `progress_callback`: Receives the dispatcher's progress lines; never shipped into workers.
- `dashboard_title`: The live dashboard's heading; ``None`` is ``"<n> job(s)"``.
- `accumulate_results`: ``False`` discards return values on the driver, so ``results`` comes back empty.
- `result_failure`: ``result_failure(result) -> message | None`` for a job that returns its failure; a message marks the job failed on the dashboard only.
