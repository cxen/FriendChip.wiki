# Developer reference: `_helpers.dashboard`

*Generated from the source (v1.5.1, commit `v1.5.1`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Live terminal dashboard for ``run_jobs_parallel``.

It shows an overall bar, a row per job and the latest events, updated from the main
thread.

* It never affects the work. Every method handles its own errors, and a broken dashboard
  falls back to the plain log.
* It draws only on a real terminal, unless ``FRIENDCHIP_PROGRESS`` says otherwise
  (``make_dashboard``).
* It never reaches a browser. The webapp runs stages in a thread of its own process and
  reads the state through ``active_snapshot(owner)``.
* Log lines print above it, and the log file keeps everything.
* A console has one live display. The dashboard suspends the CLI's spinner and restores
  it. Of two stages at once, only the first draws.

A worker calls :func:`report_job_progress` to fill its row's ``k/N`` bar. This goes
through a small counter file per job, which works on every backend and in ``bio2tiff``'s
own pool.

### `_helpers.LiveDashboard`

```python
class LiveDashboard
    # constructor: __init__(jobs: list[Any], *, title: str, console: Any, render: bool = True) -> None
```

Job-progress tracking, plus an optional rich ``Live`` terminal overlay.

Construct via :func:`make_dashboard`. Use as a context manager around the
dispatch loop; call :meth:`on_result` / :meth:`on_error` / :meth:`log` from
the (main-thread) result callbacks. Every public method is defensive: a
rendering error is swallowed and the dashboard goes quiet rather than
propagating into the job loop.

``render=False`` keeps all the tracking (statuses + intra-job counters, read
via :meth:`snapshot`) but draws nothing — that is how the webapp gets numbers
for the browser without a terminal.

#### `_helpers.LiveDashboard.on_result`

```python
def on_result(job: Any, _res: Any = None) -> None
```

*No docstring.*

#### `_helpers.LiveDashboard.on_error`

```python
def on_error(job: Any, exc: Any = None) -> None
```

*No docstring.*

#### `_helpers.LiveDashboard.log`

```python
def log(message: str) -> None
```

Record a rolling event line (also visible in the footer tail).

#### `_helpers.LiveDashboard.will_render`

```python
def will_render() -> bool
```

Will this dashboard paint a terminal once entered?

Distinct from :func:`terminal_overlay_active`, which asks whether one IS
painting *now*. A caller that must decide before ``__enter__`` — as
``run_jobs_parallel`` does, since it constructs the dashboard well before
the ``with`` — has to ask this instead, or it reads False and turns off
the very protections it is setting up.

#### `_helpers.LiveDashboard.snapshot`

```python
def snapshot() -> dict[str, Any]
```

Current progress as plain JSON-able data (for the webapp's SSE feed).

``percent`` counts a running job's own ``k/N`` as a fraction of one job, so
the bar advances *within* a position instead of stepping once per position.

#### `_helpers.LiveDashboard.progress_paths`

```python
def progress_paths() -> dict[str, str]
```

``{job label: counter file}`` — hand to a worker via :func:`job_progress`.

Keyed by ``_job_label`` (the dashboard's identity notion everywhere), so
two jobs with the same label share a row *and* a counter — a cosmetic
collision, same as ``_mark``'s.

### `_helpers.active_snapshot`

```python
def active_snapshot(owner: int | None = None) -> dict[str, Any] | None
```

Progress of the running dispatch, for an out-of-band consumer (the webapp).

Returns the most recently started active dashboard's :meth:`snapshot`, or
``None`` when nothing is running. Safe to call from another thread — the
webapp's ticker does exactly that while the stage runs in a sibling thread.

``owner`` restricts the search to the dashboard entered by that thread
(``threading.get_ident`` of the thread running the stage). The webapp must
pass it: it can run two stages at once (a movies render started during a
bio2tiff export), and an unscoped "most recent" would feed both browser bars
from whichever dashboard started last.

**Args:**

- `owner`: The ``threading.get_ident`` of the thread that entered the dashboard; ``None`` takes the most recent active one of any thread.

### `_helpers.enable_headless_progress`

```python
def enable_headless_progress() -> None
```

Track job progress even with no terminal, for :func:`active_snapshot`.

### `_helpers.job_progress`

```python
@contextlib.contextmanager
def job_progress(path: str | None) -> Generator[None, None, None]
```

Bind this thread's :func:`report_job_progress` calls to one job's counter.

``path`` of ``None`` (no dashboard) leaves reporting a no-op.

**Args:**

- `path`: The job's counter file in the dashboard's temp directory, which each report overwrites with ``"<done> <total>"``. The thread's previous binding is restored on exit.

### `_helpers.make_dashboard`

```python
def make_dashboard(
    jobs: Iterable[Any],
    *,
    title: str,
    mode: str | None = None,
) -> LiveDashboard | None
```

Return a ``LiveDashboard`` when enabled for this invocation, else ``None``.

``None`` means the caller keeps its plain progress path unchanged. Never
raises — any failure to construct the dashboard degrades to ``None``. The
returned dashboard renders to the terminal only when one is attached; with a
headless consumer registered and no TTY it tracks silently.

**Args:**

- `jobs`: The jobs about to be dispatched, one row each, labelled as the dispatcher labels them; an empty list gives ``None``.
- `title`: The dashboard's heading.
- `mode`: ``"auto"`` (draw only on a real terminal), ``"on"``, or ``"off"`` / ``"plain"`` (never draw; a headless reader still gets data). Blank reads ``FRIENDCHIP_PROGRESS``; unknown warns.

### `_helpers.report_job_progress`

```python
def report_job_progress(done: int, total: int) -> None
```

Report intra-job progress (``done`` of ``total``) from inside a worker.

A no-op unless the calling thread is inside :func:`job_progress` — so a runner
calls it unconditionally and pays nothing when no dashboard is active. Never
raises: the dashboard is cosmetic and must not fail a job.

**Args:**

- `done`: Units of this job finished so far (cast to ``int``).
- `total`: Units of this job in all (cast to ``int``); the bar is ``done`` of ``total``.
