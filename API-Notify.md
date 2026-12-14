# API: Notify

*Generated from the source (v1.1.1, commit `v1.1.1`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.notify`](#friendchipnotify)
- [`friendchip.notify.outbox`](#friendchipnotifyoutbox)

## `friendchip.notify`

Pipeline notifications — one door, one contract, several backends.

### `notify.BACKENDS`

```python
BACKENDS = ('telegram', 'discord', 'email', 'none')
```

The selectable backends. ``none`` is a real choice, not an absence: it turns notifications off without clearing anyone's credentials.

### `notify.DEFAULT_BACKEND`

```python
DEFAULT_BACKEND = 'telegram'
```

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

## `friendchip.notify.outbox`

The on-disk notification outbox: movies a stage queued, waiting for the sender.

### `notify.outbox.OUTBOX_DIRNAME`

```python
OUTBOX_DIRNAME = 'notify_outbox'
```

### `notify.outbox.RECORD_SCHEMA`

```python
RECORD_SCHEMA = 'friendchip.notify_outbox/1'
```

### `notify.outbox.PENDING`

```python
PENDING = 'pending'
```

Item statuses. ``pending`` is the only one the sender acts on; every other is final, and is what ``--list`` and the album caption report.

### `notify.outbox.SENT`

```python
SENT = 'sent'
```

### `notify.outbox.REPLY`

```python
REPLY = 'reply'
```

### `notify.outbox.PATH_ONLY`

```python
PATH_ONLY = 'path'
```

### `notify.outbox.MISSING`

```python
MISSING = 'missing'
```

### `notify.outbox.REFUSED`

```python
REFUSED = 'refused'
```

### `notify.outbox.KINDS`

```python
KINDS = ('raw', 'growth', 'interface')
```

The kinds of movie one record can hold. ``raw`` is the movies side tool's ``Movies/PosNN_<range>.mp4``, the only kind queued automatically; the other two are queued on demand (``notify send --position``).

### `notify.outbox.outbox_dir`

```python
def outbox_dir(config: Mapping[str, Any]) -> Path | None
```

``<experiment>/.friendchip/notify_outbox``, or None without a source directory.

**Args:**

- `config`: The experiment config; its source directory locates the outbox.

### `notify.outbox.outbox_dir_at`

```python
def outbox_dir_at(experiment: Path) -> Path
```

The outbox directory of the experiment directory ``experiment``.

**Args:**

- `experiment`: An experiment directory (a source, origin or working one).

### `notify.outbox.item_label`

```python
def item_label(path: Path) -> str
```

``Pos03`` for ``Pos03_1-841.mp4``; the file stem when no position leads it.

**Args:**

- `path`: A movie file.

### `notify.outbox.OutboxRecord`

```python
@dataclass(frozen=True)
class OutboxRecord
    # constructor: __init__(
    key: str,
    kind: str,
    stage: str,
    title: str,
    text_html: str,
    items: list[dict[str, str]],
    created_at: str,
    path: Path,
) -> None
```

Fields:

```python
key: str
kind: str
stage: str
title: str
text_html: str
items: list[dict[str, str]]
created_at: str
path: Path
```

One queued album: what the stage asked to send. Immutable once written.

#### `notify.outbox.OutboxRecord.state_path`

```python
@property
state_path: Path
```

*No docstring.*

#### `notify.outbox.OutboxRecord.work_dir`

```python
@property
work_dir: Path
```

Where the sender keeps stills and shrunk copies; removed when done.

### `notify.outbox.OutboxState`

```python
@dataclass
class OutboxState
    # constructor: __init__(
    chat_id: str = '',
    thread_id: int | None = None,
    text_sent: bool = False,
    parts: list[list[int]] = list(),
    items: list[dict[str, str]] = list(),
    done: bool = False,
) -> None
```

Fields:

```python
chat_id: str = ''
thread_id: int | None = None
text_sent: bool = False
parts: list[list[int]] = field(default_factory=list)  # One list of message ids per album part, in item order; empty until sent.
items: list[dict[str, str]] = field(default_factory=list)  # One ``{"status", "detail"}`` per item, in record order.
done: bool = False
```

The sender's progress on one record. Saved after every confirmed call.

#### `notify.outbox.OutboxState.to_json`

```python
def to_json() -> dict[str, Any]
```

*No docstring.*

#### `notify.outbox.OutboxState.fresh`

```python
@classmethod
def fresh(n_items: int) -> OutboxState
```

*No docstring.*

#### `notify.outbox.OutboxState.pending_indices`

```python
def pending_indices() -> list[int]
```

*No docstring.*

### `notify.outbox.enqueue`

```python
def enqueue(
    config: Mapping[str, Any],
    *,
    stage: str,
    title: str,
    text_html: str,
    movies: Sequence[Path],
    kind: str = 'raw',
) -> OutboxRecord | None
```

Write one album record into the experiment's outbox; return it, or None.

No network, no subprocess: this runs inside ``notify_stage_result`` at the
end of a stage and must return in milliseconds. None when there is nothing to
queue or no experiment directory to queue it in.

**The same movies are never queued twice.** A record of the same kind over
the same files that still has something pending wins: if it has posted
nothing yet it is replaced by this one (a re-render before any send, a
retried batch stage), and if its album is already part-way up it is returned
as it is and nothing new is written (a re-run ``--position`` after a failed
pass). A record whose album is done does not block a new one.

**Args:**

- `config`: The experiment config; locates the outbox.
- `stage`: The stage that queued it: stored in the record and, sanitised, part of its key. The album caption does not show it.
- `title`: The album's first caption line, e.g. the experiment's name.
- `text_html`: The stage's message, already rendered as Telegram HTML; the sender posts it as its own message before the album.
- `movies`: The movie files, in album order. Missing files are dropped.
- `kind`: One of ``KINDS``.

### `notify.outbox.load_record`

```python
def load_record(path: Path) -> OutboxRecord | None
```

Read one record; None (logged) when it is unreadable or not a record.

**Args:**

- `path`: A ``<key>.json`` file in an outbox.

### `notify.outbox.load_state`

```python
def load_state(record: OutboxRecord) -> OutboxState
```

The record's state, or a fresh one (every item pending) when none is saved.

A state whose item count does not match the record is read as fresh.

**Args:**

- `record`: The queued album.

### `notify.outbox.save_state`

```python
def save_state(record: OutboxRecord, state: OutboxState) -> None
```

Write the sender's progress beside its record, atomically.

**Args:**

- `record`: The queued album.
- `state`: Its progress, saved after every call Telegram confirms.

### `notify.outbox.records`

```python
def records(config: Mapping[str, Any]) -> list[OutboxRecord]
```

Every record in the experiment's outbox, oldest first (the key is a timestamp).

**Args:**

- `config`: The experiment config; locates the outbox.

### `notify.outbox.REROOTED_FROM`

```python
REROOTED_FROM = 'rerooted_from'
```

The record key ``reroot_records`` adds: the experiment directory the record was queued in before its paths were re-pointed.

### `notify.outbox.RerootReport`

```python
@dataclass
class RerootReport
    # constructor: __init__(
    rerooted: int = 0,
    left: list[str] = list(),
    failed: list[str] = list(),
) -> None
```

Fields:

```python
rerooted: int = 0  # Item paths rewritten from the old root to the new one, over every record.
left: list[str] = field(default_factory=list)  # Pending items still naming a file under the old root, as stored.
failed: list[str] = field(default_factory=list)  # Records that could not be read or written; each one is left as it was.
```

What ``reroot_records`` changed in one outbox, and what it left alone.

### `notify.outbox.reroot_records`

```python
def reroot_records(
    outbox: Path,
    old_root: Path,
    new_root: Path,
    trees: Sequence[str],
) -> RerootReport
```

Point an outbox's queued movies at the copies under ``new_root``.

A record names each movie by its full path at queue time. When an experiment
worked on in a local copy is returned to where it came from, the outbox
moves with it, but its paths still name the local copy. An item is
rewritten only when its file lies under ``old_root`` inside one of ``trees``
(what was just copied) AND the same relative path is a file under
``new_root``; anything else keeps its path, and a pending one is reported in
``left``. A rewritten record also gains ``rerooted_from`` (``old_root``), so
``drop_superseded_records`` can still tell where it was queued;
every other key stays as written and the schema is unchanged. A record
nothing changes in is not rewritten, which makes a second call a no-op.
Records whose album is done are skipped. Never raises for a record: one that
cannot be read or written is named in ``failed`` and kept as it was.

**Args:**

- `outbox`: The outbox directory to rewrite (``outbox_dir_at`` of ``new_root``).
- `old_root`: The experiment directory the records were queued in.
- `new_root`: The experiment directory now holding the outbox and the movies.
- `trees`: The ``old_root``-relative trees just copied to ``new_root`` (``Movies``, ``Growth_rates_analysis``, ...); a file outside them is never re-rooted, even when ``new_root`` holds an older file there.

### `notify.outbox.record_signatures`

```python
def record_signatures(
    outbox: Path,
    root: Path,
) -> dict[str, tuple[str, tuple[str, ...]]]
```

Each record's key mapped to its kind and its ``root``-relative movie paths.

What ``drop_superseded_records`` compares a record against: ``enqueue``
replaces a record only by one of the same kind over the same files. Read-only;
an unreadable record is left out.

**Args:**

- `outbox`: An outbox directory (``outbox_dir_at`` of ``root``).
- `root`: The experiment directory the records were queued in.

### `notify.outbox.DropReport`

```python
@dataclass
class DropReport
    # constructor: __init__(dropped: list[str] = list(), failed: list[str] = list()) -> None
```

Fields:

```python
dropped: list[str] = field(default_factory=list)  # Record file names removed, each replaced in the outbox it was queued in.
failed: list[str] = field(default_factory=list)  # Records that matched but could not be removed; each one is left as it was.
```

What ``drop_superseded_records`` removed from one outbox.

### `notify.outbox.drop_superseded_records`

```python
def drop_superseded_records(
    outbox: Path,
    queued_in: Path,
    new_root: Path,
    signatures: Mapping[str, tuple[str, tuple[str, ...]]],
) -> DropReport
```

Remove copies of records the outbox they came from has since replaced.

A copy of an outbox (an experiment worked on in a local copy, copied home
more than once) never loses a file at the destination. When a record copied
home is later replaced where it was queued (``enqueue`` replaces an unsent
record over the same movies), the copy stays beside its replacement and both
would be sent. A record here is removed, with its state and work
directory, only when ALL of these hold:

* its key is not in ``signatures`` (the outbox it came from no longer has it);
* it was queued in ``queued_in``: an item names a file under it, or
  ``reroot_records`` stamped it as re-pointed from there, so a record queued
  at ``new_root`` itself is never touched;
* the sender has not touched it (no state, or a state with nothing sent);
* a record in ``signatures`` has the same kind and the same movies, relative
  to their experiment directory: its replacement. A record only absent,
  with no replacement, is kept.

Never raises for a record: one that cannot be removed is named in ``failed``.

**Args:**

- `outbox`: The outbox to prune (``outbox_dir_at`` of ``new_root``).
- `queued_in`: The experiment directory the copied records were queued in.
- `new_root`: The experiment directory holding ``outbox``.
- `signatures`: ``record_signatures`` of ``queued_in``'s outbox, read before the copy (a move empties it).

### `notify.outbox.duplicate_pending_records`

```python
def duplicate_pending_records(
    outbox: Path,
    roots: Sequence[Path],
) -> list[list[OutboxRecord]]
```

Groups of pending records that would post the same album, oldest first.

``enqueue`` never queues the same movies twice in one outbox, but a copy of
an outbox can: a record queued at an experiment's origin and one queued in
its local working copy over the same movies are both pending there after the
copy is carried home. Two records match when they have the same
kind and the same movies, each path taken relative to the first of ``roots``
holding it, so a movie still named by its working-directory path matches
the same file at the origin. A record with nothing pending is never in a
group. Read-only: ``dedupe_pending_records`` is what keeps one. Never raises
for a record; an unreadable one is left out.

**Args:**

- `outbox`: The outbox to look in (``outbox_dir_at`` of the first root).
- `roots`: The experiment directories the records may name movies under, e.g. the origin and the working directory.

### `notify.outbox.holds_records`

```python
def holds_records(outbox: Path) -> bool
```

True when the outbox directory holds at least one record file, readable or not.

**Args:**

- `outbox`: An outbox directory; an absent one holds nothing.

### `notify.outbox.DedupeReport`

```python
@dataclass
class DedupeReport
    # constructor: __init__(
    kept: list[tuple[str, list[str]]] = list(),
    held: list[list[OutboxRecord]] = list(),
    failed: list[str] = list(),
    sender_busy: bool = False,
) -> None
```

Fields:

```python
kept: list[tuple[str, list[str]]] = field(default_factory=list)  # One ``(kept record file name, removed record file names)`` per group.
held: list[list[OutboxRecord]] = field(default_factory=list)  # Groups that still hold more than one pending record: several were part-way sent, one could not be removed, or nothing was tried.
failed: list[str] = field(default_factory=list)  # Records that could not be removed; each one is left as it was.
sender_busy: bool = False  # True when the outbox's sender lock could not be taken, so nothing was tried.
```

What ``dedupe_pending_records`` kept and removed in one outbox.

### `notify.outbox.dedupe_pending_records`

```python
def dedupe_pending_records(outbox: Path, roots: Sequence[Path]) -> DedupeReport
```

Keep one pending record per album where a copied outbox holds several.

The groups are ``duplicate_pending_records``'s: same kind, same movies. In
each group the record with send progress is kept (its album is part-way up,
and only its state can finish it without posting again); when none has any,
the newest is kept, by key, which is a timestamp. Every other record without
send progress is removed, with its state and work directory. A record with
send progress is never removed, so a group in which several have some keeps
all of those and is returned in ``held`` (user decision 2026-11-22).

Removal happens under the outbox's sender lock: a sender that is live there
may be about to post a record this would remove, so when the lock cannot be
taken nothing is removed and every group is returned in ``held``.

The caller must know that no outbox still holds the removed records to carry
them back: a copy never deletes at its destination, so a record removed here
and copied in again would be posted once the kept one is done. Never raises
for a record: one that cannot be removed is named in ``failed``.

**Args:**

- `outbox`: The outbox to prune (``outbox_dir_at`` of the first root).
- `roots`: The experiment directories the records may name movies under, e.g. the origin and the working directory.

### `notify.outbox.PendingAlbum`

```python
@dataclass(frozen=True)
class PendingAlbum
    # constructor: __init__(record: OutboxRecord, pending_labels: list[str]) -> None
```

Fields:

```python
record: OutboxRecord
pending_labels: list[str]
```

A record with items still to send, for ``--list``, ``status`` and ``batch``.

### `notify.outbox.pending`

```python
def pending(config: Mapping[str, Any]) -> list[PendingAlbum]
```

The records that still hold a pending item, oldest first. Never raises.

**Args:**

- `config`: The experiment config; locates the outbox.

### `notify.outbox.pending_count`

```python
def pending_count(config: Mapping[str, Any]) -> int
```

How many movies are queued and not yet sent, over every record.

**Args:**

- `config`: The experiment config; locates the outbox.

### `notify.outbox.SENDER_LOCK_STALE_S`

```python
SENDER_LOCK_STALE_S = 900.0
```

A sender touches its lock after every item, so a lock this old was left by a killed sender. Long, because one 48 MB upload on a slow link takes minutes, and two senders on one album post it twice.

### `notify.outbox.sender_lock`

```python
@contextlib.contextmanager
def sender_lock(config: Mapping[str, Any]) -> Generator[Path | None]
```

Hold the experiment's sender lock, or yield None when another sender has it.

One sender per experiment: ``batch``'s post-experiment send and a ``--watch``
tab would otherwise both post the same album. ``O_CREAT | O_EXCL`` for the
reason ``_experiment_creation_lock`` gives (the experiment is often on CIFS).
The holder calls ``touch_lock`` per item; a lock untouched for
``SENDER_LOCK_STALE_S`` is taken over.

**Args:**

- `config`: The experiment config; the lock lives in its outbox.

### `notify.outbox.touch_lock`

```python
def touch_lock(lock: Path | None) -> None
```

Mark a held sender lock as alive, so no other sender takes it over.

**Args:**

- `lock`: What ``sender_lock`` yielded; None does nothing.

### `notify.outbox.find_movies`

```python
def find_movies(config: Mapping[str, Any], position: str, kind: str) -> list[Path]
```

One position's movies of one kind, for ``notify send --position``.

``raw``: ``Movies/PosNN_*.mp4`` (the movies side tool). ``growth``:
``Growth_rates_analysis/whole_chamber/movies/[<split>/]PosNN_*.mp4``.
``interface``: ``Growth_rates_analysis/interface*_<R>um/movies/[<split>/]PosNN_*.mp4``.
A killed render's ``*.tmp.mp4`` is never offered.

**Args:**

- `config`: The experiment config; locates the experiment directory.
- `position`: ``PosNN`` (case-insensitive).
- `kind`: One of ``KINDS``.
