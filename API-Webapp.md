# API: Webapp

*Generated from the source (v1.7.0, commit `v1.7.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

- [`friendchip.webapp.blueprints`](#friendchipwebappblueprints)
- [`friendchip.webapp.blueprints.bio2tiff`](#friendchipwebappblueprintsbio2tiff)
- [`friendchip.webapp.blueprints.core`](#friendchipwebappblueprintscore)
- [`friendchip.webapp.blueprints.crop`](#friendchipwebappblueprintscrop)
- [`friendchip.webapp.blueprints.fs`](#friendchipwebappblueprintsfs)
- [`friendchip.webapp.blueprints.movies`](#friendchipwebappblueprintsmovies)
- [`friendchip.webapp.blueprints.segmentation`](#friendchipwebappblueprintssegmentation)
- [`friendchip.webapp.blueprints.settings`](#friendchipwebappblueprintssettings)
- [`friendchip.webapp.blueprints.staging`](#friendchipwebappblueprintsstaging)
- [`friendchip.webapp.blueprints.tracking`](#friendchipwebappblueprintstracking)
- [`friendchip.webapp.busy`](#friendchipwebappbusy)
- [`friendchip.webapp.channel_table`](#friendchipwebappchannel_table)
- [`friendchip.webapp.detected`](#friendchipwebappdetected)
- [`friendchip.webapp.model_training`](#friendchipwebappmodel_training)
- [`friendchip.webapp.segmentation_sidecar`](#friendchipwebappsegmentation_sidecar)
- [`friendchip.webapp.server`](#friendchipwebappserver)
- [`friendchip.webapp.settings_patches`](#friendchipwebappsettings_patches)
- [`friendchip.webapp.staging`](#friendchipwebappstaging)
- [`friendchip.webapp.tiff_import`](#friendchipwebapptiff_import)
- [`friendchip.webapp.tracking_view`](#friendchipwebapptracking_view)
- [`friendchip.webapp.training_pairs`](#friendchipwebapptraining_pairs)

## `friendchip.webapp.blueprints`

Flask blueprints for the FriendChip config webapp.

### `webapp.blueprints.PUBLIC_ENDPOINTS`

```python
PUBLIC_ENDPOINTS = frozenset({'core.root', 'static'})
```

### `webapp.blueprints.QUERY_TOKEN_ENDPOINTS`

```python
QUERY_TOKEN_ENDPOINTS = ...
```

### `webapp.blueprints.register_blueprints`

```python
def register_blueprints(app: Flask) -> None
```

Add every page and request of the webapp to the application.

**Args:**

- `app`: The Flask application.

## `friendchip.webapp.blueprints.bio2tiff`

Bio2TIFF endpoints: file discovery, progress, and the [INV-10] single-run guard.

### `webapp.blueprints.bio2tiff.api_bio2tiff_files`

```python
@bp.route('/api/bio2tiff/files')
def api_bio2tiff_files() -> ResponseReturnValue
```

The raw files in the image folder.

### `webapp.blueprints.bio2tiff.api_bio2tiff_progress`

```python
@bp.route('/api/bio2tiff/progress')
def api_bio2tiff_progress() -> ResponseReturnValue
```

How much of the selected export is on disk.

### `webapp.blueprints.bio2tiff.api_bio2tiff_run_status`

```python
@bp.route('/api/bio2tiff/run-status')
def api_bio2tiff_run_status() -> ResponseReturnValue
```

How the current or last export is going.

### `webapp.blueprints.bio2tiff.api_bio2tiff_discover`

```python
@bp.route('/api/bio2tiff/discover', methods=['POST'])
def api_bio2tiff_discover() -> ResponseReturnValue
```

Scan the raw files and answer with what they hold; nothing is saved.

### `webapp.blueprints.bio2tiff.api_bio2tiff_selection`

```python
@bp.route('/api/bio2tiff/selection', methods=['POST'])
def api_bio2tiff_selection() -> ResponseReturnValue
```

Save the positions and frames to export and, after a scan, the channels it found.

### `webapp.blueprints.bio2tiff.api_bio2tiff_channels`

```python
@bp.route('/api/bio2tiff/channels', methods=['GET'])
def api_bio2tiff_channels() -> ResponseReturnValue
```

The rows of the channel table: each raw channel, its name and whether it is
exported.

### `webapp.blueprints.bio2tiff.api_bio2tiff_channels_edit`

```python
@bp.route('/api/bio2tiff/channels', methods=['POST'])
def api_bio2tiff_channels_edit() -> ResponseReturnValue
```

Save the edited rows of the channel table.

### `webapp.blueprints.bio2tiff.api_bio2tiff_test`

```python
@bp.route('/api/bio2tiff/test', methods=['POST'])
def api_bio2tiff_test() -> ResponseReturnValue
```

Start a test export with the page's unsaved edits; nothing is saved.

### `webapp.blueprints.bio2tiff.api_bio2tiff_run`

```python
@bp.route('/api/bio2tiff/run', methods=['POST'])
def api_bio2tiff_run() -> ResponseReturnValue
```

Start the export; refused while one is running.

### `webapp.blueprints.bio2tiff.api_bio2tiff_import_preview`

```python
@bp.route('/api/bio2tiff/import/preview', methods=['POST'])
def api_bio2tiff_import_preview() -> ResponseReturnValue
```

Map the form's folder of TIFFs and answer the mapping; nothing is written.

### `webapp.blueprints.bio2tiff.api_bio2tiff_import`

```python
@bp.route('/api/bio2tiff/import', methods=['POST'])
def api_bio2tiff_import() -> ResponseReturnValue
```

Import the mapping that was previewed and start the export.

### `webapp.blueprints.bio2tiff.api_bio2tiff_apply_defaults`

```python
@bp.route('/api/bio2tiff/apply-defaults', methods=['POST'])
def api_bio2tiff_apply_defaults() -> ResponseReturnValue
```

Scan the raw files and save a selection of everything found.

## `friendchip.webapp.blueprints.core`

Core endpoints: HTML root, SSE event stream, state/schema, finish.

### `webapp.blueprints.core.root`

```python
@bp.route('/')
@bp.route('/index.html')
def root() -> ResponseReturnValue
```

The page itself.

### `webapp.blueprints.core.api_events`

```python
@bp.route('/api/events')
def api_events() -> ResponseReturnValue
```

The stream of progress messages the page listens to; refused when too many pages
are connected.

### `webapp.blueprints.core.api_state`

```python
@bp.route('/api/state')
def api_state() -> ResponseReturnValue
```

Everything the page needs to draw itself: the config, the defaults, and the state
of each section and stage.

### `webapp.blueprints.core.api_schema`

```python
@bp.route('/api/schema')
def api_schema() -> ResponseReturnValue
```

The config sections, and what each stage requires.

### `webapp.blueprints.core.api_config_health`

```python
@bp.route('/api/config/health')
def api_config_health() -> ResponseReturnValue
```

What startup changed in this experiment's config, and what is still stale.

Two different questions, because the webapp is not a passive reader:
`start_config_server` **already** back-fills every current default into the
config file and regenerates `run_pipeline.sh` before the first request. So
the original framing of this endpoint — "warn that runners will silently use
inline defaults" — was wrong: they will not, the file has been rewritten.

What the user is not told is that their config *was* rewritten, which is why
`startup_migration` (captured pre-rewrite, the only surviving record) is
reported here. Live `config_health` is reported alongside it because one
thing startup does NOT fix is a hand-edited `run_pipeline.sh`:
`generate_pipeline_script` leaves a user-owned script alone, so a stale one
survives startup and only the migrate action replaces it.

Advisory throughout — missing keys are defaults, not breakage — so this never
fails a page that is otherwise working.

### `webapp.blueprints.core.api_config_migrate`

```python
@bp.route('/api/config/migrate', methods=['POST'])
def api_config_migrate() -> ResponseReturnValue
```

Fill in keys added since setup + refresh the pipeline script.

Defaults are merged UNDERNEATH the config, so a hand-picked crop/stab ROI
always wins and cannot be overwritten; `migrate_config` also keeps a
`.json.old` copy. The webapp confirms before calling this (see app.js).

[INV-02]/[INV-03]: the path is not taken from the request. It is the
server's own `state.config_path`, and it must equal the path derived from
`source_directory` — the same test `_save_active_config` applies — so this
endpoint cannot be used to write a config anywhere else.

### `webapp.blueprints.core.api_update`

```python
@bp.route('/api/update')
def api_update() -> ResponseReturnValue
```

Whether a newer FriendChip release exists, from the per-user cache only.

The request to GitHub is made by the background check the server starts
(``update_check.start_background_check``); this route never waits on the
network. ``checking`` true means ask again shortly.

### `webapp.blueprints.core.api_update_dismiss`

```python
@bp.route('/api/update/dismiss', methods=['POST'])
def api_update_dismiss() -> ResponseReturnValue
```

Hide the update notice for one release version; a later one shows again.

### `webapp.blueprints.core.finish`

```python
@bp.route('/finish', methods=['POST'])
def finish() -> ResponseReturnValue
```

Close the webapp.

## `friendchip.webapp.blueprints.crop`

Crop/stabilisation endpoints, including the [INV-06] overlap rejection.

### `webapp.blueprints.crop.api_crop_positions`

```python
@bp.route('/api/crop/positions')
def api_crop_positions() -> ResponseReturnValue
```

The positions to draw rectangles on, with those already saved.

### `webapp.blueprints.crop.api_crop_progress`

```python
@bp.route('/api/crop/progress')
def api_crop_progress() -> ResponseReturnValue
```

How many positions have their rectangles.

### `webapp.blueprints.crop.api_crop_image`

```python
@bp.route('/api/crop/image/<pos_name>')
def api_crop_image(pos_name: str) -> ResponseReturnValue
```

A sample image of one position, as a PNG; a chamber shows the image it is cut
from.

**Args:**

- `pos_name`: The position or chamber.

### `webapp.blueprints.crop.api_crop_detect`

```python
@bp.route('/api/crop/detect', methods=['POST'])
def api_crop_detect() -> ResponseReturnValue
```

Detect the stabilisation ROI (bright label) near a clicked point.

Click-to-seed: the browser sends the position and the clicked image-pixel
``(x, y)``; the server returns the bright-blob bbox around it. Crop ROIs are
placed client-side (a chamber-sized box), so this endpoint is stab-only.

### `webapp.blueprints.crop.api_crop_seed`

```python
@bp.route('/api/crop/seed', methods=['POST'])
def api_crop_seed() -> ResponseReturnValue
```

Seed the UNLABELLED positions' rects from the ones already drawn by hand.

Twenty positions is twenty hand-draws of the same chip, and these rects are
the one thing in an experiment nothing can regenerate. This builds a
row-profile template from the positions that already carry both rects,
locates the label band on each position that carries neither, and returns
**proposals** — it saves nothing and patches no config.

Review is the design, not a caveat: the measured error is 0.58 µm median over
150 hand-labelled positions, but the obvious per-position confidence score
does not predict the outliers (rho = +0.01, p = 0.91), so there is no
threshold at which "seed everything and proceed" would be safe. See
`friendchip.roi_template` for the method and its known failure mode.

### `webapp.blueprints.crop.api_crop_save`

```python
@bp.route('/api/crop/save', methods=['POST'])
def api_crop_save() -> ResponseReturnValue
```

Save one position's crop and stabilisation rectangles; refused when the two
overlap.

### `webapp.blueprints.crop.api_crop_rotation`

```python
@bp.route('/api/crop/rotation', methods=['POST'])
def api_crop_rotation() -> ResponseReturnValue
```

Turn an exported image (or, with ``all``, every one) by an angle.

Payload ``{"image": "PosNN", "rotation_deg": float, "all": bool}``. Written to
``crop_stabilisation.image_rotation_deg`` under the IMAGE: its chambers turn
with it. The rectangles already saved are kept (a small turn moves a chamber
little) and the answer names any that now reach a corner the turn leaves
empty, in ``outside``, so the page can say to redraw them; the stages refuse
those at use ([INV-06]).

### `webapp.blueprints.crop.api_crop_chamber_add`

```python
@bp.route('/api/crop/chamber', methods=['POST'])
def api_crop_chamber_add() -> ResponseReturnValue
```

Cut one more chamber out of an exported image.

Chamber k of ``PosNN`` is the position `chamber_name` spells (``Pos02-02`` for
Pos02's second), with its own rectangles and ``source: PosNN``. The first
press on a plain image makes TWO: chamber 1 takes the image's rectangles
(nothing drawn is lost) and chamber 2 its stabilisation rectangle, with a crop
still to draw; the image's own entry goes, since an image with chambers is not
itself analysed. A later press adds chamber max(k) + 1 with the same
stabilisation rectangle. Chambers are never renumbered: their numbers name
their output folders. An image named in a declared exclusion keeps its
line, which excludes every selected chamber of it, the new ones included
; a new chamber is selected as its image was
(`_selections_after_add`). On the first press a Movies grid
slot naming the image goes to chamber 1 (`_movies_grid_after_first_add`).

### `webapp.blueprints.crop.api_crop_chamber_remove`

```python
@bp.route('/api/crop/chamber/remove', methods=['POST'])
def api_crop_chamber_remove() -> ResponseReturnValue
```

Remove a chamber; an image left with one chamber is one position again.

An image holds no chambers or at least two: removing the second
last moves the remaining chamber's rectangles back onto the image (the
inverse of the first Add chamber), and removing a lone chamber, which only a
hand-edited config holds, moves its own back. The other chambers keep their
numbers. Nothing on disk is deleted: outputs already written under a
removed chamber's folder stay where they are. A chamber named in
``positions.selected`` follows in the same save (`_selection_after_remove`), and so does one named in a declared exclusion
(`_exclusions_after_remove`), and one named on the Movies tab
(`_movies_after_remove`).

### `webapp.blueprints.crop.api_crop_import`

```python
@bp.route('/api/crop/import', methods=['POST'])
def api_crop_import() -> ResponseReturnValue
```

Propose rects read from a file another tool wrote (see `config.roi_import`).

Same contract as `/api/crop/seed`: it returns **proposals** and saves
nothing. An imported rect is a measurement, not a guess, but it was drawn
on a frame the user has not looked at in this app — a different export,
possibly a different tool's idea of which frame is first — so it lands as
an unsaved rectangle and is saved by stepping through the positions, which
is the review the campaign procedure asks for anyway.

The file may live anywhere the server can read (the old pipeline kept its
configs under a sibling tree, never inside the experiment), so the
source-directory guard the image endpoints use does not apply; only JSON is
opened, and only rectangles are read out of it.

## `friendchip.webapp.blueprints.fs`

Filesystem browsing and microscopy-file inspection endpoints.

### `webapp.blueprints.fs.api_filesystem`

```python
@bp.route('/api/filesystem')
def api_filesystem() -> ResponseReturnValue
```

The folders inside ``path``, for the directory picker; over SSH, only inside the
home folder.

### `webapp.blueprints.fs.api_inspect`

```python
@bp.route('/api/inspect')
def api_inspect() -> ResponseReturnValue
```

The metadata of one raw file, read without exporting it.

### `webapp.blueprints.fs.api_pixel_size`

```python
@bp.route('/api/pixel-size')
def api_pixel_size() -> ResponseReturnValue
```

The pixel size a raw file states; with no ``file``, the experiment's first one.

## `friendchip.webapp.blueprints.movies`

Movies side-tool endpoints: settings, run/test, status, LIF frame probe.

### `webapp.blueprints.movies.api_movies_run_status`

```python
@bp.route('/api/movies/run-status')
def api_movies_run_status() -> ResponseReturnValue
```

How the current or last render is going.

### `webapp.blueprints.movies.api_movies_settings`

```python
@bp.route('/api/movies/settings', methods=['POST'])
def api_movies_settings() -> ResponseReturnValue
```

Save the Movies page; the answer names each value the save changed.

### `webapp.blueprints.movies.api_movies_colours`

```python
@bp.route('/api/movies/colours', methods=['POST'])
def api_movies_colours() -> ResponseReturnValue
```

Which of the page's colours the movies can read: ``{"readable": {c: bool}}``.

The renderer's own parser answers (`parse_colour`), so the tab's check is
its vocabulary, not the browser's, which also reads `oklch(...)`,
`color(...)` and `inherit`: a colour only the browser read was saved white. A value that is not a string is left out of the answer.

### `webapp.blueprints.movies.api_movies_run`

```python
@bp.route('/api/movies/run', methods=['POST'])
def api_movies_run() -> ResponseReturnValue
```

Start rendering the movies; refused while a render is running.

### `webapp.blueprints.movies.api_movies_test`

```python
@bp.route('/api/movies/test', methods=['POST'])
def api_movies_test() -> ResponseReturnValue
```

Start a short test render.

### `webapp.blueprints.movies.api_movies_lif_frame_count`

```python
@bp.route('/api/movies/lif-frame-count')
def api_movies_lif_frame_count() -> ResponseReturnValue
```

How many frames the raw file holds, or ``null`` when it cannot be read.

### `webapp.blueprints.movies.api_movies_preview`

```python
@bp.route('/api/movies/preview', methods=['POST'])
def api_movies_preview() -> ResponseReturnValue
```

One composited preview frame for the Movies tab, at the LIVE settings.

POST, not GET, and it previews the posted settings rather than the saved
config: the tab autosaves 600 ms after the last edit, so a preview of what is
on disk would lag every drag by a beat and show the previous colour. The
payload is exactly what `getMoviesSettings` builds, run through
`_movies_settings_patch` — the same validation door the save uses, so the
preview cannot accept a value the save would reject — and applied to a COPY.
Nothing here writes the config.

### `webapp.blueprints.movies.api_movies_preview_positions`

```python
@bp.route('/api/movies/preview-positions')
def api_movies_preview_positions() -> ResponseReturnValue
```

Position NAMES the preview can draw — the movie's own selection, else all.

Names, not records: `_positions_for_crop` returns the crop tab's per-position
dicts (rects, image URL, …), and returning those made the &lt;option> values read
`[object Object]`, which the server then dutifully reported as a position with
no images. Whatever this returns is put straight into an option value, so it
has to be the string the runner resolves.

## `friendchip.webapp.blueprints.segmentation`

The segmentation preview, the correction of masks by hand, and the training on them.

### `webapp.blueprints.segmentation.api_segmentation_preview`

```python
@bp.route('/api/segmentation/preview', methods=['POST'])
def api_segmentation_preview() -> ResponseReturnValue
```

One frame segmented at the page's settings, beside the saved mask.

Nothing is written.

### `webapp.blueprints.segmentation.api_segmentation_frames`

```python
@bp.route('/api/segmentation/frames', methods=['POST'])
def api_segmentation_frames() -> ResponseReturnValue
```

The first and the last frame that a run reads of a channel at a position.

### `webapp.blueprints.segmentation.api_segmentation_corrections`

```python
@bp.route('/api/segmentation/corrections')
def api_segmentation_corrections() -> ResponseReturnValue
```

The saved corrections of the open experiment.

### `webapp.blueprints.segmentation.api_segmentation_correction_open`

```python
@bp.route('/api/segmentation/correction/open', methods=['POST'])
def api_segmentation_correction_open() -> ResponseReturnValue
```

A frame to correct: from its saved mask, the preview, or a saved correction.

Nothing is written.

### `webapp.blueprints.segmentation.api_segmentation_correction_save`

```python
@bp.route('/api/segmentation/correction/save', methods=['POST'])
def api_segmentation_correction_save() -> ResponseReturnValue
```

Save corrected labels as a training pair. No mask, setting or record of a stage
is touched.

### `webapp.blueprints.segmentation.api_segmentation_correction_delete`

```python
@bp.route('/api/segmentation/correction/delete', methods=['POST'])
def api_segmentation_correction_delete() -> ResponseReturnValue
```

Delete one saved correction; the page has asked.

### `webapp.blueprints.segmentation.api_segmentation_training`

```python
@bp.route('/api/segmentation/training')
def api_segmentation_training() -> ResponseReturnValue
```

How far the training is, and the models trained in the open experiment.

### `webapp.blueprints.segmentation.api_segmentation_training_picture`

```python
@bp.route('/api/segmentation/training/picture')
def api_segmentation_training_picture() -> ResponseReturnValue
```

A held-out frame of a model: corrected, by the built-in network, by the model.

### `webapp.blueprints.segmentation.api_segmentation_training_start`

```python
@bp.route('/api/segmentation/training/start', methods=['POST'])
def api_segmentation_training_start() -> ResponseReturnValue
```

Train a model on the saved corrections of a role; refused while one trains.

### `webapp.blueprints.segmentation.api_segmentation_training_stop`

```python
@bp.route('/api/segmentation/training/stop', methods=['POST'])
def api_segmentation_training_stop() -> ResponseReturnValue
```

Stop the training. Nothing of it is saved.

## `friendchip.webapp.blueprints.settings`

Config-write endpoints: save, source-dir, validate, and the per-section settings-patch handlers (config-key-lifecycle step 2).

### `webapp.blueprints.settings.api_factors`

```python
@bp.route('/api/factors', methods=['GET'])
def api_factors() -> ResponseReturnValue
```

Candidate grouping factors for this experiment.

Feeds the Grouping/Dose dropdowns so the user picks a real column instead of
typing a name, and so a CONSTANT factor is visibly flagged — binding one
collapses every grouped analysis into a single group, which is the failure
this whole feature exists to make impossible to hit silently.

Read-only, and best-effort: an experiment with no metadata yet simply
returns an empty factor set rather than an error.

### `webapp.blueprints.settings.api_save`

```python
@bp.route('/api/save', methods=['POST'])
def api_save() -> ResponseReturnValue
```

Save the whole config from the raw JSON editor.

### `webapp.blueprints.settings.api_source_dir`

```python
@bp.route('/api/source-dir', methods=['POST'])
def api_source_dir() -> ResponseReturnValue
```

Open another experiment folder.

### `webapp.blueprints.settings.api_validate`

```python
@bp.route('/api/validate', methods=['POST'])
def api_validate() -> ResponseReturnValue
```

What stops each stage from running, for the config sent or, with none, the open
one.

### `webapp.blueprints.settings.api_pipeline_settings`

```python
@bp.route('/api/pipeline-settings', methods=['POST'])
def api_pipeline_settings() -> ResponseReturnValue
```

Save the Pipeline Settings page; the answer names each value the save changed.

### `webapp.blueprints.settings.api_optical_flow_settings`

```python
@bp.route('/api/optical-flow/settings', methods=['POST'])
def api_optical_flow_settings() -> ResponseReturnValue
```

Save the optical-flow settings.

### `webapp.blueprints.settings.api_growth_of_settings`

```python
@bp.route('/api/growth-of/settings', methods=['POST'])
def api_growth_of_settings() -> ResponseReturnValue
```

Save the settings of the optical-flow growth rates.

### `webapp.blueprints.settings.api_experiment`

```python
@bp.route('/api/experiment', methods=['POST'])
def api_experiment() -> ResponseReturnValue
```

Save the experiment's name and notes.

### `webapp.blueprints.settings.api_acquisition`

```python
@bp.route('/api/acquisition', methods=['POST'])
def api_acquisition() -> ResponseReturnValue
```

Save the acquisition settings.

### `webapp.blueprints.settings.api_splits`

```python
@bp.route('/api/splits', methods=['POST'])
def api_splits() -> ResponseReturnValue
```

Save the timelapse splits; the answer says what the save left out or changed.

### `webapp.blueprints.settings.api_notifications_settings`

```python
@bp.route('/api/notifications/settings', methods=['POST'])
def api_notifications_settings() -> ResponseReturnValue
```

Save the notification settings.

### `webapp.blueprints.settings.api_generate_slurm`

```python
@bp.route('/api/generate-slurm', methods=['POST'])
def api_generate_slurm() -> ResponseReturnValue
```

Save the cluster settings and write the SLURM scripts.

## `friendchip.webapp.blueprints.staging`

"Work locally" staging endpoints (rclone).

### `webapp.blueprints.staging.api_staging_status`

```python
@bp.route('/api/staging/status')
def api_staging_status() -> ResponseReturnValue
```

Whether the open experiment is a working copy, where its original lies, and how a
copy back is going.

### `webapp.blueprints.staging.api_staging_preflight`

```python
@bp.route('/api/staging/preflight', methods=['POST'])
def api_staging_preflight() -> ResponseReturnValue
```

Whether an experiment can be worked on in a local folder, and what stands in the
way.

### `webapp.blueprints.staging.api_staging_prepare`

```python
@bp.route('/api/staging/prepare', methods=['POST'])
def api_staging_prepare() -> ResponseReturnValue
```

Make a local working copy of the experiment and open it.

### `webapp.blueprints.staging.api_staging_push_back`

```python
@bp.route('/api/staging/push-back', methods=['POST'])
def api_staging_push_back() -> ResponseReturnValue
```

Start copying the chosen results back to the experiment's own folder.

### `webapp.blueprints.staging.api_staging_finish`

```python
@bp.route('/api/staging/finish', methods=['POST'])
def api_staging_finish() -> ResponseReturnValue
```

Copy back, return the CONFIG to the origin, and re-point the webapp there.

Deliberately not part of plain copy-back. A user may reasonably push results
back mid-run and keep working locally, and rewriting the config then would
unstage them under a live pipeline. This is the explicit "I am done here"
action, and it is the only path that brings the config home — the Bio2TIFF
scan, the hand-picked crop/stab ROIs, channel selection and factor bindings
all live at ``<working dir>/friendchip_config.json`` and are not regenerable.

## `friendchip.webapp.blueprints.tracking`

Tracking-viewer read endpoints (datasets, frames, tracks, cells, frame PNG).

### `webapp.blueprints.tracking.api_tracking_state`

```python
@bp.route('/api/tracking/state')
def api_tracking_state() -> ResponseReturnValue
```

The tracked series found on disk; ``rescan=1`` looks again.

### `webapp.blueprints.tracking.api_tracking_select`

```python
@bp.route('/api/tracking/select')
def api_tracking_select() -> ResponseReturnValue
```

Load one tracked series, so its frames answer at once.

### `webapp.blueprints.tracking.api_tracking_frame_rows`

```python
@bp.route('/api/tracking/frame_rows')
def api_tracking_frame_rows() -> ResponseReturnValue
```

The lineage-table rows of one frame.

### `webapp.blueprints.tracking.api_tracking_track`

```python
@bp.route('/api/tracking/track')
def api_tracking_track() -> ResponseReturnValue
```

The details of one track.

### `webapp.blueprints.tracking.api_tracking_cell`

```python
@bp.route('/api/tracking/cell')
def api_tracking_cell() -> ResponseReturnValue
```

The cell under one pixel of a frame.

### `webapp.blueprints.tracking.api_tracking_lineage_tree`

```python
@bp.route('/api/tracking/lineage_tree')
def api_tracking_lineage_tree() -> ResponseReturnValue
```

The family tree of one track or, with none named, of the whole series.

### `webapp.blueprints.tracking.api_tracking_frame_png`

```python
@bp.route('/api/tracking/frame.png')
def api_tracking_frame_png() -> ResponseReturnValue
```

One frame of a tracked series, drawn as a PNG.

## `friendchip.webapp.busy`

A marker file that says the webapp is running a stage.

### `webapp.busy.BUSY_DIR_ENV`

```python
BUSY_DIR_ENV = 'FRIENDCHIP_WEBAPP_BUSY_DIR'
```

Environment variable replacing the marker root (tests only).

### `webapp.busy.busy_marker_dir`

```python
def busy_marker_dir() -> Path
```

The directory holding this host's webapp busy markers.

**Returns:** ``<root>/<host>``, where the root is ``FRIENDCHIP_WEBAPP_BUSY_DIR`` when set and ``~/.cache/friendchip/webapp-busy`` otherwise, and the host is ``platform.node`` (what ``uname -n`` prints).

### `webapp.busy.webapp_busy`

```python
@contextlib.contextmanager
def webapp_busy(operation: str) -> Generator[None, None, None]
```

Mark this process as running ``operation`` for the length of the block.

Overlapping blocks (two runs in two threads, or nested) share the one marker
file of this process: it is written when the first block enters, rewritten as
blocks come and go, and removed when the last one leaves, also when the block
raises. A failure to write the marker is logged and never reaches the block.

**Args:**

- `operation`: What is running, written into the marker for whoever reads it (for example ``"bio2tiff"`` or ``"movies"``).

## `friendchip.webapp.channel_table`

The Bio2TIFF page's channel table: one row per channel the file holds.

### `webapp.channel_table.channel_rows`

```python
def channel_rows(config: Mapping[str, Any]) -> dict[str, Any]
```

What the table draws, from the config alone (no raw file is opened).

``scanned`` is False on a config scanned before the raw names were recorded:
the page then shows the selection and asks for a scan. ``orphans`` are selected
names no channel of the scanned file carries; they stay selected (the scan reads
one reference file) and the page says so.

**Args:**

- `config`: The experiment config; ``bio2tiff.detected_raw_channels``, ``channels.selected`` and ``acquisition.channel_names`` are read, plus what channel naming reads (the sample sheet under the source directory). Not modified.

### `webapp.channel_table.channel_scan_patch`

```python
def channel_scan_patch(
    config: Mapping[str, Any],
    scanned: Iterable[Any],
) -> dict[str, Any]
```

What a scan of these raw channels does to the config.

A first scan selects every channel it can name. A re-scan keeps the selection
the user made and adds only what was never offered: a channel the scan could not
name that can now be named (`newly_named_channels`). A config with no raw record
has no such list, so there the channels with a typed name are the ones added:
the webapp saved a typed name without selecting it.

**Args:**

- `config`: The experiment config as it stands before the scan (read only); its selection, typed names and earlier scan record decide what is added.
- `scanned`: The raw channel names the scan found, in file order.

### `webapp.channel_table.channel_edit_patch`

```python
def channel_edit_patch(
    config: Mapping[str, Any],
    edits: Any,
) -> tuple[dict[str, Any] | None, str]
```

Apply edited rows, ``[{"raw", "name"?, "export"?}]``, to the stored state.

Only the rows edited, never the whole table as drawn: Pipeline Settings writes
``channels.selected`` too, and a tab's old picture must not undo it.

**Args:**

- `config`: The experiment config (read only); it must hold a scan record (``bio2tiff.detected_raw_channels``), else the edit is refused.
- `edits`: The request body: rows with ``"raw"``, and optionally ``"name"`` (blank clears it) and ``"export"`` (bool). Unknown raw channels are ignored; a malformed body is refused.

## `friendchip.webapp.detected`

What the experiment's own metadata says, for the page to show and never to save.

### `webapp.detected.detected_settings`

```python
def detected_settings(
    source_dir: Path | str | None,
    config: dict[str, Any] | None,
) -> dict[str, Any]
```

Metadata-derived UI defaults. Always a dict; never raises.

``config`` matters and must be passed: without it `load_factors` has no
channel list, so a PACKED culture column ("Prototroph + Auxotroph") cannot be
split per channel and no role binding is visible — the reader then reports
nothing on the current Metadata.txt schema.

**Args:**

- `source_dir`: The experiment's source directory, holding ``Metadata.txt``; None returns the empty defaults.
- `config`: The experiment config (copied, not modified), for its channel list; None reads the sheet without one.

## `friendchip.webapp.model_training`

Omnipose trained further on the frames corrected by hand.

### `webapp.model_training.MODELS_DIR_NAME`

```python
MODELS_DIR_NAME = 'models'
```

The folder of the trained models, inside the folder of the corrections.

### `webapp.model_training.ROLES`

```python
ROLES: dict[str, tuple[str, str]] = ...
```

What a model can be trained for: the role, its setting and the network it starts from.

### `webapp.model_training.MIN_CORRECTIONS`

```python
MIN_CORRECTIONS = 2
```

The fewest corrections to train on: one to learn from and one held out.

### `webapp.model_training.HELD_OUT_SHARE`

```python
HELD_OUT_SHARE = 0.2
```

The share of the corrections held out, rounded up, never all of them.

### `webapp.model_training.TRAINING_STEPS`

```python
TRAINING_STEPS = 250
```

Steps of the training, one batch of crops each (`_epochs` says how nearly).

### `webapp.model_training.LEARNING_RATE`

```python
LEARNING_RATE = 0.02
```

The highest learning rate: it rises to this over ``WARM_UP_STEPS``, then falls to zero.

### `webapp.model_training.WARM_UP_STEPS`

```python
WARM_UP_STEPS = 10
```

### `webapp.model_training.CORRECTIONS_PER_EMPTY_FRAME`

```python
CORRECTIONS_PER_EMPTY_FRAME = 4
```

For this many corrections, one frame of nothing but noise is trained on as well.

### `webapp.model_training.EMPTY_FRAMES`

```python
EMPTY_FRAMES = ((1.0, 0.0), (0.7, 0.0), (0.7, 1.0), (0.0, 0.0))
```

Their kinds: the blur of the noise in pixels, from a camera's to a pre-smoothed one, and how strong an uneven field is beside it. Coarser noise is left out: it looks like cells to the built-in network too.

### `webapp.model_training.CALIBRATED_OVER`

```python
CALIBRATED_OVER = tuple(step / 2 for step in range(-4, 6))
```

The thresholds tried when a trained network's distance output is set right, and the most frames they are tried on.

### `webapp.model_training.CALIBRATED_ON`

```python
CALIBRATED_ON = 4
```

### `webapp.model_training.BATCH_CROPS`

```python
BATCH_CROPS = 8
```

Crops in a batch when the memory allows it, and the fewest a step is taken with.

### `webapp.model_training.MIN_BATCH_CROPS`

```python
MIN_BATCH_CROPS = 2
```

### `webapp.model_training.TRAINING_GPU_BASE_BYTES`

```python
TRAINING_GPU_BASE_BYTES = 512 * 2 ** 20
```

GPU memory of a training: a fixed part, and one part for each crop of the batch.

### `webapp.model_training.TRAINING_GPU_BYTES_PER_CROP`

```python
TRAINING_GPU_BYTES_PER_CROP = 1200 * 2 ** 20
```

### `webapp.model_training.FOUND_AT`

```python
FOUND_AT = (0.5, 0.75, 0.9)
```

The overlaps (IoU) at which a cell counts as found.

### `webapp.model_training.FOLLOWED_FRAMES`

```python
FOLLOWED_FRAMES = 9
```

Consecutive frames, around a held-out one, on which the two networks are followed.

### `webapp.model_training.PICTURE_SIDE`

```python
PICTURE_SIDE = 200
```

The side, in pixels of the frame, of the piece of a held-out frame that is kept as a picture beside the model, and the side it is drawn at.

### `webapp.model_training.PICTURE_DRAWN_SIDE`

```python
PICTURE_DRAWN_SIDE = 600
```

### `webapp.model_training.PICTURE_GAP`

```python
PICTURE_GAP = 36
```

The gap between the three pieces of that picture, in drawn pixels.

### `webapp.model_training.AREA_JUMP`

```python
AREA_JUMP = 0.25
```

A cell whose area changes by more than this share between two frames has jumped.

### `webapp.model_training.RAGGED_SOLIDITY`

```python
RAGGED_SOLIDITY = 0.85
```

A cell that fills less than this share of its convex hull has a ragged outline.

### `webapp.model_training.TrainingRefused`

```python
class TrainingRefused(ValueError)
```

Why no training was started, in words for the page.

### `webapp.model_training.role_of`

```python
def role_of(channel: str) -> str
```

The role a channel's corrections train: ``"phase"`` or ``"fluorescence"``.

**Args:**

- `channel`: The channel's name.

### `webapp.model_training.hold_out`

```python
def hold_out(
    pairs: Sequence[TrainingPair],
) -> tuple[list[TrainingPair], list[TrainingPair], bool]
```

The pairs to train on, those held out, and whether they share a position.

Two frames of one position show largely the same cells, so whole positions are held
out, those with the fewest corrections first, until ``HELD_OUT_SHARE`` is reached.
With one position, its last frames are held out, and the result is then the
better for it.

**Args:**

- `pairs`: The corrections of one role, at least ``MIN_CORRECTIONS``.

### `webapp.model_training.Found`

```python
@dataclass(frozen=True)
class Found
    # constructor: __init__(corrected: int, segmented: int, found: tuple[int, ...]) -> None
```

Fields:

```python
corrected: int
segmented: int
found: tuple[int, ...]  # For each of ``FOUND_AT``, the cells found at that overlap.
```

How many cells of the corrected masks a network found.

#### `webapp.model_training.Found.scores`

```python
def scores() -> list[float | None]
```

Found cells over found, missed and extra ones together; None without any.

### `webapp.model_training.cells_found`

```python
def cells_found(corrected: np.ndarray, segmented: np.ndarray) -> Found
```

Pair the cells of two masks of one frame by their overlap.

Above an overlap of a half the partner is unique, so no assignment is needed.

**Args:**

- `corrected`: The labels corrected by hand.
- `segmented`: The labels a network gave.

### `webapp.model_training.follow`

```python
def follow(masks: Sequence[np.ndarray]) -> dict[str, float | None]
```

How steadily cells carry on over consecutive masks, as shares in percent.

Tracking links cells by the same overlap between frames. No correction is needed:
bacteria do not merge, vanish or change size by a quarter in one frame, so fewer of
each is better. Cells that leave through the opening count as lost for any network.

**Args:**

- `masks`: The labels of consecutive frames, in order.

### `webapp.model_training.empty_frames`

```python
def empty_frames(shape: tuple[int, int], count: int, seed: int) -> list[np.ndarray]
```

Frames without a cell: noise, some of it over a field that varies slowly.

**Args:**

- `shape`: The height and width.
- `count`: How many.
- `seed`: Another one gives other noise, to test on than to train on.

### `webapp.model_training.batch_for`

```python
def batch_for(free_bytes: int | None, headroom: float) -> tuple[int, int]
```

The crops in a batch, and the GPU memory a training with them may take.

Raises `TrainingRefused` when the free memory does not hold the smallest batch.

**Args:**

- `free_bytes`: The free GPU memory; None when it cannot be asked.
- `headroom`: The share of it to leave free.

### `webapp.model_training.learning_rate`

```python
def learning_rate(step: int, steps: int) -> float
```

The learning rate of a step: a short rise, then half a cosine down to zero.

**Args:**

- `step`: The step, from 0.
- `steps`: How many steps there are.

### `webapp.model_training.unmatched`

```python
def unmatched(corrected: np.ndarray, segmented: np.ndarray) -> np.ndarray
```

The cells of ``segmented`` with no corrected cell that overlaps them by more than
half, as labels; the rest is 0.

**Args:**

- `corrected`: The labels corrected by hand.
- `segmented`: The labels a network gave.

### `webapp.model_training.train_model`

```python
def train_model(config: Mapping[str, Any], role: str, say: Say) -> dict[str, Any]
```

Train the built-in network of ``role`` further, compare the two and save it.

Until the comparison is made the network is a draft, under the name of an unfinished
file. ``say`` is told its path, for whoever ends the process to remove it.

Raises `TrainingRefused` when there is nothing to train on, or no memory for it.

**Args:**

- `config`: The experiment's config with the page's segmentation settings.
- `role`: One of ``ROLES``.
- `say`: Told what is going on: the phase, and how much of it is done.

**Returns:** The record saved beside the model, with the model's path in the experiment.

### `webapp.model_training.model_picture`

```python
def model_picture(root: Path, model: str) -> str | None
```

The picture kept beside a model, as a PNG data URL; None without one.

**Args:**

- `root`: The experiment folder.
- `model`: The model's path in the experiment, as `list_models` gives it. It is compared with those, never made into a path.

### `webapp.model_training.list_models`

```python
def list_models(root: Path) -> list[dict[str, Any]]
```

The trained models of an experiment that have their record, the newest first.

**Args:**

- `root`: The experiment folder.

### `webapp.model_training.ModelTraining`

```python
@dataclass
class ModelTraining
    # constructor: __init__(
    sidecar: SegmentationSidecar,
    _lock: threading.Lock = threading.Lock(),
    _thread: threading.Thread | None = None,
    _root: Path | None = None,
    _status: dict[str, Any] = (lambda: {'state': 'idle'})(),
    _stopping: bool = False,
) -> None
```

Fields:

```python
sidecar: SegmentationSidecar
```

The one training of a webapp: started, followed and stopped from the page.

#### `webapp.model_training.ModelTraining.running`

```python
@property
running: bool
```

Whether a training runs, of this experiment or of one opened earlier.

#### `webapp.model_training.ModelTraining.status`

```python
def status(root: Path) -> dict[str, Any]
```

The state, what is being done and how far it is, for the page.

**Args:**

- `root`: The open experiment. A finished training of another one is not shown; a running one is, as ``elsewhere``.

#### `webapp.model_training.ModelTraining.start`

```python
def start(config: Mapping[str, Any], role: str, segmentation: Mapping[str, Any]) -> bool
```

Start a training; False when one is running.

**Args:**

- `config`: The open config.
- `role`: One of ``ROLES``.
- `segmentation`: The page's segmentation settings.

#### `webapp.model_training.ModelTraining.stop`

```python
def stop() -> None
```

End a running training. Nothing of it is saved.

## `friendchip.webapp.segmentation_sidecar`

Omnipose kept warm beside the webapp, for the segmentation preview.

### `webapp.segmentation_sidecar.SIDECAR_IDLE_S`

```python
SIDECAR_IDLE_S = 600
```

Seconds without a request after which the sidecar exits.

### `webapp.segmentation_sidecar.SIDECAR_POLL_S`

```python
SIDECAR_POLL_S = 2
```

Seconds between two looks at the idle clock. The webapp's end is noticed at once.

### `webapp.segmentation_sidecar.SIDECAR_START_S`

```python
SIDECAR_START_S = 60
```

Seconds the webapp waits for a new sidecar to say which port it listens on.

### `webapp.segmentation_sidecar.SIDECAR_ANSWER_S`

```python
SIDECAR_ANSWER_S = 300
```

Seconds the webapp waits for one preview. The first also loads Omnipose.

### `webapp.segmentation_sidecar.SIDECAR_STOP_S`

```python
SIDECAR_STOP_S = 5
```

Seconds a sidecar told to stop has before it is killed.

### `webapp.segmentation_sidecar.SIDECAR_MAX_REQUEST`

```python
SIDECAR_MAX_REQUEST = 1024 * 1024
```

The largest request the sidecar reads, in bytes.

### `webapp.segmentation_sidecar.SidecarError`

```python
class SidecarError(RuntimeError)
```

Why the sidecar gave no answer, in words for the page.

### `webapp.segmentation_sidecar.SegmentationSidecar`

```python
class SegmentationSidecar
    # constructor: __init__() -> None
```

The webapp's handle on its sidecar: started by the first preview, one at a time.

#### `webapp.segmentation_sidecar.SegmentationSidecar.preview`

```python
def preview(
    config: Mapping[str, Any],
    request: Mapping[str, Any],
) -> tuple[int, dict[str, Any]]
```

The sidecar's answer to ``request``: an HTTP status and its JSON.

A sidecar that failed, or that belongs to another experiment, is replaced.
Raises `SidecarError` when there is none to ask or it ended.

**Args:**

- `config`: The open config: its source directory, and the CPU limit.
- `request`: ``position``, ``channel``, ``frame`` and ``segmentation``.

#### `webapp.segmentation_sidecar.SegmentationSidecar.train`

```python
def train(
    config: Mapping[str, Any],
    request: Mapping[str, Any],
    follow: Callable[[dict[str, Any]], None],
) -> dict[str, Any]
```

Train a model (`model_training.train_model`); what the page shows of it.

It takes minutes, and a preview asked for meanwhile waits. Raises `SidecarError`
with the reason when there is no model at the end, `stop` included.

**Args:**

- `config`: The open config: its source directory, and the CPU limit.
- `request`: ``role`` and ``segmentation``.
- `follow`: Told each step. What it raises ends the training.

#### `webapp.segmentation_sidecar.SegmentationSidecar.stop`

```python
def stop() -> None
```

End the sidecar, if one is running, and wait for it.

### `webapp.segmentation_sidecar.grey_picture`

```python
def grey_picture(image: np.ndarray) -> np.ndarray
```

``image`` stretched to 8-bit grey, as the page shows a frame.

**Args:**

- `image`: One frame.

### `webapp.segmentation_sidecar.png_url`

```python
def png_url(picture: np.ndarray) -> str
```

``picture`` as a PNG data URL.

**Args:**

- `picture`: An 8-bit image, grey or blue-green-red.

### `webapp.segmentation_sidecar.outlined`

```python
def outlined(
    grey: np.ndarray,
    labels: np.ndarray,
    *,
    at_edge: np.ndarray | None = None,
    rim: int = 0,
    marked: np.ndarray | None = None,
    drawn_side: int = _DRAWN_SIDE,
) -> np.ndarray
```

``grey`` in blue-green-red with each cell of ``labels`` outlined.

**Args:**

- `grey`: An 8-bit picture of the frame (`grey_picture`).
- `labels`: The cells to outline.
- `at_edge`: Cells that a run leaves out, outlined in another colour.
- `rim`: The width in pixels of the frame's rim, drawn as a line; 0 draws none.
- `marked`: Cells of ``labels`` to point out, outlined in red.
- `drawn_side`: A small picture is enlarged by a whole factor up to this side.

### `webapp.segmentation_sidecar.main`

```python
def main() -> None
```

Serve the webapp until it ends or asks for nothing for ``SIDECAR_IDLE_S``.

## `friendchip.webapp.server`

### `webapp.server.save_config_patch`

```python
def save_config_patch(
    state: ServerState,
    patch: Mapping[str, Any] | None = None,
    *,
    base: Mapping[str, Any] | None = None,
) -> tuple[Path | None, str]
```

Bind ``patch`` into the active config and persist it. THE one door for a write.

Every settings endpoint used to do this itself — read ``state.config``, merge,
publish, save — with no lock, and the server is ``threaded=True``. Two autosaves
for DISJOINT sections could therefore both read C0, build C1 and C2, and
whichever assigned last dropped the other's accepted edit; the client schedules
its sections independently, so one browser is enough. The whole
transaction now runs under ``state.config_lock``, and the patched config is
published only once the write has succeeded — a refusal leaves memory exactly
as it found it, which only ``/api/save`` used to do.

``base`` replaces ``state.config`` as the thing patched, for the handler that
must clear a section before applying (Bio2TIFF's group state). The lock is an
RLock, so a caller that already holds it may call this.

**Args:**

- `state`: The webapp's server state; its ``config`` is replaced by the patched config only once the save succeeds.
- `patch`: The keys to deep-merge in (only the keys given change); None or empty saves the base unchanged.
- `base`: The config to patch in place of ``state.config``; None patches the active config.

### `webapp.server.ServerState`

```python
class ServerState
    # constructor: __init__(
    *,
    config: dict[str, Any],
    config_path: Path | None,
    source_dir: Path | None,
    token: str,
) -> None
```

What one running webapp holds: the open config and its file, the access token, the
background runs and the connected pages.

#### `webapp.server.ServerState.mark_config_read`

```python
def mark_config_read(path: Path) -> None
```

Record the file version AND content the server now holds.

One door, so the stamp and the baseline cannot drift apart — a baseline
that lags its stamp reports this session's own saved edits as unsaved
local changes and replays them over a later external one.

#### `webapp.server.ServerState.server_address`

```python
@property
server_address: tuple[str, int]
```

*No docstring.*

#### `webapp.server.ServerState.shutdown`

```python
def shutdown() -> None
```

*No docstring.*

#### `webapp.server.ServerState.server_close`

```python
def server_close() -> None
```

*No docstring.*

#### `webapp.server.ServerState.register_sse_client`

```python
def register_sse_client() -> queue.Queue[str] | None
```

*No docstring.*

#### `webapp.server.ServerState.unregister_sse_client`

```python
def unregister_sse_client(q: queue.Queue[str]) -> None
```

*No docstring.*

#### `webapp.server.ServerState.broadcast_event`

```python
def broadcast_event(event_type: str, data: str) -> None
```

*No docstring.*

### `webapp.server.create_flask_app`

```python
def create_flask_app(state: ServerState) -> Flask
```

The webapp's Flask application: its pages, and the token check in front of every
request.

**Args:**

- `state`: The state the pages read and change.

### `webapp.server.start_config_server`

```python
def start_config_server(
    config_path: str | Path | None = None,
    *,
    source_dir: str | Path | None = None,
) -> tuple[ServerState, threading.Thread, str]
```

Start the webapp in a thread, on a free port.

Over SSH it listens on every network interface, otherwise on this computer only.

**Args:**

- `config_path`: The config to open; ``None`` with no ``source_dir`` opens none.
- `source_dir`: The experiment folder; its own config wins over ``config_path``.

**Returns:** The state, the server's thread and the link with its access token.

### `webapp.server.run_config_webapp`

```python
def run_config_webapp(
    config_path: str | Path | None = None,
    *,
    source_dir: str | Path | None = None,
) -> None
```

Start the webapp, print its link, and return when the user finishes or interrupts
it.

**Args:**

- `config_path`: The config to open; ``None`` with no ``source_dir`` opens none.
- `source_dir`: The experiment folder; its own config wins over ``config_path``.

## `friendchip.webapp.settings_patches`

Pure config settings-patch builders for the FriendChip webapp.

### `webapp.settings_patches.NUMBER_FIELDS`

```python
NUMBER_FIELDS: dict[str, tuple[str, float, float]] = ...
```

Each Pipeline Settings number box: (the config key it saves, the lowest and the highest value the save takes), the range its box states as ``min`` / ``max`` (`EveryNumberFieldsRangeIsThePagesTests`). A value outside is clamped and the save's answer says so.

## `friendchip.webapp.staging`

"Work locally": copy an experiment to a local disk and its results back.

### `webapp.staging.PUSH_BACK_SETS`

```python
PUSH_BACK_SETS: dict[str, dict[str, Any]] = ...
```

### `webapp.staging.resolve_working_directory`

```python
def resolve_working_directory(chosen: Path, origin: Path) -> Path
```

The directory actually staged into: ``chosen / <experiment name>``.

What a user types is a PARENT — "put it on the local disk", "put it in my
home" — not a per-experiment directory. Taking it literally is how staging
came to fill ``$HOME`` directly on 2026-08-07: the pipeline writes ``Tiff/``,
``Segmentation_masks/`` and ``friendchip_config.json`` at the top level of
whatever it is given, so a shared parent is never the right destination and a
second experiment staged to the same parent would collide with the first.

Appending the origin's own basename also keeps the experiment IDENTIFIABLE:
`growth_database` reads `date`/`strain_condition` out of the path, and a
working directory called `work` names nothing.

Idempotent — a path that already ends in the experiment name is returned
unchanged, so re-staging does not nest `<experiment>/<experiment>`.

**Args:**

- `chosen`: The directory the user typed, a parent (``~`` is expanded).
- `origin`: The experiment's origin directory; only its name is used.

### `webapp.staging.reject_working_directory`

```python
def reject_working_directory(work_dir: Path, origin: Path) -> str | None
```

Why ``work_dir`` must not be staged into, or ``None`` if it is fine.

Runs on the RESOLVED directory (:func:`resolve_working_directory`), so the
common mistakes it used to catch — the home directory, a shared parent — now
resolve to a per-experiment subdirectory of themselves and are simply fine.
What is left is structural and unfixable by appending a name.

Reports rather than decides everywhere else — a tight disk is a warning
(see :func:`preflight`); only these cases are refused.

**Args:**

- `work_dir`: The resolved working directory to check.
- `origin`: The experiment's origin directory.

### `webapp.staging.push_back_options`

```python
def push_back_options() -> list[dict[str, Any]]
```

The copy-back menu, for the UI to render.

### `webapp.staging.preflight`

```python
def preflight(origin: Path, work_dir: Path) -> dict[str, Any]
```

Can this experiment be staged into ``work_dir``?

Reports rather than decides: the estimate is the raw image size times a
derived-data multiplier, and a user who knows their data may reasonably
proceed on a tight margin. Only a MISSING rclone, a non-existent origin or a
working directory `reject_working_directory` refuses is fatal.

**Args:**

- `origin`: The experiment's origin directory, where the raw ``.lif`` / ``.nd2`` files (or the images of a ``.tiffset``) are sized.
- `work_dir`: The directory the user chose, a parent; resolved first with ``resolve_working_directory``.

### `webapp.staging.prepare`

```python
def prepare(work_dir: Path, origin: Path, *, breadcrumb: bool = True) -> dict[str, Any]
```

Copy the small descriptors and return the config patch that stages it.

Returns the patch rather than saving: the caller owns the config write, so
[INV-02]'s guard still sees a single well-formed save.

**Args:**

- `work_dir`: The working directory, or the parent the user chose (resolved with ``resolve_working_directory`` either way); created if absent.
- `origin`: The experiment's origin directory, copied from and given a breadcrumb naming the working directory.
- `breadcrumb`: Write the working directory into the origin's config. The webapp passes False and does it after saving the working config (:func:`record_working_directory`).

### `webapp.staging.TreeProgress`

```python
@dataclass(frozen=True)
class TreeProgress
    # constructor: __init__(index: int, count: int, path: str, bytes_done: int) -> None
```

Fields:

```python
index: int
count: int
path: str
bytes_done: int
```

Which tree of how many a copy-back has reached.

A copy-back runs one rclone process PER TREE, so ``bytes``/``totalBytes``
restart from zero at every one — and stay at 0 for the whole of that tree's
scan, which over SMB on ``Tiff/`` is minutes. Reported on their own that is a
progress bar returning to 0% up to six times in a single Finish, which is
indistinguishable from a stalled transfer. The position is what makes each
restart legible as progress, so it is published alongside the byte counter.

``bytes_done`` is what the EARLIER trees transferred, so the display has one
number that only ever grows.

### `webapp.staging.push_back`

```python
def push_back(
    work_dir: Path,
    origin: Path,
    selected: list[str],
    *,
    progress_cb: rclone.ProgressCallback | None = None,
    tree_cb: TreeCallback | None = None,
    dry_run: bool = False,
    clear_source: bool = False,
    config: Mapping[str, Any] | None = None,
) -> dict[str, Any]
```

Copy the selected result trees from the working directory to the origin.

``clear_source`` also removes each tree from the working directory once it has been
copied. Only "Finish working locally" passes True. "Copy results back" can be used
while the pipeline runs, and removing the trees then would destroy what the next
stage reads.

Only trees that were selected and copied are removed. An unselected tree was copied
nowhere, so removing it would lose data. ``remaining`` lists every top-level folder
of the working directory that still holds a file, whether a set names it or not.

``tree_cb`` is called once per tree, before its transfer, with a
:class:`TreeProgress`.

**Args:**

- `work_dir`: The working directory holding the results.
- `origin`: The experiment's origin directory, copied into.
- `selected`: Keys of ``PUSH_BACK_SETS``. An unknown key or an empty list is refused; a tree that does not exist locally is skipped.
- `progress_cb`: Passed to each rclone transfer (see ``copy_tree``).
- `tree_cb`: Called with a ``TreeProgress`` before each tree's transfer.
- `dry_run`: Run rclone with ``--dry-run``; nothing is copied or cleared.
- `clear_source`: Move instead of copy, removing each tree from the working directory once it has transferred. The finish path only.
- `config`: The working config, whose `paths.tiff_directory` names the TIFF tree (`_tree_paths`); ``None`` takes the default.

### `webapp.staging.leftover_note`

```python
def leftover_note(work_dir: Path, remaining: Sequence[str]) -> str
```

What a finished Finish says of the working directory: what is still in it.

**Args:**

- `work_dir`: The working directory, named in the sentence.
- `remaining`: The folders still holding files (``push_back``'s ``remaining``).

### `webapp.staging.config_path_for`

```python
def config_path_for(directory: Path) -> Path
```

Where the config of the experiment in ``directory`` lies.

**Args:**

- `directory`: The experiment or working directory.

### `webapp.staging.write_origin_breadcrumb`

```python
def write_origin_breadcrumb(origin: Path, work_dir: Path) -> Path
```

Record in the ORIGIN's own config that the work moved to ``work_dir``.

Without this the origin is indistinguishable from an experiment that was
never started: no ``Tiff/``, no crop rectangles, no stage reports, and
nothing anywhere saying why. Pointing the webapp at it then silently
presented the stale twin of a staged experiment, which is how settings came
to look like they had been lost.

``source_directory`` is forced to the origin in the same patch. It is what
the file already claims, and [INV-02]'s guard checks the config against its
own ``source_directory`` — so writing the breadcrumb without it would refuse
on any config copied in from another machine.

**Args:**

- `origin`: The experiment's origin directory; its ``friendchip_config.json`` is loaded, patched and saved.
- `work_dir`: The working directory recorded as ``paths.working_directory``.

### `webapp.staging.record_working_directory`

```python
def record_working_directory(origin: Path, work_dir: Path) -> None
```

Write the origin's breadcrumb, warning rather than failing when it cannot.

A read-only or unreachable origin must not fail the staging it is only
annotating: the working copy is already usable.

**Args:**

- `origin`: The experiment's origin directory.
- `work_dir`: The working directory the breadcrumb names.

### `webapp.staging.return_config_to_origin`

```python
def return_config_to_origin(
    work_config: Mapping[str, Any],
    origin: Path,
    work_dir: Path,
) -> Path
```

Write the working config back to the origin as an UNSTAGED config.

The counterpart to :func:`write_origin_breadcrumb`, and the reason copy-back
alone was never enough: every config edit made while staged — the Bio2TIFF
scan, the hand-picked crop/stab ROIs, channel selection, factor bindings —
lands at ``<working dir>/friendchip_config.json`` and nothing brought it
home, so deleting the scratch directory destroyed work that cannot be
regenerated.

Not a file copy: the working config names the scratch directory as its
``source_directory``, so copying it verbatim would leave the origin holding a
config pointing at a directory that may no longer exist — and [INV-02] would
refuse the write anyway. Both staging keys are cleared, because after this
the experiment is not staged.

**Args:**

- `work_config`: The working copy's config (copied, not modified).
- `origin`: The experiment's origin directory; the config is saved to its ``friendchip_config.json``, replacing the breadcrumb config there.
- `work_dir`: The working directory, named in the log line only.

### `webapp.staging.staged_elsewhere`

```python
def staged_elsewhere(config: Mapping[str, Any]) -> str
```

The working directory this (origin) config points at, if any.

Only ever non-empty on an ORIGIN config, and only while it is staged — so a
caller can treat it as "you are looking at the wrong copy of this
experiment" without also having to ask whether the current config is staged.

**Args:**

- `config`: An experiment config; its ``paths`` staging keys are read.

### `webapp.staging.is_staged`

```python
def is_staged(config: Mapping[str, Any]) -> bool
```

Whether this config is a working copy whose experiment lies elsewhere.

**Args:**

- `config`: The experiment config.

## `friendchip.webapp.tiff_import`

The Bio2TIFF page's form for importing a folder of TIFFs.

### `webapp.tiff_import.preview_tiff_import`

```python
def preview_tiff_import(state: ServerState, payload: Mapping[str, Any]) -> Answer
```

The mapping the form's entries come to, and nothing written.

**Args:**

- `state`: The webapp's server state; its config is read, never changed.
- `payload`: The form: ``folder``, ``pattern``, ``channels`` (as in the file names -> name), ``leaveOut``, ``pixelSizeUm`` and ``intervalMin``.

### `webapp.tiff_import.run_tiff_import`

```python
def run_tiff_import(state: ServerState, payload: Mapping[str, Any]) -> Answer
```

Write the mapping that was previewed, set the config up from it, and export.

The export is the page's own Bio2TIFF run, so [INV-10] holds: while one is live
the import is refused (409) and nothing is written.

**Args:**

- `state`: The webapp's server state.
- `payload`: The form, as `preview_tiff_import` takes it, with ``previewed``, the mapping that preview gave. A folder that now maps otherwise is refused (409), nothing written.

## `friendchip.webapp.tracking_view`

Tracking Viewer: lineage stacks, genealogy queries and frame rendering.

### `webapp.tracking_view.GROWTH_FILL_COLUMN`

```python
GROWTH_FILL_COLUMN = 'growth_rate_sliding_window'
```

The column the ``growth`` fill mode colours (and the only one smoothing applies to).

### `webapp.tracking_view.FILL_COLUMN_CANDIDATES`

```python
FILL_COLUMN_CANDIDATES = ...
```

Columns a cell can be coloured by, in menu order (the JS ``FILL_LABELS`` mirror it).

### `webapp.tracking_view.SIGNED_FILL_COLUMNS`

```python
SIGNED_FILL_COLUMNS = frozenset({GROWTH_FILL_COLUMN, 'growth_rate_all_windows'})
```

Rates that can be negative: drawn on the diverging (shrink-red) ramp.

### `webapp.tracking_view.ROW_COLUMN_ORDER`

```python
ROW_COLUMN_ORDER = ...
```

Payload rows list these first (when present), then every other column in table order.

### `webapp.tracking_view.ROW_LIMIT`

```python
ROW_LIMIT = 1500
```

### `webapp.tracking_view.NEUTRAL_HEX`

```python
NEUTRAL_HEX = '#808080'
```

### `webapp.tracking_view.SHRINK_HEX`

```python
SHRINK_HEX = '#8b0000'
```

### `webapp.tracking_view.NO_VALUE_SIGNED_RGB`

```python
NO_VALUE_SIGNED_RGB = (70, 70, 70)
```

### `webapp.tracking_view.NO_VALUE_RGB`

```python
NO_VALUE_RGB = (24, 24, 24)
```

### `webapp.tracking_view.CELL_EDGE_RGB`

```python
CELL_EDGE_RGB = (214, 28, 118)
```

### `webapp.tracking_view.SELECTED_RGB`

```python
SELECTED_RGB = (255, 214, 0)
```

### `webapp.tracking_view.SELECTED_EDGE_RGB`

```python
SELECTED_EDGE_RGB = (255, 60, 40)
```

### `webapp.tracking_view.LINEAGE_WASH_RGB`

```python
LINEAGE_WASH_RGB = (30, 144, 255)
```

### `webapp.tracking_view.LINEAGE_EDGE_RGB`

```python
LINEAGE_EDGE_RGB = (186, 222, 255)
```

### `webapp.tracking_view.SUBTREE_RGB_PAIRS`

```python
SUBTREE_RGB_PAIRS = ...
```

(fill, outline) per daughter subtree, cycling: magenta, green, orange, purple.

### `webapp.tracking_view.discover_viewer_datasets`

```python
def discover_viewer_datasets(source_dir: Path | str) -> list[Any]
```

Every viewable stack under ``<source_dir>/Tracking``, then two-strain overlays.

Positions (``Pos*``) and channel directories are visited in code-point order. A
channel with ``lineage/<h5>`` directly is one unsplit stack; otherwise each of its
sub-directories with ``lineage/<h5>`` is one split stack. Per position, a split
label present for exactly two fluorescence channels — any names, it used to be
the literal ``GFP`` and ``mCherry`` — also gets an overlay, its
channels in the position's cell-type order (`channel_display_order`: the
prototroph first). Ids ``d0, d1, …`` are consecutive in creation order; a stack
or overlay that cannot be built is skipped without taking one.

**Args:**

- `source_dir`: The experiment's source directory; ``Tracking/`` under it is walked and its sample sheet read for the cell-type order. An absent ``Tracking/`` gives an empty list.

### `webapp.tracking_view.LineageStack`

```python
class LineageStack
    # constructor: __init__(
    dataset_id: str,
    lineage_dir: Path | str,
    h5_path: Path | str,
    csv_path: Path | str | None,
    pos: str = '',
    channel: str = '',
    split: str = '',
    *,
    smooth: bool = True,
    smooth_window: int = 3,
    smooth_method: str = 'moving_average',
    smooth_min_periods: int = 1,
) -> None
```

One channel (and split) of one position: a label stack and its lineage table.

Construction opens the h5 for its shape and reads only the table's header; the
table itself, its genealogy and the per-cell value lookups are built on first use
and kept for the object's lifetime.

#### `webapp.tracking_view.LineageStack.frame_index`

```python
@cached_property
frame_index: FrameIndex
```

*No docstring.*

#### `webapp.tracking_view.LineageStack.display_name`

```python
@property
display_name: str
```

*No docstring.*

#### `webapp.tracking_view.LineageStack.has_growth_column`

```python
def has_growth_column() -> bool
```

*No docstring.*

#### `webapp.tracking_view.LineageStack.fill_columns`

```python
def fill_columns() -> list[str]
```

*No docstring.*

#### `webapp.tracking_view.LineageStack.growth_count_if_built`

```python
def growth_count_if_built() -> int
```

The growth values' cell count, or 0 while they have not been built.

#### `webapp.tracking_view.LineageStack.descriptor`

```python
def descriptor() -> dict[str, Any]
```

*No docstring.*

#### `webapp.tracking_view.LineageStack.table`

```python
def table() -> Any
```

The lineage table, id columns numeric and ``trackID`` in label-stack ids.

#### `webapp.tracking_view.LineageStack.rows_at_frame`

```python
def rows_at_frame(frame_number: int) -> Any
```

*No docstring.*

#### `webapp.tracking_view.LineageStack.rows_of_track`

```python
def rows_of_track(track: Any) -> Any
```

*No docstring.*

#### `webapp.tracking_view.LineageStack.genealogy`

```python
def genealogy() -> dict[str, dict[int, Any]]
```

``daughters`` (track → ascending ids), ``lineage_of``, ``members``.

Read from the distinct (trackID, lineageID, d1, d2) rows in table order: a
later row overwrites ``lineage_of``, a track listed under two lineages is a
member of both, and ``daughters`` keeps the order in which each mother first
gained a daughter.

#### `webapp.tracking_view.LineageStack.daughter_subtrees`

```python
def daughter_subtrees(track: Any) -> list[list[int]]
```

One pre-order walk per direct daughter (ascending), each with its own
visited set, so a cycle cannot loop and a shared descendant shows in both.

#### `webapp.tracking_view.LineageStack.lineage_members`

```python
def lineage_members(track: Any) -> list[int]
```

Every track of ``track``'s lineage (ascending, itself included).

#### `webapp.tracking_view.LineageStack.value_at`

```python
def value_at(column: str, track: Any, frame: Any) -> float | None
```

The displayed value of ``column`` for label ``track`` on stack plane ``frame``.

#### `webapp.tracking_view.LineageStack.value_stats`

```python
def value_stats(column: str) -> dict[str, Any]
```

mean / sd (population) / count / min / max of the displayed values.

### `webapp.tracking_view.ChannelPairOverlay`

```python
class ChannelPairOverlay
    # constructor: __init__(dataset_id: str, first: LineageStack, second: LineageStack) -> None
```

The two strain stacks of one position and split, drawn as one picture.

``first`` and ``second`` are in the position's cell-type order (the prototroph
first, `discover_viewer_datasets`): the first draws over the second where both
drew a cell and is the default focus. Any fluorophores — it was GFP over
mCherry by name. It owns no table: rows come from the two
children (tagged with a ``channel`` column), and every per-cell question is
asked of the child that drew the cell.

#### `webapp.tracking_view.ChannelPairOverlay.stacks`

```python
@property
stacks: list[tuple[str, LineageStack]]
```

``[(channel name, stack)]`` in draw order.

#### `webapp.tracking_view.ChannelPairOverlay.frame_index`

```python
@property
frame_index: FrameIndex
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.display_name`

```python
@property
display_name: str
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.channel_stack`

```python
def channel_stack(channel: Any) -> LineageStack | None
```

The child for a channel spelling, or None.

#### `webapp.tracking_view.ChannelPairOverlay.has_growth_column`

```python
def has_growth_column() -> bool
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.fill_columns`

```python
def fill_columns() -> list[str]
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.descriptor`

```python
def descriptor() -> dict[str, Any]
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.rows_at_frame`

```python
def rows_at_frame(frame_number: int) -> Any
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.rows_of_track`

```python
def rows_of_track(track: Any, channel: Any = '') -> Any
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.daughter_subtrees`

```python
def daughter_subtrees(track: Any, channel: Any = '') -> list[list[int]]
```

*No docstring.*

#### `webapp.tracking_view.ChannelPairOverlay.lineage_members`

```python
def lineage_members(track: Any, channel: Any = '') -> list[int]
```

*No docstring.*

### `webapp.tracking_view.ViewerSession`

```python
class ViewerSession
    # constructor: __init__(
    datasets: Sequence[Any],
    source_dir: Path | None = None,
    preload: bool = True,
) -> None
```

The datasets of one experiment, as the Tracking Viewer's endpoints see them.

``source_dir`` is read back by the server to decide whether a cached session
still belongs to the configured experiment.

#### `webapp.tracking_view.ViewerSession.dataset`

```python
def dataset(dataset_id: str) -> Any
```

*No docstring.*

#### `webapp.tracking_view.ViewerSession.datasets_payload`

```python
def datasets_payload() -> dict[str, Any]
```

*No docstring.*

#### `webapp.tracking_view.ViewerSession.preload_dataset`

```python
def preload_dataset(dataset_id: str) -> dict[str, Any]
```

Hold one dataset's planes in memory (reloading if its h5 changed on disk).

#### `webapp.tracking_view.ViewerSession.plane_arrays`

```python
def plane_arrays(dataset: Any, index: Any) -> tuple[Any, Any]
```

(image or None, labels) of one plane; for a pair, both as per-channel dicts.

#### `webapp.tracking_view.ViewerSession.display_window`

```python
def display_window(dataset_id: str, channel: str, index: int, image: Any) -> Any
```

The plane's (lo, hi) stretch window, cached per (dataset, channel, plane).

#### `webapp.tracking_view.ViewerSession.plane_rows_payload`

```python
def plane_rows_payload(dataset_id: str, frame: Any) -> dict[str, Any]
```

*No docstring.*

#### `webapp.tracking_view.ViewerSession.track_detail_payload`

```python
def track_detail_payload(
    dataset_id: str,
    track_id: Any,
    channel: Any = '',
) -> dict[str, Any]
```

*No docstring.*

#### `webapp.tracking_view.ViewerSession.pixel_payload`

```python
def pixel_payload(dataset_id: str, frame: Any, x: Any, y: Any) -> dict[str, Any]
```

*No docstring.*

#### `webapp.tracking_view.ViewerSession.lineage_tree`

```python
def lineage_tree(dataset_id: str, track_id: int | None = None) -> dict[str, Any]
```

*No docstring.*

### `webapp.tracking_view.render_viewer_png`

```python
def render_viewer_png(
    session: ViewerSession,
    dataset_id: str,
    frame: Any,
    *,
    track_id: Any = None,
    fill_mode: str = 'growth',
    show_image: bool = True,
    mask_fill: bool = True,
    mask_borders: bool = True,
    daughter_tracks: bool = True,
    lineage_tracks: bool = False,
    alpha: Any = 0.35,
    selected_channel: Any = '',
    show_centroids: bool = False,
) -> bytes
```

One stack plane drawn as PNG bytes (see the module docstring for the layers).

**Args:**

- `session`: The viewer session holding the discovered datasets.
- `dataset_id`: The dataset's id (``d0``, ``d1``, …), a stack or a pair overlay.
- `frame`: The plane as a stack index (not a frame number), clamped into range; unparseable reads as 0.
- `track_id`: The selected track's id; falsy selects nothing.
- `fill_mode`: The cell fill: ``random`` (hashed colours), ``growth``, or a numeric table column; falls back to growth, then random, when the data lacks it.
- `show_image`: Draw the stretched image under the masks; without it the fill is opaque on black.
- `mask_fill`: Fill each cell with its colour.
- `mask_borders`: Draw cell outlines.
- `daughter_tracks`: Highlight the selected track's daughter subtrees.
- `lineage_tracks`: Wash every member of the selected track's lineage.
- `alpha`: Fill opacity, 0 to 1 (clamped), over the image.
- `selected_channel`: On a pair overlay, the channel the selected track belongs to (any case); blank or unknown means the first channel. Ignored for a single stack.
- `show_centroids`: Stamp a dot at each cell centroid, the selected track's in red.

### `webapp.tracking_view.lineage_tree_payload`

```python
def lineage_tree_payload(dataset: Any, track_id: int | None = None) -> dict[str, Any]
```

Cladogram trees: one per single stack, a pair's two in its draw order.

**Args:**

- `dataset`: A discovered dataset (a stack or a pair overlay).
- `track_id`: Keep only this track's lineage in each tree (a tree with none of it comes back empty); None lays out every track.

## `friendchip.webapp.training_pairs`

Hand-corrected masks, saved as training pairs for Omnipose.

### `webapp.training_pairs.TRAINING_DIR_NAME`

```python
TRAINING_DIR_NAME = 'Segmentation_training'
```

The folder of the pairs, in the experiment folder.

### `webapp.training_pairs.MIN_LOOSE_PIECE_PX`

```python
MIN_LOOSE_PIECE_PX = 30
```

A piece that came loose from its cell stays, as a cell of its own, from this many pixels on: the smallest mask a run keeps at the default ``min_size``.

### `webapp.training_pairs.MAX_LABELS`

```python
MAX_LABELS = 65535
```

The most labels a 16-bit image holds.

### `webapp.training_pairs.STARTS`

```python
STARTS = ('saved', 'preview')
```

What a correction can start from.

### `webapp.training_pairs.CorrectionRefused`

```python
class CorrectionRefused(ValueError)
```

Why a correction was not opened, saved or deleted, in words for the page.

### `webapp.training_pairs.PairExists`

```python
class PairExists(CorrectionRefused)
    # constructor: __init__(pair: TrainingPair) -> None
```

A save that would replace a pair the page has not opened.

**Args:**

- `pair`: The pair that is there.

### `webapp.training_pairs.encode_labels`

```python
def encode_labels(labels: np.ndarray) -> str
```

``labels`` as text: their 16-bit values, low byte first, in base64.

Not an image file: a browser reads one back in 8 bits, which merges labels.

**Args:**

- `labels`: Two axes of 16-bit labels.

### `webapp.training_pairs.decode_labels`

```python
def decode_labels(text: Any, shape: tuple[int, int]) -> np.ndarray
```

The labels `encode_labels` wrote; `CorrectionRefused` when they are not.

**Args:**

- `text`: The encoded labels, as the page sent them.
- `shape`: The height and width of the frame.

### `webapp.training_pairs.image_digest`

```python
def image_digest(image: np.ndarray) -> str
```

A hash of the pixels, their type and the image's shape.

**Args:**

- `image`: The image or the labels.

### `webapp.training_pairs.CleanLabels`

```python
@dataclass(frozen=True)
class CleanLabels
    # constructor: __init__(
    labels: np.ndarray,
    links: Links,
    cells: int,
    pieces_kept: int,
    pieces_dropped: int,
    links_dropped: int,
) -> None
```

Fields:

```python
labels: np.ndarray
links: Links
cells: int
pieces_kept: int
pieces_dropped: int
links_dropped: int
```

Labels ready for training, and what `clean_labels` changed to get there.

### `webapp.training_pairs.clean_labels`

```python
def clean_labels(labels: np.ndarray, links: Collection[tuple[int, int]]) -> CleanLabels
```

One label for each connected piece, numbered 1, 2, … without a gap.

The rule: the largest piece of a label stays, whatever its size. A loose piece, one
that touches the rest of its label nowhere, corners included, becomes a cell of its
own from ``MIN_LOOSE_PIECE_PX`` pixels on, and background below that. The cells keep
their order; loose pieces come after them.

A link holds between two labels where they touch, as Omnipose reads it, so one
between labels that do not touch is dropped.

**Args:**

- `labels`: The labels as edited.
- `links`: Pairs of labels that are parts of one cell.

### `webapp.training_pairs.TrainingPair`

```python
@dataclass(frozen=True)
class TrainingPair
    # constructor: __init__(directory: Path, stem: str, record: Mapping[str, Any]) -> None
```

Fields:

```python
directory: Path
stem: str
record: Mapping[str, Any]
```

A saved pair: where it is and what its record says.

#### `webapp.training_pairs.TrainingPair.position`

```python
@property
position: str
```

The position, as its folder is named.

#### `webapp.training_pairs.TrainingPair.channel`

```python
@property
channel: str
```

The channel, as its folder is named.

#### `webapp.training_pairs.TrainingPair.frame`

```python
@property
frame: int
```

The frame number.

#### `webapp.training_pairs.TrainingPair.saved`

```python
@property
saved: str
```

When it was saved, which also tells one save of it from the next.

#### `webapp.training_pairs.TrainingPair.files`

```python
def files() -> tuple[Path, Path, Path, Path]
```

The image, the labels, the links and the record.

#### `webapp.training_pairs.TrainingPair.summary`

```python
def summary() -> dict[str, Any]
```

What the page lists of it.

### `webapp.training_pairs.list_pairs`

```python
def list_pairs(root: Path) -> tuple[list[TrainingPair], list[str]]
```

The saved pairs of an experiment, and the records that could not be read.

**Args:**

- `root`: The experiment folder.

### `webapp.training_pairs.read_pair`

```python
def read_pair(pair: TrainingPair) -> tuple[np.ndarray, np.ndarray, Links]
```

The image, the labels and the links of ``pair``, as they are on disk.

**Args:**

- `pair`: The pair, from `list_pairs`.

### `webapp.training_pairs.OpenCorrection`

```python
@dataclass(frozen=True)
class OpenCorrection
    # constructor: __init__(
    image: np.ndarray,
    labels: np.ndarray | None,
    links: Links,
    digest: str,
    saved: str | None,
    rim: int = 0,
) -> None
```

Fields:

```python
image: np.ndarray
labels: np.ndarray | None
links: Links
digest: str
saved: str | None
rim: int = 0  # The width of the frame's rim: a run leaves out every cell that touches it.
```

A frame to correct: its image, the labels to start from and their links.

### `webapp.training_pairs.open_correction`

```python
def open_correction(
    config: Mapping[str, Any],
    segmentation: Mapping[str, Any],
    position: str,
    channel: str,
    frame: int,
    *,
    start: str,
    digest: str | None = None,
) -> OpenCorrection
```

A frame to correct, from its saved mask or for the preview the page shows.

**Args:**

- `config`: The open config.
- `segmentation`: The page's segmentation settings.
- `position`: The position.
- `channel`: The channel.
- `frame`: The frame; one with no image is refused.
- `start`: ``"saved"`` for the saved mask, ``"preview"`` for the labels that the page already holds, which are not sent again.
- `digest`: The preview's `image_digest`. Labels of another image are refused.

### `webapp.training_pairs.open_pair`

```python
def open_pair(
    config: Mapping[str, Any],
    position: str,
    channel: str,
    frame: int,
) -> OpenCorrection
```

A saved pair to correct further, with its own image and not the frame's of today.

**Args:**

- `config`: The open config.
- `position`: The position.
- `channel`: The channel.
- `frame`: The frame.

### `webapp.training_pairs.save_correction`

```python
def save_correction(
    config: Mapping[str, Any],
    segmentation: Mapping[str, Any],
    position: str,
    channel: str,
    frame: int,
    *,
    labels: Any,
    links: Collection[tuple[int, int]],
    start: str,
    digest: str,
    replaces: str | None,
) -> tuple[TrainingPair, CleanLabels]
```

Save corrected labels with their image as the training pair of the frame.

Raises `PairExists` when the frame has a pair other than the one ``replaces``
names, and `CorrectionRefused` when the image is no longer the one corrected.

**Args:**

- `config`: The open config.
- `segmentation`: The page's segmentation settings.
- `position`: The position.
- `channel`: The channel.
- `frame`: The frame.
- `labels`: The corrected labels, as `encode_labels` writes them.
- `links`: Pairs of labels that are parts of one cell.
- `start`: What the correction started from, one of ``STARTS``.
- `digest`: The `image_digest` that opening the frame gave.
- `replaces`: When the pair that this save replaces was saved; None for a new one.

### `webapp.training_pairs.delete_pair`

```python
def delete_pair(
    config: Mapping[str, Any],
    position: str,
    channel: str,
    frame: int,
) -> None
```

Delete the pair of a frame, and the folders this leaves empty.

**Args:**

- `config`: The open config.
- `position`: The position.
- `channel`: The channel.
- `frame`: The frame.
