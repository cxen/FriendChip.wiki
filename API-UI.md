# API: UI

*Generated from the source (v1.6.0, commit `v1.6.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.ui.console`](#friendchipuiconsole)

## `friendchip.ui.console`

### `ui.console.GRUVBOX`

```python
GRUVBOX = ...
```

### `ui.console.FRIENDCHIP_THEME`

```python
FRIENDCHIP_THEME = _THEME
```

### `ui.console.setup_logging`

```python
def setup_logging(level: int = logging.INFO) -> None
```

Install a RichHandler on the friendchip root logger (idempotent).

**Args:**

- `level`: The ``logging`` level for both the handler and the ``friendchip`` logger. Ignored when the logger already has a handler.

### `ui.console.make_runner_callbacks`

```python
def make_runner_callbacks(stage_name: str) -> tuple[Callable[[str], None], Progress]
```

Return (progress_callback, Progress) for the CLI runner path.

The callback colour-codes messages and logs them above the progress bar.
Wrap the runner call inside ``with progress:`` to show the spinner.

**Args:**

- `stage_name`: The stage's name, shown on the spinner and prefixed to every logged message.

### `ui.console.print_info`

```python
def print_info(message: str) -> None
```

Print a message to the console, in its colour.

**Args:**

- `message`: The text.

### `ui.console.print_success`

```python
def print_success(message: str) -> None
```

Print a success to the console, in its colour.

**Args:**

- `message`: The text.

### `ui.console.print_warning`

```python
def print_warning(message: str) -> None
```

Print a warning to the console, in its colour.

**Args:**

- `message`: The text.

### `ui.console.print_error`

```python
def print_error(message: str) -> None
```

Print an error to stderr, in its colour.

**Args:**

- `message`: The text.

### `ui.console.log_info`

```python
def log_info(label: str, message: str) -> None
```

Write a message to the console, with the time and a label in front.

**Args:**

- `label`: Who is speaking, such as the stage.
- `message`: The text.

### `ui.console.log_success`

```python
def log_success(label: str, message: str) -> None
```

Write a success to the console, with the time and a label in front.

**Args:**

- `label`: Who is speaking, such as the stage.
- `message`: The text.

### `ui.console.log_warning`

```python
def log_warning(label: str, message: str) -> None
```

Write a warning to the console, with the time and a label in front.

**Args:**

- `label`: Who is speaking, such as the stage.
- `message`: The text.

### `ui.console.log_error`

```python
def log_error(label: str, message: str) -> None
```

Write an error to stderr, with the time and a label in front.

**Args:**

- `label`: Who is speaking, such as the stage.
- `message`: The text.

### `ui.console.print_data_quality_verdict`

```python
def print_data_quality_verdict(verdict: Mapping[str, Any]) -> None
```

Render the data_quality per-layer verdict as a rich table.

Keeps the runner UI-agnostic: the runner returns ``verdict`` in its
``StageResult`` details and the CLI calls this presenter. A layer that was
not evaluated (e.g. parity skipped in test mode, or L2b with no source
TIFFs) shows ``—`` rather than a pass/fail mark.

**Args:**

- `verdict`: The ``verdict`` in the stage's result details: the blocks per layer, or ``trustworthy`` with the ``per_split`` map and the splits and jobs without a result.

### `ui.console.open_file_log`

```python
def open_file_log(source_dir: Path, stage_name: str) -> logging.FileHandler
```

Attach a plain-text FileHandler to the friendchip root logger.

Returns the handler so the caller can close it with close_file_log.
File is written to &lt;source_dir>/Logs/&lt;iso_datetime>_&lt;stage_name>.log.

**Args:**

- `source_dir`: The experiment's source directory; ``Logs/`` is created under it.
- `stage_name`: The stage's name, used in the log file name.

### `ui.console.close_file_log`

```python
def close_file_log(handler: logging.FileHandler) -> None
```

Detach and close a FileHandler previously returned by open_file_log.

**Args:**

- `handler`: The handler ``open_file_log`` returned; the logger level it raised to DEBUG is restored.
