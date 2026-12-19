# API: Notify

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.notify`](#friendchipnotify)

## `friendchip.notify`

Pipeline notifications — one door, one contract, several backends.

### `notify.BACKENDS`

```python
BACKENDS = ('telegram', 'discord', 'email', 'none')
```

The selectable backends. ``none`` is a real choice, not an absence: it turns notifications off without clearing anyone's credentials.

### `notify.DEFAULT_BACKEND`

```python
DEFAULT_BACKEND = 'none'
```

Off unless a config names a service, so a fresh config sends nothing.

### `notify.resolve_backends`

```python
def resolve_backends(notif: Mapping[str, Any]) -> list[str]
```

Return the selected backend names, in ``_SENDING_BACKENDS`` order.

``notifications.backend`` is a name **or** a list of names. Every entry goes
through ``_resolve_choice`` — the one door for an enumerated config scalar —
so a blank value is silently the default while an actual typo warns naming
the valid set, instead of silently disabling every notification.

``none`` anywhere in the list means off: it is a deliberate "send nothing",
and reading it as one option among several would let a stale entry re-enable
a service the user switched off. So does an EMPTY list: it is what the webapp
saves with no service ticked, and reading it as the default made notifications
impossible to turn off there. Only the empty list itself is off;
an absent, null or blank value, or a blank entry in a list, is the default.

**Args:**

- `notif`: The config's ``notifications`` section; ``backend`` is read (a name, a list of names, or blank for the default).

### `notify.resolve_backend`

```python
def resolve_backend(notif: Mapping[str, Any]) -> str
```

The first selected backend, or ``none``.

Kept because the CLI and the webapp both ask "which service is this config
set to?" for a single-valued answer (a help message, a dropdown). Prefer
`resolve_backends` anywhere the answer drives *sending*.

**Args:**

- `notif`: The config's ``notifications`` section (see ``resolve_backends``).

### `notify.active_backends`

```python
def active_backends(config: Mapping[str, Any]) -> list[str]
```

Selected AND enabled backend names — the ones that will actually send.

**Args:**

- `config`: The experiment config; only its ``notifications`` section is read.

### `notify.backend_enabled`

```python
def backend_enabled(config: Mapping[str, Any]) -> tuple[str, bool]
```

Return ``(backend_name, is_enabled)`` for this config.

Single-valued for the callers that want one answer (the CLI's messages). With
several backends selected it reports the first; `active_backends` is the
honest question once fan-out is in play.

**Args:**

- `config`: The experiment config; only its ``notifications`` section is read.

### `notify.missing_credentials_reason`

```python
def missing_credentials_reason(config: Mapping[str, Any]) -> str
```

Say what a selected, enabled backend is still missing (or "").

With several selected, every incomplete one is named: reporting only the
first would send someone to fix one service while a second stays silent.

**Args:**

- `config`: The experiment config; only its ``notifications`` section is read.

### `notify.missing_credentials_reasons`

```python
def missing_credentials_reasons(config: Mapping[str, Any]) -> dict[str, str]
```

``{backend: reason}`` for every selected+enabled backend that cannot send.

Structured, not a sentence, because two callers want different things: the
CLI prints it, and the stage path warns once per backend. Empty when every
active backend is fully configured. One reason does not stop the send: a
backend in `backends_sending_without_login` still sends, without a login.

**Args:**

- `config`: The experiment config; only its ``notifications`` section is read.

### `notify.backends_sending_without_login`

```python
def backends_sending_without_login(config: Mapping[str, Any]) -> frozenset[str]
```

The selected+enabled backends whose named reason does not stop the send.

Only email can be here: an SMTP username with no password is named by
`missing_credentials_reasons`, yet the mail still goes to the relay without
a login. Both callers of the reasons read this to say so instead of
"nothing sent". Never under ``email_transport: sendmail``.

**Args:**

- `config`: The experiment config; only its ``notifications`` section is read.

### `notify.ensure_experiment_topic`

```python
def ensure_experiment_topic(config: Mapping[str, Any]) -> int | str | None
```

Pre-create (and cache) the per-experiment thread at a calm moment.

Call this at the *start* of a stage, before the heavy compute, so the first
stage notification doesn't have to create the thread right as the stage
finishes — when the box is saturated and a create request can time out,
silently dropping the experiment into the channel root. Once the sidecar is
cached, ``notify_stage_result`` reuses it with no network call.

With several backends selected, EVERY one is pre-created — each keeps its own
sidecar, so they do not collide — and the first id is returned for the
callers that want a single value. The id is an ``int`` under Telegram, a
snowflake ``str`` under Discord and a root ``Message-ID`` under email;
callers treat it as opaque.

Never raises — a failure here just leaves the lazy create path to retry at
notify time, so a flaky pre-create never blocks a stage.

**Silent inside a SLURM array task**, for the same reason
``notify_stage_result`` is: ``slurm.py`` launches one registry stage call per
array task, and this runs unconditionally before ``runner.run``. On a run that
starts directly at an array stage, every task finds the sidecar missing and
every task creates a thread — the duplicate-thread outcome the once-per-
experiment contract exists to prevent, and suppressing the per-task *result*
notification did not touch it. The reporter job
(``summarise_array_job``) is a single process, and its ``notify_stage_result``
creates the thread lazily, so nothing is lost by not pre-creating here.

**Args:**

- `config`: The experiment config: its ``notifications`` section picks the backends, and its source directory is where each backend's thread sidecar and the creation lock live.

### `notify.probe_backends`

```python
def probe_backends(config: Mapping[str, Any]) -> dict[str, LiveProbe]
```

Ask each selected+enabled backend's real endpoint whether it works.

The half a mock cannot cover: unit tests patch ``urlopen`` and verify the payload
built, not what the other end accepts. Reached from
``friendchip notify test``; not a unit test and never to become one.
Each backend is probed independently, so one dead endpoint hides no other's verdict.

**Args:**

- `config`: The experiment config; its ``notifications`` section picks the backends, and each probe receives the whole config. This contacts the real services.

### `notify.notify_stage_result`

```python
def notify_stage_result(
    config: Mapping[str, Any],
    result: StageResult,
    *,
    plot_paths: list[Path] | None = None,
) -> None
```

Send a completed-stage notification to every selected+enabled backend. Never raises.

Existing PNGs in *plot_paths* are attached, de-duplicated by resolved path and
batched per backend. Each send is guarded separately, so one backend's failure
never suppresses another. Silent inside a SLURM array task: the per-stage summary
comes from the ``afterany`` reporter job (``slurm.summarise_array_job``),
and silent for a stage the config switched off (`is_disabled`).

**Args:**

- `config`: The experiment config: ``notifications`` picks the backends, and the rest names the experiment in the message and locates the thread sidecars.
- `result`: The finished stage's result, summarised into the message.
- `plot_paths`: Figures to attach; paths that do not exist are skipped and duplicates dropped. None attaches nothing.
