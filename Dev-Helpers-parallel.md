# Developer reference: `_helpers.parallel`

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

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

Hold the thread-cap env vars at ``n`` while worker processes are spawned.

``_cap_worker_cpu_threads`` sets these vars *inside* the worker, which is too
late for the one library that matters most: a spawned child unpickles ``fn``,
that import chain pulls in ``friendchip`` and therefore **numpy**, and OpenBLAS
reads ``OPENBLAS_NUM_THREADS`` when it loads. By the time the worker body runs,
its BLAS pool already exists at ``cpu_count`` threads and the env var it then
sets is inert.

Measured 2026-08-20 on this 24-core box, one 1400x1400 matmul:

    no cap                       14 ms   406 GFLOPS
    env set BEFORE interpreter   25 ms   216 GFLOPS   <- capped, as intended
    env set AFTER numpy import   13 ms   407 GFLOPS   <- NOT capped

So [INV-19] was pinning torch/cv2/numba and silently missing BLAS, and 8 workers
each ran a 24-thread BLAS pool: 192 threads on 24 cores. End to end, 48 BLAS
jobs at cap 8 took **5.2 s** unpinned against **0.62 s** pinned — the
oversubscription cost 8x, and on a shared box it is other people's cores too.

A spawned child inherits the parent's environment, so setting the vars HERE —
around the spawn, restored afterwards — is what makes the cap bind. The
worker-side call stays: it still catches torch/cv2/numba, and it is the only
lever on the GPU path where the worker sizes itself.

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

``results`` is the list of successful return values **in job order** —
not completion order, which is what it used to be and what made three
analysis stages irreproducible run to run (see :func:`_in_job_order`).
``failures`` is a list of ``(job, exception)`` tuples, ordered the same way.
See the module-section comment above for backend semantics and the
purity/picklability contract.

``ram_per_job_bytes`` opts a stage into RAM-adaptive concurrency (the host-RAM
analogue of the GPU ``_auto_gpu_jobs`` path): the effective concurrency is
sized to ``available_RAM × compute.ram_headroom_frac ÷ ram_per_job_bytes``,
which tightens ``cap``. This is how a CPU-path stage scales to the box instead
of a fixed worker count; ``None`` keeps the legacy ``cap`` sizing.

``cap`` is the concurrency: the number of worker processes/threads. Every
backend honours it, and it is the ONLY admission lever — there is no separate
scheduler to re-derive it from a memory or CPU request.

``num_gpus`` no longer requests a resource from a scheduler; it declares that
this dispatch runs on the GPU, so the worker owns its own caps
(``_apply_worker_caps``, [INV-14]/[INV-17]) and the CPU-path pinning below
stands aside.

``accumulate_results=False`` discards return values instead of retaining them on
the driver — for a caller that binds ``_, failures = …`` or collects through
``on_result``.

``result_failure`` is for a job that RETURNS its failure rather than raising
(bio2tiff's position: one bad channel must not re-run the whole position): given
a result, it answers a message when that result is a failure, and the dashboard
marks the job failed with it instead of done. Cosmetic only — the result is
still a result, and the caller still owns what it means.

**Args:**

- `jobs`: The work items, one call of ``fn`` each; each must pickle for the multi-process backends. Empty returns ``([], [])`` at once.
- `fn`: The job callable, ``fn(job) -> result``; module-level (or a ``functools.partial`` of one) so it pickles, and idempotent, since a job whose worker died is run again.
- `config`: The experiment config; the ``compute`` section is read (``backend``, ``max_retries``, ``retry_backoff_s``, ``ram_headroom_frac``, ``ram_reserve_gb``, ``max_cpus``, ``max_ram_gb``). ``None`` or a missing key takes this function's own fallback, not ``default_config``'s: in particular no RAM reserve (0 GB, where the config default is 8).
- `num_gpus`: Non-zero declares a GPU dispatch: the worker applies its own caps (``_apply_worker_caps``) and the driver's per-job CPU pinning wrap is skipped; the spawn-time thread env vars (cores divided by workers) still apply on ``native`` and ``process``.
- `ram_per_job_bytes`: The estimated peak host RAM of one job, in bytes; sizes concurrency to the free RAM. ``None`` or ``<= 0`` sizes by ``cap`` alone.
- `max_retries`: How many times a job whose worker died is re-run before it counts as failed (on ``process``, how many times a broken pool is retried before the remaining jobs run one per pool); ``None`` reads ``compute.max_retries`` (default 1).
- `backend`: ``"native"`` (default), ``"process"``, ``"thread"`` or ``"serial"``; ``None`` or blank falls back to the ``FRIENDCHIP_PARALLEL_BACKEND`` environment variable, then ``compute.backend``. An unknown value warns and runs ``"native"``.
- `cap`: The most workers to run at once, always clamped to the cores the allocation allows; ``None`` is 4, or the RAM-derived count when ``ram_per_job_bytes`` is given and free RAM can be probed.
- `on_result`: ``on_result(job, result)``, called on the driver's main thread as each job succeeds.
- `progress_callback`: Receives the dispatcher's progress lines; never shipped into workers.
- `dashboard_title`: The live dashboard's heading; ``None`` is ``"<n> job(s)"``.
- `accumulate_results`: ``False`` discards return values on the driver, so ``results`` comes back empty.
- `result_failure`: ``result_failure(result) -> message | None`` for a job that returns its failure; a message marks the job failed on the dashboard only.
