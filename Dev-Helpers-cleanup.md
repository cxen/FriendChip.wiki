# Developer reference: `_helpers.cleanup`

*Generated from the source (v1.6.0, commit `v1.6.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Remove what an abnormally killed run left behind, and macOS junk files.

Files and directories only, never a process. It takes only this user's directories, and
never one whose creating process is alive. A dry run is the default; ``apply=True``
deletes.

* Temporary frame directories (``/tmp/frames_radius_*``) of a killed movie run.
* `sweep_macos_junk`: ``.DS_Store`` and AppleDouble ``._*`` files in one experiment. A
  ``._*`` file must carry the AppleDouble magic and be small, because raw recordings lie
  beside it.
* `sweep_superseded_tracking`: the per-split tracking folders that a whole-movie
  tracking replaced, once its lineage is built.
* `sweep_left_out_stale_cuts`: the stale cuts of splits that
  ``growth_analysis.selected_splits`` leaves out.

The two tracking sweeps never follow a symbolic link (`reached_through_link`): in a
scratch copy it can lead into the real experiment. Such a folder is listed in
``skipped``. Segmentation's mask removers use the same rule.

### `_helpers.friendchip_tempdir`

```python
def friendchip_tempdir(kind: str, **kwargs: Any) -> str
```

``tempfile.mkdtemp`` with the creating PID in the directory name.

The one door for a scratch directory in the system temp area. With the PID, cleanup
asks whether the creating process still exists instead of guessing from mtime,
which is wrong in both directions (a slow render looks abandoned, a young orphan
looks live), and a SIGKILLed run's directories stay attributable.

**Args:**

- `kind`: The directory name's leading part, naming what it holds; the name is ``<kind>_fcpid<pid>_<random>``.
- `**kwargs`: Passed to ``tempfile.mkdtemp`` (``suffix``, ``dir``); not ``prefix``, which this sets.
