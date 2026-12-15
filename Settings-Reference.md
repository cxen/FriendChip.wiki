# Settings Reference

Every setting the webapp shows with a help button, in the order the webapp shows them: why it is there, what it does, and the config keys it writes with their defaults. The text is the webapp's own help, so this page and the popovers say the same thing. For a tour of the webapp and how a config is saved, see [[Configuration and the Webapp]].

This page is generated from the source each time the wiki is published; do not edit it by hand.

## Experiment

### Experiment name

**Why it is here.** A readable name for messages, so you know which experiment a notification is about.

**What it does.** A label for you. It heads each stage notification. No analysis reads it.

| Config key | Default |
|---|---|
| `experiment.name` | blank |

### Notes

**Why it is here.** A place to keep what you want to remember about the experiment beside its data.

**What it does.** Free text about the experiment, kept in its config. Nothing reads it; it is for you.

| Config key | Default |
|---|---|
| `experiment.notes` | blank |

## Bio2TIFF

### Position groups

**Why it is here.** A file can hold several groups of positions, and you may want only some of them, or only part of the timelapse.

**What it does.** Mark-and-Find groups from the file, with the positions and frames to export from each.

| Config key | Default |
|---|---|
| `positions.mark_and_find_groups_selection` | blank |

### Export

**Why it is here.** Not every acquired channel is needed; leaving one out saves export time and disk space.

**What it does.** Whether this channel is written out as TIFFs. Untick one to leave it out; it stays unticked when you scan again.

| Config key | Default |
|---|---|
| `channels.selected` | blank |

### Channel names

**Why it is here.** Results, colours and figures follow the fluorophore a channel holds, and the microscope's filter label does not say which one that is.

**What it does.** The fluorophore each channel holds — your word, not the microscope's filter label. Leave it blank to use the sample sheet (the strain's fluorophore of that colour, e.g. `StrainB-mTomato` → `mTomato`). Type a name when the sheet can't tell: a channel with no name cannot be exported, and naming one ticks it.

| Config key | Default |
|---|---|
| `acquisition.channel_names` | blank |

### Digitizer bits

**Why it is here.** Cameras record 8, 12 or 16 bits per pixel and the exported TIFFs are always 16-bit; this says how far to scale the raw values to fill that range.

**What it does.** Bit depth of the raw data. **8**- and **12**-bit data are scaled up to the 16-bit range of the exported TIFFs; **16** is written as read. Changing it re-exports every frame at the next run.

| Config key | Default |
|---|---|
| `acquisition.digitizer_bits` | `"16"` |

### Contrast adjustment

**Why it is here.** Makes dim channels easy to see when you open the exported TIFFs yourself. The image stages stretch each frame as they read it, so the masks are the same either way; leave it off to keep the camera's intensities in the TIFFs.

**What it does.** Stretches each frame on its own during export (0.1–99.9 percentile; Phase on its centre third, then gamma 0.6). Exported fluorescence then no longer holds the camera's intensities, and frames cannot be compared. Off, the TIFFs keep the camera's counts and segmentation, stabilisation and denoising apply the same stretch as they read each frame, so masks are the same either way. Default off; changing it re-exports.

| Config key | Default |
|---|---|
| `acquisition.contrast_adjustment` | `false` |

### Fluorescence is expression

**Why it is here.** Some experiments measure how much a reporter is expressed instead of using colour to tell strains apart; this switches FriendChip from sorting cells by colour to measuring each cell's fluorescence.

**What it does.** For one strain whose every cell carries the reporters. Phase is segmented and tracked; cells are **not** sorted into GFP and mCherry. Every channel, Phase included, is exported without the contrast stretch; the digitizer scaling still applies, so the TIFFs hold the camera's counts only at 16 bits. Each other selected channel is measured per cell as `intensity_mean_<channel>`, with a background from the gaps between cells, one from outside the chamber, and a local one per cell from the cell-free pixels around it. Changing it means re-exporting and re-running from segmentation.

| Config key | Default |
|---|---|
| `acquisition.fluorescence_is_expression` | `false` |

## Crop / Stabilisation

### Rotation

**Why it is here.** A chip placed slightly off-axis shows its chambers tilted, and a rectangle cannot follow a tilted chamber: it either cuts the chamber or takes in the wall and the next chamber; depth from the opening is only right along a straight chamber.

**What it does.** Turns the image by this many degrees (positive = counter-clockwise, at most 10 either way) about its centre, before the crop. The page shows the turned image, and the crop and stabilisation rectangles are drawn on it; every stage that crops (denoising, segmentation, lineage&rsquo;s intensities, optical flow, movies, data quality) turns each frame the same way first, in the same step as the stabilisation shift. The corners the turn leaves empty are black; a rectangle reaching into them is refused. One angle per exported image, shared by its chambers; **Apply to all images** sets every image at once. Written to `crop_stabilisation.image_rotation_deg`. 0 changes nothing. Turning interpolates between pixels, as the stabilisation shift already does, so it smooths intensities slightly; changing the angle later makes every stage from denoising and segmentation on run again.

| Config key | Default |
|---|---|
| `crop_stabilisation.image_rotation_deg` | blank |

### Chambers

**Why it is here.** When one field of view shows two chambers, one crop mixes them: depth, neighbour density and backgrounds would run across the wall between them.

**What it does.** **Add chamber** cuts the image into chambers, each with its own crop and stabilisation rectangles, analysed as a position of its own. Chamber *k* of PosNN is the position PosNN-*kk* (Pos02&rsquo;s second chamber is Pos02-02), its folders and files named so, beside its image&rsquo;s in a sorted listing; the image itself is no longer analysed. The first press keeps the rectangles already drawn as chamber 1 and adds chamber 2 with the same stabilisation rectangle and a crop to draw; each later press adds the next chamber, up to 99. **Remove chamber** removes one; the other chambers keep their numbers, and with one chamber left the image is one position again, with that chamber&rsquo;s rectangles. Crops of one image&rsquo;s chambers may not overlap. Written as `source` in each chamber&rsquo;s `crop_stabilisation.positions` entry.

| Config key | Default |
|---|---|
| `crop_stabilisation.positions` | blank |

### Crop rectangle

**Why it is here.** The camera sees more than the chamber; cropping to it keeps the surroundings out of every later stage and makes them faster.

**What it does.** The region kept from every frame.

| Config key | Default |
|---|---|
| `crop_stabilisation.positions` | blank |

### Stabilisation rectangle

**Why it is here.** The stage drifts slightly during a long timelapse; aligning every frame on a feature that does not move keeps each cell in place so it can be tracked.

**What it does.** A static feature (e.g. a chip wall) used to align frames and cancel drift. Must not overlap the crop.

| Config key | Default |
|---|---|
| `crop_stabilisation.positions` | blank |

## Pipeline Settings

### Data Selection

#### Positions (Data Selection)

**Why it is here.** Drops a position with a problem, such as an empty or damaged chamber, from every later stage without exporting again.

**What it does.** Positions processed by every stage **after** export. Export takes its positions from the Position groups on the Bio2TIFF page, and an export, or a save of those groups, ticks every exported position here again: untick positions here after exporting.

| Config key | Default |
|---|---|
| `positions.selected` | blank |

#### Channels

**Why it is here.** Sets which exported channels the pipeline works on, so an unused channel costs no time.

**What it does.** The experiment's channels: what export writes and segmentation reads. Tracking and lineage take the strain channels among them unless their own channel lists say otherwise. With *Fluorescence is expression* on, a reporter channel is exported and measured per cell but not segmented or tracked.

| Config key | Default |
|---|---|
| `channels.selected` | blank |

#### Timelapse splits

**Why it is here.** Experiments often change the medium partway through and cells behave differently in each period; splitting the timelapse keeps those periods from being averaged together.

**What it does.** Named segments analysed separately. Each starts at a frame; a blank end runs to the frame before the next split, a typed end can leave a gap (e.g. baseline 1–26, starved 75–382). Frames outside every split are dropped. An end left blank stays blank after a save and follows the next split's start when that moves. A save says, beside the table, what it did to a row: a split starting outside the exported frames or with no name or start is not saved, an end below its start makes a one-frame split, and splits that overlap are named and saved as typed. Empty = one segment.

| Config key | Default |
|---|---|
| `splits.split_ranges` | blank |
| `splits.selected` | blank |
| `splits.auto_ends` | blank |

### Denoising

#### Denoising channels

**Why it is here.** Noisy fluorescence can break cells apart or merge them in segmentation; denoising only the channels that need it saves time.

**What it does.** Channels to denoise. Unticked channels are still copied (cropped, unremapped) so later stages get every channel. Untick all to skip the stage. A denoised fluorescence channel is not quantitative: use it for segmentation only.

| Config key | Default |
|---|---|
| `denoising.channels` | `"*"` |

#### Method

**Why it is here.** Different kinds of noise respond to different filters, so you can try another when one does not help.

**What it does.** **Wavelet** (default), **TV**, **bilateral** or **non-local means**. All CPU.

| Config key | Default |
|---|---|
| `denoising.method` | `"wavelet"` |

#### Wavelet

**Why it is here.** How strongly the wavelet filter smooths: too little leaves the noise, too much blurs cell edges.

**What it does.** **Strength**: how hard coefficients are shrunk. **Mode**: hard or soft thresholding.

| Config key | Default |
|---|---|
| `denoising.params` | blank |

#### TV-Chambolle

**Why it is here.** How strongly this filter flattens noise; too strong a setting erases the thin gaps between cells.

**What it does.** Favours flat regions. **Weight**: smoothing strength, above 0; a save refuses 0 or below, at which every frame would fail. **Eps**: stopping tolerance.

| Config key | Default |
|---|---|
| `denoising.params` | blank |

#### Bilateral

**Why it is here.** What the filter treats as noise and what as a real edge, so cell outlines stay sharp.

**What it does.** Edge-preserving. **σ color** weights by intensity similarity, **σ spatial** by distance, above 0; a save refuses 0 or below, at which every frame would get NaN pixels.

| Config key | Default |
|---|---|
| `denoising.params` | blank |

#### Non-local means

**Why it is here.** How strongly the filter averages and how far it looks for similar patches; a wider search is slower.

**What it does.** Averages similar patches. **h**: strength. **Patch size / dist**: the patch search, each at least 1; a save refuses less (a distance of 0 leaves every frame unchanged).

| Config key | Default |
|---|---|
| `denoising.params` | blank |

### Segmentation

#### Use denoised images

**Why it is here.** For images too noisy for Omnipose to outline cells reliably. It changes the images the masks are drawn from, and the colour calls with them.

**What it does.** Segment the denoised images instead of the raw TIFFs. Run denoising first. The identity rule then reads its red/green ratio from the denoised fluorescence, which is not quantitative (every method stretches each frame on its own; wavelet adds CLAHE), so strain calls stop being fluorescence measurements. Reporter readouts still read the raw TIFFs. With no denoised images at all, segmentation reads the raw TIFFs and the log says so; images denoised with another method or other settings are refused, so re-run denoising after changing them.

| Config key | Default |
|---|---|
| `segmentation.use_denoised` | `false` |

#### Derive GFP masks from Phase

**Why it is here.** Omnipose on fluorescence tends to split cells where two strains touch; outlining cells on Phase and then deciding each one's colour gives whole cells there.

**What it does.** Phase is segmented (every cell), and the identity rule assigns each cell GFP or mCherry, or leaves an object it cannot call in neither. GFP's own Omnipose masks are never tracked (Omnipose on fluorescence fragments cells at the interface); under the Validated rule they are kept in `<GFP>_omnipose/` as evidence only. Default on; off = segment GFP directly (pre-2026).

| Config key | Default |
|---|---|
| `segmentation.derive_gfp_from_phase` | `true` |

#### Derive mCherry masks from Phase

**Why it is here.** Taking the second strain's masks from the same Phase cells means a cell is counted in one channel at most, never in both.

**What it does.** The red-family channel's masks (mCherry, or whatever you named it) = the Phase cells called that colour, plus objects Phase missed (only in frames with enough called cells). Omnipose's own masks stay in `<channel>_omnipose/`. Every Phase cell then sits in at most one channel (an unassigned object is in neither). Needs the GFP option. Default on. Off: that channel is tracked from Omnipose's own masks, boundary-cleaned in `<channel>/`, while an uncleaned copy in `<channel>_omnipose/` still feeds the GFP derivation.

| Config key | Default |
|---|---|
| `segmentation.derive_mcherry_from_phase` | `true` |

#### Segmentation max GPU jobs

**Why it is here.** Gives segmentation its own limit on how many positions share a card, apart from the other GPU stages.

**What it does.** Ceiling on segmentation positions run at once on each GPU, for this stage only. **0** (default) = the Compute section's Max GPU jobs. Measured gains flatten past 6. Still a ceiling: the count run is sized to free VRAM, cores and RAM.

| Config key | Default |
|---|---|
| `segmentation.max_gpu_jobs` | `0` |

#### Omnipose mask threshold

**Why it is here.** Omnipose sometimes drops patches of real cells for a frame; a lower cut lets more of each image count as cell, which keeps those cells.

**What it does.** How much of Omnipose's distance field counts as cell. Default **-2**. Lower admits more: try **-4** (with tiling off) if patches of cells vanish for single frames. **-5** masks the empty chamber. Set per experiment; changing it re-segments.

| Config key | Default |
|---|---|
| `segmentation.omnipose.mask_threshold` | `-2.0` |

#### Tile frames

**Why it is here.** Omnipose adjusts brightness tile by tile; on some images that loses patches of cells, which working on the whole frame at once avoids.

**What it does.** On (default): each frame is cut into tiles normalised separately. Off: the whole frame at once — helps against single-frame patch dropouts.

| Config key | Default |
|---|---|
| `segmentation.omnipose.tile` | `true` |

#### Pre-smooth sigma

**Why it is here.** A slight blur can stop Omnipose from losing whole frames on grainy images, at the risk of merging neighbouring cells.

**What it does.** Gaussian blur (σ, px) on the image Omnipose sees; nothing else reads it. **0** = off (default). Try **0.7** if whole frames collapse every few frames. **1.0** merges cells. 0–3; outside that it is clamped. Changing it re-segments.

| Config key | Default |
|---|---|
| `segmentation.omnipose.presmooth_sigma` | `0.0` |

#### Smallest object

**Why it is here.** Specks and slivers at cell junctions are not cells; on images at another magnification, the size that tells them from a cell is another one.

**What it does.** Omnipose drops any object with fewer pixels than this. An area in pixels, not scaled by the pixel size. Default **30**; **0** keeps every object. Changing it re-segments.

| Config key | Default |
|---|---|
| `segmentation.omnipose.min_size` | `30` |

#### Flow threshold

**Why it is here.** It can remove badly formed masks on images where Omnipose draws some; it is off because it did not help on crowded chambers.

**What it does.** Omnipose drops a mask whose shape disagrees with the flow field it was drawn from by more than this. Default **0** = the check is off. On 12 crowded frames 0.4 gave no better masks for tracking and took 80% longer. Changing it re-segments.

| Config key | Default |
|---|---|
| `segmentation.omnipose.flow_threshold` | `0.0` |

#### Phase model

**Why it is here.** The built-in model was trained on other people's images; one trained on yours may outline your cells better.

**What it does.** The network that outlines cells in Phase. Blank = `bact_phase_omni`. Type another built-in (`bact_fluor_omni`, `worm_omni`, `worm_bact_omni`, `worm_high_res_omni`, `cyto2_omni`) or the path of a model file you trained with Omnipose; a relative path starts at the experiment folder. A name or path that does not exist is refused. Changing it, or retraining the file, re-segments.

| Config key | Default |
|---|---|
| `segmentation.omnipose.model_phase` | blank |

#### Fluorescence model

**Why it is here.** Under the Validated identity rule the fluorescence masks are the evidence for which strain a cell is, so a better model there can improve those calls.

**What it does.** As the Phase model, for the fluorescence images Omnipose segments. Blank = `bact_fluor_omni`. It is used only for the channels ticked under **Applies to**, which starts as Phase alone, so tick the fluorescence channel too; the threshold, tiling and the other settings here then apply to it as well.

| Config key | Default |
|---|---|
| `segmentation.omnipose.model_fluorescence` | blank |

#### Omnipose knob channels

**Why it is here.** The tuned Omnipose settings help on Phase but can hurt on a fluorescence channel, so you choose where they apply.

**What it does.** Channels the Omnipose settings here apply to, the models included; others keep the defaults. Default **Phase** only — on mCherry, -4 / untiled can mask a whole empty frame. Changing it re-segments.

| Config key | Default |
|---|---|
| `segmentation.omnipose.channels` | `["Phase"]` |

#### Identity rule

**Why it is here.** Cells where the two strains meet are the hardest to assign to a strain, and this chooses how that call is made.

**What it does.** How each Phase cell gets its channel. **Validated** (default): mCherry when the mCherry mask covers half the cell or its calibrated mCherry share exceeds the threshold, unless GFP's own masks cover it (half the cell, or 95% where both masks do); a small object under neither mask is unassigned, and so is one of any size whose calibrated mCherry share is between 0.5 and 0.9. **Mask coverage only**: mCherry when the mCherry mask covers more than 80% of the cell; misses unmasked interface cells. **Plane**: experimental, scored worse — don't compare it with other runs.

| Config key | Default |
|---|---|
| `segmentation.gfp_derivation.identity_rule` | `"validated"` |

#### Plane floor

**Why it is here.** Under the Plane rule a cell too dim in both colours should not be forced into either strain; this sets how bright is bright enough.

**What it does.** Plane rule only. A cell carries a colour when its signal clears this fraction of the position's bright-cell reference. Neither colour = **unassigned**. Default 0.35.

| Config key | Default |
|---|---|
| `segmentation.gfp_derivation.plane_floor` | `0.35` |

#### Min corroborated cells

**Why it is here.** A stray mask on a channel with no cells would otherwise add false objects; asking for a few confirmed cells first stops that, and marks when each strain is present.

**What it does.** Every identity rule reads it. In a frame where fewer Phase cells than this are called a colour, no Omnipose object outside the Phase cells is admitted into that channel, so a false mask on an empty channel admits nothing; the cells already called keep their colour (under Plane they are unassigned instead). The strain's presence window runs from the first to the last frame where a 9-frame rolling median of that count reaches this number. Default 3.

| Config key | Default |
|---|---|
| `segmentation.gfp_derivation.min_corroborated_cells` | `3` |

#### Calibrated ratio threshold

**Why it is here.** A cell the mCherry mask misses can still be clearly red in its own pixels; this sets how red it must be to count.

**What it does.** Calibrated mCherry/(mCherry+GFP) above which a Phase cell the mCherry mask covers by less than half is called mCherry, unless GFP's own masks cover half of it. Under Validated, on a frame with GFP's own masks, a cell no mask covers whose share is between 0.5 and 0.9 is unassigned whatever this says, so at the default 0.75 such a cell is called mCherry only above 0.9. Under Plane, a cell clearing both floors is mCherry above it and GFP below 1 − it. 0–1; default 0.75.

| Config key | Default |
|---|---|
| `segmentation.gfp_derivation.calibrated_ratio_threshold` | `0.75` |

### Tracking & Lineage

#### Tracking channels

**Why it is here.** Tracking costs time per channel, and the analyses need only the strain channels; add Phase only if you want to look at its tracks.

**What it does.** Channels to track. Empty = the strain channels: Phase is left out unless it is the only channel (no analysis reads Phase tracks on a co-culture). Tick Phase here to track it too, e.g. for the Tracking Viewer.

| Config key | Default |
|---|---|
| `tracking.channels` | blank |

#### Max distance

**Why it is here.** Cells move between frames; this bounds how far a cell may move and still be the same cell, so neighbours are not linked by mistake.

**What it does.** Farthest a cell that overlaps nothing in the next frame may move and still be linked to a cell there. Cells whose masks overlap are linked first, at any distance. px; default 50. A pixel value tuned on images at 0.13 µm per pixel: it is not scaled by the pixel size.

| Config key | Default |
|---|---|
| `tracking.max_distance` | `50` |

#### Max angle

**Why it is here.** A real division leaves the daughters roughly in line with the mother; limiting the angle stops a neighbouring cell being taken for a daughter.

**What it does.** Division cone: a second daughter must lie within this angle of the mother's long axis. Ordinary links are not limited. °; default 30.

| Config key | Default |
|---|---|
| `tracking.max_angle` | `30` |

#### Momentum

**Why it is here.** Cells in a chamber are pushed along steadily; favouring links that continue each cell's motion picks the right cell in a crowd.

**What it does.** Bias links toward each cell's prior motion.

| Config key | Default |
|---|---|
| `tracking.use_momentum` | `true` |

#### Momentum weight

**Why it is here.** How much a cell's earlier motion counts when choosing where it went; too much can link a cell to the wrong neighbour ahead of it.

**What it does.** Strength of the momentum bias: at most weight ÷ 10 off the link distance (5% at the default **0.5**), whatever the speed. **0** = no bias; turn Momentum off for the exact unbiased path. Up to **10**, where an aligned link's distance reaches zero.

| Config key | Default |
|---|---|
| `tracking.momentum_weight` | `0.5` |

#### Division area band

**Why it is here.** Two daughters together are about the size of their mother; checking that stops a neighbour being taken for a daughter in a packed chamber.

**What it does.** A division counts only when the daughters' areas sum to this range × the mother's. Default **0.7, 1.3**. Blank = angle rule only, which accepts neighbours as daughters in packed columns. Changing it re-tracks.

| Config key | Default |
|---|---|
| `tracking.division_area_band` | `[0.7, 1.3]` |

#### Use GPU

**Why it is here.** The GPU makes tracking much faster; switching it off is for checking that a result does not depend on the device.

**What it does.** On (default): GPU when available, else CPU. Off: force CPU (~5× slower). Results are the same except on exact orientation ties — a reproducibility check, not a quality setting. Changing it does not re-track finished splits; to compare the two, re-run tracking with `--force`.

| Config key | Default |
|---|---|
| `tracking.use_gpu` | `true` |

#### Tracking max GPU jobs

**Why it is here.** Tracking keeps getting faster with more positions per card than other stages do, so it has a limit of its own.

**What it does.** Ceiling on tracking positions run at once on each GPU, for this stage only (default 12): tracking keeps gaining past the global 6. **0** = the Compute section's Max GPU jobs. Still a ceiling: the count run is sized to free VRAM, cores and RAM.

| Config key | Default |
|---|---|
| `tracking.max_gpu_jobs` | `12` |

#### Lineage channels

**Why it is here.** Building lineages costs time per channel; narrow it when you need only some channels.

**What it does.** Channels to build lineages for. Empty = the strain channels, as for tracking (Phase only when it is the only channel).

| Config key | Default |
|---|---|
| `lineage.channels` | blank |

#### Skip cell properties

**Why it is here.** Measuring every cell makes lineage slow; skip it only to look at the tracks quickly, since the growth analyses need the measurements.

**What it does.** Leave out per-cell size/shape/intensity for a faster export. Only for inspecting the tracks: every growth analysis needs these properties and refuses a table built without them. Turn this off and re-run lineage before the growth analyses.

| Config key | Default |
|---|---|
| `lineage.skip_cell_props` | `false` |

### Growth Analysis

#### Recalculate growth rates

**Why it is here.** Fitting growth rates takes time; reusing a fit nothing has changed since makes repeat runs faster without changing any result.

**What it does.** On: refit every window on every run. Off: reuse a channel's fitted table only when it was fitted with the current growth settings and the tracking table has not changed since; anything else is refitted. Off only saves time.

| Config key | Default |
|---|---|
| `growth_analysis.calculate_growth` | `true` |

#### Truncate tracks at jumps

**Why it is here.** A sudden jump in a cell's area is usually a segmentation error; you choose whether to keep the parts of the track on both sides of it or end the track there.

**What it does.** On: end a track at its first area jump. Off (default): split it there and keep every usable segment.

| Config key | Default |
|---|---|
| `growth_analysis.truncate_at_jump` | `false` |

#### Pixel size

**Why it is here.** Turns pixels into micrometres, so cell sizes and distances are in real units; it depends on the objective and the camera.

**What it does.** µm per pixel, for every channel. Default 0.13 (100× oil). **Detect** reads the source file's calibration.

| Config key | Default |
|---|---|
| `growth_analysis.pixel_size_um` | `0.13` |

#### Grouping factor

**Why it is here.** Results are compared between groups of positions, such as doses or media, and FriendChip needs to know which factor defines the groups.

**What it does.** The factor results are reported per (dose, medium, strain pairing…). **Auto**: the one treatment that varies in `Metadata.txt`, else the Mark-and-Find group names if they vary; refuses if two treatments do. **None** pools every position — only for a single-condition experiment.

| Config key | Default |
|---|---|
| `analysis.factors.group_by` | `"auto"` |

#### Dose factor

**Why it is here.** A dose-response fit needs a numeric dose; this names the factor that holds it.

**What it does.** The numeric axis for IC50, the Greulich fit and vs-dose views. **Auto**: the one varying numeric sample-sheet column with a unit (never a strains.csv property). **None** skips dose-response. A blank value is read as Auto.

| Config key | Default |
|---|---|
| `analysis.factors.dose` | `"auto"` |

#### Dose applied in splits

**Why it is here.** The drug is often present for only part of an experiment; naming those splits keeps dose comparisons to the periods that actually had it.

**What it does.** Splits that actually received the treatment. Elsewhere a level label is just position-to-position variation — a noise floor. Blank = **unknown**, not none: the dose-response fit then runs on every split, and no prototroph and auxotroph are taken out together.

| Config key | Default |
|---|---|
| `analysis.factors.dose_splits` | blank |

#### Frames per window

**Why it is here.** Each growth rate is fitted over a short run of frames: more frames give steadier rates but fewer of them, and lose the short tracks.

**What it does.** Frames in each growth-rate window (at least 2), so changing it changes every rate. A track or jump-gate segment shorter than this gets no rate. Default 5.

| Config key | Default |
|---|---|
| `growth_analysis.min_image_number` | `5` |

#### Min cells / frame

**Why it is here.** A position with a handful of cells gives an unreliable average yet counts as much as a full one; leaving it out of the comparisons keeps them fair.

**What it does.** A position & channel with fewer cells than this (median per frame) keeps its rows but is left out — and named — in every level statistic. In a split named under Dose applied in splits, a prototroph and an auxotroph sharing a position leave together when either is below it. Default 20; **0** = off.

| Config key | Default |
|---|---|
| `growth_analysis.min_cells_per_frame` | `20.0` |

#### Excluded positions

**Why it is here.** A position can be technically bad, for example a chamber that emptied, while its numbers look normal; this takes it out of the comparisons and records why.

**What it does.** One `Pos02: reason` per line. The position (both strains) leaves every per-level statistic, fit and summary figure; its own tables, figures and movies stay. Re-run the analyses after changing it.

| Config key | Default |
|---|---|
| `growth_analysis.excluded_positions` | blank |

#### Reporter-only exclusions

**Why it is here.** A fluorescence problem at one position, such as a stray glow, can spoil its reporter readings while its growth is fine; this drops only the readings.

**What it does.** Only with **Fluorescence is expression**. One `Pos02: reason` per line. The position's reporter readout (each reporter minus either background, and its promoter activity) leaves every pooled reporter statistic, level summary and per-level reporter figure, which name it with the reason. Its growth, its tracks and every other output stay, and its own reporter rows stay, flagged. For a fluorescence-only defect, such as a glow over one field, that leaves Phase and growth fine. Re-run the reporter analyses after changing it.

| Config key | Default |
|---|---|
| `acquisition.reporter_excluded_positions` | blank |

#### Restrict to splits (Growth Analysis)

**Why it is here.** To analyse only the periods you are interested in, which saves time on a long experiment.

**What it does.** Split names to analyse, comma-separated (for example `starvedDrug`). Blank = every split. Also narrows the proximity and depth stages, which read this list; the time series and the radius sweep have their own Restrict to splits. Single-cell analysis, data quality, the interaction model and lineage selection read every split whatever it says. Re-run the analyses after changing it.

| Config key | Default |
|---|---|
| `growth_analysis.selected_splits` | blank |

#### Frame interval (Growth Analysis)

**Why it is here.** Growth rates are per hour, so the time between frames has to be known wherever the microscope did not record it.

**What it does.** Nominal acquisition interval (min), used when recorded frame times are missing. Also saved as lineage selection's copy, so the two stay equal. Default 5.

| Config key | Default |
|---|---|
| `growth_analysis.time_between_images_min` | `5.0` |
| `lineage_selection.time_between_images_min` | `5.0` |

#### R² threshold

**Why it is here.** A rate from a poor straight-line fit may be noise; this can drop such rates.

**What it does.** Minimum fit quality to keep a growth rate. **0** keeps all (default).

| Config key | Default |
|---|---|
| `growth_analysis.rsquared_threshold` | `0.0` |

#### Max step growth rate

**Why it is here.** No cell grows faster than a certain rate, so a sudden jump in area means a segmentation error; this sets where that line is drawn.

**What it does.** A frame-to-frame area change faster than this is a segmentation artefact; the track is split there (with Truncate tracks at jumps on, it ends there). Default 1.664 h⁻¹ (25-min doubling). **0** is not off: every change in area is then a jump.

| Config key | Default |
|---|---|
| `growth_analysis.max_step_growth_rate_per_hour` | `1.6635532333438685` |

### Growth Time Series

#### Min frames

**Why it is here.** Very short tracks make the curves over time jump about; asking for a few frames of rates per track steadies them.

**What it does.** Keep a track only if it holds a growth window on at least this many frames, counted separately for the positive-only and signed curves and for each scope. Default 3.

| Config key | Default |
|---|---|
| `growth_time_analysis.min_frames` | `3` |

#### Restrict to splits (Growth Time Series)

**Why it is here.** To draw the time series for only some periods of the experiment.

**What it does.** Splits to include, comma-separated. Blank = every split: it does not follow Growth Analysis's Restrict to splits, so give both the same list to analyse the same splits.

| Config key | Default |
|---|---|
| `growth_time_analysis.selected_splits` | blank |

### Growth Visualization & Statistics

#### Movie channels

**Why it is here.** Rendering movies takes time; choose only the channels you want to watch.

**What it does.** Channels to render growth-rate movies for.

| Config key | Default |
|---|---|
| `growth_movies.channels` | blank |

#### Cell types

**Why it is here.** Colours and the analyses that compare strains need to know which channel is the prototroph and which the auxotroph; the sample sheet usually says, and this corrects it when it is wrong.

**What it does.** Which channel holds which cell type. **Purple = prototroph**, **yellow = auxotroph** (a second auxotroph indigo). Detected from the sample sheet; set only to override. *Roles not declared* means the sample sheet decides, so it gives green/red only where the sheet declares no roles.

| Config key | Default |
|---|---|
| `general.experiment_type` | blank |
| `growth_movies.expt_config` | blank |
| `growth_significance.expt_config` | blank |
| `single_cell_analysis.expt_config` | blank |
| `growth_depth_analysis.expt_config` | blank |
| `interaction_model.expt_config` | blank |
| `data_quality.expt_config` | blank |
| `lineage_selection.expt_config` | blank |
| `growth_radius_movies.expt_config` | blank |

#### Experiment group

**Why it is here.** Experiments are compared only with others of the same kind; this names the kind when the folder name does not.

**What it does.** The group this experiment is compared within across experiments. Blank = derived: a strain-pairing folder takes its culture (*Prototroph + Auxotroph*), any other folder its own name.

| Config key | Default |
|---|---|
| `general.experiment_group` | blank |

#### Smoothing

**Why it is here.** Per-frame growth rates are noisy, so a little smoothing makes the movies easier to watch; it changes no table.

**What it does.** Smooths per-frame growth rates in the movies: **window**, **method**, and minimum points per window.

| Config key | Default |
|---|---|
| `growth_movies.movie_smoothing_window` | `3` |
| `growth_movies.movie_smoothing_method` | `"moving_average"` |
| `growth_movies.movie_smoothing_min_obs` | `1` |
| `growth_radius_movies.movie_smoothing_window` | `3` |
| `growth_radius_movies.movie_smoothing_method` | `"moving_average"` |
| `growth_radius_movies.movie_smoothing_min_obs` | `1` |

#### Brightness scale

**Why it is here.** Growth rates vary a lot between experiments; this chooses between each movie's own brightness range, for contrast, and a fixed one, so movies can be compared.

**What it does.** How growth rate maps to brightness in growth and radius movies. **Hybrid** (default): each channel's 5–95 percentile, clamped to 0–0.7 h⁻¹. **Percentile**: unclamped, best contrast. **Absolute**: Range low/high read as a fixed h⁻¹ window, comparable across movies; switching mode keeps the 5–95 percentile range, and while Range is still 5–95 the window is 0–0.7 h⁻¹ (the log and a line under the fields say so). The hint beside Range low/high names the unit the chosen mode reads them in. The four boxes take −10 to 100, which covers both units; a value outside is saved at the nearest end, and the page says so. **Legacy**: pre-2026-09 renders (too dark for current rates).

| Config key | Default |
|---|---|
| `growth_movies.brightness_scale.mode` | `"hybrid"` |
| `growth_movies.brightness_scale.range` | `[5.0, 95.0]` |
| `growth_movies.brightness_scale.clamp` | `[0.0, 0.7]` |

#### Skip movie rendering

**Why it is here.** Movies take long to render and no number depends on them; skip them when you want only the tables and figures.

**What it does.** No growth-rate videos: the growth movies stage then does nothing. The summary figures are drawn by growth analysis either way, and the radius movies have their own switch.

| Config key | Default |
|---|---|
| `growth_movies.skip_movies` | `false` |

#### Unfiltered movies

**Why it is here.** A side-by-side check that the cells and their strain colours are right before you trust the growth colouring.

**What it does.** Also render, per position and split, a movie of every tracked cell in its strain's fixed colour, with no growth rate drawn: to check the segmentation and the strain calls against the growth movie beside it.

| Config key | Default |
|---|---|
| `growth_movies.unfiltered_movies` | `true` |

#### Significance metric

**Why it is here.** A shrinking cell can be real or a segmentation artefact; you choose whether the statistics count shrinkage.

**What it does.** **Positive-only** windows, **signed** (includes shrinkage), or **both**. Also the metrics the `growth_model` dose-response fit uses, which has no metric setting of its own.

| Config key | Default |
|---|---|
| `growth_significance.metric` | `"both"` |

#### Alpha

**Why it is here.** How strong the evidence must be before two groups are called different.

**What it does.** Significance level of the pairwise tests: the `reject` column of Tukey, Dunn and Dunnett, and so the letters built from Tukey. The ANOVA and Kruskal–Wallis tables report p with no cut. Figure stars use fixed cut-offs (0.05 / 0.01 / 0.001). Any value between 0 and 1, kept as typed. Default 0.05.

| Config key | Default |
|---|---|
| `growth_significance.alpha` | `0.05` |

#### Dormant threshold

**Why it is here.** Separates cells that are barely growing from growing ones, to report the share that are dormant.

**What it does.** |growth| below this (h⁻¹) counts as dormant. Default 0.02.

| Config key | Default |
|---|---|
| `growth_significance.dormant_threshold` | `0.02` |

#### Filament percentile

**Why it is here.** A stressed cell can stop dividing and keep growing long; this sets how long counts as unusually long next to the zero-dose cells.

**What it does.** Filamented = longer than this percentile of the zero-dose lengths, per channel. Needs a numeric grouping axis with a zero level: without one no filament share is reported, and the long-cell threshold is the measure to read. Default 95.

| Config key | Default |
|---|---|
| `single_cell_analysis.filament_percentile` | `95.0` |

#### Long-cell threshold

**Why it is here.** A fixed length works on any experiment, including one with no zero dose, and puts the strains on one scale.

**What it does.** Long = longer than this many µm; reports the biomass share in long cells. Absolute, so strains stay comparable. Default 4.08 µm.

| Config key | Default |
|---|---|
| `single_cell_analysis.long_cell_threshold_um` | `4.08` |

#### Intensity analysis

**Why it is here.** Worth drawing only when fluorescence measures something: when it only marks a cell's strain, its brightness mostly follows the cell's size.

**What it does.** Also plot fluorescence intensity against dose and growth. Off by default: a constitutive marker's intensity tracks size, not a quantity. Turn on when fluorescence is a readout. With *Fluorescence is expression* on this is overridden: the reporters are drawn instead, whatever this says.

| Config key | Default |
|---|---|
| `single_cell_analysis.intensity_analysis` | `false` |

#### Depth bin

**Why it is here.** How finely the growth-against-depth profile is drawn: narrower bins show more detail but hold fewer cells each.

**What it does.** Width, in µm, of the bins of the growth-vs-depth profile (default 2). Bins start at the chamber opening, depth 0. It moves the profile only: the depth-growth correlations use every cell-frame unbinned.

| Config key | Default |
|---|---|
| `growth_depth_analysis.depth_bin_microns` | `2.0` |

#### Chamber width

**Why it is here.** Lets the crop box start at the right size when you click on a chamber.

**What it does.** Nominal chamber width, in µm (default 60). No analysis or figure reads it: with the chamber depth it sizes the crop box a click on Crop/Stab seeds. The growth database stores it with the analysis settings, so two experiments that differ in it are listed as analysed differently.

| Config key | Default |
|---|---|
| `chamber.chamber_width_microns` | `60.0` |

#### Chamber depth

**Why it is here.** A crop rarely reaches the chamber's opening exactly, so the true depth is needed to measure each cell's distance from the opening.

**What it does.** Nominal chamber depth, in µm (default 60). It sets the depth axis and anchors every depth at the closed end: the part of the chamber the crop leaves out at the opening is added back from this number, so depth 0 is the true opening. That assumes each crop reaches the closed end wall; a crop that stops short places its cells too deep by the gap. It also sizes the crop box a Crop/Stab click seeds.

| Config key | Default |
|---|---|
| `chamber.chamber_depth_microns` | `60.0` |

#### Phenotype bins

**Why it is here.** How finely the trait distributions are divided; too fine leaves bins nearly empty.

**What it does.** Histogram bins of the chronological and retrospective phenotype distributions and of the fitness landscape (default 20, at least 3), equal-width over each group's 1st to 99th percentile: the tails are left out of the selection strength and the landscape, and each level is binned on its own grid.

| Config key | Default |
|---|---|
| `lineage_selection.n_phenotype_bins` | `20` |

#### Min tracks per group

**Why it is here.** A selection estimate from a few lineages is mostly noise, so small groups are skipped.

**What it does.** A channel × level group with fewer tracks in the window than this is skipped and has no row (default 50; a test run uses 4).

| Config key | Default |
|---|---|
| `lineage_selection.min_tracks_per_group` | `50` |

#### Boundary margin

**Why it is here.** Once cells start leaving the image, lineages are cut off and the estimate is biased, so the analysis stops before then.

**What it does.** Edge band, in µm (default 5). The window ends at the last frame before more than 1% of a frame's cells have their centroid this close to an edge. A colony whose cells reach the edge within its first 10 frames fills the field and is reported not applicable. At 0 or below the boundary cannot be tested, and every group is reported not applicable.

| Config key | Default |
|---|---|
| `lineage_selection.boundary_margin_um` | `5.0` |

#### End frame T*

**Why it is here.** To stop the analysis earlier than the edge rule would, for example before a medium change.

**What it does.** An absolute frame number that caps where each colony's window ends: the earlier of this frame and the end found from the boundary margin. Blank (default) = the boundary margin alone. It can shorten a window, never lengthen one, and never makes a not-applicable colony applicable. An end that falls in a gap snaps back to the frame before it. It applies to every split, so a split that starts after it is left empty.

| Config key | Default |
|---|---|
| `lineage_selection.analysis_end_frame` | blank |

#### Intensity phenotype

**Why it is here.** Selection on fluorescence means something only when fluorescence measures something about the cell.

**What it does.** Also measure selection on each track's mean fluorescence (off by default). Leave it off where the fluorescence only labels the strain. With *Fluorescence is expression* on it is ignored: each reporter is analysed instead.

| Config key | Default |
|---|---|
| `lineage_selection.intensity_phenotype` | `false` |

#### QC positions

**Why it is here.** Checking every position is thorough but slow; a sample is enough to recheck data that was checked in full once.

**What it does.** How many positions the checks run on. **0** (default) = all of them, the strong claim. A small number (3 is sensible) samples instead, the seed choosing which: fine for a re-run of data already checked once, not for a first pass.

| Config key | Default |
|---|---|
| `data_quality.qc_positions` | `0` |

#### QC position seed

**Why it is here.** Makes a sampled check repeatable: the same seed picks the same positions.

**What it does.** Chooses which positions are sampled when QC positions is above 0 (default 0). Unused when every position is checked.

| Config key | Default |
|---|---|
| `data_quality.qc_position_seed` | `0` |

#### Parity sample frames

**Why it is here.** Re-measuring a sample of frames from the masks shows the tables were built correctly, without redoing every frame.

**What it does.** L2a: how many evenly spaced frames per position × channel are re-measured from the HDF5 mask stack and compared with the table (default 12). L2b draws its own sample of at most 6, because it reads the source TIFFs.

| Config key | Default |
|---|---|
| `data_quality.parity_sample_frames` | `12` |

#### Parity relative tolerance

**Why it is here.** A re-measured value can differ in its last digits through rounding; this sets what difference still counts as the same value.

**What it does.** L2a: the largest relative difference between a table value and its re-measured value that still counts as a match (default 0.001).

| Config key | Default |
|---|---|
| `data_quality.parity_rel_tol` | `0.001` |

#### Montage tracks

**Why it is here.** Numbers can look fine while the cells are wrong; a few strips of real images let you see whether segmentation and tracking hold up.

**What it does.** How many frame strips the visual montage draws in each split (default 8), shared across the channels (at least one each) and across highest-growth, lowest-growth, divided and flagged tracks. **0** draws none, so there is nothing to review. `friendchip status` warns until they have been reviewed (`friendchip montage-review`).

| Config key | Default |
|---|---|
| `data_quality.montage_n_tracks` | `8` |

#### Min track frames

**Why it is here.** Many very short tracks mean tracking keeps losing cells; this sets what counts as short.

**What it does.** L3: a track shorter than this many frames counts toward the fragmentation rate (default 5). The montage draws only tracks at least this long.

| Config key | Default |
|---|---|
| `data_quality.min_track_frames` | `5` |

#### ID-switch jump

**Why it is here.** A cell does not jump across the chamber between frames, so a big jump flags a track that may have switched to another cell.

**What it does.** L3 ID-switch check: a centroid jump between consecutive frames larger than this multiple of the median cell radius is flagged (default 3).

| Config key | Default |
|---|---|
| `data_quality.id_switch_jump_factor` | `3.0` |

#### Max area ratio

**Why it is here.** A cell's area changes little from one frame to the next, so a large change flags a track that may have switched to another cell.

**What it does.** L3 ID-switch check: an area ratio between consecutive frames outside [1/x, x] is flagged (default 4).

| Config key | Default |
|---|---|
| `data_quality.area_ratio_max` | `4.0` |

### Proximity & interface

#### Interface distances

**Why it is here.** Defines what counts as near the other strain, so the cells close to it can be analysed apart from the rest of the chamber.

**What it does.** Distances (µm) at which proximity is measured. Each one gets an `interface_both_<R>um` growth scope (and `interface_<R>um` when the sample sheet declares a prototroph and an auxotroph), a proximity column and a radius bundle. A new distance needs its own cut in Interface threshold (or one number there), or the save is refused. Default **5, 10, 15**. Blank = whole chamber only.

| Config key | Default |
|---|---|
| `growth_radius_analysis.distances_microns` | `[5.0, 10.0, 15.0]` |

#### Interface threshold

**Why it is here.** Separates cells at the boundary between the strains from cells inside a patch of their own, so the two can be analysed apart.

**What it does.** A cell-frame is **at the interface** when the partner covers at least this share of its circle. One cut per distance (default `5: 0.1, 10: 0.2, 15: 0.3`), keeping roughly the closest quarter of cells; one number = the same cut everywhere. `interface_<R>um` applies it to the auxotroph only; `interface_both_<R>um` to both strains.

| Config key | Default |
|---|---|
| `growth_radius_analysis.interface_threshold` | `{"5": 0.1, "10": 0.2, "15": 0.3}` |

#### Radius range

**Why it is here.** How growth relates to the cells around it depends on how far you look; sweeping a range of distances shows how that relation changes with distance.

**What it does.** Smallest and largest radius swept, µm (default 1.3–26). The interface distances are always included.

| Config key | Default |
|---|---|
| `growth_radius_analysis.radius_range_um` | `[1.3, 26.0]` |

#### Step

**Why it is here.** Smaller steps give a finer curve and take longer to compute.

**What it does.** Spacing between swept radii, µm (default 2.6).

| Config key | Default |
|---|---|
| `growth_radius_analysis.radius_step_um` | `2.6` |

#### Radius snap tolerance

**Why it is here.** Some summaries ask for a radius the sweep did not measure exactly; this lets the nearest measured one stand in.

**What it does.** How far (µm) a target radius may lie from a swept radius and still be read at it. The larger of this and one sweep step is used, so with the sweep step left at 2.6 µm it is the step. Default 1.

| Config key | Default |
|---|---|
| `growth_radius_analysis.density_radius_tolerance` | `1.0` |

#### Restrict to splits (Proximity & interface)

**Why it is here.** To run the slow radius analysis only on the periods you need.

**What it does.** Split names the radius analysis covers, comma-separated. Blank = every split. The interface movies and verify follow the same list.

| Config key | Default |
|---|---|
| `growth_radius_analysis.selected_splits` | blank |

#### Min peak correlation

**Why it is here.** Almost any noisy curve has a highest point; this stops a peak that is only noise from being reported as a distance.

**What it does.** A group's peak radius is reported only when its peak annulus correlation exceeds this. Default **0.05**, a noise floor; **0** = merely positive. A kept peak says only that the correlation cleared this floor.

| Config key | Default |
|---|---|
| `growth_radius_analysis.min_peak_correlation` | `0.05` |

#### Base name

**Why it is here.** The radius sweep's tables are named from it; change it only if you need other file names.

**What it does.** Prefix of the radius sweep's tables, for example `<prefix>_raw_whole_chamber_<split>.csv` and `<prefix>_correlations_whole_chamber_<split>.csv`.

| Config key | Default |
|---|---|
| `growth_radius_analysis.output_prefix` | `"partner_fraction_radius"` |

#### Interaction model frame stride

**Why it is here.** The model is slow to fit on every frame and neighbouring frames are much alike, so it fits on every Nth.

**What it does.** Fit on every Nth frame. Default 10.

| Config key | Default |
|---|---|
| `interaction_model.frame_stride` | `10` |

#### Screening length range

**Why it is here.** Bounds the distances the model tries for how far a neighbour's influence on growth reaches, so the fit stays among plausible values.

**What it does.** Scan range for ℓ<sub>s</sub>, µm (default 1–50). The refine that follows may move ℓ<sub>s</sub> from half the lower end to twice the upper end; a fit at either end of that box is flagged *pinned* (not identifiable) — widen the range if many land there. An upper end not above the lower one is replaced by ten times the lower.

| Config key | Default |
|---|---|
| `interaction_model.screening_length_min_um` | `1.0` |
| `interaction_model.screening_length_max_um` | `50.0` |

### Radius Movies

#### Skip radius movies

**Why it is here.** The interface movies are slow to render and only for viewing; skip them when you need only the numbers.

**What it does.** Don't render the interface movies.

| Config key | Default |
|---|---|
| `growth_radius_movies.skip_movies` | `false` |

### Compute & Parallelism

#### Backend

**Why it is here.** Running each job in a process of its own means a crash or a memory failure costs one job, not the whole run; the other modes help when tracing a problem.

**What it does.** How a stage's job loop runs. **Native** (default): spawned workers, one job each, so a crash costs one job and an out-of-memory kill is named. Thread, process and serial are for debugging; thread and serial also run segmentation and tracking on the CPU, much slower. Export and the growth movie renderers use threads whatever this says. An unrecognised value runs native and the log says so.

| Config key | Default |
|---|---|
| `compute.backend` | `"native"` |

#### Max GPU jobs

**Why it is here.** Several positions at once on a GPU run faster, until the card runs out of memory; this caps how many.

**What it does.** Ceiling on jobs run at once on each GPU (default 6; it takes 1 to 64, and a 0 is saved as 6), not on the number of cards: several jobs share one card. The count run is sized to free VRAM, cores and RAM. Lineage uses this one; segmentation and tracking can each set their own, and tracking sets 12 of its own unless that is set to 0. Choose the cards used with `CUDA_VISIBLE_DEVICES`.

| Config key | Default |
|---|---|
| `compute.max_gpu_jobs` | `6` |

#### GPU memory per job

**Why it is here.** When a stage's own memory estimate is wrong for your data, too many or too few jobs share a card; this replaces the estimate.

**What it does.** VRAM budget per position, in MiB, used to size how many GPU jobs fit. **0** (default) = each stage's own estimate. Each worker's VRAM is capped either way.

| Config key | Default |
|---|---|
| `compute.gpu_mem_per_job_mb` | `0` |

#### GPU memory headroom

**Why it is here.** Other programs may use the card too; holding some memory back keeps a run from failing when they do.

**What it does.** Share of the card's free VRAM held back when sizing (default 0.15): jobs are sized against free × (1 − headroom), and each worker's VRAM cap shrinks by the same share. Raise it if a GPU stage runs out of memory beside another program on the card.

| Config key | Default |
|---|---|
| `compute.gpu_mem_headroom` | `0.15` |

#### RAM headroom fraction

**Why it is here.** On a shared computer a run that takes all the free memory can crash its own or other people's work; this limits its share.

**What it does.** Share of the currently free RAM a run may commit (default 0.75). Lower it on a shared machine. **0** commits none, so a RAM-sized stage runs one job at a time; **1** commits all of it above the reserve.

| Config key | Default |
|---|---|
| `compute.ram_headroom_frac` | `0.75` |

#### RAM reserve

**Why it is here.** Keeps a fixed amount of memory free for the system and other users, however much is free when the run starts.

**What it does.** Host RAM, in GiB, always left free for other users and the system (default 8). Raise it on a shared machine. Sizing still floors at one job.

| Config key | Default |
|---|---|
| `compute.ram_reserve_gb` | `8.0` |

#### Max retries

**Why it is here.** A worker can die for a reason that does not recur, and putting its job back once can save it.

**What it does.** How many times a job whose worker died is put back (default 1; 0 = no retry; no upper limit). A retry does not make a job fit in memory: if a stage thrashes, lower the RAM headroom or raise the reserve.

| Config key | Default |
|---|---|
| `compute.max_retries` | `1` |

#### Retry backoff

**Why it is here.** A short pause lets a passing problem clear before the job runs again.

**What it does.** Pause, in seconds, before a crashed job is put back (default 5; no upper limit).

| Config key | Default |
|---|---|
| `compute.retry_backoff_s` | `5` |

#### bio2tiff max positions

**Why it is here.** Reading many positions at once speeds export from a fast disk but overloads a network share.

**What it does.** How many positions the export reads at once. **0** (default) = decided from the storage: few over a network share, more from a local disk. Set it when that guess is wrong for your storage.

| Config key | Default |
|---|---|
| `compute.bio2tiff_max_positions` | `0` |

#### bio2tiff read batch

**Why it is here.** Over a network share every read request has a delay; reading frames in batches makes fewer requests.

**What it does.** Frames per channel read from the raw file in one request (default 8). Larger batches save round trips over a network share and hold more in memory; 1 reads frame by frame.

| Config key | Default |
|---|---|
| `compute.bio2tiff_read_batch` | `8` |

#### Max CPUs

**Why it is here.** Every stage sizes itself to the cores it thinks it has; this corrects a wrong count, or leaves cores for other users.

**What it does.** Hard ceiling on the CPU cores a run sizes to. **0** (default) = read from the SLURM allocation, the cgroup or the CPU affinity, else the whole machine. Set it when that detection is wrong, or to leave cores to others.

| Config key | Default |
|---|---|
| `compute.max_cpus` | `0` |

#### Max RAM

**Why it is here.** Every stage sizes itself to the memory it thinks it has; this corrects a wrong detection, or makes a run use less.

**What it does.** Hard ceiling, in GiB, on the host RAM a run sizes to. **0** (default) = read from the SLURM allocation or the cgroup, else the whole machine.

| Config key | Default |
|---|---|
| `compute.max_ram_gb` | `0.0` |

#### Max GPUs

**Why it is here.** It limits nothing today; to choose the cards a run uses, set CUDA_VISIBLE_DEVICES instead.

**What it does.** Changes nothing today: **0** (default) is auto, and a higher number is not read as a limit. Every GPU stage uses one card, the first it can see; choose which with `CUDA_VISIBLE_DEVICES`.

| Config key | Default |
|---|---|
| `compute.max_gpus` | `0` |

## Movies

### Channel colours

**Why it is here.** Each channel needs a colour and brightness that show its cells clearly next to the others.

**What it does.** Colour, opacity and tint per channel. The text field takes any colour the movies read (`#RRGGBB`, `rgba()`, `hsl()`, `white`…); one they cannot (`oklch()`, `color()`) is marked, and the swatch's colour is saved instead. **Natural** draws the channel untinted and unboosted — e.g. a plain Phase under tinted fluorescence. **Range** (fluorescence only): the min drawn as black and the max as full colour, the same on every frame and position. Blank = each frame stretched between its own darkest and brightest pixels, which for a dim channel turns the background grey and its noise into speckle. The unit beside it (`range_unit`) says what the two numbers are in: *counts* (raw counts for an image; counts above the paint background for cells) or *pct*, percentiles 0–100 of the experiment's readings (every cell reading for cells; a sample of the crop's pixels over a few frames of each position, for an image), turned into counts once per movie run over every position it renders. Switching to pct with the fields empty proposes 99 and 99.9, a good start. To choose, read the histogram the preview draws under the row (log scale, the experiment's readings, the min and max as lines with the counts they map): put the min where the dark bulk ends and the max inside the bright tail. The preview also lists this frame's counts. **Blur**: a blur in pixels before display (1–2 calms a dim channel's speckle; 0 = none). **Paint** (`paint`): *image* draws the frame's pixels; *cells* fills each tracked cell with its reporter mean minus a background, read from the lineage table (nothing re-measured), with the background (`paint_background`) *gap* (between the cells), *outside* (beyond the crop rectangle), *local* (the cell-free pixels around each cell) or *band* (the cell-free pixels at the cell's depth, across the chamber) named on every frame. Cells needs `fluorescence_is_expression`, a lineage run, a crop/stab or LIF source, and a range, here in counts *above the background* (the preview then lists the cells' readings); a cell with no reading is drawn grey. Where it cannot paint cells the channel is drawn as its image and the frame and the preview say why.

| Config key | Default |
|---|---|
| `movies.channels` | blank |
| `movies.colour_preset` | `"default"` |

### Preview

**Why it is here.** To check colours and brightness on one frame before rendering a whole movie.

**What it does.** One frame from the middle of the movie, drawn by the renderer itself with the live (unsaved) settings.

This control writes no config key.

### FPS

**Why it is here.** How fast the timelapse plays: faster shows the whole experiment quickly, slower lets you follow single cells.

**What it does.** Playback frames per second. 1–120; default 30.

| Config key | Default |
|---|---|
| `movies.fps` | `30` |

### Quality

**Why it is here.** Higher quality gives sharper frames and larger files.

**What it does.** Frame quality, 0–100; default 100.

| Config key | Default |
|---|---|
| `movies.quality` | `100` |

### Boost factor

**Why it is here.** Fluorescence is often dim on screen; a boost makes the cells visible without changing any data.

**What it does.** Brightness multiplier for every channel except those drawn Natural. 1.0 = none; default 1.4.

| Config key | Default |
|---|---|
| `movies.boost_factor` | `1.4` |

### Layout

**Why it is here.** One movie per position is easier to inspect; a grid shows several positions side by side to compare.

**What it does.** **Single**: one file per position. **Multipanel**: positions tiled into one grid, from a TIFF source only; a LIF/ND2 source always writes one file per position.

| Config key | Default |
|---|---|
| `movies.layout` | `"single"` |

### Source

**Why it is here.** Reading the raw file directly makes movies before, or without, exporting TIFFs.

**What it does.** The exported TIFFs, or the raw LIF/ND2 directly.

| Config key | Default |
|---|---|
| `movies.tiff_source` | `"raw"` |

### Processing

**Why it is here.** Without crop and stabilisation the movie shows the whole field and wobbles with the stage drift.

**What it does.** Crop/stab applies to either source; denoising to TIFFs only (run denoising first).

| Config key | Default |
|---|---|
| `movies.tiff_source` | `"raw"` |

### Encoder

**Why it is here.** A GPU encodes movies much faster where there is one; the CPU encoder works everywhere.

**What it does.** Auto: GPU (NVENC) when available, else CPU.

| Config key | Default |
|---|---|
| `movies.gpu_encode` | `"auto"` |

### Dark background

**Why it is here.** A dark band suits watching on screen; a white one suits print.

**What it does.** On (default): the band around the image, which carries the header and the frame number, is black with light text. Off: white with dark text, for print. The image is drawn the same either way, so the preview does not change. An empty multipanel slot takes the band's colour; a panel with no image at a frame keeps a black image area.

| Config key | Default |
|---|---|
| `movies.dark_background` | `true` |

### Multipanel grid

**Why it is here.** Arranges the positions so that the ones you want to compare sit side by side.

**What it does.** Rows × columns, and which position fills each slot.

| Config key | Default |
|---|---|
| `movies.multipanel_rows` | blank |
| `movies.multipanel_cols` | blank |
| `movies.multipanel_assignments` | blank |

### Raw-file frame range

**Why it is here.** Rendering only part of a long acquisition saves time.

**What it does.** Start/end frames when reading the LIF/ND2. A blank start is the first frame and a blank end the last, so the end you give is kept; both blank renders every frame. A start below 1, or an end below the start, is refused with the reason.

| Config key | Default |
|---|---|
| `movies.lif_frame_range` | blank |

### Timelapse labels

**Why it is here.** A viewer needs to know which medium the cells are in at each moment, which the analysis splits do not always say.

**What it does.** The condition shown on each frame. Give each its start frame; it runs until the next. Separate from the analysis splits. Empty = use the splits. Single-cell analysis also reads these start frames, and only these, as the medium switches (size homeostasis leaves out cycles born within 3 h of one), so changing them changes its results.

| Config key | Default |
|---|---|
| `movies.timelapse_labels` | blank |

### Condition label

**Why it is here.** A caption naming the condition makes clear what the cells are in at each point of the movie.

**What it does.** On (default): each frame is captioned with its condition from the timelapse labels, and a TIFF-source movie spans every frame. Off: no caption, and on a TIFF source the start and end frames choose the frames.

| Config key | Default |
|---|---|
| `movies.use_split_ranges` | `true` |

### Frame range

**Why it is here.** To render only part of the experiment, which is quicker and gives a shorter movie.

**What it does.** First and last frame number, inclusive, by the number in the TIFF filenames. A blank start is the first frame and a blank end the last, so the end you give is kept; both blank spans every frame. A start below 1, or an end below the start, is refused with the reason. Read only with the condition label off, and only from a TIFF source (a raw-file source has its own frame range). A range that misses the acquisition writes no movie, and the run says so.

| Config key | Default |
|---|---|
| `movies.frame_range` | blank |

### Positions (Movies)

**Why it is here.** Rendering every position takes long; choose only those you want to watch.

**What it does.** Positions to render. Blank = all selected.

| Config key | Default |
|---|---|
| `movies.positions` | blank |

## Optical Flow

### Enable optical flow

**Why it is here.** Optical flow is a slow, separate way of measuring growth that the main results do not need, so it runs only when asked.

**What it does.** Off by default: the pipeline skips the stage. On, it computes a dense flow field between consecutive frames over the whole frame (the masks set its low-speed cut and what the figures average over), which the flow growth rates read.

| Config key | Default |
|---|---|
| `optical_flow.enabled` | `false` |

### Mask types

**Why it is here.** The flow analysis needs to know where the cells are, and each kind of mask marks them differently.

**What it does.** **binary** (default) and **shadow** need the accessory_masks stage first; **cp_masks** and **outlines** come from segmentation.

| Config key | Default |
|---|---|
| `optical_flow.mask_types` | `["binary"]` |

### Pairing mode

**Why it is here.** Flow on the real image follows the texture inside cells; flow on masks sees only the cells' outlines move.

**What it does.** **Paired**: flow on the channel's images; the mask sets the low-speed cut and what the figures average over, and does not clip the stored field. **Unpaired**: flow on the masks.

| Config key | Default |
|---|---|
| `optical_flow.pairing_mode` | `"paired"` |

### Denoised method

**Why it is here.** Image noise shows up as false motion, so denoised images can give a cleaner flow.

**What it does.** Denoised images to compute flow on (paired mode). Blank = raw TIFFs. A method with no matching denoised images (not run, or run with other settings) also reads the raw TIFFs, with a warning in the log.

| Config key | Default |
|---|---|
| `optical_flow.denoised_method` | blank |

### Save visualizations

**Why it is here.** Pictures of the flow let you check by eye that it follows the cells; they cost time and disk space.

**What it does.** Write per-frame flow overlays and an MP4. Changing it makes the next run compute the flow again, not only the pictures.

| Config key | Default |
|---|---|
| `optical_flow.save_visualizations` | `true` |

### Enable flow growth rates

**Why it is here.** Flow growth rates are an independent cross-check on the rates measured from tracked cells, so they run only when wanted.

**What it does.** Off by default. On, growth rates are computed from the flow field: the biomass flux across the chamber opening, normalised by the biomass inside. Needs the flow field to have been run.

| Config key | Default |
|---|---|
| `growth_of.enabled` | `false` |

### Analysis type

**Why it is here.** Growth can differ across the chamber; measuring strips as well as the whole shows where in the chamber it happens.

**What it does.** **Single**: one rectangle, the ROI below (else the frame minus the Margin). **Multi**: the frame minus the Margin, plus full-height columns (Horizontal slices) and full-width bands (Vertical slices), each with a growth rate of its own; the ROI is not used.

| Config key | Default |
|---|---|
| `growth_of.analysis_type` | `"multi"` |

### Frame interval (Optical Flow)

**Why it is here.** Flow is measured per frame, and turning it into a growth rate per hour needs the time between frames.

**What it does.** Seconds between frames, to turn flow into a growth rate per hour. A fallback: where the export recorded every frame's time, each frame pair uses its own recorded interval. Blank = Growth Analysis's frame interval × 60.

| Config key | Default |
|---|---|
| `growth_of.frame_interval_seconds` | blank |

### ROI

**Why it is here.** To measure only part of the image, such as one chamber.

**What it does.** [x, y, width, height] in pixels, analysed as given in single mode. Blank, malformed or outside the frame: the whole frame minus the Margin, with a warning in the log.

| Config key | Default |
|---|---|
| `growth_of.roi` | blank |

### Horizontal slices

**Why it is here.** Splitting the chamber into columns shows whether growth differs across its width.

**What it does.** Full-height columns across the chamber's width, each measured on its own (multi mode), 1–10.

| Config key | Default |
|---|---|
| `growth_of.h_slices` | `1` |

### Vertical slices

**Why it is here.** Splitting the chamber into bands shows how growth changes with distance from the opening.

**What it does.** Full-width bands along the chamber's depth, each measured on its own (multi mode), 1–10.

| Config key | Default |
|---|---|
| `growth_of.v_slices` | `5` |

### Margin

**Why it is here.** Keeps the edges of the image, where cells are cut off by the frame, out of the measurement.

**What it does.** Pixels trimmed from each edge of the frame to make the analysed area (multi mode, or single mode with no valid ROI); a typed ROI is used as given. 0–200. Default 30. A pixel value tuned on images at 0.13 µm per pixel: it is not scaled by the pixel size.

| Config key | Default |
|---|---|
| `growth_of.margin` | `30` |

### Flux line depth

**Why it is here.** Cells leave the chamber through its opening; counting them a little way inside measures that loss more accurately than at the edge.

**What it does.** Where biomass is counted as leaving, as a fraction of the analysed ROI's height (after the margin) in from the opening. 0 = the ROI edge. Default 0.30, range 0–0.45; below ~0.2 the rate is underestimated. Used in both modes, and only where the crop and stabilisation rectangles show which side the opening is on; elsewhere flux is counted across all four edges.

| Config key | Default |
|---|---|
| `growth_of.flux_line_depth_frac` | `0.3` |

## Notifications

### Notification services

**Why it is here.** A run can take hours; a message as each stage finishes saves you checking the terminal. Pick the services you actually read.

**What it does.** Every ticked service sends. Each keeps its own switch and credentials, so unticking one loses nothing. Untick all to turn notifications off.

| Config key | Default |
|---|---|
| `notifications.backend` | `"telegram"` |

### Enable Telegram

**Why it is here.** Turns Telegram off while keeping its settings, so you can switch it back on later.

**What it does.** Telegram's own switch: it sends only when this is on and Telegram is ticked under Services. Unticking either keeps its settings.

| Config key | Default |
|---|---|
| `notifications.telegram_enabled` | `true` |

### Per-experiment forum topics

**Why it is here.** Keeps each experiment's messages in a thread of their own, so several runs do not mix in one chat.

**What it does.** One forum topic per experiment, so each run's messages stay together (on by default). Works in a private chat once topic mode is on for the bot (BotFather), or in a supergroup with Topics where the bot has the *Manage Topics* right. Elsewhere messages go to the chat itself; `friendchip notify test` says so.

| Config key | Default |
|---|---|
| `notifications.telegram_topics` | `true` |

### Telegram chat ID

**Why it is here.** Tells the bot where to post; typing it here is simpler than an environment variable when the chat is not secret.

**What it does.** The chat to post into, stored in the config. Blank (default) = read from the chat ID env var. Find it with `friendchip notify discover`.

| Config key | Default |
|---|---|
| `notifications.telegram_chat_id` | blank |

### Chat ID env var

**Why it is here.** Reads the chat ID from the environment, keeping it out of a config file that may be shared.

**What it does.** Name of the environment variable holding the chat ID (default `FRIENDCHIP_TELEGRAM_CHAT_ID`), read when the chat ID above is blank. Only the name is stored.

| Config key | Default |
|---|---|
| `notifications.telegram_chat_id_env` | `"FRIENDCHIP_TELEGRAM_CHAT_ID"` |

### Bot token env var

**Why it is here.** The bot token lets anyone control your bot, so it is read from the environment and never stored.

**What it does.** Name of the environment variable holding the bot token (default `FRIENDCHIP_TELEGRAM_TOKEN`). There is no key for the token itself, so it never reaches the config.

| Config key | Default |
|---|---|
| `notifications.telegram_bot_token_env` | `"FRIENDCHIP_TELEGRAM_TOKEN"` |

### API ID env var

**Why it is here.** Telegram bots cannot upload large files; with your own API ID and hash, long movies arrive at full size instead of shrunk.

**What it does.** Optional. With the API hash, `friendchip notify send` uploads movies over 48 MB full size over MTProto (up to 2 GB) instead of shrinking them. Get your own pair at `my.telegram.org` → API development tools. Name of the variable only; it is never written to the config. MTProto does not go through `HTTPS_PROXY`.

| Config key | Default |
|---|---|
| `notifications.telegram_api_id_env` | `"FRIENDCHIP_TELEGRAM_API_ID"` |

### API hash env var

**Why it is here.** The second half of the API pair, and a secret tied to your account, so it is read from the environment and never stored.

**What it does.** Name of the variable holding your api_hash, a secret tied to your Telegram account: **never** written to the config or logged. The login session is kept mode 600 in `~/.config/friendchip/telegram/`.

| Config key | Default |
|---|---|
| `notifications.telegram_api_hash_env` | `"FRIENDCHIP_TELEGRAM_API_HASH"` |

### Enable Discord

**Why it is here.** Turns Discord off while keeping its settings, so you can switch it back on later.

**What it does.** Discord's own switch: it sends only when this is on and Discord is ticked under Services. Unticking either keeps its settings.

| Config key | Default |
|---|---|
| `notifications.discord_enabled` | `false` |

### Per-experiment forum threads

**Why it is here.** Keeps each experiment's messages in a thread of their own, so several runs do not mix in one channel.

**What it does.** One forum post per experiment (on by default). The webhook must be on a forum or media channel; on a plain text channel every stage posts to the channel itself. FriendChip finds out by trying and remembers the answer per experiment.

| Config key | Default |
|---|---|
| `notifications.discord_threads` | `true` |

### Webhook URL env var

**Why it is here.** Anyone holding a webhook URL can post to your channel, so reading it from the environment keeps it out of a config file that may be copied or shared.

**What it does.** Environment variable holding the Discord webhook URL. Recommended: the URL never reaches the config file.

| Config key | Default |
|---|---|
| `notifications.discord_webhook_url_env` | `"FRIENDCHIP_DISCORD_WEBHOOK"` |

### Webhook URL (plaintext)

**Why it is here.** For a quick setup where an environment variable is impractical, at the cost of keeping the secret in the config file.

**What it does.** Stored **in plaintext** in the config. Anyone holding the URL can post to the channel. Prefer the environment variable.

| Config key | Default |
|---|---|
| `notifications.discord_webhook_url` | blank |

### Email transport

**Why it is here.** Mail relays differ: some take a direct connection with a login, others, common on clusters, take mail only from the machine's own mail program.

**What it does.** **SMTP** connects to a relay you name. **sendmail** hands the message to this machine's own mail binary (no host, port or credential) — use it when the relay refuses socket clients, as many cluster relays do.

| Config key | Default |
|---|---|
| `notifications.email_transport` | `"smtp"` |

### Enable email

**Why it is here.** Turns email off while keeping its settings, so you can switch it back on later.

**What it does.** Email's own switch: it sends only when this is on and Email is ticked under Services. Unticking either keeps its settings.

| Config key | Default |
|---|---|
| `notifications.email_enabled` | `false` |

### Thread each experiment

**Why it is here.** Keeps an experiment's mails together in your inbox as one conversation.

**What it does.** Thread an experiment's mails together (on by default): one root Message-ID per experiment and recipient list, kept beside the experiment, which every stage mail refers to. Off, each mail stands alone.

| Config key | Default |
|---|---|
| `notifications.email_threads` | `true` |

### STARTTLS

**Why it is here.** Encrypts the connection to the relay so the login and the mail are not sent in the clear; only a relay that cannot encrypt needs it off.

**What it does.** Upgrade the SMTP connection to TLS with STARTTLS (on by default, for port 587). Ignored on port 465, which is TLS from the start, and by the sendmail transport. Off is honoured as written; a plain relay on port 25 that does not offer STARTTLS needs it off, or the send fails.

| Config key | Default |
|---|---|
| `notifications.smtp_starttls` | `true` |

### Recipients

**Why it is here.** Who receives the stage mails.

**What it does.** One or more addresses, comma-separated. Stored in the config.

| Config key | Default |
|---|---|
| `notifications.email_to` | blank |

### From address

**Why it is here.** Relays deliver mail only from addresses they may send for; any other sender is quietly treated as spam.

**What it does.** Must be an address the relay will send as. Anything else fails SPF/DMARC and lands in spam without a bounce — check the mailbox after `notify test`.

| Config key | Default |
|---|---|
| `notifications.email_from` | blank |

### sendmail path

**Why it is here.** The sendmail transport has to find this machine's mail program, which sits somewhere else only on unusual systems.

**What it does.** The local mail binary, normally `/usr/sbin/sendmail`. sendmail transport only.

| Config key | Default |
|---|---|
| `notifications.sendmail_path` | `"/usr/sbin/sendmail"` |

### SMTP host

**Why it is here.** The SMTP transport needs a relay to hand each mail to.

**What it does.** Your institution's mail relay. Mail stays inside the institution only when the relay and every recipient are institutional.

| Config key | Default |
|---|---|
| `notifications.smtp_host` | blank |

### SMTP port

**Why it is here.** Relays listen on different ports for different kinds of encryption, and this must be the one your relay uses.

**What it does.** **587** STARTTLS (default), **465** implicit TLS, **25** plain internal relay. STARTTLS is asked for on every port but 465 while it is on, and a relay that does not offer it fails the send: a plain relay on 25 needs STARTTLS off.

| Config key | Default |
|---|---|
| `notifications.smtp_port` | `587` |

### Username env var

**Why it is here.** Many relays ask for a login before they send; reading the name from the environment keeps account details out of the config.

**What it does.** Environment variable holding the SMTP username. Leave it unset if the relay needs no login.

| Config key | Default |
|---|---|
| `notifications.smtp_user_env` | `"FRIENDCHIP_SMTP_USER"` |

### Password env var

**Why it is here.** The relay password is a secret, so it is read from the environment when a mail is sent and never stored.

**What it does.** Name of the variable only. The password is **never** written to the config.

| Config key | Default |
|---|---|
| `notifications.smtp_password_env` | `"FRIENDCHIP_SMTP_PASSWORD"` |

### CA bundle (PEM)

**Why it is here.** A relay whose certificate comes from your institution's own authority is not in the system's trusted list, and the connection is refused without this.

**What it does.** Blank = the system trust store. Set it only for a relay whose certificate comes from a private institutional CA. Whenever the connection is encrypted (port 465, or STARTTLS on) the certificate and hostname are verified; with STARTTLS off on any other port nothing is encrypted, so nothing is verified.

| Config key | Default |
|---|---|
| `notifications.smtp_ca_bundle` | blank |

### Attachment budget

**Why it is here.** A relay rejects a mail over its size limit outright, summary and all; this keeps each mail under the limit by leaving figures out.

**What it does.** The largest a whole mail may be, in MiB, as sent: headers, text and the figures, which grow by about a third when encoded. Relays often cap a message at 10–25 MB, so set it a little under yours. Figures that do not fit are listed by path instead; the summary is always sent.

| Config key | Default |
|---|---|
| `notifications.email_max_attachment_mb` | `20.0` |

## HPC / SLURM

### HPC experiment path

**Why it is here.** The cluster sees the experiment folder under a different path from your computer, and the jobs must find it there.

**What it does.** The experiment's path as the cluster sees it. Nothing is copied up or back: where the share is mounted on the compute nodes, the run works in place. Blank = derived from the two share roots below; a path typed here always wins.

| Config key | Default |
|---|---|
| `slurm.hpc_experiment_path` | blank |

### HPC repo parent dir

**Why it is here.** The cluster jobs run FriendChip from its checkout on the cluster, so the scripts must know where that is.

**What it does.** The directory **containing** the FriendChip checkout: `/home/you` for `/home/you/FriendChip`.

| Config key | Default |
|---|---|
| `slurm.hpc_repo_dir` | blank |

### Share roots

**Why it is here.** One experiment folder has a different path on your computer and on the cluster; with both mount points the cluster path is worked out instead of typed for each experiment.

**What it does.** The same share's mount point here and on the cluster. The cluster path of every experiment is then derived by swapping the prefix. An explicit HPC experiment path wins.

| Config key | Default |
|---|---|
| `slurm.share_root_local` | blank |
| `slurm.share_root_hpc` | blank |

### Account

**Why it is here.** Clusters bill jobs to an account, and some refuse a job that names none.

**What it does.** The SLURM account the jobs are billed to (`--account`), not your username. Blank = SLURM's default for you. Override at submission with `SLURM_ACCOUNT`.

| Config key | Default |
|---|---|
| `slurm.account` | blank |

### Email

**Why it is here.** Lets the cluster tell you when a job fails or the run ends, so you need not watch the queue.

**What it does.** Where SLURM mails about the jobs (`--mail-user`): array tasks only when one fails, the setup and final jobs at start and end. Blank = no SLURM mail.

| Config key | Default |
|---|---|
| `slurm.email` | blank |

### CPU partition

**Why it is here.** Clusters group their machines into partitions; jobs that need no GPU belong on CPU machines, where they do not hold up the GPUs.

**What it does.** Partition for the CPU jobs: setup, denoising and the final analysis job (default `cpu`). Take the names from your cluster's documentation: a wrong one makes a job pend or be refused at submission. Override with `CPU_PARTITION`.

| Config key | Default |
|---|---|
| `slurm.cpu_partition` | `"cpu"` |

### GPU partition

**Why it is here.** The GPU stages must run on machines with a GPU, which clusters group in a partition of their own.

**What it does.** Partition for segmentation, tracking and lineage (default `gpu`). Override at submission with `GPU_PARTITION`.

| Config key | Default |
|---|---|
| `slurm.gpu_partition` | `"gpu"` |

### GPU resource

**Why it is here.** Clusters give a GPU only to a job that asks for one, in the cluster's own spelling.

**What it does.** The `--gres` request of the three GPU stages, in your cluster's own spelling (default `gpu:1`; some name the card type, `gpu:<type>:1`). Override at submission with `SEGMENT_GRES`, `TRACK_GRES` or `LINEAGE_GRES`.

| Config key | Default |
|---|---|
| `slurm.gpu_gres` | `"gpu:1"` |

### Array concurrency

**Why it is here.** More tasks at once finish sooner but hold more of the cluster, and queues often limit how many you may run.

**What it does.** How many array tasks run at once (default 2). Override at submission with `ARRAY_CONCURRENCY`.

| Config key | Default |
|---|---|
| `slurm.array_concurrency` | `2` |

### Positions per array task

**Why it is here.** Some queues limit how many GPU jobs you may hold; giving each task several positions gets the work done within that limit.

**What it does.** Positions each array task hands to one FriendChip process, which may run them at once on the card (default 1). Raise it when the queue limits how many GPUs you may hold; each stage's time limit scales with it. Override at submission with `POSITIONS_PER_TASK`.

| Config key | Default |
|---|---|
| `slurm.array_positions_per_task` | `1` |

### CUDA module

**Why it is here.** Some clusters need a module loaded before a GPU can be used, although FriendChip's environments usually bring what they need.

**What it does.** An environment module the GPU jobs (segmentation, tracking, lineage) load first; the other jobs skip it. Usually blank: the pixi environments ship their own CUDA. Override at submission with `CUDA_MODULE`.

| Config key | Default |
|---|---|
| `slurm.cuda_module` | blank |
