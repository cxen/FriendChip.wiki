# Developer reference: `_helpers.cleanup`

*Generated from the source (v1.1.0, commit `v1.1.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

Import every name below from the package, never the submodule: `from friendchip.runners._helpers import X`. Underscore names are included: this page documents the shared helpers' whole import surface.

Reap the directories an abnormally-killed run left behind, and macOS junk files.

Disk only: ``growth_radius_movies`` cleans its frame directories in a ``finally``
that a SIGKILL skips, so ``/tmp/frames_radius_*`` accumulate. No process is ever
hunted, by design: each ``native`` worker retires itself via a watchdog thread, and
nothing can tell a spawned child of ours from a co-tenant's on a shared box. The
legacy Ray sweep is gone. Conservative: only this user's directories,
never one whose creating process is alive; dry-run by default, ``apply=True`` deletes.

`sweep_macos_junk` is the other half: `.DS_Store` and AppleDouble ``._*`` files in one
experiment. It works beside raw acquisitions, so a ``._*`` name is not
enough: the file must carry the AppleDouble magic and be small.

`sweep_superseded_tracking` takes the per-split tracking folders a re-track over the
whole movie left beside the new tree, once that tree's lineage is built.

`sweep_left_out_stale_cuts` takes the stale cuts, ``lineage/splits/<split>/`` of a
whole-movie lineage, of the splits ``growth_analysis.selected_splits`` leaves out:
every stage refuses them and no stage cuts them again. Which they are is the
stages' own rule (`left_out_stale_cuts`), so the cleanup removes exactly what a
stage refuses as left out.

Both tracking sweeps list a folder for removal only when no path component from
the experiment's ``Tracking/`` (itself included) down to the folder is a symbolic
link (`reached_through_link`): a scratch copy of an experiment may link its
``Tracking/``, a position, a channel or a ``lineage/`` into the real one, and
removing through that link would delete in the real tree. Such a folder is in
``skipped``, neither followed nor removed. The same rule guards
segmentation's mask removers, `friendchip cleanup --config`'s absent-channel
sweep among them.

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
