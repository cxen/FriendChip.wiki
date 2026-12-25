# API: Runner helpers

*Generated from the source (v1.6.0, commit `v1.6.0`) by `scripts/build_api_wiki.py`. Do not edit this page: edit the docstring and republish.*

The public names of `friendchip.runners._helpers`, by submodule. Each links to its full entry in the Developer reference, which also lists the underscore helpers.

## [`back_wall`](Dev-Helpers-back_wall)

Where a chamber's walls sit inside its crop.

| Name | Summary |
|---|---|
| [`BACK_WALL_MAX_PX`](Dev-Helpers-back_wall#_helpersback_wall_max_px) | The largest buffer, either way, read as a wall: drawn crops measure -8 to +13 px; past this a reading is a cell front or a feature in the substrate, not the wall. |
| [`BACK_WALL_METHOD`](Dev-Helpers-back_wall#_helpersback_wall_method) | The method's name, in every record: a changed method re-measures. |
| [`BackWall`](Dev-Helpers-back_wall#_helpersbackwall) | One chamber's reading. |
| [`ChamberAnchor`](Dev-Helpers-back_wall#_helperschamberanchor) | Everything a depth needs from the crop: which edge opens, the crop's height and the back-wall buffer, all in pixels of the turned frame. |
| [`ChamberWindow`](Dev-Helpers-back_wall#_helperschamberwindow) | Whole pixels of the crop past each wall, which the density disks leave out: ``top`` / ``bottom`` rows and ``left`` / ``right`` columns. |
| [`SideWall`](Dev-Helpers-back_wall#_helperssidewall) | One side wall's reading: how far the crop's side edge lies past the wall (negative: the crop stops inside the chamber), 0 when unmeasured. |
| [`anchor_record`](Dev-Helpers-back_wall#_helpersanchor_record) | An anchor as a stage's record holds it: ``[side, crop height]`` while the wall is unmeasured, exactly what a record held before the wall was measured, and ``[side, crop height, buffer]`` once it is, so a measured buffer (0 included) reads every earlier record as stale and an unmeasured one does not. |
| [`back_wall_record_path`](Dev-Helpers-back_wall#_helpersback_wall_record_path) | Where *pos_name*'s reading is cached: its image's ``meta/``, a chamber's file named for the chamber (two chambers of one image have their own crops). |
| [`chamber_anchor`](Dev-Helpers-back_wall#_helperschamber_anchor) | `_chamber_orientation` with the back-wall buffer: everything a reported depth needs (`scope._opening_depth_um`). |
| [`chamber_anchors_record`](Dev-Helpers-back_wall#_helperschamber_anchors_record) | Every cropped position's MEASURED anchor (`anchor_record`), for a stage whose depths pool positions it does not list (partner_effect); empty while no wall is measured. |
| [`chamber_frames`](Dev-Helpers-back_wall#_helperschamber_frames) | ``{position: (chamber bounds, frame shape)}`` where the crop runs past a wall. |
| [`chamber_window`](Dev-Helpers-back_wall#_helperschamber_window) | The pixels of *pos_name*'s crop past its back and side walls, which the density disks leave out. |
| [`cropped_positions`](Dev-Helpers-back_wall#_helperscropped_positions) | Every position the config draws a crop for, sorted by name. |
| [`measure_back_walls`](Dev-Helpers-back_wall#_helpersmeasure_back_walls) | Measure each position's back wall where its record is missing or stale, and write the record. |
| [`side_from_profile`](Dev-Helpers-back_wall#_helpersside_from_profile) | Read one side wall's buffer from a per-column texture profile, as `wall_from_profile` reads the back wall: walking in from the substrate, the first column through the midpoint between the outside's level and the chamber's (its central half of columns), bounded by `BACK_WALL_MAX_PX`. |
| [`wall_from_profile`](Dev-Helpers-back_wall#_helperswall_from_profile) | Read the back-wall buffer from a per-row texture profile. |
| [`walls_recorded`](Dev-Helpers-back_wall#_helperswalls_recorded) | Whether *pos_name* has a current walls' record, which `chamber_window` reads: without one its window is the whole crop because nobody measured, not because the crop holds no margin. |

## [`cleanup`](Dev-Helpers-cleanup)

Remove what an abnormally killed run left behind, and macOS junk files.

| Name | Summary |
|---|---|
| [`friendchip_tempdir`](Dev-Helpers-cleanup#_helpersfriendchip_tempdir) | ``tempfile.mkdtemp`` with the creating PID in the directory name. |

## [`colour`](Dev-Helpers-colour)

CSS colour parsing — the ONE door for reading a colour string.

| Name | Summary |
|---|---|
| [`colour_rgba`](Dev-Helpers-colour#_helperscolour_rgba) | `parse_colour` with a fallback to opaque white, said out loud. |
| [`format_colour_hex`](Dev-Helpers-colour#_helpersformat_colour_hex) | ``#RRGGBB``, or ``#RRGGBBAA`` when the colour is not fully opaque. |
| [`parse_colour`](Dev-Helpers-colour#_helpersparse_colour) | ``(r, g, b, a)`` in 0-1 from any CSS colour form, ``None`` if unreadable. |

## [`compute`](Dev-Helpers-compute)

Adaptive hardware sizing for compute-heavy stages: GPU/RAM probing, the probe→size→cap execution planner, per-worker VRAM/CPU caps, and the per-stage budget calibration table.

| Name | Summary |
|---|---|
| [`GpuExecutionPlan`](Dev-Helpers-compute#_helpersgpuexecutionplan) | Resolved execution plan for a GPU-capable stage. |
| [`LINEAGE_BUDGET`](Dev-Helpers-compute#_helperslineage_budget) | lineage's GPU use is cuCIM regionprops over one (mask, intensity) plane pair at a time, so its device footprint is a few planes plus per-frame property tables. |
| [`SEGMENTATION_BUDGET`](Dev-Helpers-compute#_helperssegmentation_budget) |  |
| [`TRACKING_BUDGET`](Dev-Helpers-compute#_helperstracking_budget) |  |
| [`gpu_fft_module`](Dev-Helpers-compute#_helpersgpu_fft_module) | ``cupy`` when this process can compute on the device, else ``None``. |

## [`dashboard`](Dev-Helpers-dashboard)

Live terminal dashboard for ``run_jobs_parallel``.

| Name | Summary |
|---|---|
| [`LiveDashboard`](Dev-Helpers-dashboard#_helperslivedashboard) | Job-progress tracking, plus an optional rich ``Live`` terminal overlay. |
| [`active_snapshot`](Dev-Helpers-dashboard#_helpersactive_snapshot) | Progress of the running dispatch, for an out-of-band consumer (the webapp). |
| [`enable_headless_progress`](Dev-Helpers-dashboard#_helpersenable_headless_progress) | Track job progress even with no terminal, for :func:`active_snapshot`. |
| [`job_progress`](Dev-Helpers-dashboard#_helpersjob_progress) | Bind this thread's :func:`report_job_progress` calls to one job's counter. |
| [`make_dashboard`](Dev-Helpers-dashboard#_helpersmake_dashboard) | Return a ``LiveDashboard`` when enabled for this invocation, else ``None``. |
| [`report_job_progress`](Dev-Helpers-dashboard#_helpersreport_job_progress) | Report intra-job progress (``done`` of ``total``) from inside a worker. |

## [`density`](Dev-Helpers-density)

Partner and own-channel density around a cell: the one implementation.

| Name | Summary |
|---|---|
| [`ChamberFrame`](Dev-Helpers-density#_helperschamberframe) | ``(chamber bounds, frame shape)``: what `chamber_frames` gives a position. |
| [`DENSITY_DEFINITION`](Dev-Helpers-density#_helpersdensity_definition) | Bump when any rule above changes; resume records fingerprint it. |
| [`DiskSampler`](Dev-Helpers-density#_helpersdisksampler) | Disk-occupancy counts at CELL CENTROIDS from row prefix sums — no field. |
| [`FrameDiskSampler`](Dev-Helpers-density#_helpersframedisksampler) | One frame's row prefix sums, sampled per radius at cell coordinates. |
| [`NeighbourhoodCounts`](Dev-Helpers-density#_helpersneighbourhoodcounts) | Exact per-cell counts at each radius, aligned with the cells passed in. |
| [`OUTSIDE_CHAMBER_RULE`](Dev-Helpers-density#_helpersoutside_chamber_rule) | The rule a lineage row is left out of every analysis by: its rounded centroid (`centroid_pixels`) lies past a measured wall, outside the pixels `chamber_bounds` keeps. |
| [`PERIMETER_DEFINITION`](Dev-Helpers-density#_helpersperimeter_definition) | How `perimeter_profile` measures a neighbourhood, for a record that stores one. |
| [`PROXIMITY_CSV_NAME`](Dev-Helpers-density#_helpersproximity_csv_name) | Written by the ``proximity`` stage beside each channel's lineage outputs. |
| [`centroid_pixels`](Dev-Helpers-density#_helperscentroid_pixels) | ``(ys, xs)`` as int64 pixel indices — the one rounding rule (``np.rint``). |
| [`chamber_bounds`](Dev-Helpers-density#_helperschamber_bounds) | The chamber's pixels in a frame, ``(row0, row1, col0, col1)`` half-open. |
| [`density_fractions`](Dev-Helpers-density#_helpersdensity_fractions) | ``(own_fraction, partner_fraction)`` at *radius*, float64, NaN = unmeasured. |
| [`disk_row_spans`](Dev-Helpers-density#_helpersdisk_row_spans) | The disk ``x² + y² <= radius²`` on a ``(2r+1)²`` grid, ``r = round(radius)``, as per-row half-widths ``(dys, half_widths)``. |
| [`distance_radius_px`](Dev-Helpers-density#_helpersdistance_radius_px) | A µm distance as the pixel radius the disk is drawn at (6 d.p., unrounded). |
| [`distance_token`](Dev-Helpers-density#_helpersdistance_token) | ``5um``, ``7p5um`` — the token for a distance in µm, in a column or a path. |
| [`interface_verdicts`](Dev-Helpers-density#_helpersinterface_verdicts) | ``{distance: {(trackID, frame): at the interface}}`` from the proximity table. |
| [`neighbourhood_counts`](Dev-Helpers-density#_helpersneighbourhood_counts) | Own (focal cell excluded) and partner counts plus disk area, per radius. |
| [`outside_chamber`](Dev-Helpers-density#_helpersoutside_chamber) | Whether each centroid lies outside the chamber (`OUTSIDE_CHAMBER_RULE`). |
| [`own_fraction_column`](Dev-Helpers-density#_helpersown_fraction_column) | The proximity table's column for the share of a cell's surroundings its own strain covers. |
| [`partner_fraction_column`](Dev-Helpers-density#_helperspartner_fraction_column) | The proximity table's column for the share of a cell's surroundings the other strain covers. |
| [`perimeter_profile`](Dev-Helpers-density#_helpersperimeter_profile) | ``(partner, both)`` pixels WITHIN each distance of each cell's own outline. |
| [`rows_outside_chamber`](Dev-Helpers-density#_helpersrows_outside_chamber) | ``(left out, reason not applied)``: which rows of a lineage table lie past a measured wall (`outside_chamber`), the one row rule every reader shares. |

## [`depth_time`](Dev-Helpers-depth_time)

Depth x time binning: a value's median per (frame, depth bin), and its group median.

| Name | Summary |
|---|---|
| [`ACTIVITY_NOTE`](Dev-Helpers-depth_time#_helpersactivity_note) | What a promoter-activity map shows, written on each; c is the reading minus the background its colour bar names. |
| [`BLEED_THROUGH_NOTE`](Dev-Helpers-depth_time#_helpersbleed_through_note) | The note every reporter figure carries: a reading in a cell also holds the other fluorophore's leak. |
| [`EDGE_CENSORED`](Dev-Helpers-depth_time#_helpersedge_censored) |  |
| [`EDGE_FOUND`](Dev-Helpers-depth_time#_helpersedge_found) | ``edge_status`` values: an edge found; growth never falls to half within the measured depth (depth NaN, never the chamber length); too few populated bins in the mouth band; a mouth-band rate at or below zero (half of it means nothing); no populated bin in the frame at all. |
| [`EDGE_HALF_FRACTION`](Dev-Helpers-depth_time#_helpersedge_half_fraction) | The growth edge is where the growth rate falls to this fraction of the mouth-band rate. |
| [`EDGE_NO_DATA`](Dev-Helpers-depth_time#_helpersedge_no_data) |  |
| [`EDGE_NO_GROWTH`](Dev-Helpers-depth_time#_helpersedge_no_growth) |  |
| [`EDGE_NO_MOUTH`](Dev-Helpers-depth_time#_helpersedge_no_mouth) |  |
| [`GROWTH_RATE_COLUMN`](Dev-Helpers-depth_time#_helpersgrowth_rate_column) | The growth column `promoter_activity` reads by default: the per-window rate (ln units, per hour) the maps draw. |
| [`MAP_EXIT_SPEED`](Dev-Helpers-depth_time#_helpersmap_exit_speed) | The speed toward the exit's value name in a depth bin table: `depth_time_bins` names its columns ``exit_speed_median`` and ``exit_speed_n``. |
| [`MAP_GROWTH`](Dev-Helpers-depth_time#_helpersmap_growth) | The growth value's name in the depth x time table and figures. |
| [`MATURATION_NOTE`](Dev-Helpers-depth_time#_helpersmaturation_note) | The reporter-onset caveat every promoter-activity map carries, in a few words: the two fluorescent proteins mature at different speeds, and how much depends on the green variant; the published times are on the wiki's How to interpret. |
| [`MIN_CELLS_PER_BIN`](Dev-Helpers-depth_time#_helpersmin_cells_per_bin) | Fewest measured cell-frames for one position's (frame, depth bin) median to be shown. |
| [`MOUTH_BAND_UM`](Dev-Helpers-depth_time#_helpersmouth_band_um) | How deep (µm) the mouth band reaches past the shallowest populated bin of a frame. |
| [`MOUTH_MIN_BINS`](Dev-Helpers-depth_time#_helpersmouth_min_bins) | Fewest populated bins in the mouth band for a growth edge to be measured. |
| [`NOT_REPORTER_VALUES`](Dev-Helpers-depth_time#_helpersnot_reporter_values) | The values measured from the masks and tracks alone, never a reporter reading: a reporter-only exclusion (``reporter_excluded``) leaves a position's reporter values out of a group median, never these. |
| [`PEAK_AT_DEEPEST`](Dev-Helpers-depth_time#_helperspeak_at_deepest) |  |
| [`PEAK_FOUND`](Dev-Helpers-depth_time#_helperspeak_found) | ``peak_status`` values: a peak inside the measured depth; the maximum is in the deepest populated bin, so the true peak may lie deeper; no populated bin. |
| [`PEAK_NO_DATA`](Dev-Helpers-depth_time#_helperspeak_no_data) |  |
| [`STEADY_CENSORED`](Dev-Helpers-depth_time#_helperssteady_censored) |  |
| [`STEADY_FOUND`](Dev-Helpers-depth_time#_helperssteady_found) | ``steady_status`` values of a split's steady-state depth: a median over the recorded steady frames; censored (at least half of those frames are); the record has no steady interval in the split; it has steady frames but none with a value; no record for this panel (data_quality not run). |
| [`STEADY_NONE`](Dev-Helpers-depth_time#_helperssteady_none) |  |
| [`STEADY_NOT_ASSESSED`](Dev-Helpers-depth_time#_helperssteady_not_assessed) |  |
| [`STEADY_NO_VALUE`](Dev-Helpers-depth_time#_helperssteady_no_value) |  |
| [`STORED_SIGNAL_NOTE`](Dev-Helpers-depth_time#_helpersstored_signal_note) | Where cells stop growing they stop diluting their fluorescent protein, so a reporter map there shows protein made earlier, not what is made now. |
| [`along_track_rate`](Dev-Helpers-depth_time#_helpersalong_track_rate) | Per row: d(value)/dt along the row's own track, on the rows' own times. |
| [`depth_bin_centre`](Dev-Helpers-depth_time#_helpersdepth_bin_centre) | The centre (µm) of the anchored bin each depth falls in. |
| [`depth_time_bins`](Dev-Helpers-depth_time#_helpersdepth_time_bins) | Per (frame, depth bin): each value's median and how many cell-frames gave it. |
| [`depth_time_panels`](Dev-Helpers-depth_time#_helpersdepth_time_panels) | ``[(key, title, rows)]``: the panels of one (channel, value) depth x time view. |
| [`group_depth_time_median`](Dev-Helpers-depth_time#_helpersgroup_depth_time_median) | Per (group, frame, depth bin): the median over the group's positions. |
| [`growth_edge_depth`](Dev-Helpers-depth_time#_helpersgrowth_edge_depth) | Per frame: the depth where growth falls to half the mouth-band rate. |
| [`map_activity_value`](Dev-Helpers-depth_time#_helpersmap_activity_value) | One reporter's promoter-activity value name against one background. |
| [`map_activity_values`](Dev-Helpers-depth_time#_helpersmap_activity_values) | One reporter's promoter-activity value names, one per `REPORTER_BACKGROUNDS` entry, in that order (`map_activity_value` names each). |
| [`map_reporter_value`](Dev-Helpers-depth_time#_helpersmap_reporter_value) | One reporter's depth x time value name against one background. |
| [`map_reporter_values`](Dev-Helpers-depth_time#_helpersmap_reporter_values) | One reporter's depth x time value names, one per `REPORTER_BACKGROUNDS` entry. |
| [`panel_position_counts`](Dev-Helpers-depth_time#_helperspanel_position_counts) | ``{level label: positions}``: how many positions a grouped panel of *value* is the median of, after the gate and, for a reporter value, the reporter-only exclusions (`_left_out_for`). |
| [`promoter_activity`](Dev-Helpers-depth_time#_helperspromoter_activity) | Per cell-frame: dc/dt + λc, one reporter's promoter activity per unit volume. |
| [`reporter_peak_depth`](Dev-Helpers-depth_time#_helpersreporter_peak_depth) | Per frame: the depth bin of a reporter's maximum. |
| [`steady_state_depth`](Dev-Helpers-depth_time#_helperssteady_state_depth) | One split's steady-state depth: the median over its recorded steady frames. |

## [`divisions`](Dev-Helpers-divisions)

Division validation: is a recorded division a real one?

| Name | Summary |
|---|---|
| [`DIVISION_CHECKS`](Dev-Helpers-divisions#_helpersdivision_checks) | `division_check` values carried on each dividing track. |
| [`DIVISION_COUNT_COLUMNS`](Dev-Helpers-divisions#_helpersdivision_count_columns) | Per-position/level count columns of the validation, summed when pooling. |
| [`DIVISION_FAIL_COLUMNS`](Dev-Helpers-divisions#_helpersdivision_fail_columns) | The three criteria's per-division fail flags (a verdict's ``division_fail_*``) and the count column each is summed into. |
| [`DIVISION_LINEAGE_COLUMNS`](Dev-Helpers-divisions#_helpersdivision_lineage_columns) | The lineage-table columns validation reads: the mask label and bounding box of each row, and the daughters each dividing track names. |
| [`DIVISION_MASK_FILE`](Dev-Helpers-divisions#_helpersdivision_mask_file) | The mask stack the lineage table's ``labelID`` indexes (lineage writes it beside `TRACK_STACK_H5_NAME`). |
| [`LARGE_DAUGHTER_MIN_SHARE`](Dev-Helpers-divisions#_helperslarge_daughter_min_share) |  |
| [`SMALL_DAUGHTER_MAX_SHARE`](Dev-Helpers-divisions#_helperssmall_daughter_max_share) | A recorded division whose smaller daughter is under this share of the mother's area and whose larger daughter is at or above `LARGE_DAUGHTER_MIN_SHARE` of it (areas at each daughter's first frame, the mother's at its last) is REPORTED apart, in counts and shares beside the raw and validated ones. |
| [`division_refusal`](Dev-Helpers-divisions#_helpersdivision_refusal) | Decide, per (channel, level), whether the division metrics may be read. |
| [`division_validation_counts`](Dev-Helpers-divisions#_helpersdivision_validation_counts) | Validation counts over one group's recorded divisions. |
| [`pooled_keep_fraction`](Dev-Helpers-divisions#_helperspooled_keep_fraction) | The keep fraction of pooled counts: validated ÷ checked, NaN where none was checked. |
| [`small_daughter_divisions`](Dev-Helpers-divisions#_helperssmall_daughter_divisions) | The mothers whose recorded division has the small-daughter shape. |
| [`validate_divisions`](Dev-Helpers-divisions#_helpersvalidate_divisions) | Check every recorded division in one lineage table against its mask stack. |

## [`factors`](Dev-Helpers-factors)

Experiment factors: the treatments a sample sheet gives each position.

| Name | Summary |
|---|---|
| [`ANY_CHANNEL`](Dev-Helpers-factors#_helpersany_channel) | Channel wildcard in an :class:`ExcludedPairs` set: a declared exclusion is the WHOLE position, both strains, whatever a table calls its channels. |
| [`AXIS_FACTOR_COLUMN`](Dev-Helpers-factors#_helpersaxis_factor_column) | Column naming the factor each row's level came from — ``Antibiotic_uM``, ``Medium``, ``Cm``. |
| [`CELL_IDENTITY_RECORD`](Dev-Helpers-factors#_helperscell_identity_record) | The identity record: what the sample sheet says each (position, channel) IS — strain, Culture word, folded role, and the colour/label the pipeline draws it with — written once beside `factors.json` so readers that cannot import FriendChip (the notebooks, the warehouse) read the door's answer instead of re-parsing the sheet. |
| [`CELL_TYPE_COLOUR_COLUMN`](Dev-Helpers-factors#_helperscell_type_colour_column) | Its colour, carried through the replicate collapse (which drops the channel). |
| [`CELL_TYPE_COLUMN`](Dev-Helpers-factors#_helperscell_type_column) | The column a STUDY's level statistics group by: the cell type. |
| [`COUPLED_NOTE_PREFIX`](Dev-Helpers-factors#_helperscoupled_note_prefix) | How each gate's entry in ``details["sparse_gate_notes"]`` starts, so a reader printing one split's notes can tell which gate could not run. |
| [`DECLARED_FLAG_COLUMN`](Dev-Helpers-factors#_helpersdeclared_flag_column) | The two ``growth_data.csv`` columns ``growth_analysis`` stamps on every row from ``growth_analysis.excluded_positions``: the row's position was declared out of every level statistic by the user, and why. |
| [`DECLARED_REASON_COLUMN`](Dev-Helpers-factors#_helpersdeclared_reason_column) |  |
| [`DOSE_FACTOR_COLUMN`](Dev-Helpers-factors#_helpersdose_factor_column) |  |
| [`DOSE_LEVEL_COLUMN`](Dev-Helpers-factors#_helpersdose_level_column) | Each row's level of the factor its experiment binds to the ``dose`` role, and that factor's NAME: written by ``growth_aggregate`` beside ``level`` / ``axis_factor``, which carry the ``group_by`` role. |
| [`DOSE_SPLIT_COLUMN`](Dev-Helpers-factors#_helpersdose_split_column) | The ``growth_data.csv`` / aggregate column a STUDY row carries when its own experiment declared the row's split a dose split (``analysis.factors.dose_splits``); ``growth_aggregate`` re-stamps it from each member's CURRENT config, as it does the declared exclusions. |
| [`DeclaredExclusionError`](Dev-Helpers-factors#_helpersdeclaredexclusionerror) | ``growth_analysis.excluded_positions`` cannot be read as written. |
| [`DqGateVerdict`](Dev-Helpers-factors#_helpersdqgateverdict) | What :func:`drop_untrustworthy_acquisitions` decided: ``kept`` is the rows that may enter a study statistic; ``dropped`` names each acquisition (``date`` or ``date/microscope``) whose data_quality verdict is False; ``applied`` is False when the frame has no such column (an aggregate built before the verdict was stamped). |
| [`ExcludedPairs`](Dev-Helpers-factors#_helpersexcludedpairs) | :func:`sparse_channel_pairs`' ``(position, channel)`` set. |
| [`Factor`](Dev-Helpers-factors#_helpersfactor) | One named experimental axis. |
| [`FactorTable`](Dev-Helpers-factors#_helpersfactortable) | Every factor an experiment carries, plus the role bindings. |
| [`GroupAxis`](Dev-Helpers-factors#_helpersgroupaxis) | The factor an analysis groups across, resolved once for every consumer. |
| [`GroupingUnavailable`](Dev-Helpers-factors#_helpersgroupingunavailable) | The grouping axis cannot be resolved; ``reason`` says which way. |
| [`IDENTITY_COLUMNS`](Dev-Helpers-factors#_helpersidentity_columns) | The per-row identity columns a cross-experiment table carries, read from each member's `CELL_IDENTITY_RECORD`: what the cells on that (position, channel) ARE, so a reader labels, colours and groups by the cell, never by the channel name. |
| [`LEGACY_LEVEL_COLUMNS`](Dev-Helpers-factors#_helperslegacy_level_columns) | Names the grouping level has been written under on disk. |
| [`LEVEL_COLUMN`](Dev-Helpers-factors#_helperslevel_column) | The factor-neutral name a runner uses for the grouping level in its OWN in-memory frames. |
| [`LevelCoverage`](Dev-Helpers-factors#_helperslevelcoverage) | How completely the sample sheet names a level for these positions. |
| [`MIN_CELLS_PER_FRAME`](Dev-Helpers-factors#_helpersmin_cells_per_frame) | Default for ``growth_analysis.min_cells_per_frame`` (mirrors ``config/store.py``): a position x channel whose median cells per frame is below this is not a replicate of the condition. |
| [`PACK_SEP`](Dev-Helpers-factors#_helperspack_sep) | Packed multi-channel values separate on this, and only this. |
| [`POOLED`](Dev-Helpers-factors#_helperspooled) |  |
| [`POOLED_AXIS`](Dev-Helpers-factors#_helperspooled_axis) | The axis a pooled run is grouped by: one factor, one level. |
| [`POOLED_LEVEL`](Dev-Helpers-factors#_helperspooled_level) | The one level every position carries when the grouping axis is POOLED. |
| [`PartialLevelCoverage`](Dev-Helpers-factors#_helperspartiallevelcoverage) | The sample sheet names a level for SOME analysed positions but not all. |
| [`REPORTER_FLAG_COLUMN`](Dev-Helpers-factors#_helpersreporter_flag_column) | The column a per-position reporter table (the depth x time map, its edge and steady-state tables) carries: the row's position is declared out of every pooled REPORTER statistic (``acquisition.reporter_excluded_positions``); its growth rows are untouched. |
| [`ROLE_NONE_MEANS`](Dev-Helpers-factors#_helpersrole_none_means) | What setting a role to `POOLED` does, per role, worded for a user: on `group_by` it pools every level into one group, on `dose` it pools nothing and only switches the dose-response views off. |
| [`ReplicateGate`](Dev-Helpers-factors#_helpersreplicategate) | Which position x channel rows may enter a LEVEL statistic: the sparse threshold, the user's declared exclusions AND the coupling of a prototroph + auxotroph pair, carried together so no consumer can apply one and not the others. |
| [`ReporterExclusionError`](Dev-Helpers-factors#_helpersreporterexclusionerror) | ``acquisition.reporter_excluded_positions`` cannot be read as written. |
| [`SAMPLE_SHEET_NAMES`](Dev-Helpers-factors#_helperssample_sheet_names) |  |
| [`SENSITIVITY_MIN_CELLS`](Dev-Helpers-factors#_helperssensitivity_min_cells) | The second threshold the baseline-relative outputs are also read at, beside ``min_cells_per_frame`` (user 2026-11-05: "keep 20 and report the gain at 40 beside it"). |
| [`SPARSE_CHANNEL_COLUMN`](Dev-Helpers-factors#_helperssparse_channel_column) | Column ``growth_analysis`` writes on every ``growth_data.csv`` row: the median number of tracked cells per frame in that position × channel × split. |
| [`SPARSE_NOTE_PREFIX`](Dev-Helpers-factors#_helperssparse_note_prefix) |  |
| [`SparseChannelPairs`](Dev-Helpers-factors#_helperssparsechannelpairs) | :func:`sparse_channel_pairs`' answer for one split: ``pairs`` are the ``(position number, channel)`` that may not enter a level statistic — the sparse ones, the ones whose partner is (``coupled_pairs``, a subset: both channels of a coupled position are explicit pairs) and every declared position (as ``(pos, ANY_CHANNEL)``, an :class:`ExcludedPairs`) — and ``verdict`` is :func:`drop_sparse_channels`' own (``dropped`` names the sparse, ``coupled`` the coupled, ``declared`` the declared; ``applied=False`` + ``reason`` when the count could not run). |
| [`SparseChannelVerdict`](Dev-Helpers-factors#_helperssparsechannelverdict) | What :func:`drop_sparse_channels` decided. |
| [`applicable_channel_jobs`](Dev-Helpers-factors#_helpersapplicable_channel_jobs) | Split positions × channels into jobs, not-acquired skips, and real losses. |
| [`auxotroph_channel`](Dev-Helpers-factors#_helpersauxotroph_channel) | The partner channel of `prototroph_channel` — the auxotroph's — or None. |
| [`axis_column`](Dev-Helpers-factors#_helpersaxis_column) | Column name for the grouping level in an emitted table. |
| [`axis_from_factor_name`](Dev-Helpers-factors#_helpersaxis_from_factor_name) | Rebuild the grouping axis from a factor's name alone. |
| [`axis_is_numeric`](Dev-Helpers-factors#_helpersaxis_is_numeric) | Is the `level` column a usable continuous (dose) axis? |
| [`axis_label`](Dev-Helpers-factors#_helpersaxis_label) | X-axis label for the bound grouping factor. |
| [`axis_slug`](Dev-Helpers-factors#_helpersaxis_slug) | Filename token for the grouping axis itself. |
| [`axis_title_suffix`](Dev-Helpers-factors#_helpersaxis_title_suffix) | ``"Cm"`` or the factor's label — the trailing word in a "… vs X" title. |
| [`axis_vs_phrase`](Dev-Helpers-factors#_helpersaxis_vs_phrase) | ``" vs <axis>"`` to append to a title, ``""`` when the run is POOLED. |
| [`build_group_map`](Dev-Helpers-factors#_helpersbuild_group_map) | ``{position: value}`` for the bound ``group_by`` factor. |
| [`cell_group_looks`](Dev-Helpers-factors#_helperscell_group_looks) | ``{group: {"label", "color"}}`` of an experiment whose plate mixes orientations. |
| [`cell_identity`](Dev-Helpers-factors#_helperscell_identity) | ``{position: {channel: {"strain", "culture", "role"}}}`` from the sample sheet. |
| [`cell_identity_record`](Dev-Helpers-factors#_helperscell_identity_record-1) | The `CELL_IDENTITY_RECORD` content, computed from the sheet now. |
| [`cell_type_kept_whole`](Dev-Helpers-factors#_helperscell_type_kept_whole) | The cell type every row of a study's ``interface_<R>um`` table says the scope keeps over the whole chamber, as the figures' legends name it, or None (the scope line then says "partner"). |
| [`cell_type_of`](Dev-Helpers-factors#_helperscell_type_of) | Each row's cell type, the group a STUDY pools by: a swapped member's mCherry prototroph pools with the usual members' GFP prototrophs, because both are the prototroph. |
| [`cell_type_token`](Dev-Helpers-factors#_helperscell_type_token) | A cell type as it appears in a file name: ``Prototroph``, ``Auxotroph_1``, ``GFP_role_not_declared`` — readable, case kept, like the channel tokens it replaces (``tukey_GFP``). |
| [`channel_groups`](Dev-Helpers-factors#_helperschannel_groups) | *channels* as the groups `experiment_cell_groups` left in *frame*: each channel itself, or — where it was split by cell type — its groups, in the channel's place. |
| [`channel_naming_inputs`](Dev-Helpers-factors#_helperschannel_naming_inputs) | The `NamingInputs` for this experiment: the user's ``acquisition.channel_names``, every fluorophore the sample sheet's strain names spell (with its spectral family), and the channel folders an earlier export already wrote. |
| [`channel_roles`](Dev-Helpers-factors#_helperschannel_roles) | ``{position: {channel: trophic role}}`` — the fluorophore&lt;->role binding, from the sheet and nothing else (identity assignment v2). |
| [`channel_strains`](Dev-Helpers-factors#_helperschannel_strains) | ``{position: {channel: strain label}}``: which strain is on which channel. |
| [`colour_preset_for_roles`](Dev-Helpers-factors#_helperscolour_preset_for_roles) | Channel colour and label preset for one position's trophic roles. |
| [`count_only_gate`](Dev-Helpers-factors#_helperscount_only_gate) | A gate that judges the COUNT alone: no declaration, no pairing. |
| [`coupled_pairs_of`](Dev-Helpers-factors#_helperscoupled_pairs_of) | The coupled subset a :func:`sparse_channel_pairs` ``pairs`` carries (empty for any other set). |
| [`coupled_partners`](Dev-Helpers-factors#_helperscoupled_partners) | The channels of ONE position that are a prototroph + auxotroph pair, or nothing: exactly one prototroph and at least one auxotroph, each by the SAMPLE SHEET's ``Culture`` (``cells`` is one position's ``{channel: role or {"role": ...}}``), never by the fluorophore. |
| [`coupled_row_mask`](Dev-Helpers-factors#_helperscoupled_row_mask) | Per row of ``frame``: does it belong to a ``(position, channel)`` in ``coupled_pairs`` (:attr:`SparseChannelPairs.coupled_pairs`) — a row left out of level statistics only because its partner is below the gate? |
| [`coupling_armed`](Dev-Helpers-factors#_helperscoupling_armed) | Can this gate couple anything: a prototroph + auxotroph pair is bound AND a dose split is declared. |
| [`coverage_message`](Dev-Helpers-factors#_helperscoverage_message) | The one wording for a PARTIAL level coverage (see `level_coverage`). |
| [`culture_roles`](Dev-Helpers-factors#_helpersculture_roles) | ``{position: trophic roles}`` from whichever culture column the sheet has. |
| [`declared_channels`](Dev-Helpers-factors#_helpersdeclared_channels) | ``{position: fluorescence channels that hold a strain}``, from the sheet. |
| [`declared_exclusion_details`](Dev-Helpers-factors#_helpersdeclared_exclusion_details) | ``{"Pos02": reason}`` for a stage's ``details["declared_excluded"]`` — the declaration, whether or not the stage's rows held that position. |
| [`declared_exclusions`](Dev-Helpers-factors#_helpersdeclared_exclusions) | ``{position number: reason}`` from ``growth_analysis.excluded_positions``. |
| [`declared_multi_strain`](Dev-Helpers-factors#_helpersdeclared_multi_strain) | Position numbers whose metadata declares MORE THAN ONE strain. |
| [`declared_pair_mask`](Dev-Helpers-factors#_helpersdeclared_pair_mask) | Per row of ``frame``: is its position DECLARED excluded in ``pairs`` (held as ``(position, ANY_CHANNEL)``)? |
| [`declared_positions`](Dev-Helpers-factors#_helpersdeclared_positions) | ``{"<acquisition/>PosNN": reason}`` for the rows of ``frame`` the gate's declaration excludes — what a study stage names (and footnotes) when the declaration comes from each row (``gate.excluded is None``). |
| [`declared_row_mask`](Dev-Helpers-factors#_helpersdeclared_row_mask) | Per row of ``frame``: is its position declared excluded? |
| [`default_replicate_gate`](Dev-Helpers-factors#_helpersdefault_replicate_gate) | The placeholder a settings dataclass holds before ``_build_settings`` fills in the real gate: the default threshold, nothing declared, no pairing. |
| [`describe_axes`](Dev-Helpers-factors#_helpersdescribe_axes) | A human-readable candidate list — the text of the degenerate-axis warning. |
| [`detect_numeric`](Dev-Helpers-factors#_helpersdetect_numeric) | Is this column numeric, and what unit does it carry? |
| [`display_label`](Dev-Helpers-factors#_helpersdisplay_label) | The factor's label naming the SUBSTANCE, when the sheet names one. |
| [`dose_axis`](Dev-Helpers-factors#_helpersdose_axis) | The bound ``dose`` factor, or None when dose-response does not apply. |
| [`dose_splits`](Dev-Helpers-factors#_helpersdose_splits) | THE resolver for ``analysis.factors.dose_splits``: the split tokens the dose applies in, spelled as every analysis spells a split (``sanitize_split_label``: ``starvedDrug`` -> ``starveddrug``), sorted, de-duplicated. |
| [`dose_unit`](Dev-Helpers-factors#_helpersdose_unit) | The bound dose axis's unit, for a label that states a dose itself (an MIC). |
| [`dq_verdict_of`](Dev-Helpers-factors#_helpersdq_verdict_of) | One ``dq_trustworthy`` cell as the three-valued verdict: True, False, or None (the stage never ran, or the cell says nothing). |
| [`drop_sparse_channels`](Dev-Helpers-factors#_helpersdrop_sparse_channels) | Decide which rows may enter a level statistic. |
| [`drop_untrustworthy_acquisitions`](Dev-Helpers-factors#_helpersdrop_untrustworthy_acquisitions) | The ONE door for "may this acquisition enter a STUDY statistic?" by its data_quality verdict, the warehouse's rule: a row whose verdict is False leaves, True and None (never ran) stay, and an aggregate without the column is an old table that passes silently. |
| [`experiment_cell_group`](Dev-Helpers-factors#_helpersexperiment_cell_group) | One (position, channel)'s level-statistic group within an experiment: the channel, or ``<channel>-<cell type token>`` where the channel carries two cell types (`experiment_cell_groups`, the frame form). |
| [`experiment_cell_groups`](Dev-Helpers-factors#_helpersexperiment_cell_groups) | *frame* with each row's ``channel`` replaced by its level-statistic GROUP within one experiment: (channel, cell type). |
| [`experiment_colour_preset`](Dev-Helpers-factors#_helpersexperiment_colour_preset) | One preset for the whole experiment: every position's, which must agree. |
| [`experiment_fluor_channels`](Dev-Helpers-factors#_helpersexperiment_fluor_channels) | The fluorescence channels this experiment holds a strain in. |
| [`experiment_group`](Dev-Helpers-factors#_helpersexperiment_group) | The named group an experiment belongs to, for views across experiments. |
| [`factor_token`](Dev-Helpers-factors#_helpersfactor_token) | A filesystem-safe token for one level of a factor. |
| [`find_level_column`](Dev-Helpers-factors#_helpersfind_level_column) | The column holding the grouping level, whatever it is called on disk. |
| [`format_position`](Dev-Helpers-factors#_helpersformat_position) | ``2`` → ``"Pos02"``, ``10402`` → ``"Pos04-02"``: `io.names.position_name`. |
| [`group_axis`](Dev-Helpers-factors#_helpersgroup_axis) | The bound ``group_by`` factor, or an empty axis when nothing is bound. |
| [`group_map_or_pooled`](Dev-Helpers-factors#_helpersgroup_map_or_pooled) | ``(axis, {position: level})`` for a grouped or a deliberately pooled run. |
| [`has_cell_identity`](Dev-Helpers-factors#_helpershas_cell_identity) | Does *frame* carry the per-row identity `friendchip aggregate` stamps? |
| [`identity_rows`](Dev-Helpers-factors#_helpersidentity_rows) | One dict per (position, channel) in *record*: ``position`` (int), ``channel`` and every `IDENTITY_COLUMNS` entry. |
| [`is_coculture`](Dev-Helpers-factors#_helpersis_coculture) | Does this position hold two strains? |
| [`is_numeric_map`](Dev-Helpers-factors#_helpersis_numeric_map) | Can this group map be used as a dose axis (plotted, fitted, ordered)? |
| [`left_out_items`](Dev-Helpers-factors#_helpersleft_out_items) | ``(("Pos02", "below 20 cells per frame"), ...)``: the chambers a split's verdict took out of the level statistics, for ``active_exclusions(gate, left_out_items(verdict, gate))``. |
| [`level_coverage`](Dev-Helpers-factors#_helperslevel_coverage) | The ONE door for "does the sheet cover every position?". |
| [`level_group_label`](Dev-Helpers-factors#_helperslevel_group_label) | The text a level is grouped by, and the tick that names that group. |
| [`level_key`](Dev-Helpers-factors#_helperslevel_key) | Normalise one level for use as a DICT KEY (missing → None). |
| [`level_label`](Dev-Helpers-factors#_helperslevel_label) | Human-readable label for one level of the grouping axis. |
| [`level_text`](Dev-Helpers-factors#_helperslevel_text) | Display text for one level, named by the axis it is a level of. |
| [`levels_are_dose`](Dev-Helpers-factors#_helperslevels_are_dose) | Are these levels usable as an ordered numeric DOSE with a zero? |
| [`load_factors`](Dev-Helpers-factors#_helpersload_factors) | Resolve every factor an experiment carries, plus its role bindings. |
| [`load_strains`](Dev-Helpers-factors#_helpersload_strains) | Strain properties keyed by the sheet's value **verbatim**. |
| [`log_declared_exclusions`](Dev-Helpers-factors#_helperslog_declared_exclusions) | Name each declared exclusion WITH its reason in the run log, once per stage, and return :func:`declared_exclusion_details` for ``details``. |
| [`log_reporter_exclusions`](Dev-Helpers-factors#_helperslog_reporter_exclusions) | Name each reporter-only exclusion WITH its reason in the run log, once per stage, and return :func:`reporter_exclusion_details` for ``details``. |
| [`marker_channel`](Dev-Helpers-factors#_helpersmarker_channel) | ``(marker, None)``: the one colour the sheet's strains name beside an non-fluorescent strain (``acquisition.nonfluorescent_strain``), or ``(None, reason)``. |
| [`member_cell_identity`](Dev-Helpers-factors#_helpersmember_cell_identity) | A member experiment's identity for a cross-experiment reader: ``(record, source)``. |
| [`merged_style`](Dev-Helpers-factors#_helpersmerged_style) | One style for a picture showing several positions, or ``None``. |
| [`min_cells_per_frame`](Dev-Helpers-factors#_helpersmin_cells_per_frame-1) | THE resolver for ``growth_analysis.min_cells_per_frame``, the threshold every caller of :func:`drop_sparse_channels` passes. |
| [`mixed_channels`](Dev-Helpers-factors#_helpersmixed_channels) | ``{channel: [cell types]}`` for each channel the record binds to MORE than one cell type across the experiment's positions (a plate mixing orientations). |
| [`name_axis_columns`](Dev-Helpers-factors#_helpersname_axis_columns) | Rename the internal ``level`` columns to the bound factor's column name. |
| [`no_strain_declared`](Dev-Helpers-factors#_helpersno_strain_declared) | Does the sheet say this position holds NO strain in this channel? |
| [`nonfluorescent_strain_refusal`](Dev-Helpers-factors#_helpersnonfluorescent_strain_refusal) | Why a run with ``acquisition.nonfluorescent_strain`` on cannot start, or None. |
| [`note_coupling`](Dev-Helpers-factors#_helpersnote_coupling) | The coupled gate's "not applied" reason for one split: a pair is bound but no dose split is declared, so the partner is judged by nothing. |
| [`note_coupling_by_split`](Dev-Helpers-factors#_helpersnote_coupling_by_split) | `note_coupling` for each split ``frame`` holds, for a verdict drawn over a table that spans splits: the key is the row's ``split_label`` as written, ``"root"`` for a row with none (and for a table without the column). |
| [`note_sparse`](Dev-Helpers-factors#_helpersnote_sparse) | The sparse gate's own "could not run" reason for one split: no count table, or a table without the cell-count column, so no position was judged sparse. |
| [`note_sparse_by_split`](Dev-Helpers-factors#_helpersnote_sparse_by_split) | `note_sparse` for each split ``frame`` holds, for a verdict drawn over a table that spans splits: keyed as `note_coupling_by_split` keys. |
| [`pair_gate`](Dev-Helpers-factors#_helperspair_gate) | The count AND the pairing for a reader that holds an experiment's roles and dose splits as data, not as a config (the warehouse's ``partner_below_min_cells`` column). |
| [`position_has_channel`](Dev-Helpers-factors#_helpersposition_has_channel) | Was this channel ACQUIRED at this position? |
| [`position_number_of`](Dev-Helpers-factors#_helpersposition_number_of) | One position cell as a number: ``2``, ``2.0``, ``"Pos02"`` — the scalar twin of the column parser the declared-exclusion masks use. |
| [`position_strains`](Dev-Helpers-factors#_helpersposition_strains) | ``{position: [strain, ...]}``: the sheet's Species cell, split on ``" + "`` and otherwise verbatim (``E. |
| [`position_styles`](Dev-Helpers-factors#_helpersposition_styles) | ``{position: ExperimentStyle}`` — each position's colour/label vocabulary from `cell_identity`, named by the preset it matches (else ``"custom"``). |
| [`prototroph_channel`](Dev-Helpers-factors#_helpersprototroph_channel) | Which fluorescence channel carries the prototroph under *expt_config*. |
| [`read_cell_identity`](Dev-Helpers-factors#_helpersread_cell_identity) | The `CELL_IDENTITY_RECORD` in *analysis_dir*, or None (absent/unreadable). |
| [`replicate_gate`](Dev-Helpers-factors#_helpersreplicate_gate) | The gate one experiment's runners pass to :func:`drop_sparse_channels` / :func:`sparse_channel_pairs`. |
| [`replicate_gate_record`](Dev-Helpers-factors#_helpersreplicate_gate_record) | What a resume / verification record fingerprints of the gate. |
| [`report_coupled`](Dev-Helpers-factors#_helpersreport_coupled) | Name what the coupled gate did for one split, once, in the run log and in the stage's ``details``: the rows a partner took out go to ``coupled_excluded[key]``; a pair that was bound but could not be judged (no dose split known) goes to ``notes[key]`` beside the sparse gate's own note, never silent. |
| [`reporter_exclusion_details`](Dev-Helpers-factors#_helpersreporter_exclusion_details) | ``{"Pos10": reason}`` for a stage's ``details["reporter_excluded"]``: the declaration, whether or not the stage's rows held that position. |
| [`reporter_exclusions`](Dev-Helpers-factors#_helpersreporter_exclusions) | THE resolver for ``acquisition.reporter_excluded_positions``: ``{position number: reason}``. |
| [`reporter_row_mask`](Dev-Helpers-factors#_helpersreporter_row_mask) | Per row of ``frame``: is its position's reporter readout declared out (:func:`reporter_exclusions`)? |
| [`resolve_channel_scope`](Dev-Helpers-factors#_helpersresolve_channel_scope) | The ONE door for which channels apply at which position ([INV-11]). |
| [`resolve_expt_config`](Dev-Helpers-factors#_helpersresolve_expt_config) | The experiment type for ``section``: stage key → global → metadata sheet. |
| [`resolve_pooled_axis`](Dev-Helpers-factors#_helpersresolve_pooled_axis) | The grouping axis of a frame pooled from several experiments, and its level column. |
| [`resolve_pooled_dose`](Dev-Helpers-factors#_helpersresolve_pooled_dose) | The dose axis a pooled frame's members bind, from :data:`DOSE_FACTOR_COLUMN`. |
| [`roles_of_identity_rows`](Dev-Helpers-factors#_helpersroles_of_identity_rows) | ``{position: {channel: role}}`` from :func:`identity_rows` (the warehouse's ``cell_identity`` rows, ``identity_role`` per position x channel). |
| [`sample_sheet_is_legacy`](Dev-Helpers-factors#_helperssample_sheet_is_legacy) | Is this experiment's sample sheet the LEGACY schema? |
| [`sensitivity_gate`](Dev-Helpers-factors#_helperssensitivity_gate) | ``gate`` with the sensitivity threshold: the SAME door, so the coupling comes with it by construction. |
| [`sheet_channel_declaration`](Dev-Helpers-factors#_helperssheet_channel_declaration) | The sheet's per-position channel declaration, or empty when it cannot say. |
| [`slug_for_factor_name`](Dev-Helpers-factors#_helpersslug_for_factor_name) | The filename token for a factor, from its NAME alone. |
| [`sparse_channel_pairs`](Dev-Helpers-factors#_helperssparse_channel_pairs) | :func:`drop_sparse_channels` for a stage that pools lineage tables per level. |
| [`sparse_row_mask`](Dev-Helpers-factors#_helperssparse_row_mask) | Per row of ``frame``: does it belong to a sparse ``(position, channel)`` in ``pairs`` (:func:`sparse_channel_pairs`)? |
| [`split_skipped_channels`](Dev-Helpers-factors#_helperssplit_skipped_channels) | ``(declared_absent, not_acquired)`` for the skips ``resolve_channel_scope`` returns. |
| [`stamp_cell_identity`](Dev-Helpers-factors#_helpersstamp_cell_identity) | *frame* with `IDENTITY_COLUMNS` filled per row from *record*, joined on (position number, channel). |
| [`stamp_declared_exclusions`](Dev-Helpers-factors#_helpersstamp_declared_exclusions) | ``frame`` with ``DECLARED_FLAG_COLUMN`` (bool) and ``DECLARED_REASON_COLUMN`` (the reason, ``""`` when not declared) from ``excluded`` (``{position number: reason}``) — the flag + reason every ``growth_data.csv`` row carries, re-stamped by a study aggregate from each member's current config. |
| [`stamp_dose_splits`](Dev-Helpers-factors#_helpersstamp_dose_splits) | ``frame`` with ``DOSE_SPLIT_COLUMN`` (bool): is the row's split one of ``splits`` (:func:`dose_splits`, sanitised tokens)? |
| [`strains_without_channel`](Dev-Helpers-factors#_helpersstrains_without_channel) | ``{position: strains whose name spells no selected channel}``, from the sheet. |
| [`study_replicate_gate`](Dev-Helpers-factors#_helpersstudy_replicate_gate) | The gate for a study aggregate: the default threshold (no single experiment's settings apply) and each row's own declaration, role and dose split columns. |
| [`unbound_identity`](Dev-Helpers-factors#_helpersunbound_identity) | ``{position: why the sheet cannot bind it}`` — what `cell_identity` left out. |
| [`unknown_declared_positions`](Dev-Helpers-factors#_helpersunknown_declared_positions) | The declared positions *known* does not hold, sorted: THE test of "is each position a declared exclusion names a real one?". |
| [`without_sparse_pairs`](Dev-Helpers-factors#_helperswithout_sparse_pairs) | ``frame`` minus the rows :func:`sparse_row_mask` matches — for a LEVEL statistic only; per-position tables keep every row. |
| [`write_cell_identity`](Dev-Helpers-factors#_helperswrite_cell_identity) | Write `CELL_IDENTITY_RECORD`: the door's per-(position, channel) answer (`cell_identity_record`). |
| [`write_profile`](Dev-Helpers-factors#_helperswrite_profile) | Record the resolved factors and role bindings beside the outputs. |

## [`imaging`](Dev-Helpers-imaging)

Per-frame image utilities: TIFF reading, shift-and-crop, ECC stabilisation shift computation, and the denoising method dispatch (CPU only).

| Name | Summary |
|---|---|
| [`DEFAULT_DENOISING_METHOD`](Dev-Helpers-imaging#_helpersdefault_denoising_method) |  |
| [`DENOISED_NOT_QUANTITATIVE`](Dev-Helpers-imaging#_helpersdenoised_not_quantitative) | Denoised frames are for SEGMENTATION, never for measuring fluorescence. |
| [`DENOISING_METHODS`](Dev-Helpers-imaging#_helpersdenoising_methods) |  |
| [`DENOISING_METHOD_ALIASES`](Dev-Helpers-imaging#_helpersdenoising_method_aliases) | Accepted spellings for a denoising method, mapped to the canonical key. |
| [`DenoisedSourceMissing`](Dev-Helpers-imaging#_helpersdenoisedsourcemissing) | A configured denoising's output is not there, but another method's is. |
| [`PARAMS_SCOPE`](Dev-Helpers-imaging#_helpersparams_scope) |  |
| [`WAVELET_MODES`](Dev-Helpers-imaging#_helperswavelet_modes) | The thresholding modes the wavelet method runs with: skimage's ``denoise_wavelet`` modes, stated once. |
| [`configured_denoised_dir`](Dev-Helpers-imaging#_helpersconfigured_denoised_dir) | Where the configured denoising writes (``method`` default ``denoising.method``, with `denoising_params`). |
| [`denoised_fluorescence_channels`](Dev-Helpers-imaging#_helpersdenoised_fluorescence_channels) | The selected non-Phase channels ``denoising.channels`` denoises (``"*"`` or absent = every selected channel). |
| [`denoised_geometry_refusal`](Dev-Helpers-imaging#_helpersdenoised_geometry_refusal) | Why a denoised channel set was cut under other geometry than now, or None. |
| [`denoising_param_refusal`](Dev-Helpers-imaging#_helpersdenoising_param_refusal) | Why the denoising stage cannot use ``params`` for ``method``, or ``None``. |
| [`denoising_params`](Dev-Helpers-imaging#_helpersdenoising_params) | The parameters ``method`` runs with: ``denoising.params`` for the configured method, else that method's defaults — never another method's tuned values. |
| [`find_denoised_root`](Dev-Helpers-imaging#_helpersfind_denoised_root) | THE answer to "which denoised tree do I read?". |
| [`method_directory_name`](Dev-Helpers-imaging#_helpersmethod_directory_name) | The directory one denoising method + its parameters writes under. |
| [`paint_labels`](Dev-Helpers-imaging#_helperspaint_labels) | An image of ``labels`` with every label id (0 included) replaced by its value. |
| [`phase_frame_numbers`](Dev-Helpers-imaging#_helpersphase_frame_numbers) | The absolute frame numbers of *pos_dir*'s Phase listing (``[]`` if none). |
| [`quoted_false_sets_read`](Dev-Helpers-imaging#_helpersquoted_false_sets_read) | ``(switch, channel sets)`` a quoted ``"false"`` wrote where a reader looks. |
| [`raw_tiffs_refusal`](Dev-Helpers-imaging#_helpersraw_tiffs_refusal) | Why ``pos_name``'s raw TIFFs cannot be read as one image per frame, or ``None``. |
| [`resolve_denoise_channels`](Dev-Helpers-imaging#_helpersresolve_denoise_channels) | The one door for ``denoising.channels``: ``"*"`` or a list of channel names. |
| [`resolve_denoising_method`](Dev-Helpers-imaging#_helpersresolve_denoising_method) | The one door for ``denoising.method`` -> a key of :data:`DENOISING_METHODS`. |
| [`resolve_wavelet_mode`](Dev-Helpers-imaging#_helpersresolve_wavelet_mode) | The wavelet mode ``params`` runs with, a member of `WAVELET_MODES`. |
| [`rotate_frame`](Dev-Helpers-imaging#_helpersrotate_frame) | *image* turned by *rotation_deg* about its centre, on a canvas of its size. |

## [`io`](Dev-Helpers-io)

Atomic on-disk I/O for runner outputs: JSON (re-exported from config.store), HDF5 (temp-file + os.replace, ESTALE-retried for network filesystems), TIFF and CSV.

| Name | Summary |
|---|---|
| [`CLOCK_PARAM`](Dev-Helpers-io#_helpersclock_param) | The key of the clock in a stage's parameter record (`clock_record`). |
| [`FrameIndex`](Dev-Helpers-io#_helpersframeindex) | Absolute-frame ↔ stack-index mapping for one lineage output. |
| [`H5Frames`](Dev-Helpers-io#_helpersh5frames) | Frame-indexed view of one HDF5 dataset: ``frames[i]`` reads ONE plane. |
| [`TIME_METRIC_COLUMNS`](Dev-Helpers-io#_helperstime_metric_columns) | `growth_time_analysis`'s filename metric token -> the `growth_data` COLUMN a reader names the metric by, so every growth table is keyed on one spelling. |
| [`clock_record`](Dev-Helpers-io#_helpersclock_record) | The clock a stage's timed outputs were read on, by CONTENT, for its record. |
| [`frame_index_inputs`](Dev-Helpers-io#_helpersframe_index_inputs) | Every file :func:`load_frame_index` may read for one ``h5_path``. |
| [`growth_time_clock`](Dev-Helpers-io#_helpersgrowth_time_clock) | ``frame`` with ``hours`` and ``time_source`` per row. |
| [`growth_time_files`](Dev-Helpers-io#_helpersgrowth_time_files) | ``(files, stale)``: one scope's time-course tables, and the folders left out. |
| [`growth_time_tags`](Dev-Helpers-io#_helpersgrowth_time_tags) | ``frame`` (one ``all_positions_*.csv`` of `growth_time_analysis`) tagged with ``cell_group``, ``channel`` and ``metric`` from its filename, or ``None`` for a name carrying no known metric. |
| [`has_track_rows`](Dev-Helpers-io#_helpershas_track_rows) | True if a track table holds at least one data row. |
| [`label_stack_ids`](Dev-Helpers-io#_helperslabel_stack_ids) | The id each row of a post-gate table carries IN THE LABEL STACK's namespace. |
| [`load_frame_index`](Dev-Helpers-io#_helpersload_frame_index) | Read the absolute-frame mapping beside a lineage ``labels`` stack. |
| [`load_h5_dataset`](Dev-Helpers-io#_helpersload_h5_dataset) | Load one dataset from an HDF5 file as float32, or ``None`` on any failure. |
| [`open_h5_frames`](Dev-Helpers-io#_helpersopen_h5_frames) | `load_h5_dataset`'s lazy counterpart: same key fallback, same ``None`` on failure. |
| [`read_csv_keeping_text`](Dev-Helpers-io#_helpersread_csv_keeping_text) | A CSV read with pandas' defaults, except where they would lose a text level. |
| [`read_stack_expression`](Dev-Helpers-io#_helpersread_stack_expression) | ``{(label id, stack index): reporter mean minus background}`` from a lineage table. |
| [`read_stack_growth_rates`](Dev-Helpers-io#_helpersread_stack_growth_rates) | ``{(label id, stack index): growth rate}`` from a lineage per-cell table. |
| [`read_stack_segment_breaks`](Dev-Helpers-io#_helpersread_stack_segment_breaks) | ``{label id: stack indices where a new jump-gate segment of it begins}``. |
| [`rekey_by_source_track`](Dev-Helpers-io#_helpersrekey_by_source_track) | Re-key a ``(original trackID, frame)`` mapping onto the segment ids of *csv_path*. |
| [`restore_track_identity`](Dev-Helpers-io#_helpersrestore_track_identity) | Re-key an ``_updated.csv`` frame by the original lineage ``trackID``. |
| [`save_csv_atomic`](Dev-Helpers-io#_helperssave_csv_atomic) | Write a CSV that an interrupted run cannot leave half-written. |
| [`save_h5_atomic`](Dev-Helpers-io#_helperssave_h5_atomic) | Write an HDF5 file atomically with ESTALE retry for network filesystems. |
| [`save_json_atomic`](Dev-Helpers-io#_helperssave_json_atomic) | Write ``data`` as JSON in one step: a reader sees the old file or the new one, never a part. |
| [`save_npy_atomic`](Dev-Helpers-io#_helperssave_npy_atomic) | `np.save` that an interrupted run cannot leave half-written. |
| [`save_parquet_atomic`](Dev-Helpers-io#_helperssave_parquet_atomic) | Write a parquet table through a same-directory temp file and one rename. |
| [`save_text_atomic`](Dev-Helpers-io#_helperssave_text_atomic) | Write *text* to *path* atomically: a temp file in the same directory, then ``os.replace``; removed on every exit, Ctrl-C included. |
| [`save_tiff_atomic`](Dev-Helpers-io#_helperssave_tiff_atomic) | Write a TIFF that an interrupted run cannot leave half-written. |
| [`source_track_ids`](Dev-Helpers-io#_helperssource_track_ids) | ``(segment trackID, frame) -> original trackID``, for every RENUMBERED row. |
| [`stream_csv_atomic`](Dev-Helpers-io#_helpersstream_csv_atomic) | A temp path to stream a CSV into part by part; it replaces ``path`` once. |
| [`updated_or_raw_csv`](Dev-Helpers-io#_helpersupdated_or_raw_csv) | The cleaned per-cell table, falling back to the raw one when it is absent or a fit of an earlier lineage table (`SplitLineage.updated_or_raw`). |
| [`window_stack`](Dev-Helpers-io#_helperswindow_stack) | The planes of a stack a reader of this handle keeps, and their frame index. |

## [`lineage_outputs`](Dev-Helpers-lineage_outputs)

Where a split's lineage outputs are: (position, channel, split) to its files.

| Name | Summary |
|---|---|
| [`MASK_STACK_H5_NAME`](Dev-Helpers-lineage_outputs#_helpersmask_stack_h5_name) | The mask stack the lineage table's ``labelID`` indexes (lineage writes it beside `TRACK_STACK_H5_NAME`). |
| [`POOLED_LINEAGE_KEY`](Dev-Helpers-lineage_outputs#_helperspooled_lineage_key) | ``growth_scopes.json``'s key naming lineage's own tables the run's ``growth_data.csv`` tables were pooled from, each with its fingerprint, so that a reader of a pooled table refuses it once one is rebuilt. |
| [`PROXIMITY_FINGERPRINTED`](Dev-Helpers-lineage_outputs#_helpersproximity_fingerprinted) | Set in an interface scope's split record once its inputs also fingerprint each channel's proximity table, which the interface cell-frame selection reads (`split_input_files` with ``proximity``). |
| [`RETRACK_ADVICE`](Dev-Helpers-lineage_outputs#_helpersretrack_advice) | The advice for a split declared outside the frames a whole-movie tree was tracked over: no cut can supply frames the movie lacks, so growth_analysis refuses to cut it, and only a re-tracked movie holds them. |
| [`SPLIT_CUTS_DIR_NAME`](Dev-Helpers-lineage_outputs#_helperssplit_cuts_dir_name) | Inside a whole-movie ``lineage/``: one folder per split, holding that split's two tables cut out of the movie's. |
| [`SPLIT_CUT_RECORD_NAME`](Dev-Helpers-lineage_outputs#_helperssplit_cut_record_name) | Written last into a split's cut folder: the window its tables were cut to and the rule that cut them. |
| [`SPLIT_CUT_RULE`](Dev-Helpers-lineage_outputs#_helperssplit_cut_rule) | The cut rule's name in that record: rule P, a split's statistics from its own frames only. |
| [`SplitLineage`](Dev-Helpers-lineage_outputs#_helperssplitlineage) | One (position, channel, split)'s lineage outputs. |
| [`TRACK_STACK_H5_NAME`](Dev-Helpers-lineage_outputs#_helperstrack_stack_h5_name) | The label stack whose ``labels`` are relabelled to track ids, carrying the absolute-frame mapping as its ``frames`` dataset. |
| [`TableOlderThanItsLineage`](Dev-Helpers-lineage_outputs#_helperstableolderthanitslineage) | An experiment's scope table was given by path, and a lineage table it was pooled from has been rebuilt since (`pooled_table_refusal`); nothing was written or removed. |
| [`blank_absent_links`](Dev-Helpers-lineage_outputs#_helpersblank_absent_links) | A lineage table whose links name only tracks it still has rows of, in place. |
| [`channel_lineages`](Dev-Helpers-lineage_outputs#_helperschannel_lineages) | Every split's lineage outputs for one (position, channel), as handles. |
| [`current_time_files`](Dev-Helpers-lineage_outputs#_helperscurrent_time_files) | ``(files, refused)``: the time-course files that still describe the tracking on disk, and ``{folder under source_dir: why}`` for the ones that do not. |
| [`cut_split_rows`](Dev-Helpers-lineage_outputs#_helperscut_split_rows) | A whole-movie lineage table cut to one split's window, by rule P. |
| [`lineage_files`](Dev-Helpers-lineage_outputs#_helperslineage_files) | The handle for a lineage directory a caller already holds. |
| [`pooled_lineage_record`](Dev-Helpers-lineage_outputs#_helperspooled_lineage_record) | ``{path under source_dir: fingerprint}`` of the lineage tables a run pooled, for ``growth_scopes.json``'s `POOLED_LINEAGE_KEY`. |
| [`pooled_table_refusal`](Dev-Helpers-lineage_outputs#_helperspooled_table_refusal) | Why a scope's ``growth_data.csv`` may not be read: a lineage table it was pooled from was rebuilt since (a re-track, growth_analysis not run again), so its rows are another tracking's; ``None`` otherwise. |
| [`position_lineages`](Dev-Helpers-lineage_outputs#_helpersposition_lineages) | Every channel's `channel_lineages` for one position, channel by channel. |
| [`split_cut_record`](Dev-Helpers-lineage_outputs#_helperssplit_cut_record) | The record a split's cut folder gets, last (`SPLIT_CUT_RECORD_NAME`). |
| [`split_input_files`](Dev-Helpers-lineage_outputs#_helperssplit_input_files) | The lineage files one split reads, for its job record: run and verify alike. |
| [`split_lineage`](Dev-Helpers-lineage_outputs#_helperssplit_lineage) | The lineage outputs of one (position, channel, split), or ``None``. |
| [`window_outside_span`](Dev-Helpers-lineage_outputs#_helperswindow_outside_span) | Whether a split's window lies outside a whole-movie tree's tracked span. |
| [`window_planes`](Dev-Helpers-lineage_outputs#_helperswindow_planes) | The stack planes a reader that walks every plane may use for this handle. |

## [`parallel`](Dev-Helpers-parallel)

The parallel execution layer: ``run_jobs_parallel`` and its backend implementations (native / process / thread / serial), plus CPU-path thread pinning.

| Name | Summary |
|---|---|
| [`WorkerDied`](Dev-Helpers-parallel#_helpersworkerdied) | A job's worker process died without returning a result. |
| [`run_jobs_parallel`](Dev-Helpers-parallel#_helpersrun_jobs_parallel) | Run ``fn`` over ``jobs`` in parallel; return ``(results, failures)``. |

## [`plotting`](Dev-Helpers-plotting)

Matplotlib plotting helpers: headless backend selection, the canonical FriendChip plot style + DPI, atomic figure save, and the cross-position 95% CI.

| Name | Summary |
|---|---|
| [`CM_AXIS_LABEL`](Dev-Helpers-plotting#_helperscm_axis_label) |  |
| [`CM_CONCENTRATION_UNIT`](Dev-Helpers-plotting#_helperscm_concentration_unit) |  |
| [`GROWTH_RATE_UNIT`](Dev-Helpers-plotting#_helpersgrowth_rate_unit) |  |
| [`LEGEND_WRAP_CHARS`](Dev-Helpers-plotting#_helperslegend_wrap_chars) | A legend line, in characters: a group's label wider than this is wrapped, so a legend stays a few inches wide whatever the group names. |
| [`PLOT_DPI`](Dev-Helpers-plotting#_helpersplot_dpi) |  |
| [`active_exclusions`](Dev-Helpers-plotting#_helpersactive_exclusions) | Declare the positions the figures saved inside the block leave out by the user's declaration: each such figure carries a foot caption naming them, with the reason where the line has room (every reason is in ``details``) — a level mean drawn without Pos02 reads exactly like one drawn with it. |
| [`active_footnote`](Dev-Helpers-plotting#_helpersactive_footnote) | Add *text* to the foot caption of every figure saved inside the block, beside the scope and declared-exclusion lines (one door, so the lines never overprint). |
| [`active_reporter_exclusions`](Dev-Helpers-plotting#_helpersactive_reporter_exclusions) | Declare the positions whose REPORTER readout the figures saved inside the block leave out (``acquisition.reporter_excluded_positions``): each such figure names them on its left-out line, with the reason where the line has room, after the declared exclusions. |
| [`active_scope`](Dev-Helpers-plotting#_helpersactive_scope) | Declare the analysis scope for the figures saved inside the block. |
| [`category_figsize`](Dev-Helpers-plotting#_helperscategory_figsize) | Widen a figure so N categorical levels each get room for their label. |
| [`clear_active_axis`](Dev-Helpers-plotting#_helpersclear_active_axis) | Forget the axis. |
| [`deterministic_jitter`](Dev-Helpers-plotting#_helpersdeterministic_jitter) | Draw a jittered plot reproducibly, then give numpy its state back. |
| [`exclusion_caption`](Dev-Helpers-plotting#_helpersexclusion_caption) | The foot line for declared exclusions, then the chambers the data's own gate left out, ``left_out`` ("Pos02 left out of the level statistics: below 20 cells per frame"): ONE line cut to ``width_in``, ending "and N more" past what fits (`_left_out_line`); ``""`` when there are none. |
| [`figure_is_uninformative`](Dev-Helpers-plotting#_helpersfigure_is_uninformative) | The reason a figure was stamped uninformative, or ``None`` (incl. |
| [`fit_category_ticks`](Dev-Helpers-plotting#_helpersfit_category_ticks) | Keep long categorical tick labels legible instead of overlapping. |
| [`frame_on_values`](Dev-Helpers-plotting#_helpersframe_on_values) | Frame ``ax`` on the values that are measurements, and say what falls outside. |
| [`legend_beside_panels`](Dev-Helpers-plotting#_helperslegend_beside_panels) | Hang ``ax``'s legend outside the panels, at their right, its top on ``ax``'s top. |
| [`level_colours`](Dev-Helpers-plotting#_helperslevel_colours) | One RGBA per level, by RANK along viridis (never by value: a colour ramp is not a dose axis, and a level may be text). |
| [`metric_is_normalised`](Dev-Helpers-plotting#_helpersmetric_is_normalised) | Is this metric a baseline-normalised RATIO rather than a rate? |
| [`metric_label`](Dev-Helpers-plotting#_helpersmetric_label) | Human-readable display label for a growth-trajectory metric column. |
| [`metric_unit`](Dev-Helpers-plotting#_helpersmetric_unit) | The unit string for a metric — dimensionless for a normalised one. |
| [`plot_growth_rate_boxplot`](Dev-Helpers-plotting#_helpersplot_growth_rate_boxplot) | Box-and-whisker of growth rate by Cm × channel — the single source for the dose-response BW plot produced by both ``growth_model`` and ``growth_movies``. |
| [`reporter_exclusion_caption`](Dev-Helpers-plotting#_helpersreporter_exclusion_caption) | The foot line for reporter-only exclusions ("Pos10, Pos11 reporter readout left out (declared): &lt;reason>"), positions sharing a reason named together, on one line cut to ``width_in`` (`_left_out_line`); ``""`` when there are none. |
| [`scope_caption`](Dev-Helpers-plotting#_helpersscope_caption) | ``""`` for the whole chamber; in a few words, the cells an interface scope shows — per family, since the default ``interface_<R>um`` keeps one channel whole and a caption saying only "cells within R" would misdescribe it. |
| [`set_active_axis`](Dev-Helpers-plotting#_helpersset_active_axis) | Declare the grouping axis for figures drawn from here on (this thread). |
| [`wrap_footnote`](Dev-Helpers-plotting#_helperswrap_footnote) | *text* broken into lines that fit *fig*'s width at the foot caption's size, ready for `active_footnote` (the caption does not wrap a note itself). |
| [`wrap_labels`](Dev-Helpers-plotting#_helperswrap_labels) | Each label wrapped to ``width`` characters, broken only at spaces: a long group name (a level of 166 characters) makes its legend or tick label taller, never the saved figure inches wider. |
| [`wrap_level`](Dev-Helpers-plotting#_helperswrap_level) | Wrap a factor level, breaking at ``+`` component boundaries. |

## [`resume`](Dev-Helpers-resume)

Records that decide whether a job's outputs can be kept ([INV-21]).

| Name | Summary |
|---|---|
| [`FORCED_REASON`](Dev-Helpers-resume#_helpersforced_reason) | The reason every forced decision carries — one string, so a log can be grepped for it. |
| [`JOB_MANIFEST_NAME`](Dev-Helpers-resume#_helpersjob_manifest_name) |  |
| [`ResumeDecision`](Dev-Helpers-resume#_helpersresumedecision) | Whether a job may be skipped, and — always — why. |
| [`fingerprint_inputs`](Dev-Helpers-resume#_helpersfingerprint_inputs) | Hash the identity of a job's inputs without reading them. |
| [`fingerprint_params`](Dev-Helpers-resume#_helpersfingerprint_params) | Stable hash of a stage's own config section. |
| [`inputs_fingerprint_matches`](Dev-Helpers-resume#_helpersinputs_fingerprint_matches) | Does ``recorded`` still describe ``paths``? |
| [`item_fingerprint`](Dev-Helpers-resume#_helpersitem_fingerprint) | The pair of hashes that decides whether ONE item in a shared directory is stale. |
| [`item_is_complete`](Dev-Helpers-resume#_helpersitem_is_complete) | Whether this one output may be skipped, where a directory holds many. |
| [`job_is_complete`](Dev-Helpers-resume#_helpersjob_is_complete) | Whether this job may be skipped. |
| [`job_manifest_path`](Dev-Helpers-resume#_helpersjob_manifest_path) | Where a stage's record for this directory lives. |
| [`load_manifest_items`](Dev-Helpers-resume#_helpersload_manifest_items) | `items` of a movie resume manifest, or `{}` when absent/unreadable (= re-render). |
| [`log_resume_decision`](Dev-Helpers-resume#_helperslog_resume_decision) | Say why, either way. |
| [`manifest_contradicts_disk`](Dev-Helpers-resume#_helpersmanifest_contradicts_disk) | Why this job's record disagrees with what is on disk, else None. |
| [`read_job_manifest`](Dev-Helpers-resume#_helpersread_job_manifest) | The record a stage wrote for this directory, or None if there is none. |
| [`write_job_manifest`](Dev-Helpers-resume#_helperswrite_job_manifest) | Record a completed job **beside its outputs**. |

## [`scope`](Dev-Helpers-scope)

Config / path / frame-range resolvers, output-dir constants, and the base logging + progress primitives shared by every runner.

| Name | Summary |
|---|---|
| [`ACCESSORY_MASK_TYPES`](Dev-Helpers-scope#_helpersaccessory_mask_types) | The mask sets the accessory_masks stage writes; ``optical_flow.mask_types`` naming one of them is what makes the stage needed. |
| [`ANALYSIS_DIR_NAME`](Dev-Helpers-scope#_helpersanalysis_dir_name) |  |
| [`BIOMASS_WEIGHTED_GAP_PER_HOUR`](Dev-Helpers-scope#_helpersbiomass_weighted_gap_per_hour) | \|biomass-weighted - reported\| above this (h^-1) is the signal that cell size or filamentation is steering a position's reported rate. |
| [`BIOMASS_WEIGHTED_METRICS`](Dev-Helpers-scope#_helpersbiomass_weighted_metrics) | reported metric column -> its biomass-weighted twin column in growth_data.csv. |
| [`BIOMASS_WEIGHTED_TOKEN`](Dev-Helpers-scope#_helpersbiomass_weighted_token) | The WEIGHTING axis, orthogonal to the sign axis above. |
| [`CELL_NUMBER_COLUMNS`](Dev-Helpers-scope#_helperscell_number_columns) |  |
| [`CELL_NUMBER_METRIC`](Dev-Helpers-scope#_helperscell_number_metric) | The CELL-NUMBER growth rate: d ln N/dt, the rate the NUMBER of cells grows at, measured without a single division call. |
| [`CELL_PROP_COLUMNS`](Dev-Helpers-scope#_helperscell_prop_columns) | The per-cell property columns lineage writes: all of them, or none under `SKIP_CELL_PROPS_KEY`. |
| [`CHAMBER_NUMBER_BASE`](Dev-Helpers-scope#_helperschamber_number_base) | Several chambers on one image: chamber k of acquired position NN is named ``PosNN-kk`` (``Pos02-02``) and numbered CHAMBER_NUMBER_OFFSET + NN x CHAMBER_NUMBER_BASE + k (10202); both convert by arithmetic (`io.names.position_name` / `parse_position_index`). |
| [`CHAMBER_NUMBER_OFFSET`](Dev-Helpers-scope#_helperschamber_number_offset) |  |
| [`CHANNEL_SPLIT_EXCLUDES`](Dev-Helpers-scope#_helperschannel_split_excludes) | Subdirectories under a channel dir that are NOT split directories — the ONE set every split walker uses (`_discover_midap_dirs` had its own, which disagreed on tracking_output_backup, masks and meta). |
| [`COLOUR_PRESETS`](Dev-Helpers-scope#_helperscolour_presets) | The two-colour presets: Phase there is the whole chamber, both strains together. |
| [`CONFIG_CHOICES`](Dev-Helpers-scope#_helpersconfig_choices) | The valid values of each enumerated config key a stage reads, stated ONCE: the stage resolves through `config_choice`, and the webapp's save path imports the same set. |
| [`CULTURE_COLOURS`](Dev-Helpers-scope#_helpersculture_colours) | COLOUR FOLLOWS THE CELL TYPE: the built-in "Culture type -> colour" table, keyed by the sheet's Culture word (folded to `prototroph` / `auxotroph` where it names one). |
| [`ChannelPalette`](Dev-Helpers-scope#_helperschannelpalette) | Channel -> colour (a plain ``dict`` to every reader) that also carries each channel's LEGEND label, so a figure handed only the colour map can name the cell type its colour stands for — `channel_legend`. |
| [`ConfigRefusedError`](Dev-Helpers-scope#_helpersconfigrefusederror) | A config value every reader refuses, named in the message. |
| [`DEFAULT_CHAMBER_DEPTH_UM`](Dev-Helpers-scope#_helpersdefault_chamber_depth_um) | Nominal chamber depth (µm) when ``chamber.chamber_depth_microns`` is unset. |
| [`DEFAULT_DISTANCES_MICRONS`](Dev-Helpers-scope#_helpersdefault_distances_microns) | The partner distances (µm) the proximity measurements answer for, absent any config. |
| [`DEFAULT_FLUOR_CHANNELS`](Dev-Helpers-scope#_helpersdefault_fluor_channels) | The two fluorescence channels every growth analysis defaults to. |
| [`DEFAULT_FLUX_LINE_DEPTH_FRAC`](Dev-Helpers-scope#_helpersdefault_flux_line_depth_frac) |  |
| [`DEFAULT_INTERFACE_THRESHOLDS`](Dev-Helpers-scope#_helpersdefault_interface_thresholds) | The share of a cell's disk the partner must cover for the cell to be AT the interface at each distance (µm), absent any config. |
| [`DENOISED_DIR_NAME`](Dev-Helpers-scope#_helpersdenoised_dir_name) | Where denoising writes, under the experiment: ``Denoised_images/<method dir>/PosNN/<Channel>/``. |
| [`DISTANCE_DIR`](Dev-Helpers-scope#_helpersdistance_dir) |  |
| [`ExperimentStyle`](Dev-Helpers-scope#_helpersexperimentstyle) | The colour/label vocabulary of one experiment, built from its sheet. |
| [`FAMILY_COLOURS`](Dev-Helpers-scope#_helpersfamily_colours) | A spectral family's colour, for a channel whose name spells a family but no fluorophore above: ``Green`` / ``Red`` (the shipped demo's neutral names), ``mScarlet``, ``Cy5``. |
| [`FIGURE_COLOURS_COLUMN`](Dev-Helpers-scope#_helpersfigure_colours_column) | The same record as JSON text, on each row of a study's aggregate and in the warehouse's ``experiments`` table (`member_figure_colours`). |
| [`FILE_POSITIONS_KEY`](Dev-Helpers-scope#_helpersfile_positions_key) | Runtime-only config key the CLI sets beside a ``--positions`` override: the ``positions.selected`` list the config FILE holds, which the override replaced for this run. |
| [`FIT_STATUS_OK`](Dev-Helpers-scope#_helpersfit_status_ok) | --------------------------------------------------------------------------- THE RESULT-USABILITY CONTRACT — defined once here, honoured by every consumer of a Greulich fit: this runner's MIC bar, its MIC markers and its CLI summary, and `growth_database`'s `v_ic50_across_dates`. |
| [`FIT_STATUS_UNCONSTRAINED`](Dev-Helpers-scope#_helpersfit_status_unconstrained) |  |
| [`FLUOROPHORE_COLOURS`](Dev-Helpers-scope#_helpersfluorophore_colours) | The fluorophore colours a cell falls back to (and a channel with no declared type takes): green GFP, red mCherry; common others by their emission; any other name grey. |
| [`FORCE_KEY`](Dev-Helpers-scope#_helpersforce_key) | Also listed in `config.store.RUNTIME_ONLY_KEYS`, which strips it at the write primitive so a `--force` run cannot persist it. |
| [`FRAME_REPORTER_BACKGROUNDS`](Dev-Helpers-scope#_helpersframe_reporter_backgrounds) | The backgrounds of `REPORTER_BACKGROUNDS` that are one number per frame, the whole field's: what data_quality's switch detector reads as a frame-wide disturbance. |
| [`GrowthOfGeometry`](Dev-Helpers-scope#_helpersgrowthofgeometry) | growth_of's analysis geometry, resolved once. |
| [`LEGACY_CROPPED_TIFF_DIR`](Dev-Helpers-scope#_helperslegacy_cropped_tiff_dir) | The output of the legacy crop scripts: frames already cropped and stabilised. |
| [`LEGACY_TRACKING_DIR_NAME`](Dev-Helpers-scope#_helperslegacy_tracking_dir_name) |  |
| [`LINEAGE_CSV_NAME`](Dev-Helpers-scope#_helperslineage_csv_name) | The per-channel lineage table every growth analysis reads. |
| [`LINEAGE_DIR_NAME`](Dev-Helpers-scope#_helperslineage_dir_name) |  |
| [`MAX_CHAMBERS_PER_IMAGE`](Dev-Helpers-scope#_helpersmax_chambers_per_image) | The most chambers one image can be cut into: k runs 1 to this. |
| [`METRIC_TOKENS`](Dev-Helpers-scope#_helpersmetric_tokens) | The two growth trajectories write the SAME base filenames, so they need a discriminator. |
| [`MIN_CORROBORATED_CELLS`](Dev-Helpers-scope#_helpersmin_corroborated_cells) | Fewer called (or tracked) cells of a colour than this in a frame is not a population — noise, or the last stragglers of a washout. |
| [`NON_STRAIN_CHANNELS`](Dev-Helpers-scope#_helpersnon_strain_channels) | Channels that hold no strain: the transmitted-light references. |
| [`NOT_ACQUIRED_KEY`](Dev-Helpers-scope#_helpersnot_acquired_key) | The bio2tiff export record's per-entry key for a channel's frames the microscope did not acquire (a loop a mixed-cadence file skipped), as runs. |
| [`OPTICAL_FLOW_METHOD`](Dev-Helpers-scope#_helpersoptical_flow_method) |  |
| [`OTHER_CULTURE_COLOURS`](Dev-Helpers-scope#_helpersother_culture_colours) | A Culture word with no `CULTURE_COLOURS` entry — another lab's vocabulary, a neutral sheet's "Type A + Type B" — takes these, one per (type, copy) in the order the types first appear on the sheet (`other_culture_slots`), so two such types are never drawn in one colour: without it both fall to the same grey when their channels are named Green and Red. |
| [`PHASE_CELLS_COLOUR`](Dev-Helpers-scope#_helpersphase_cells_colour) | Phase drawn as the cells themselves on an experiment with no fluorescence: a soft blue, because the chamber-average grey read as "no data" on every plot and growth movie of a single-strain run. |
| [`PHASE_CHAMBER_LABEL`](Dev-Helpers-scope#_helpersphase_chamber_label) | How a figure names the Phase trace under a two-colour preset. |
| [`PHASE_COLOUR`](Dev-Helpers-scope#_helpersphase_colour) | The colour of a Phase channel drawn as the CHAMBER AVERAGE beside coloured strains (Phase as the cells takes `PHASE_CELLS_COLOUR` or a reporter's movie colour). |
| [`PLOTS_DIR_NAME`](Dev-Helpers-scope#_helpersplots_dir_name) | The experiment-level growth-rate summary figures, under Growth_rates_analysis/. |
| [`POSITIONS_SELECTED_KEY`](Dev-Helpers-scope#_helperspositions_selected_key) | The record key (and `StageResult` details key) naming the positions a run read when ``positions.selected`` left a tracked position out. |
| [`POSITION_LABEL_COLUMN`](Dev-Helpers-scope#_helpersposition_label_column) | The display column written beside a table's integer position column, which carries the identity: ``Pos02-02`` for a chamber, ``Pos01`` for a plain position. |
| [`PRESENCE_SMOOTHING_FRAMES`](Dev-Helpers-scope#_helperspresence_smoothing_frames) | The presence window is read off a centred rolling MEDIAN of the per-frame count over this many frames. |
| [`PRE_CALIBRATION_INTERFACE_THRESHOLD`](Dev-Helpers-scope#_helperspre_calibration_interface_threshold) | The uniform cut every interface scope used before the per-distance calibration — a movie colouring default, never calibrated. |
| [`PositionSelection`](Dev-Helpers-scope#_helperspositionselection) | The tracked positions a whole-experiment analysis reads, and why. |
| [`ProgressCallback`](Dev-Helpers-scope#_helpersprogresscallback) |  |
| [`RADIUS_ANALYSIS_DIR`](Dev-Helpers-scope#_helpersradius_analysis_dir) | growth_radius_analysis output roots under Growth_rates_analysis/. |
| [`RAW_LINEAGE_CSV_NAME`](Dev-Helpers-scope#_helpersraw_lineage_csv_name) | The per-channel table the lineage stage writes, before growth_analysis adds its rates (`LINEAGE_CSV_NAME` is that table plus the rates). |
| [`RENDERER_SLOTS`](Dev-Helpers-scope#_helpersrenderer_slots) | The two-panel renderer's slots (growth_movies' movies, growth_analysis's per-position histograms, growth_radius_movies' interface movies): a DRAW ORDER and nothing else — slot A's cells are drawn over slot B's. |
| [`REPORTER_BACKGROUNDS`](Dev-Helpers-scope#_helpersreporter_backgrounds) | The backgrounds a reporter's cell reading can be taken against, all measured by lineage and none chosen here: ``gap`` is the median of the in-crop pixels no segmented cell covers, one number per frame (it collects neighbours' light, so it errs high and rises with the signal); ``outside`` is the uncropped frame beyond the crop rectangle, one number per frame (it misses whatever fills the chamber); ``local`` is per cell, the mean of the cell-free pixels in a box around it, so a field that varies across the chamber is not read as expression (it takes in a bright cluster's own light, so it reads a clustered bright cell low); ``band`` is per cell, the median of the cell-free in-chamber pixels in a band of chamber depth centred on the cell, across the chamber, which follows the field without being carried by one cluster. |
| [`ROLE_NOT_DECLARED`](Dev-Helpers-scope#_helpersrole_not_declared) | What a channel the sample sheet does not bind to a role is called on a figure: its fluorophore and this, never a guessed role. |
| [`SEGMENTATION_DIR_NAME`](Dev-Helpers-scope#_helperssegmentation_dir_name) |  |
| [`SHARED_DISTURBANCE_SHARE_COLUMN`](Dev-Helpers-scope#_helpersshared_disturbance_share_column) | growth_data.csv: the share of the row's windows that hold a shared disturbance, a frame where at least `DISTURBANCE_SHARE` of the positions jumped at once (`timeline.shared_disturbances`). |
| [`SKIP_CELL_PROPS_KEY`](Dev-Helpers-scope#_helpersskip_cell_props_key) | The lineage setting that leaves the per-cell size, shape and intensity columns out of the lineage tables. |
| [`ScopedTableInAnalysisRoot`](Dev-Helpers-scope#_helpersscopedtableinanalysisroot) | A table with a ``scope`` column was given by path where its per-scope output would land in an experiment's ``<scope>/`` directories; nothing was written or removed. |
| [`TRACKING_DIR_NAME`](Dev-Helpers-scope#_helperstracking_dir_name) |  |
| [`TRACKING_OUTPUT_DIR`](Dev-Helpers-scope#_helperstracking_output_dir) | Tracking's own output directory under a channel dir (spelled once; scope re-exports). |
| [`UnscopedTableInAnalysisRoot`](Dev-Helpers-scope#_helpersunscopedtableinanalysisroot) | A scope-less table was given by path where its output would land in an experiment's analysis directory; nothing was written or removed. |
| [`WHOLE_CHANNEL_BIOMASS_METRIC`](Dev-Helpers-scope#_helperswhole_channel_biomass_metric) | growth_data.csv columns the rate is published with: the rate, the drift of the mean cell size that separates it from the biomass rate, and that size at the two ends of the split so a reader sees what the drift was. |
| [`WITHOUT_SHARED_DISTURBANCE`](Dev-Helpers-scope#_helperswithout_shared_disturbance) | ``{headline rate: the same rate without those windows}``, the sensitivity beside it; like `BIOMASS_WEIGHTED_METRICS`, no stage fits or tests these. |
| [`accessory_masks_not_needed`](Dev-Helpers-scope#_helpersaccessory_masks_not_needed) | Why no stage needs this run's masks, or `None` when one does. |
| [`analysis_positions`](Dev-Helpers-scope#_helpersanalysis_positions) | The tracked positions an analysis reads: ``positions.selected`` (which ``--positions`` sets for one run) narrows the tracked tree. |
| [`biomass_weighted_gaps`](Dev-Helpers-scope#_helpersbiomass_weighted_gaps) | Long table of reported vs biomass-weighted per position x channel x split. |
| [`cell_number_rate`](Dev-Helpers-scope#_helperscell_number_rate) | The cell-number growth rate of one channel over one split. |
| [`cell_number_series`](Dev-Helpers-scope#_helperscell_number_series) | The cell-number rate frame by frame, for a time course. |
| [`chamber_aliases`](Dev-Helpers-scope#_helperschamber_aliases) | ``{chamber number: acquired number}`` for the int-keyed readers. |
| [`chamber_flux_roi`](Dev-Helpers-scope#_helperschamber_flux_roi) | growth_of's chamber ROI ``[x, y, w, h]`` in mask coordinates. |
| [`chamber_labels`](Dev-Helpers-scope#_helperschamber_labels) | ``{chamber number: shown name}`` (``{202: "Pos02-02"}``) over every chamber. |
| [`chamber_name`](Dev-Helpers-scope#_helperschamber_name) | The analysed position name of chamber ``k`` of acquired position ``source``. |
| [`chamber_parts`](Dev-Helpers-scope#_helperschamber_parts) |  |
| [`chamber_source`](Dev-Helpers-scope#_helperschamber_source) | The acquired position a chamber is cut from, or ``None`` for a plain one. |
| [`chambered_images`](Dev-Helpers-scope#_helperschambered_images) | Each acquired position that has chambers, with its chambers' names in order. |
| [`chambered_numbers`](Dev-Helpers-scope#_helperschambered_numbers) | The numbers of the acquired positions the config cut into chambers. |
| [`channel_color_map`](Dev-Helpers-scope#_helperschannel_color_map) | Channel -> colour for the growth analyses (`phase` is `PHASE_COLOUR`), with the matching legend labels (`channel_legend`). |
| [`channel_colour`](Dev-Helpers-scope#_helperschannel_colour) | The colour ``channel`` (or cell type) is drawn in: the door's palette entry (`channel_color_map`, `channel_style`'s colours, a cell-type map), matched case-blind, else Phase's grey for Phase, else the channel's `fluorophore_colour`. |
| [`channel_display_order`](Dev-Helpers-scope#_helperschannel_display_order) | *channels* in the order a figure lists them: by the cell type each one shows, never by channel name. |
| [`channel_legend`](Dev-Helpers-scope#_helperschannel_legend) | A legend entry for ``channel``: the cell type its colour stands for ("Prototroph (GFP)"; "mCherry (role not declared)" without a binding), from the labels a `channel_color_map` palette carries. |
| [`channel_pair`](Dev-Helpers-scope#_helperschannel_pair) | The two strain channels this stage's statistics are keyed on, in order. |
| [`channel_style`](Dev-Helpers-scope#_helperschannel_style) | ``(label_of, colour_of)`` for a figure, keyed by LOWER-CASED channel name. |
| [`condition_timeline`](Dev-Helpers-scope#_helperscondition_timeline) | The DISPLAY condition timeline: ``[(label, start frame), ...]`` as declared. |
| [`config_choice`](Dev-Helpers-scope#_helpersconfig_choice) | The canonical value of the enumerated config key ``key``. |
| [`config_switch`](Dev-Helpers-scope#_helpersconfig_switch) | The value of the true/false config key ``key``, or a refusal. |
| [`configured_growth_channels`](Dev-Helpers-scope#_helpersconfigured_growth_channels) | `growth_channels` from the config alone, before the sample sheet narrows it. |
| [`crop_stab_geometry_refusal`](Dev-Helpers-scope#_helperscrop_stab_geometry_refusal) | Check a position's crop and stabilisation rectangles where a stage applies them. |
| [`declared_interval_min`](Dev-Helpers-scope#_helpersdeclared_interval_min) | ``<section>.time_between_images_min`` in minutes, or None when it is unset. |
| [`depth_axis_label`](Dev-Helpers-scope#_helpersdepth_axis_label) | The one wording for a depth axis or column: zero is the true opening, and the offset that places it there assumes the nominal chamber depth. |
| [`depth_offset_um`](Dev-Helpers-scope#_helpersdepth_offset_um) | How far the imaged opening edge sits inside the true chamber mouth (µm): ``chamber_depth_um − (crop_height_px − back_buffer_px) × pixel_size_um``, the crop measured from the chamber's back WALL, not its own closed edge. |
| [`display_position`](Dev-Helpers-scope#_helpersdisplay_position) | How a position is shown: its name (``Pos02-02`` for a chamber). |
| [`display_position_list`](Dev-Helpers-scope#_helpersdisplay_position_list) | Position numbers shown for a reader, joined: ``"Pos01, Pos02-02"``. |
| [`display_position_names`](Dev-Helpers-scope#_helpersdisplay_position_names) | ``text`` with each ``PosNNN`` name in it shown through ``labels``. |
| [`display_position_number`](Dev-Helpers-scope#_helpersdisplay_position_number) | `position_name`, for a reader: ``10202`` → ``"Pos02-02"``. |
| [`expand_roots`](Dev-Helpers-scope#_helpersexpand_roots) | Expand root globs, and an optional registry file, into directories. |
| [`export_settings`](Dev-Helpers-scope#_helpersexport_settings) | ``(digitizer_bits, apply_contrast)``: the two settings bio2tiff turns a raw frame's counts into a TIFF's with, read once for the run and its preview. |
| [`export_was_raw`](Dev-Helpers-scope#_helpersexport_was_raw) | Whether ``position``/``channel``'s TIFFs were exported WITHOUT the contrast stretch, by the export's own record. |
| [`expression_column`](Dev-Helpers-scope#_helpersexpression_column) | The per-cell-frame column name of ``channel`` minus one background. |
| [`expression_columns`](Dev-Helpers-scope#_helpersexpression_columns) | ``DataFrame[expression_minus_<bg> for each background]`` for one reporter. |
| [`expression_value_column`](Dev-Helpers-scope#_helpersexpression_value_column) | ``expression_minus_<background>``: a column of `expression_columns`' frame. |
| [`figure_colour_overrides`](Dev-Helpers-scope#_helpersfigure_colour_overrides) | Lower-cased channel -> colour that figures and growth movies draw it in, where the generic tables would not match the movie. |
| [`fit_usability`](Dev-Helpers-scope#_helpersfit_usability) | ``"ok"`` \| ``"provisional"`` \| ``"refused"`` for a fit row's ``status``. |
| [`flow_mask_types`](Dev-Helpers-scope#_helpersflow_mask_types) | ``optical_flow.mask_types``: the mask sets optical flow reads, one door. |
| [`fluorescence_is_expression`](Dev-Helpers-scope#_helpersfluorescence_is_expression) | ``acquisition.fluorescence_is_expression``: fluorescence measures, not labels. |
| [`fluorophore_colour`](Dev-Helpers-scope#_helpersfluorophore_colour) | A channel's own colour — the fallback when its cell type has none: its fluorophore's (`FLUOROPHORE_COLOURS`), else its name's spectral family's (`FAMILY_COLOURS`), else grey. |
| [`flux_line_depth_frac`](Dev-Helpers-scope#_helpersflux_line_depth_frac) | ``growth_of.flux_line_depth_frac``, clamped to [0, 0.45]; THE resolver. |
| [`flux_line_image_row`](Dev-Helpers-scope#_helpersflux_line_image_row) | The image row growth_of's flux line sits on, or None when there is none to draw: no resolved opening, or a fraction of 0 (the ROI-edge form). |
| [`follow_recorded_colours`](Dev-Helpers-scope#_helpersfollow_recorded_colours) | A study's rows with each group's recorded colour as its ``identity_colour``. |
| [`force_recompute`](Dev-Helpers-scope#_helpersforce_recompute) | True when the user asked for a full recompute (``--force``). |
| [`forget_sheet_narrowing`](Dev-Helpers-scope#_helpersforget_sheet_narrowing) | Let the next stage state its sheet-declared channel skip again. |
| [`frame_interval_min`](Dev-Helpers-scope#_helpersframe_interval_min) | The nominal minutes between frames: ``growth_analysis.time_between_images_min``, or its default when unset (`declared_interval_min`, which refuses a bad value). |
| [`frame_pair_stride`](Dev-Helpers-scope#_helpersframe_pair_stride) | The frame step one flow pair spans: the DOMINANT step of a frame list. |
| [`frame_runs`](Dev-Helpers-scope#_helpersframe_runs) | Sorted frame numbers folded into inclusive ``[first, last]`` runs, the shape the export record and the identity records store frame sets in. |
| [`growth_channels`](Dev-Helpers-scope#_helpersgrowth_channels) | The channels whose tables a growth analysis reads. |
| [`growth_of_geometry`](Dev-Helpers-scope#_helpersgrowth_of_geometry) | The one reading of ``growth_of``'s geometry keys, for run, verify and figures. |
| [`identity_table`](Dev-Helpers-scope#_helpersidentity_table) | ``{channel: {label, partner_label, color}}`` for one chamber's cells. |
| [`interface_scope_gaps`](Dev-Helpers-scope#_helpersinterface_scope_gaps) | What a stage's interface scopes lack because of how ``growth_analysis`` last ran, as one sentence per gap for its message; empty when nothing is missing. |
| [`interface_thresholds`](Dev-Helpers-scope#_helpersinterface_thresholds) | ``{distance µm: cut}`` — ``partner_fraction_<R>um >= cut`` puts a cell-frame in ``interface_<R>um``. |
| [`is_analysis_root`](Dev-Helpers-scope#_helpersis_analysis_root) | Is ``directory`` one experiment's analysis directory: named as one, holding growth_analysis's scope record, or holding a scope's growth table. |
| [`kept_split_tokens`](Dev-Helpers-scope#_helperskept_split_tokens) | The tokens of the split folders whose outputs a reader takes. |
| [`logger`](Dev-Helpers-scope#_helperslogger) |  |
| [`member_config`](Dev-Helpers-scope#_helpersmember_config) | A member experiment's own ``friendchip_config.json``, as stored. |
| [`member_figure_colours`](Dev-Helpers-scope#_helpersmember_figure_colours) | A study member's figure colours as JSON text, for `FIGURE_COLOURS_COLUMN`. |
| [`member_tiff_root`](Dev-Helpers-scope#_helpersmember_tiff_root) | A member experiment's TIFF root, as `_tiff_root` resolves it for that member. |
| [`metric_owner`](Dev-Helpers-scope#_helpersmetric_owner) | The metric a filename is tagged with, or None — by WHOLE token, longest first. |
| [`metric_token`](Dev-Helpers-scope#_helpersmetric_token) | Short, self-explaining discriminator for a growth-trajectory metric. |
| [`missing_reporter_columns`](Dev-Helpers-scope#_helpersmissing_reporter_columns) | The reporter columns a lineage table's header lacks, in a stable order. |
| [`movie_channel_colour`](Dev-Helpers-scope#_helpersmovie_channel_colour) | ``#RRGGBB``: the colour the Movies tab draws ``channel`` in, globally. |
| [`name_list`](Dev-Helpers-scope#_helpersname_list) | A configured list of names — positions, channels — as clean strings. |
| [`name_with_metric`](Dev-Helpers-scope#_helpersname_with_metric) | ``<base>_<metric-token>`` — the qualifier FOLLOWS what the file shows. |
| [`nonfluorescent_strain`](Dev-Helpers-scope#_helpersnonfluorescent_strain) | ``acquisition.nonfluorescent_strain``: one strain of a co-culture has no fluorescence, and is what the labelled strain's marker does not call. |
| [`not_acquired_by_dir`](Dev-Helpers-scope#_helpersnot_acquired_by_dir) | ``{(PosNN, channel): frames}`` the export recorded as not acquired, for every channel that has any. |
| [`not_acquired_frames`](Dev-Helpers-scope#_helpersnot_acquired_frames) | The frames of ``position``/``channel`` the export recorded as not acquired (`not_acquired_by_dir`); empty when none are. |
| [`optical_flow_channel_dirs`](Dev-Helpers-scope#_helpersoptical_flow_channel_dirs) | Return ``(channel, channel_dir)`` under one ``<mask>_<pairing>`` directory. |
| [`optical_flow_job_dir`](Dev-Helpers-scope#_helpersoptical_flow_job_dir) | The ONE door for an optical-flow job directory, in either flow tree. |
| [`other_culture_slots`](Dev-Helpers-scope#_helpersother_culture_slots) | The ``(type key, copy)`` slots of every Culture word with no `CULTURE_COLOURS` entry, in the order they first appear on the sheet (positions ascending, each row's cells in sheet order) — the index into `OTHER_CULTURE_COLOURS`. |
| [`position_labels`](Dev-Helpers-scope#_helpersposition_labels) | ``{number: shown name}`` for code that draws without the config (a worker). |
| [`position_name`](Dev-Helpers-scope#_helpersposition_name) |  |
| [`position_numbers`](Dev-Helpers-scope#_helpersposition_numbers) | ``_parse_position_index`` over a pandas Series, vectorised: float, NaN where a name carries no trailing number. |
| [`position_selection_record`](Dev-Helpers-scope#_helpersposition_selection_record) | `PositionSelection.record` for ``config``'s own tracking tree: what a job record's parameters add, so run and verify compute it alike. |
| [`positions_without_rois`](Dev-Helpers-scope#_helperspositions_without_rois) | Selected positions lacking a usable cropping OR stabilisation rectangle. |
| [`presence_window`](Dev-Helpers-scope#_helperspresence_window) | ``{"first", "last", "n_frames"}`` of the frames where the smoothed count of a channel's cells is at least *min_cells* — the direct reading of "this strain lasted until frame N". |
| [`read_lineage_csv`](Dev-Helpers-scope#_helpersread_lineage_csv) | Read the columns of a lineage CSV that exist, or ``None`` when it cannot serve. |
| [`read_registry`](Dev-Helpers-scope#_helpersread_registry) | A registry is a JSON array of paths, or a newline-delimited list (# comments). |
| [`renderer_slots`](Dev-Helpers-scope#_helpersrenderer_slots-1) | ``{channel name (lower) → renderer slot}``, from `growth_channels`. |
| [`report_positions_without_data`](Dev-Helpers-scope#_helpersreport_positions_without_data) | Name the positions that were asked for but contributed nothing, and warn. |
| [`reporter_background_column`](Dev-Helpers-scope#_helpersreporter_background_column) | The lineage-table column of one reporter background, e.g. |
| [`reporter_channels`](Dev-Helpers-scope#_helpersreporter_channels) | The selected channels that are reporters to MEASURE, never strains to track. |
| [`reporter_columns`](Dev-Helpers-scope#_helpersreporter_columns) | ``(mean, *backgrounds)``: the lineage-table columns of one reporter. |
| [`reporter_export_refusal`](Dev-Helpers-scope#_helpersreporter_export_refusal) | Why this export cannot be measured as expression, or None when it can. |
| [`reporter_table_refusal`](Dev-Helpers-scope#_helpersreporter_table_refusal) | Why a reporter analysis cannot run on these lineage tables, or ``None``. |
| [`resolve_growth_metrics`](Dev-Helpers-scope#_helpersresolve_growth_metrics) | Resolve a configured growth ``metric`` value to the list of metrics to run. |
| [`restore_export_contrast`](Dev-Helpers-scope#_helpersrestore_export_contrast) | Whether a stage that computes on ``position``/``channel``'s TIFF pixels applies the export's contrast transform to each frame itself. |
| [`scoped_analysis_root`](Dev-Helpers-scope#_helpersscoped_analysis_root) | The experiment analysis directory that makes a table with a ``scope`` column given by path a refusal, or ``None`` when it is not one. |
| [`shown_chamber_refusal`](Dev-Helpers-scope#_helpersshown_chamber_refusal) | Why ``name`` cannot name a position: it is a chamber's old shown name. |
| [`skipped_cell_props_refusal`](Dev-Helpers-scope#_helpersskipped_cell_props_refusal) | Why a stage cannot read these lineage tables, or ``None``. |
| [`slot_style`](Dev-Helpers-scope#_helpersslot_style) | *expt_config* re-keyed by renderer slot: ``table[slot]`` is the label and colour of the CHANNEL in that slot (``slot_channels``: slot → channel). |
| [`sort_for_output`](Dev-Helpers-scope#_helperssort_for_output) | Return *df* ordered for a human reading the file, position first. |
| [`source_position`](Dev-Helpers-scope#_helperssource_position) | The acquired position whose raw TIFFs and records ``pos_name`` reads. |
| [`source_position_number`](Dev-Helpers-scope#_helperssource_position_number) | `source_position` for a position number: a chamber's acquired number. |
| [`split_left_uncut`](Dev-Helpers-scope#_helperssplit_left_uncut) | Whether ``growth_analysis.selected_splits`` leaves ``split`` out. |
| [`split_range_for_token`](Dev-Helpers-scope#_helperssplit_range_for_token) | The configured ``(start, end)`` frames of one split token, or ``None``. |
| [`splits_were_removed`](Dev-Helpers-scope#_helperssplits_were_removed) | Whether *config* says the experiment has no splits, for a reader of its outputs. |
| [`stale_cut_refusal`](Dev-Helpers-scope#_helpersstale_cut_refusal) | Why a stage cannot read these splits' growth tables, or ``None``. |
| [`study_type_colours`](Dev-Helpers-scope#_helpersstudy_type_colours) | Cell type to colour, for a figure that pools several experiments. |
| [`style_or_blank`](Dev-Helpers-scope#_helpersstyle_or_blank) | *expt_config* itself, or ``""`` when nothing resolved. |
| [`table_position_selection`](Dev-Helpers-scope#_helperstable_position_selection) | `analysis_positions`' twin for a stage that reads a table's rows (a scope's ``growth_data.csv``) instead of the tracked tree: ``positions.selected`` (which ``--positions`` sets for one run) narrows the positions the table holds, and "narrowed" means a position of the TABLE is left out. |
| [`test_frame_window`](Dev-Helpers-scope#_helperstest_frame_window) | The frames ``--test`` analyses **within one split**. |
| [`test_scope_positions`](Dev-Helpers-scope#_helperstest_scope_positions) | Which positions ``--test`` touches — the ONE door for every growth stage. |
| [`undeclared_split_rows`](Dev-Helpers-scope#_helpersundeclared_split_rows) | ``(frame, left_out)``: a table holding every split in its body, less the rows of a split the config no longer declares, and those splits' labels. |
| [`unread_table_lines`](Dev-Helpers-scope#_helpersunread_table_lines) | The lines naming the lineage tables data_quality's advisory checks went on without, as its message and ``friendchip status`` both word them; none when every table was read. |
| [`unscoped_analysis_root`](Dev-Helpers-scope#_helpersunscoped_analysis_root) | The experiment analysis directory that makes a growth table given by path a refusal, or ``None`` when it is not one. |
| [`uses_legacy_cropped_tree`](Dev-Helpers-scope#_helpersuses_legacy_cropped_tree) | Whether the experiment's frames come from the legacy pre-cropped tree. |
| [`with_chambers`](Dev-Helpers-scope#_helperswith_chambers) | ``names`` with each image that has chambers replaced by its chambers. |
| [`with_figure_colours`](Dev-Helpers-scope#_helperswith_figure_colours) | *style* carrying *source*'s figure colours (`ExperimentStyle.figure_colours`). |
| [`with_position_label`](Dev-Helpers-scope#_helperswith_position_label) | ``df`` with `POSITION_LABEL_COLUMN` right after its integer ``column``. |
| [`without_position_prefix`](Dev-Helpers-scope#_helperswithout_position_prefix) | ``text`` without the position a refusal begins with, for a line that names it. |
| [`write_figure_colours`](Dev-Helpers-scope#_helperswrite_figure_colours) | Record the colours this experiment's figures draw its channels in. |

## [`split_resume`](Dev-Helpers-split_resume)

What the stages that resume split by split share ([INV-21]).

| Name | Summary |
|---|---|
| [`channel_styles`](Dev-Helpers-split_resume#_helperschannel_styles) | ``{group: [colour, name]}``, as the figures draw each channel or cell type. |
| [`kept_warnings`](Dev-Helpers-split_resume#_helperskept_warnings) | Collect the text of every warning ``log`` gives on this thread, for the record of the split being analysed: a later run that keeps it repeats them. |
| [`shown_names`](Dev-Helpers-split_resume#_helpersshown_names) | ``{PosNN: the name a figure shows}`` for the positions that have one of their own (a chamber's). |
| [`split_rate_tables`](Dev-Helpers-split_resume#_helperssplit_rate_tables) | One split's fitted lineage tables, by (position number, channel); a pair without one is absent. |
| [`split_record_decision`](Dev-Helpers-split_resume#_helperssplit_record_decision) | Is the record in one split's directory the one a run would write now? |
| [`split_view_params`](Dev-Helpers-split_resume#_helperssplit_view_params) | What one split's positions, tables, levels, names, colours, chambers and gate resolve to: the part of its record a stage that reads the lineage tables per level shares with its siblings. |
| [`splits_preview`](Dev-Helpers-split_resume#_helperssplits_preview) | The count ``friendchip plan`` shows for a stage that resumes by split. |

## [`stats`](Dev-Helpers-stats)

Shared statistical fits whose SOLVER is part of the contract.

| Name | Summary |
|---|---|
| [`DUNNETT_COLUMNS`](Dev-Helpers-stats#_helpersdunnett_columns) | The columns of a Dunnett table, one row per dosed level. |
| [`dunnett_against_level_zero`](Dev-Helpers-stats#_helpersdunnett_against_level_zero) | Dunnett's test of every dosed level against level 0. |
| [`has_positive_baseline`](Dev-Helpers-stats#_helpershas_positive_baseline) | True where a level-0 mean can normalise a rate: finite AND strictly positive. |
| [`partner_effect_adjusted`](Dev-Helpers-stats#_helperspartner_effect_adjusted) | ``growth ~ chamber + b_partner·partner + b_own·own + b_depth·depth``. |
| [`track_clustered_slope_p`](Dev-Helpers-stats#_helperstrack_clustered_slope_p) | ``(two-sided p, n_tracks)`` of the slope of ``y`` on ``x``, SEs clustered by track. |

## [`timeline`](Dev-Helpers-timeline)

Where a timelapse's medium switched, and where each stretch of it is steady.

| Name | Summary |
|---|---|
| [`NOT_ASSESSED`](Dev-Helpers-timeline#_helpersnot_assessed) | The column's value on a window of a movie no disturbance could be looked for in: never a blank, which says the search ran and found none. |
| [`SHARED_DISTURBANCE_COLUMN`](Dev-Helpers-timeline#_helpersshared_disturbance_column) | The column of the fitted lineage table naming the shared disturbances a row's fit window holds (``40`` or ``40;41``). |
| [`SHARED_DISTURBANCE_NOTE`](Dev-Helpers-timeline#_helpersshared_disturbance_note) | What a shared disturbance is and is not, in the one wording the figures, the verdict and ``friendchip status`` carry. |
| [`SHARED_DISTURBANCE_RECORD_NAME`](Dev-Helpers-timeline#_helpersshared_disturbance_record_name) | growth_analysis's record of the shared disturbances it labelled the windows with, at the root of its output directory. |
| [`current_shared_disturbances`](Dev-Helpers-timeline#_helperscurrent_shared_disturbances) | The record in *analysis_dir* when it still answers for the tables there now: the same positions, reporters and rule, every table unchanged ([INV-21]). |
| [`disturbance_rule`](Dev-Helpers-timeline#_helpersdisturbance_rule) | The constants `shared_disturbances` decides by: part of the key a growth fit and the record are current under, so a changed rule labels again. |
| [`disturbances_held`](Dev-Helpers-timeline#_helpersdisturbances_held) | For each run of *window_len* consecutive rows of one track, the disturbed frames it holds. |
| [`disturbed_window_summaries`](Dev-Helpers-timeline#_helpersdisturbed_window_summaries) | How many growth windows hold a shared disturbance, for the stage message and ``status``: one line saying what is counted, one per split that has any. |
| [`draw_switch_evidence_figure`](Dev-Helpers-timeline#_helpersdraw_switch_evidence_figure) | ``data_quality_switch_<frame>``: what ``switch_evidence`` is read from, over `SWITCH_VIEW_H` on either side of one declared switch. |
| [`draw_switch_figure`](Dev-Helpers-timeline#_helpersdraw_switch_figure) | ``data_quality_medium_switch``: the traces the switch detector read. |
| [`find_shared_disturbances`](Dev-Helpers-timeline#_helpersfind_shared_disturbances) | Look for the movie's shared disturbances in the tables lineage wrote: the record growth_analysis labels its windows by. |
| [`frames_inside`](Dev-Helpers-timeline#_helpersframes_inside) | The disturbed frames a growth window inside *window* could hold: the jump at frame f is the step from f-1 to f, so both must lie in it. |
| [`frames_text`](Dev-Helpers-timeline#_helpersframes_text) | ``frame 40`` or ``frames 40, 41``, as the figures and ``status`` name them. |
| [`label_state`](Dev-Helpers-timeline#_helperslabel_state) | ``(assessed, holds one)`` per row of `SHARED_DISTURBANCE_COLUMN`, as two boolean Series: the one reading of the column. |
| [`measure_timeline`](Dev-Helpers-timeline#_helpersmeasure_timeline) | The whole-movie switch and steady-state measurement over *positions*. |
| [`movie_split_order`](Dev-Helpers-timeline#_helpersmovie_split_order) | ``(the splits read, the stale tracking folders left alone)`` of every split the movie holds, whatever a stage's ``selected_splits`` leaves out: one answer for `data_quality` and the search for shared disturbances. |
| [`read_shared_disturbances`](Dev-Helpers-timeline#_helpersread_shared_disturbances) | growth_analysis's record of the shared disturbances, or None when there is none to read (a tree analysed before it existed). |
| [`recorded_disturbed_frames`](Dev-Helpers-timeline#_helpersrecorded_disturbed_frames) | The shared disturbances' frames a figure may shade: the recorded ones, and none without a record or when nobody could look. |
| [`shared_disturbance_record_path`](Dev-Helpers-timeline#_helpersshared_disturbance_record_path) | Where growth_analysis records the shared disturbances it labelled by: the one locator its readers use. |
| [`switch_cohort_summaries`](Dev-Helpers-timeline#_helpersswitch_cohort_summaries) | One line per declared switch with both rates of at least one channel. |
| [`switch_summary`](Dev-Helpers-timeline#_helpersswitch_summary) | One line on the medium switch, for the stage message and ``status``. |
| [`window_summaries`](Dev-Helpers-timeline#_helperswindow_summaries) | One line per declared analysis window against the steady intervals. |

## [`video`](Dev-Helpers-video)

One door for writing MP4s: NVENC on the GPU, with a graceful CPU fallback.

| Name | Summary |
|---|---|
| [`CPU_CODEC`](Dev-Helpers-video#_helperscpu_codec) |  |
| [`FfmpegVideoWriter`](Dev-Helpers-video#_helpersffmpegvideowriter) | cv2.VideoWriter-compatible writer that pipes BGR frames to ffmpeg. |
| [`MAX_NVENC_SESSIONS`](Dev-Helpers-video#_helpersmax_nvenc_sessions) |  |
| [`NVENC_CODEC`](Dev-Helpers-video#_helpersnvenc_codec) |  |
| [`NVENC_MIN_DIM`](Dev-Helpers-video#_helpersnvenc_min_dim) |  |
| [`encode_pngs_to_mp4`](Dev-Helpers-video#_helpersencode_pngs_to_mp4) | Encode an ordered list of PNGs to an MP4 through :func:`open_video_writer`. |
| [`ffmpeg_available`](Dev-Helpers-video#_helpersffmpeg_available) | Whether an ``ffmpeg`` program is on the path. |
| [`ffmpeg_bin`](Dev-Helpers-video#_helpersffmpeg_bin) | Absolute path to the ffmpeg binary (falls back to bare name for PATH lookup). |
| [`nvenc_available`](Dev-Helpers-video#_helpersnvenc_available) | True iff the ffmpeg binary can actually encode with NVENC on this machine. |
| [`open_video_writer`](Dev-Helpers-video#_helpersopen_video_writer) | Open a writer: NVENC → libx264 → cv2 mp4v, first one that opens. |
| [`quality_to_cq`](Dev-Helpers-video#_helpersquality_to_cq) | Map the 0–100 quality knob to a constant-quality value (lower = better). |
| [`resolve_gpu_encode`](Dev-Helpers-video#_helpersresolve_gpu_encode) | Resolve a ``gpu_encode`` config value to an effective GPU/CPU decision. |

## [`violins`](Dev-Helpers-violins)

Violin figures that compare one measurement over many chambers.

| Name | Summary |
|---|---|
| [`BinnedValues`](Dev-Helpers-violins#_helpersbinnedvalues) | One chamber's values of one group, counted on a fixed grid. |
| [`VIOLIN_MIN_OBSERVATIONS`](Dev-Helpers-violins#_helpersviolin_min_observations) | A chamber with fewer observations than this in a group is not drawn there: its histogram is mostly noise and would count as much as a full chamber's. |
| [`Violin`](Dev-Helpers-violins#_helpersviolin) | One violin's outline: bin centres and the density there. |
| [`ViolinPanel`](Dev-Helpers-violins#_helpersviolinpanel) | One panel: per level, each group's chambers (``{chamber: its values}``). |
| [`bin_values`](Dev-Helpers-violins#_helpersbin_values) | Count values on the grid of multiples of *width*; None when none is finite. |
| [`chamber_violin`](Dev-Helpers-violins#_helperschamber_violin) | The violin of one group at one level, each chamber counting once; None when no chamber has enough observations. |
| [`draw_violins`](Dev-Helpers-violins#_helpersdraw_violins) | Draw one figure: the panels side by side, per level one violin per group. |
| [`tint`](Dev-Helpers-violins#_helperstint) | *colour* mixed with white. |
| [`violin_limits`](Dev-Helpers-violins#_helpersviolin_limits) | The y range that holds every one of these violins whole. |

## [`worklog`](Dev-Helpers-worklog)

Worker-side log records reach the stage's own log file.

| Name | Summary |
|---|---|
| [`driver_console_level`](Dev-Helpers-worklog#_helpersdriver_console_level) | The level the DRIVER's console is showing, for the worker to mirror. |
| [`make_worker_log_relay`](Dev-Helpers-worklog#_helpersmake_worker_log_relay) | A relay when the driver has a stage log to relay INTO, else ``None``. |
| [`worker_log_call`](Dev-Helpers-worklog#_helpersworker_log_call) | Install this worker's log handlers, then run ``_fn(job)``. |
