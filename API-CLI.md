# API: CLI

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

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

`friendchip describe --json`: the tool's own description.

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

One entry per registered stage: its title, environment, config section, what it
reads, where it writes, and its place in the pipeline and in `reanalyse`.

### `cli.describe.commands`

```python
def commands(parser: argparse.ArgumentParser) -> list[dict[str, Any]]
```

Every command of ``parser`` as ``{name, help, arguments}``.

A command with commands of its own (``study``, ``notify``) also has
``subcommands``, a list of the same shape.

**Args:**

- `parser`: The command-line parser to walk; one without subcommands gives ``[]``.

### `cli.describe.layout`

```python
def layout() -> dict[str, Any]
```

Where an experiment's files lie: the config, the analysis folders and tables, the
names of the scopes at the default distances, and the rules for reading them.

### `cli.describe.describe`

```python
def describe(parser: argparse.ArgumentParser) -> dict[str, Any]
```

Everything `friendchip describe --json` prints: the stages, the commands and their
flags, the config keys, the help of the settings and the output layout.

**Args:**

- `parser`: The command-line parser, read for the commands and their flags.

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

### `cli.import_tiffs.ImportRefused`

```python
class ImportRefused(Exception)
    # constructor: __init__(
    message: str,
    *,
    files: int = 0,
    examples: Sequence[str] = (),
    patterns: Sequence[str] = (),
) -> None
```

Why an import stopped, in the command's words.

``files``, ``examples`` and ``patterns`` are filled when no pattern was given:
how many TIFFs the folder holds, some of their names, and the patterns that fit
every one of them.

### `cli.import_tiffs.PlannedImport`

```python
@dataclass(frozen=True)
class PlannedImport
    # constructor: __init__(
    plan: TiffSetPlan,
    mapping: dict[str, Any],
    target: Path,
    home: Path,
    earlier: Mapping[str, Any],
    channels: Mapping[str, str],
    renamed: bool,
) -> None
```

Fields:

```python
plan: TiffSetPlan
mapping: dict[str, Any]  # The mapping as ``--json`` prints it; its ``problems`` say why nothing may be written.
target: Path  # The ``.tiffset`` file the import writes, and the folder it is written in.
home: Path
earlier: Mapping[str, Any]  # What that file held before this import; empty on a first one.
channels: Mapping[str, str]  # The channel names given with this import, and whether they change the config's.
renamed: bool
```

An import mapped and checked, nothing written (`plan_import`).

### `cli.import_tiffs.plan_import`

```python
def plan_import(
    experiment: Path,
    config: Mapping[str, Any],
    folder: Path,
    *,
    pattern: str | None = None,
    channels: Mapping[str, str] | Sequence[str] = (),
    leave_out: Sequence[str] = (),
    name: str | None = None,
    pixel_size_um: float | None = None,
    interval_min: float | None = None,
) -> PlannedImport
```

Map a folder of TIFFs onto an experiment and check it. Nothing is written.

The command and the webapp's form both plan here. Raises `ImportRefused` when
there is no mapping to show; a mapping that may not be written carries the
reasons in ``mapping["problems"]``.

**Args:**

- `experiment`: The experiment's folder.
- `config`: The experiment's config; not changed.
- `folder`: The folder holding the TIFFs.
- `pattern`: How the names are spelled; ``None`` takes the last import's.
- `channels`: What the channels in the names are, ``{"w1": "Phase"}``, or the command's ``w1=Phase`` flags.
- `leave_out`: Positions and channels not to import; commas separate several.
- `name`: What the exported files are called after; ``None`` keeps the last import's name, else the folder's.
- `pixel_size_um`: Micrometres per pixel, a number above 0; ``None`` takes the last import's, else the files'.
- `interval_min`: Minutes between two frames, a number above 0; ``None`` as for the pixel size.

### `cli.import_tiffs.write_tiff_set`

```python
def write_tiff_set(ready: PlannedImport) -> None
```

Write the import's ``.tiffset``.

**Args:**

- `ready`: A planned import whose mapping has no problem.

### `cli.import_tiffs.import_config_patch`

```python
def import_config_patch(
    ready: PlannedImport,
    config: Mapping[str, Any],
) -> dict[str, Any]
```

What an import changes in the config, read back from the ``.tiffset`` it wrote.

The same images under the same names keep the ranges and channels set since.
Raises `ImportRefused` when the file cannot be read back.

**Args:**

- `ready`: The planned import, after `write_tiff_set`.
- `config`: The experiment's config; not changed.

### `cli.import_tiffs.import_tiffs`

```python
def import_tiffs(args: argparse.Namespace) -> int
```

Map a folder of TIFFs, then set the experiment up from it and export.

**Args:**

- `args`: The parsed ``import-tiffs`` arguments: the experiment, ``folder`` and ``pattern`` (how the names are spelled), the mapping options, ``dry_run``, ``json`` and ``force``.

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

`friendchip configure`: write the experiment's config and open the webapp on it.

With ``--template`` or ``--init-only`` the config is first made from a template or
the defaults; ``--init-only`` stops there.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the webapp closed or the config was written, 1 when it was refused.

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

- `args`: The parsed ``montage-review`` arguments. ``record`` (with ``reviewer`` and ``from_sheet``) wins over ``sheet``; neither lists the strips, with ``json`` as JSON.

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

- `args`: The parsed ``status`` arguments: ``config``, ``all`` (also list stages with no report) and ``json`` (print the ``friendchip.status/2`` document, with the same exit code).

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

`friendchip validate`: name what stops a stage from running, without running it.

It also reports how far the config is behind the installed version and what the
sample sheet leaves unclear.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when nothing stops the stages asked about, non-zero otherwise.

### `cli.main.migrate`

```python
def migrate(args: argparse.Namespace) -> int
```

Fill in config keys added since the experiment was set up + refresh the
pipeline script. Idempotent; safe to re-run.

**Args:**

- `args`: The parsed ``migrate`` arguments; only ``config`` is read, at its own ``source_directory``. The old file is kept as ``.json.old`` when a value changes.

### `cli.main.RE_ANALYSE_HINT`

```python
RE_ANALYSE_HINT = 'friendchip reanalyse --config <config>'
```

### `cli.main.print_plan`

```python
@_stdout_is_json(lambda args: True)
def print_plan(args: argparse.Namespace) -> int
```

`friendchip plan`: print, as JSON, what each stage would check and run, and what a
re-run would skip.

The summary for a person goes to stderr. Nothing is run or written.

**Args:**

- `args`: The parsed command line.

### `cli.main.run_stage_command`

```python
@_stdout_is_json(lambda args: bool(getattr(args, 'print_plan', False) or getattr(args, 'dry_run', False)))
def run_stage_command(args: argparse.Namespace) -> int
```

Run one pipeline stage, the command behind `friendchip <stage>`.

With ``--interactive`` a missing config is created first.

**Args:**

- `args`: The parsed command line.

**Returns:** The stage's return code; 1 when the command was refused before it ran.

### `cli.main.run_movies_command`

```python
def run_movies_command(args: argparse.Namespace) -> int
```

`friendchip movies`: render the timelapse movies the config's ``movies`` section
describes.

**Args:**

- `args`: The parsed command line.

**Returns:** The renderer's return code; 1 when there is no config.

### `cli.main.run_single_track_movie_command`

```python
def run_single_track_movie_command(args: argparse.Namespace) -> int
```

`friendchip single-track-movie`: draw one cell's track as a two-panel movie, or
three tracks as images with ``--multi-track``.

**Args:**

- `args`: The parsed command line.

**Returns:** The renderer's return code; 1 when there is no config.

### `cli.main.generate_slurm_command`

```python
def generate_slurm_command(args: argparse.Namespace) -> int
```

`friendchip generate-slurm`: write the cluster scripts beside the experiment's
config.

A flag wins over the config's ``slurm`` section. The cluster path is worked out
from the two share roots when it is not given.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the scripts were written, 1 with the reason otherwise.

### `cli.main.GROWTH_ANALYSIS_STAGES`

```python
GROWTH_ANALYSIS_STAGES = tuple(stage for _env, stage in GROWTH_ANALYSIS_STAGE_ORDER)
```

### `cli.main.run_reanalyse_command`

```python
def run_reanalyse_command(args: argparse.Namespace) -> int
```

`friendchip reanalyse`: run every growth analysis in order on one experiment.

It stops at the first stage that fails unless ``--keep-going`` is given.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when every stage succeeded, non-zero otherwise.

### `cli.main.run_cleanup_command`

```python
def run_cleanup_command(*, apply: bool = False, config_path: str | None = None) -> int
```

Remove the temporary files a killed run left behind.

Files and directories only: ``native`` workers stop by themselves when their driver
is gone, and nothing can tell one of them from another user's process.

With ``--config`` it also sweeps that experiment for:

* mask, TIFF and denoised folders of a channel the sheet says holds no strain;
* macOS junk, orphaned temps and staging directories;
* the per-split tracking folders that a whole-movie tracking replaced;
* stale cuts (``lineage/splits/<split>/``) of splits that
  ``growth_analysis.selected_splits`` leaves out.

With a config, the temps are listed but never removed while a live run holds the
config. The tracking folders and the cuts are held back too.

A dry run unless ``--apply``. Returns 1 when ``--apply`` left something behind,
checked on disk. A dry run returns 0.

**Args:**

- `apply`: Delete what is found (``--apply``); ``False`` lists it only.
- `config_path`: Path to one experiment's ``friendchip_config.json`` (``--config``), to sweep it as listed above. ``None`` sweeps the temporary frame directories only.

### `cli.main.run_verify_command`

```python
def run_verify_command(args: argparse.Namespace) -> int
```

`friendchip verify`: check that a stage's outputs are on disk and belong to the
current settings.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when they are, 1 with what is missing or stale otherwise.

### `cli.main.EXPERIMENT_CONFIG_LEVELS_UP`

```python
EXPERIMENT_CONFIG_LEVELS_UP = 3
```

How many directories up from a table `growth-model --growth-data` looks for the experiment's `friendchip_config.json`.

### `cli.main.run_growth_model_command`

```python
def run_growth_model_command(args: argparse.Namespace) -> int
```

`friendchip growth-model`: fit the dose-response curve to a pooled table or to one
experiment's growth table.

Each scope the table holds is fitted on its own.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the fits were written or no dose applies, non-zero otherwise.

### `cli.main.run_growth_significance_multi_command`

```python
def run_growth_significance_multi_command(args: argparse.Namespace) -> int
```

`friendchip growth-significance-multi`: test growth across the experiments of a
pooled table, one scope at a time.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the tests were written, non-zero otherwise.

### `cli.main.run_aggregate_command`

```python
def run_aggregate_command(args: argparse.Namespace) -> int
```

`friendchip aggregate`: pool the growth tables of several experiments into one
CSV.

The experiments come from ``--base-dir``, ``--study`` or ``--roots``.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the table was written, 1 with the reason otherwise.

### `cli.main.run_growth_database_command`

```python
def run_growth_database_command(args: argparse.Namespace) -> int
```

`friendchip growth-database`: build the DuckDB database of several analysed
experiments.

It prints the tables and views made, and names every output it left out.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the database was built, 1 with the reason otherwise.

### `cli.main.run_explore_command`

```python
def run_explore_command(args: argparse.Namespace) -> int
```

`friendchip explore`: put the notebook of one experiment in its folder and print
the commands that open it.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the notebook was installed, 1 with the reason otherwise.

### `cli.main.run_notify_command`

```python
def run_notify_command(args: argparse.Namespace) -> int
```

`friendchip notify`: find a Telegram chat id, send a test message, or report a
finished cluster array.

**Args:**

- `args`: The parsed command line.

**Returns:** 0 when the subcommand did its work, 1 otherwise.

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

The command-line parser of `friendchip`, with every command and flag.

### `cli.main.main`

```python
def main(argv: list[str] | None = None) -> int
```

Run one `friendchip` command and return its exit status.

A config that is not JSON stops any command with one line and status 1.

**Args:**

- `argv`: The words after ``friendchip``; ``None`` reads the process's own.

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
