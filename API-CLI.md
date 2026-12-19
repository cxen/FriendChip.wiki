# API: CLI

*Generated from the source (v1.4.0, commit `v1.4.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.cli.completion`](#friendchipclicompletion)
- [`friendchip.cli.describe`](#friendchipclidescribe)
- [`friendchip.cli.import_tiffs`](#friendchipcliimport_tiffs)
- [`friendchip.cli.main`](#friendchipclimain)
- [`friendchip.cli.self_update`](#friendchipcliself_update)

## `friendchip.cli.completion`

`friendchip completion zsh|bash`: a shell completion script, read off the parser.

### `cli.completion.SHELLS`

```python
SHELLS: tuple[str, ...] = ('zsh', 'bash')
```

The shells a script is generated for.

### `cli.completion.command_tree`

```python
def command_tree(parser: argparse.ArgumentParser) -> list[_Command]
```

Every subcommand of the CLI, its flags and its positional words, in parser order.

**Args:**

- `parser`: The CLI's parser (`cli.main.build_parser`).

### `cli.completion.zsh_script`

```python
def zsh_script(commands: list[_Command], version: str) -> str
```

The zsh completion script for *commands*.

**Args:**

- `commands`: `command_tree` of the CLI's parser.
- `version`: The FriendChip version named in the script's header.

### `cli.completion.bash_script`

```python
def bash_script(commands: list[_Command], version: str) -> str
```

The bash completion script for *commands*.

**Args:**

- `commands`: `command_tree` of the CLI's parser.
- `version`: The FriendChip version named in the script's header.

### `cli.completion.completion_script`

```python
def completion_script(shell: str, parser: argparse.ArgumentParser) -> str
```

The completion script for *shell*, generated from *parser*.

**Args:**

- `shell`: One of `SHELLS`.
- `parser`: The CLI's parser (`cli.main.build_parser`).

## `friendchip.cli.describe`

`friendchip describe --json`: the tool's own description, derived.

### `cli.describe.DESCRIBE_JSON_SCHEMA`

```python
DESCRIBE_JSON_SCHEMA = 'friendchip.describe/1'
```

Bumped when a field is renamed, removed or changes meaning; adding one does not.

### `cli.describe.help_config_keys`

```python
def help_config_keys(html_path: Path = _INDEX_HTML) -> dict[str, list[str]]
```

``{help key: [config key, …]}`` from each button's ``data-config-key``.

A key on several buttons gets the union, in first-seen order; a button whose
control writes no config key declares ``data-config-key=""``.

**Args:**

- `html_path`: The webapp page to scan for ``data-param-help`` buttons; defaults to the packaged ``webapp/templates/index.html``.

### `cli.describe.parameter_help`

```python
def parameter_help(
    js_path: Path = _PARAM_HELP_JS,
    html_path: Path = _INDEX_HTML,
) -> list[dict[str, Any]]
```

Every ``PARAM_HELP`` entry as ``{key, icon, title, text, why, config_keys}``.

Tags are stripped from ``title`` and ``text``. ``why`` is the entry's
plain-text reason the setting exists, whitespace collapsed; ``""`` for an
entry without one.

**Args:**

- `js_path`: The ``PARAM_HELP`` source to parse; defaults to the packaged ``webapp/static/js/param-help.js``.
- `html_path`: The page whose buttons give the ``config_keys`` join (`help_config_keys`); defaults to the packaged ``index.html``.

### `cli.describe.config_keys`

```python
def config_keys() -> list[dict[str, Any]]
```

Every leaf of ``default_config`` as ``{key, default, type, help}``.

A leaf is a non-dict value or an EMPTY dict (a section whose keys the user
supplies, such as a per-position map). ``help`` names the parameter-help
entries whose control writes that key, or a section holding it.

### `cli.describe.stages`

```python
def stages() -> list[dict[str, Any]]
```

*No docstring.*

### `cli.describe.commands`

```python
def commands(parser: argparse.ArgumentParser) -> list[dict[str, Any]]
```

*No docstring.*

### `cli.describe.layout`

```python
def layout() -> dict[str, Any]
```

*No docstring.*

### `cli.describe.describe`

```python
def describe(parser: argparse.ArgumentParser) -> dict[str, Any]
```

*No docstring.*

## `friendchip.cli.import_tiffs`

``friendchip import-tiffs``: bring a folder of TIFFs into an experiment.

### `cli.import_tiffs.IMPORT_JSON_SCHEMA`

```python
IMPORT_JSON_SCHEMA = 'friendchip.import-tiffs/1'
```

Bumped when a field of ``--dry-run --json`` is renamed, removed or changes meaning.

### `cli.import_tiffs.ROWS_SHOWN`

```python
ROWS_SHOWN = 40
```

How many position x channel rows the text mapping prints; ``--json`` has them all.

### `cli.import_tiffs.import_tiffs`

```python
def import_tiffs(args: argparse.Namespace) -> int
```

Map a folder of TIFFs, then set the experiment up from it and export.

**Args:**

- `args`: The parsed ``import-tiffs`` arguments: ``config`` or ``source_dir`` (the experiment), ``folder`` and ``pattern`` (how the names are spelled), ``channel``, ``leave_out``, ``name``, ``pixel_size_um``, ``interval_min``, ``dry_run``, ``json`` and ``force``.

## `friendchip.cli.main`

### `cli.main.run_config_webapp`

```python
def run_config_webapp(*args: Any, **kwargs: Any) -> Any
```

Open the config webapp, importing the Flask server only when asked to.

A thin wrapper rather than a top-level ``from friendchip.webapp import …``:
`webapp.server` imports `runners._helpers` -> `imaging` -> numpy/cv2/skimage,
and on a cluster login node whose CPU predates conda-forge numpy's x86-64-v2
baseline `import numpy` RAISES. A module-level edge here put
that on the import path of every CLI command, including `status`,
`validate`, `generate-slurm` and `plan`, none of which need an array library —
so the read-only half of the CLI could not run on the machine a person would
naturally run it from.

It stays a module-level NAME on purpose: `friendchip.cli.main.run_config_webapp`
is what the CLI tests patch, and a function-level import would move the target
and break them without changing any behaviour worth changing.

**Args:**

- `*args`: Passed unchanged to `friendchip.webapp.run_config_webapp`; the CLI passes the config path first.
- `**kwargs`: Passed unchanged to it (the CLI passes ``source_dir``).

### `cli.main.configure`

```python
def configure(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.STATUS_NEVER_RUN_MESSAGE`

```python
STATUS_NEVER_RUN_MESSAGE = 'No stage has a report: nothing has run for this experiment yet.'
```

What `friendchip status` says, exiting 1, when no stage has any report.

### `cli.main.STATUS_JSON_SCHEMA`

```python
STATUS_JSON_SCHEMA = 'friendchip.status/2'
```

Bumped when a field of `friendchip status --json` is renamed, removed or changes meaning; adding a field does not bump it.

### `cli.main.montage_review_command`

```python
@_stdout_is_json(lambda args: bool(getattr(args, 'json', False)) and not getattr(args, 'record', False) and not getattr(args, 'sheet', False))
def montage_review_command(args: argparse.Namespace) -> int
```

List data_quality's montage strips, write the verdict sheet, or record it.

The record is what `friendchip status` asks about ([INV-26]): a
look is owed on every newly processed experiment, and a written rule alone
was skipped before.

**Args:**

- `args`: The parsed ``montage-review`` arguments: ``config`` (the experiment's ``friendchip_config.json``), ``record`` with ``reviewer`` (``None`` = the login name) and ``from_sheet`` (the filled sheet to record), ``sheet`` with ``overwrite`` (write the blank verdict sheet), and ``json`` (print the strip list as JSON). ``record`` wins over ``sheet``; neither lists the strips.

### `cli.main.status`

```python
@_stdout_is_json(lambda args: bool(getattr(args, 'json', False)))
def status(args: argparse.Namespace) -> int
```

Print what each stage's report says happened, and flag what looks wrong.

Reads ``.friendchip/reports/`` (and a few advisory files beside the data, such
as tracking split folders an older tracking spelt without a ``+``) — [INV-21]
keeps that one-way, so nothing here decides work. It exists because the
reports already answer "did this finish?" and until now nothing asked them: a stage killed by the OOM killer
writes no log line and leaves ``return_code: null``, which sat unnoticed for
an hour on 2026-08-06 while four later stages ran on its missing output.

In human mode it ends with one line when a newer FriendChip release is
cached for this user; it reads that cache and asks nothing.

**Args:**

- `args`: The parsed ``status`` arguments: ``config`` (the experiment's ``friendchip_config.json``, whose location is checked against its ``source_directory``), ``all`` (also list stages with no report) and ``json`` (print the ``friendchip.status/2`` document instead of the table, with the same exit code).

### `cli.main.completion_command`

```python
@_stdout_is_json(lambda args: True)
def completion_command(args: argparse.Namespace) -> int
```

Print the completion script for ``args.shell``, generated from this parser.

**Args:**

- `args`: The parsed ``completion`` arguments; ``shell`` is ``zsh`` or ``bash``.

### `cli.main.describe_command`

```python
@_stdout_is_json(lambda args: True)
def describe_command(args: argparse.Namespace) -> int
```

The tool's own description, derived from its registries.

JSON only for now: its readers are agents, and a prose rendering would be a
second thing to keep in step with the first. Without ``--json`` it still
prints JSON rather than guess at a human layout.

**Args:**

- `args`: The parsed ``describe`` arguments; none is read, since the output is JSON whether or not ``--json`` was given.

### `cli.main.validate`

```python
def validate(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.migrate`

```python
def migrate(args: argparse.Namespace) -> int
```

Fill in config keys added since the experiment was set up + refresh the
pipeline script. Idempotent; safe to re-run.

**Args:**

- `args`: The parsed ``migrate`` arguments; only ``config`` is read (the experiment's ``friendchip_config.json``, refused unless it sits at its own ``source_directory``). The previous file is kept as ``.json.old`` when a key or value changes (a key-order-only re-save keeps none).

### `cli.main.RE_ANALYSE_HINT`

```python
RE_ANALYSE_HINT = 'friendchip reanalyse --config <config>'
```

### `cli.main.print_plan`

```python
@_stdout_is_json(lambda args: True)
def print_plan(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_stage_command`

```python
@_stdout_is_json(lambda args: bool(getattr(args, 'print_plan', False) or getattr(args, 'dry_run', False)))
def run_stage_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_movies_command`

```python
def run_movies_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_single_track_movie_command`

```python
def run_single_track_movie_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.generate_slurm_command`

```python
def generate_slurm_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.GROWTH_ANALYSIS_STAGES`

```python
GROWTH_ANALYSIS_STAGES = tuple(stage for _env, stage in GROWTH_ANALYSIS_STAGE_ORDER)
```

### `cli.main.run_reanalyse_command`

```python
def run_reanalyse_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_cleanup_command`

```python
def run_cleanup_command(*, apply: bool = False, config_path: str | None = None) -> int
```

Reap the temp directories a SIGKILLed run left behind.

Directories only, and that is the design: the ``native`` backend's workers watch
for their driver disappearing and retire themselves within seconds, so a killed
run strands no fleet the way Ray's detached raylet did — and nothing can tell a
spawned ``multiprocessing`` child of ours from a co-tenant's on a shared box.
The legacy Ray sweep was removed in 2026-08 once every machine
that could still hold such debris had been checked clear.

With ``--config`` it also sweeps that experiment for mask, TIFF and denoised
directories belonging to a channel the sheet declares holds no strain — a monoculture position should not
have the missing channel's directory at all, and 44 positions carried 27,656 such
files from before segmentation refused to write them. Those positions are
complete, so no batch will re-segment them; this is the door that clears them.
It also takes the per-split tracking folders a re-track over the whole movie left
beside the new tree, once that tree's lineage is built: about 11 GB on
one experiment, and nothing reads them. And the stale split cuts
(``lineage/splits/<split>/``) of splits ``growth_analysis.selected_splits``
leaves out, which every stage refuses and none cuts again.

Dry-run by default; ``--apply`` deletes.

Returns 1 when ``--apply`` left something behind: removal is confirmed against
disk, and a directory still there means the caller did not get the space back. A dry run always returns 0.

**Args:**

- `apply`: Delete what is found (``--apply``); ``False`` lists it only.
- `config_path`: Path to one experiment's ``friendchip_config.json`` (``--config``); ``None`` sweeps the temp frame directories only. With one, that experiment's no-strain channel directories, macOS junk, orphaned writer temps, a killed run's staging directories, the superseded per-split tracking folders and the stale cuts of splits growth_analysis leaves out are swept too; the temps are listed but never removed while a live run holds the config, and the tracking folders and the cuts are held back the same way.

### `cli.main.run_verify_command`

```python
def run_verify_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.EXPERIMENT_CONFIG_LEVELS_UP`

```python
EXPERIMENT_CONFIG_LEVELS_UP = 3
```

How many directories up from a table `growth-model --growth-data` looks for the experiment's `friendchip_config.json`.

### `cli.main.run_growth_model_command`

```python
def run_growth_model_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_growth_significance_multi_command`

```python
def run_growth_significance_multi_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_aggregate_command`

```python
def run_aggregate_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_growth_database_command`

```python
def run_growth_database_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_explore_command`

```python
def run_explore_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.run_notify_command`

```python
def run_notify_command(args: argparse.Namespace) -> int
```

*No docstring.*

### `cli.main.STAGE_SUMMARIES`

```python
STAGE_SUMMARIES: dict[str, str] = ...
```

One line per stage for the top-level help, in plain words.

### `cli.main.OTHER_COMMAND_GROUPS`

```python
OTHER_COMMAND_GROUPS: tuple[tuple[str, tuple[tuple[str, str], ...]], ...] = ...
```

The top-level help's other groups: (heading, ((command, summary), ...)). With the stage groups `_command_groups` adds, every command `build_parser` registers is listed exactly once; an alias (``segment``, ``track``) is not (``TopLevelHelpListsEveryCommandTests``).

### `cli.main.build_parser`

```python
def build_parser() -> argparse.ArgumentParser
```

*No docstring.*

### `cli.main.main`

```python
def main(argv: list[str] | None = None) -> int
```

*No docstring.*

## `friendchip.cli.self_update`

``friendchip self-update``: move this install to its latest release.

### `cli.self_update.DEVELOPMENT_BRANCH`

```python
DEVELOPMENT_BRANCH = 'main'
```

The branch a detached release checkout is told to switch back to when it was not on a branch: the installer's clone has it.

### `cli.self_update.RELEASE_TAG`

```python
RELEASE_TAG = re.compile('^v\\d+(?:\\.\\d+)*$')
```

A release tag: ``v`` and a version.

### `cli.self_update.LOCK_CHECK_ENV`

```python
LOCK_CHECK_ENV = 'bioio'
```

The environment that runs ``check-lock``.

### `cli.self_update.LOCK_STEP`

```python
LOCK_STEP = 'check the lock'
```

The name of the last step, the lock check, whose failure is the release's.

### `cli.self_update.LAUNCHER`

```python
LAUNCHER = Path('~/.local/bin/friendchip')
```

The command the installer writes; ``_installed_at=`` in it names its checkout.

### `cli.self_update.SelfUpdateRefused`

```python
class SelfUpdateRefused(Exception)
```

The checkout cannot be moved as it is; the message says why and what to do.

### `cli.self_update.Plan`

```python
@dataclass
class Plan
    # constructor: __init__(
    root: Path,
    current: str,
    latest: str,
    tag: str,
    back_to: str,
    old_rev: str = 'HEAD',
    envs: list[str] = list(),
    git_move: list[str] = list(),
) -> None
```

Fields:

```python
root: Path
current: str
latest: str
tag: str
back_to: str
old_rev: str = 'HEAD'
envs: list[str] = field(default_factory=list)
git_move: list[str] = field(default_factory=list)
```

What :func:`self_update` will do to one checkout.

#### `cli.self_update.Plan.up_to_date`

```python
@property
up_to_date: bool
```

*No docstring.*

### `cli.self_update.ToolUpdate`

```python
@dataclass(frozen=True)
class ToolUpdate
    # constructor: __init__(name: str, question: str, cmd: list[str]) -> None
```

Fields:

```python
name: str
question: str
cmd: list[str]
```

One recommended update to a tool FriendChip runs on: asked, then run.

#### `cli.self_update.ToolUpdate.shown`

```python
@property
shown: str
```

The command as a person would type it (the program by its name).

### `cli.self_update.tool_updates`

```python
def tool_updates(pixi: str) -> list[ToolUpdate]
```

The tool updates to offer: pixi always; uv and marimo only when the installer
recorded installing them and they are still here.

**Args:**

- `pixi`: The pixi executable that runs this install.

### `cli.self_update.choose_tool_updates`

```python
def choose_tool_updates(updates: list[ToolUpdate]) -> list[ToolUpdate]
```

Ask each question, all before any runs; Enter, ``y`` or ``yes`` (any case) is
yes. With no terminal nothing is asked and nothing is chosen.

**Args:**

- `updates`: What :func:`tool_updates` offers.

### `cli.self_update.latest_release`

```python
def latest_release(tags: Iterable[str]) -> str | None
```

The latest release among ``tags``: the highest one :data:`RELEASE_TAG`
spells (``v`` and a version; a pre-release never is one), by version; None
when there is none.

The installer, which runs before any Python environment exists, applies the
same rule in shell (its ``latest_release_tag``), and the maintainers' test
suite holds the two to one answer.

**Args:**

- `tags`: Tag names, in any order.

### `cli.self_update.live_processes`

```python
def live_processes(root: Path) -> list[tuple[int, str]]
```

(pid, command) of every other FriendChip process running from ``root``.

A process counts when one of its arguments is this checkout's ``friendchip``
command or it is a Python of this checkout's environments running ``-m
friendchip``: their workers import from disk. This process and its ancestors
(the ``pixi run`` that launched it) never count. Linux only; elsewhere none is
found.

**Args:**

- `root`: The checkout.

### `cli.self_update.local_envs`

```python
def local_envs(root: Path) -> list[str]
```

The manifest's environments this checkout has installed, in manifest order.

**Args:**

- `root`: The checkout.

### `cli.self_update.plan_update`

```python
def plan_update(root: Path) -> Plan
```

Check that ``root`` can be moved, fetch, and say how and to what.

Raises :class:`SelfUpdateRefused` with the reason when it cannot. Fetching is
the only change it makes.

**Args:**

- `root`: The checkout.

### `cli.self_update.launcher_for`

```python
def launcher_for(root: Path) -> Path | None
```

The installed ``friendchip`` launcher when it names the checkout at ``root``,
else ``None`` (no launcher, an unreadable one, or one for another install). A
shared install's is the one beside its checkout.

**Args:**

- `root`: The checkout.

### `cli.self_update.launcher_command`

```python
def launcher_command(root: Path) -> list[str]
```

The command that rewrites this install's launcher with its own installer.

**Args:**

- `root`: The checkout.

### `cli.self_update.release_highlights`

```python
def release_highlights(changelog: str, version: str) -> list[str]
```

The ``### Highlights`` bullets of ``version``'s CHANGELOG section, as text.

**Args:**

- `changelog`: The CHANGELOG's text.
- `version`: The release, e.g. ``1.1.0``.

### `cli.self_update.self_update`

```python
def self_update(root: Path, *, dry_run: bool) -> int
```

Move the checkout at ``root`` to its latest release and rebuild its
environments; 0 when done or already up to date, 1 when refused or a step fails.

**Args:**

- `root`: The checkout (:func:`friendchip.io.install.checkout_root` from the CLI).
- `dry_run`: Fetch and say what would be done; change nothing else.

### `cli.self_update.self_update_command`

```python
def self_update_command(args: argparse.Namespace) -> int
```

``friendchip self-update [--dry-run]`` on the install this command runs from.

**Args:**

- `args`: The parsed arguments: ``dry_run``.
