# Developer reference: `_helpers.worklog`

*Generated from the source (v1.5.1, commit `v1.5.1`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Worker-side log records reach the stage's own log file.

A spawned worker inherits no logging handler, so a stage log would hold only the
driver's lines. Each worker writes its own ``worker-<pid>.log`` in a driver-made
temp dir (never a shared append), and the driver drains it into the stage log
between job completions, so a killed run keeps everything drained so far. The
worker also mirrors records to stderr at ``driver_console_level`` (env override
``FRIENDCHIP_WORKER_CONSOLE_LEVEL``), no propagation. Inert without a stage log.

### `_helpers.driver_console_level`

```python
def driver_console_level() -> int | None
```

The level the DRIVER's console is showing, for the worker to mirror.

Read on the driver and shipped to the worker, so "does this line reach a
terminal?" is answered by one rule for driver and worker records alike, in
every environment. ``None`` means "no console replica" — the user asked for
silence.

``FRIENDCHIP_WORKER_CONSOLE_LEVEL`` overrides it: a level name, or ``off``.
This is the volume knob that the file half of this module made affordable —
the stage log holds every record either way, so quietening the console now
loses nothing.

### `_helpers.make_worker_log_relay`

```python
def make_worker_log_relay() -> WorkerLogRelay | None
```

A relay when the driver has a stage log to relay INTO, else ``None``.

Gating on the stage log is what keeps this free where it would have no reader:
a test, a webapp request or an ad-hoc call makes no temp directory and wraps
no callable, so nothing about those paths changes.

### `_helpers.worker_log_call`

```python
def worker_log_call(job, *, _fn, _dir: str, _driver_pid: int, _console: int | None)
```

Install this worker's log handlers, then run ``_fn(job)``.

The logging analogue of ``_pinned_call`` / ``_reporting_call``, and applied
outermost so anything they emit is captured too. Module-level so the partial
that binds it stays picklable for the spawn / cloudpickle path.

``_driver_pid`` is the guard that keeps these *worker*-only handlers: were the
wrapped callable ever run in the driver (a future backend, a fallback that
stops using a pool), a second FileHandler there would double every driver line
in the stage log, and turning off ``propagate`` would change what the driver
itself prints.

**Args:**

- `job`: The job, passed through to ``_fn`` unchanged.
- `_fn`: The job callable the dispatcher wraps.
- `_dir`: The relay directory; this worker logs to ``<_dir>/worker-<pid>.log``, which the driver drains into the stage log.
- `_driver_pid`: The driver's PID; when this call runs in that process no handler is installed.
- `_console`: The level of the worker's stderr replica handler (the driver console's level); ``None`` installs none, as while a live dashboard owns the terminal.
