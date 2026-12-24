# First-level GLM analysis of fUSI data

The General Linear Model (GLM) is the workhorse of task-based neuroimaging analysis. It treats every voxel independently and asks a simple question: how much of this voxel's time course can be explained by the experimental paradigm, once we account for nuisance signals such as slow drifts and physiological noise? Fitting that model voxel-by-voxel turns a fUSI recording into a statistical map that highlights where the brain responded to the stimulus.

In this example we run a complete first-level (single-subject) GLM on stimulus-evoked fUSI data from the [Khallaf et al. 2026 dataset](<https://doi.org/10.1038/s41586-026-10772-5>)[^/0.11.2/examples/_built/glm/first_level/#collection]—functional ultrasound imaging of a naked mole-rat exposed to repeated olfactory stimulation. The notebook will go through the following steps:

1. **Fetch and load** the five fUSI recordings.
2. **Register** the recording to a reference template aligned with an anatomical atlas, so we can define masks and draw region boundaries in a common space.
3. **Choose a fUSI-specific HRF** and **extract CompCor noise regressors** from a non-task region.
4. **Fit** a [`FirstLevelModel`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel> "<span class=\"doc doc-object-name doc-class-name\">FirstLevelModel</span>") across all runs and **compute a contrast** for the stimulation condition.
5. **Threshold** the resulting map for statistical significance and visualize it.

> [!WARNING]
>
> **Download size**
>
> Running this notebook fetches the five recordings for subject `5622`, session `IPM` (about 200 MB each, \~1 GB in total) into the ConfUSIus dataset cache.

## Fetch the olfactory-stimulation recordings

Using [`fetch_khallaf_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_khallaf_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_khallaf_2026</span>"), we take subject `5622`, session `IPM`, and the `resampled` reconstruction (the runs already aligned to a common within-session space), which yields five task runs.

```python
import warnings
from functools import partial
from pathlib import Path

import matplotlib as mpl
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import scipy.stats as sps
import xarray as xr

import confusius as cf

# Adapt background color to the current Matplotlib style.
bg_color = mpl.colors.to_hex(mpl.rcParams["figure.facecolor"])

# Keep notebook output compact for large DataArray displays. The coordinates section is
# left expanded on purpose; `display_expand_data` alone does not cover the attributes.
xr.set_options(display_expand_data=False, display_expand_attrs=False)

template_pepe_mariani = cf.datasets.fetch_template_pepe_mariani_2026()
bids_root = cf.datasets.fetch_khallaf_2026(
    datasets="rawdata",
    subjects="5622",
    sessions="IPM",
    reconstruction="resampled",
)

pwd_path_pattern = (
    Path(bids_root)
    / "sub-5622"
    / "ses-IPM"
    / "fusi"
    / "sub-5622_ses-IPM_task-olfactory_rec-resampled_run-*_space-5622run1_pwd.nii"
)

pwd_paths = sorted(Path(bids_root).rglob(str(pwd_path_pattern.relative_to(bids_root))))
```

```
If you use this template in your work, please cite the following source:

Pepe, C., Mariani, J.-C., Urosevic, M., Gini, S., Stuefer, A., Ricci, F., Galbusera, A., Iurilli, G., & Gozzi, A. 
(2026). Structural and dynamic embedding of the mouse functional connectome revealed by functional ultrasound 
imaging (fUSI). bioRxiv. https://doi.org/10.64898/2026.02.05.704055
```

```
If you use this dataset in your work, please cite the following source:

Khallaf, M. A., Hart, D. W., Luo, W., Murad, F., Cybis Pereira, F., Mendez-Aranda, D., Hagenah, N., Rossi, A., 
Bégay, V., Okrouhlík, J., Krautwurst, D., Ngalameno, M. K., Ganswindt, A., Barker, A. J., Šumbera, R., Knaden, M., 
Pezet, S., Woehler, A., Hansson, B. S., Bennett, N. C., & Lewin, G. R. (2026). A queen odour mediates reproductive 
suppression in a eusocial mammal. Nature. https://doi.org/10.1038/s41586-026-10772-5
```

The experimental paradigm is a **block design**: the stimulus (odour puff) is presented in five 30 s blocks (`trial_type` `"active"`, onsets at 30, 90, 150, 210 and 270 s) interleaved with 30 s of baseline. The single `events.tsv` table in the root of the dataset applies to every run, capturing the same `"active"` regressor that we are interested in.

```python
events_path = Path(bids_root) / "events.tsv"
events = pd.read_csv(events_path, sep="\t")
events
```

|  | trial\_type | onset | duration |
| --- | --- | --- | --- |
| 0 | active | 30 | 30 |
| 1 | active | 90 | 30 |
| 2 | active | 150 | 30 |
| 3 | active | 210 | 30 |
| 4 | active | 270 | 30 |

## Load the recordings and fix their spatial convention

This dataset doesn't follow the [spatial convention that ConfUSIus assumes](<https://confusius.tools/0.11.2/user-guide/voxeldata/index.md#spatial-conventions>): its axes come in a different order, depth points the other way, and its world-space affine isn't metric. The collapsed `_load_and_prepare_fusi` helper converts each recording; expand it to see how, or skip to the next cell.

> [!NOTE]
>
> **Code for `_load_and_prepare_fusi` helper**
>
> ```python
> def _load_and_prepare_fusi(pwd_path: Path) -> xr.DataArray:
>     """Load a recording and convert it to ConfUSIus's spatial convention.
>
>     The Khallaf et al. 2026 files store `(k, j, i)` as `(depth, elevation, lateral)`,
>     with depth pointing toward the transducer. Their `sform` affines, which ConfUSIus
>     uses by default because `sform_code` is non-zero, map to an undocumented world
>     space that isn't metric, so we load the metric `qform` instead.
>
>     We only change the world geometry, so the array is never rebuilt and `k` still runs
>     along depth. The recordings are therefore not axis-aligned. That's fine here: we
>     only average them, register them, and resample them onto the atlas grid.
>     """
>     with warnings.catch_warnings():
>         # The fUSI-BIDS validator warns that this dataset lacks
>         # FrameAcquisitionDuration, which this analysis doesn't use.
>         warnings.filterwarnings(
>             "ignore", message="fUSI-BIDS validation warning", category=UserWarning
>         )
>         da = cf.load(pwd_path, coordinate_affine="qform")
>
>     # In `qform` space, elevation runs along world x, depth along z, and lateral along y
>     # (we checked this on the data). Rename them z, y, and x, then flip y so depth points
>     # away from the transducer, and flip z and x to match the atlas orientation. Each
>     # flip mirrors the data about its geometry center. Last, convert meters to
>     # millimeters, which also rescales the space transforms.
>     return (
>         da.vd.permute("xzy")
>         .vd.flip("zyx")
>         .vd.convert_world_units("mm")
>     )
> ```

```python
fusi_list = [_load_and_prepare_fusi(pwd_path) for pwd_path in pwd_paths]
```

Averaging each run over time and then across runs gives a single, high-SNR power-Doppler volume. This averaged image carries no task information, but it is a clean anatomical reference that we use for registration in the next step.

```python
average_fusi = xr.concat([fusi.mean("time") for fusi in fusi_list], dim="extra").mean(
    "extra"
)
```

## Bring the data into a common anatomical space

To interpret the activation map anatomically (and to define the masks the analysis needs) we register the averaged recording to the [Pepe, Mariani et al. 2026 mouse fUSI template](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_template_pepe_mariani_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_template_pepe_mariani_2026</span>"), which is itself registered to the Allen Mouse Brain atlas. This gives us a common space in which we can draw region boundaries and pull out anatomically defined masks.

[`fetch_brainglobe_atlas`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_brainglobe_atlas> "<span class=\"doc doc-object-name doc-function-name\">fetch_brainglobe_atlas</span>") gives us the Allen atlas as an `xarray.Dataset`, holding the `template`, `annotation` and `hemispheres` volumes on a common grid plus an `.atlas` accessor for structure queries. The template carries its scanner-to-Allen transform in `sform`. Composing its inverse with the estimated registration transform maps atlas coordinates back to the recording's world space.

The registration itself gives us the transform between template and average fUSI image. We initialize the registration from a coarse manual alignment (`napari_transform`) that we previously obtained using [napari's manual transform tool](<https://napari.org/stable/howtos/layers/image.html#buttons>). The call returns the resampled moving image, the estimated transform, and a diagnostics object; here we only keep the transform.

> [!NOTE]
>
> Registration results are sensitive to their arguments. See the [registration examples](<https://confusius.tools/0.11.2/examples/index.md#registration>) for guidance on inspecting convergence and tuning the optimizer.

```python
# Copied and pasted transform after manual transformation in napari.
napari_transform = np.array(
    [
        [7.96845195e-01, 1.42854004e-01, -3.83286557e-04, 2.48554433e01],
        [-1.12364739e-01, 8.50118815e-01, -7.18591162e-05, 3.43594205e01],
        [3.26392590e-04, 3.23725114e-04, 1.00007398e00, 6.61602528e00],
        [0.0, 0.0, 0.0, 1.0],
    ]
)

_, template_to_fusi_transform, _ = cf.registration.register_volume(
    average_fusi,
    template_pepe_mariani,
    transform_type="affine",
    learning_rate="auto",
    initialization=np.linalg.inv(napari_transform),
)
```

The estimated transform maps template scanner coordinates back onto the recording's world space. Compose it with the inverse scanner-to-Allen transform to obtain the atlas-to-recording mapping. With that affine in hand, [`resample_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span>") reslices each volume onto the atlas grid. We resample the averaged image (for display) and every individual run (the GLM input).

```python
atlas = cf.datasets.fetch_brainglobe_atlas("allen_mouse_100um")
atlas_to_fusi_transform = template_to_fusi_transform @ np.linalg.inv(
    template_pepe_mariani.vd.transforms["sform"]
)

resampled_average_in_atlas = cf.registration.resample_like(
    average_fusi, atlas.annotation, atlas_to_fusi_transform
)

resampled_fusi_list = []
for fusi in fusi_list:
    resampled_fusi = cf.registration.resample_like(
        fusi, atlas.annotation, atlas_to_fusi_transform
    )
    resampled_fusi_list.append(resampled_fusi)
```

## Choose a hemodynamic response function

A stimulus does not produce an instantaneous change in the power Doppler signal: the vascular response is usually delayed through the neurovascular coupling. The GLM accounts for this by convolving the stimulation boxcar with a **hemodynamic response function (HRF)**. ConfUSIus offers different types of [HRFs](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm> "<span class=\"doc doc-object-name doc-module-name\">glm</span>"), some of them originally proposed for fMRI analysis. Here we use [`claron2021_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.claron2021_hrf> "<span class=\"doc doc-object-name doc-function-name\">claron2021_hrf</span>"), an inverse-gamma HRF proposed for functional ultrasound, rather than a canonical BOLD HRF. We tune its `beta` scale parameter to `6.7` to obtain a faster peak response (around 2–3 seconds).

```python
modified_claron2021 = partial(cf.glm.claron2021_hrf, beta=6.7)

# Sample the kernel on a fine grid to visualize its shape.
hrf_kernel = modified_claron2021(dt=1.0)
hrf_time = np.linspace(0, 32, len(hrf_kernel))

fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(hrf_time, hrf_kernel, color="#d93a54")
ax.set_xlabel("Time since stimulus onset (s)")
ax.set_ylabel("Response (a.u.)")
_ = ax.set_title("Claron et al. 2021 fUSI HRF (beta=6.7)")
```

[![Example output from cell 15, image 0](<https://confusius.tools/shared-assets/5ce5844ca7107c1955f684ad60eb9bb442c5a961b9059eeb9d72dc8d06cd79b5.png#only-light>)](<https://confusius.tools/shared-assets/5ce5844ca7107c1955f684ad60eb9bb442c5a961b9059eeb9d72dc8d06cd79b5.png#only-light>)[![Example output from cell 15, image 0](<https://confusius.tools/shared-assets/fff9e4cc5fea68255ccbf92fe9ea6b4b0e6bdd95b656a17a8b6a22ec2176b942.png#only-dark>)](<https://confusius.tools/shared-assets/fff9e4cc5fea68255ccbf92fe9ea6b4b0e6bdd95b656a17a8b6a22ec2176b942.png#only-dark>)

## Model physiological noise with CompCor

Beyond the stimulus response, the signal contains structured nuisance fluctuations. [`compute_compcor_confounds`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.compute_compcor_confounds> "<span class=\"doc doc-object-name doc-function-name\">compute_compcor_confounds</span>") extracts the leading principal components from a noise region—here the atlas `"fiber tracts"`, that ideally carries little task signal and global vascular fluctuations—and we add them to the design as nuisance regressors (anatomical CompCor). We take three components per run.

```python
confounds = [
    cf.signal.compute_compcor_confounds(
        fusi,
        noise_mask=atlas.atlas.get_masks("fiber tracts")[0],
        n_components=3,
    )
    for fusi in resampled_fusi_list
]
```

## Fit the first-level GLM

We hand the model specification to [`FirstLevelModel`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel> "<span class=\"doc doc-object-name doc-class-name\">FirstLevelModel</span>") up front: the HRF, the `"cosine"` drift model that high-pass filters slow scanner/physiological drifts below `0.01` Hz, and the AR(1) noise model that accounts for temporal autocorrelation in the residuals. [`fit`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel.fit> "<span class=\"doc doc-object-name doc-function-name\">fit</span>") then takes the runs together with the `events` table and the per-run CompCor `confounds`, assembles a design matrix for each run internally, and fits it to the data voxel by voxel. We apply a light Gaussian spatial smoothing (0.3 mm FWHM per axis) to boost SNR and fit every voxel, leaving the anatomical masking to the thresholding step below. Passing the list of runs together combines them with a fixed-effects model.

```python
glm = cf.glm.FirstLevelModel(
    smoothing_fwhm=0.3,
    hrf_model=modified_claron2021,
    drift_model="cosine",
    low_cutoff=0.01,
    noise_model="ar1",
    show_progress=True,
)
glm.fit(resampled_fusi_list, events=events, confounds=confounds)
```

```
FirstLevelModel(hrf_model=functools.partial(<function claron2021_hrf at 0x7f8623096770>, beta=6.7),
                show_progress=True, smoothing_fwhm=0.3)
```

**In a Jupyter environment, please rerun this cell to show the HTML representation or trust the notebook.  
On GitHub, the HTML representation is unable to render, please try loading this page with nbviewer.org.**

**FirstLevelModeliFitted**

**Parameters**

|  |  |  |
| --- | --- | --- |
|  | hrf\_model | functools.par...70\>, beta=6.7) |
|  | smoothing\_fwhm | 0.3 |
|  | show\_progress | True |
|  | drift\_model | 'cosine' |
|  | low\_cutoff | 0.01 |
|  | drift\_order | 1 |
|  | fir\_delays | None |
|  | noise\_model | 'ar1' |
|  | minimize\_memory | True |
|  | oversampling | 50 |
|  | min\_onset | \-24.0 |
|  | uniformity\_tolerance | 0.01 |
|  | mask | None |

**Fitted attributes**

| Name | Type | Value |
| --- | --- | --- |
| design\_matrices\_ | list | \[ acti...00 1.0 , acti...00 1.0 , acti...00 1.0 , acti...00 1.0 , ...\] |
| results\_ | list | \[\<confusius.gl...x7f861f1ba350\>, \<confusius.gl...x7f86047dd350\>, \<confusius.gl...x7f86047ba210\>, \<confusius.gl...x7f86046787c0\>, ...\] |

## Inspect the design matrix

The fit assembled one design matrix per run (through [`make_first_level_design_matrix`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.make_first_level_design_matrix> "<span class=\"doc doc-object-name doc-function-name\">make_first_level_design_matrix</span>")) and stored them on the fitted model as `design_matrices_`. Each run gets its own matrix because its CompCor regressors are estimated from its own data. Pulling the first run's matrix back out lets us see exactly what the model fit.

Visualizing that matrix makes the model concrete. Each column is a regressor and each row a volume (time runs top to bottom). The leftmost `active` column shows the HRF-convolved stimulation blocks; the CompCor and drift columns follow, and the constant column models the baseline.

```python
design_matrix = glm.design_matrices_[0]

_ = cf.plotting.plot_design_matrix(
    design_matrix,
    title="Design matrix (first run)",
    index_yaxis=True,
    bg_color=bg_color,
)
```

[![Example output from cell 22, image 0](<https://confusius.tools/shared-assets/a8b0b3c069a325997a8c3794490c018cc96cec86be12debb0a11e5ffbd1c81dc.png#only-light>)](<https://confusius.tools/shared-assets/a8b0b3c069a325997a8c3794490c018cc96cec86be12debb0a11e5ffbd1c81dc.png#only-light>)[![Example output from cell 22, image 0](<https://confusius.tools/shared-assets/7df4abd5927c9e16f5aee3b183ec5337b676682d782aa255a57fc03362eedfc8.png#only-dark>)](<https://confusius.tools/shared-assets/7df4abd5927c9e16f5aee3b183ec5337b676682d782aa255a57fc03362eedfc8.png#only-dark>)

## Compute and display the activation map

[`compute_contrast`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel.compute_contrast> "<span class=\"doc doc-object-name doc-function-name\">compute_contrast</span>") turns the fitted model into a statistical map from a *contrast*: a weight vector over the design-matrix columns. Before computing it, we can look at the contrast itself with [`plot_contrast_matrix`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_contrast_matrix> "<span class=\"doc doc-object-name doc-function-name\">plot_contrast_matrix</span>"), which lays the weights over the design regressors and makes explicit that the `"active"` contrast simply selects the stimulation regressor while ignoring the CompCor, drift, and constant nuisance columns.

```python
_ = cf.plotting.plot_contrast_matrix(
    "active", design_matrix, cmap="coolwarm", bg_color=bg_color
)
```

[![Example output from cell 24, image 0](<https://confusius.tools/shared-assets/30b624a72b3129be9ecadf70fda2c8107eb23e21b1fdae6d8586efb42f73eb95.png#only-light>)](<https://confusius.tools/shared-assets/30b624a72b3129be9ecadf70fda2c8107eb23e21b1fdae6d8586efb42f73eb95.png#only-light>)[![Example output from cell 24, image 0](<https://confusius.tools/shared-assets/66ad7079ebe8b92b51aa678f07db1bfb2b9c45b3b91a5f77eb8082fc2812eac8.png#only-dark>)](<https://confusius.tools/shared-assets/66ad7079ebe8b92b51aa678f07db1bfb2b9c45b3b91a5f77eb8082fc2812eac8.png#only-dark>)

The `"active"` contrast then tests, at every voxel, whether that stimulation regressor has a non-zero effect, and returns a z-score map. We display it over a range of atlas slices with the region boundaries drawn on top for anatomical context.

```python
z_score = glm.compute_contrast("active")

z_1d = resampled_average_in_atlas.z.isel(j=0, i=0).values
slice_coords = z_1d[(z_1d > 5.5) & (z_1d < 9)][::4]

plotter = cf.plotting.plot_stat_map(
    z_score,
    slice_coords=slice_coords,
    nrows=3,
    vmax=10,
    bg_color=bg_color,
    fontsize=20,
)
_ = plotter.add_contours(
    atlas.annotation,
    linewidths=0.6,
    slice_coords=slice_coords,
    alpha=0.4,
)
```

[![Example output from cell 26, image 0](<https://confusius.tools/shared-assets/ebd46c58a825683f1badd2edcd4b4f4a68e944917cc4e52cfaa1f2d7e2c19c32.png#only-light>)](<https://confusius.tools/shared-assets/ebd46c58a825683f1badd2edcd4b4f4a68e944917cc4e52cfaa1f2d7e2c19c32.png#only-light>)[![Example output from cell 26, image 0](<https://confusius.tools/shared-assets/de347babf05f3042967bf70d26d84454ed0ad9936c791d32d14398bdb4f25470.png#only-dark>)](<https://confusius.tools/shared-assets/de347babf05f3042967bf70d26d84454ed0ad9936c791d32d14398bdb4f25470.png#only-dark>)

## Threshold for statistical significance

The raw z-map shows the effect at every voxel; we might want to keep only those that are statistically significant while controlling for the many thousands of simultaneous tests. [`apply_statistical_threshold`](<https://confusius.tools/0.11.2/api/stats/index.md#confusius.stats.apply_statistical_threshold> "<span class=\"doc doc-object-name doc-function-name\">apply_statistical_threshold</span>") applies a multiple-comparison correction (here Holm family-wise-error control at `alpha=0.01`, restricted to the whole-brain `"root"` mask from the atlas), followed by a cluster-extent threshold that drops surviving clusters smaller than 30 voxels. It returns the map with the non-surviving voxels zeroed out, along with the z-value at which the correction cut.

A hard threshold is not the only way to show significance. Rather than hiding the sub-threshold voxels outright, we can let significance drive the *opacity* of the overlay, which keeps the sub-threshold structure visible while still making the significant clusters stand out. For that we convert the z-scores into two-sided p-values and correct them with the same Holm procedure via [`adjust_pvalues`](<https://confusius.tools/0.11.2/api/stats/index.md#confusius.stats.adjust_pvalues> "<span class=\"doc doc-object-name doc-function-name\">adjust_pvalues</span>"), which sets untested voxels (those outside the mask) to `1.0`. `1 - adjusted_p_values` then gives an opacity scale that we can hand to the plot as an alpha map.

```python
thresholded_zscore, threshold = cf.stats.apply_statistical_threshold(
    z_score,
    mask=atlas.atlas.get_masks("root")[0],
    alpha=0.01,
    method="holm",
    cluster_threshold=30,
)

p_values = z_score.copy(deep=True)
p_values.values = np.clip(2.0 * sps.norm.sf(np.abs(z_score)), 0.0, 1.0)
adjusted_p_values = cf.stats.adjust_pvalues(
    p_values, mask=atlas.atlas.get_masks("root")[0], method="holm"
)
```

> [!TIP]
>
> **Explore the result interactively**
>
> The thresholded map, the anatomical reference, and the atlas labels can be loaded together into a [napari](<https://napari.org/>) viewer for 3D exploration:
>
> ```python
> viewer, _ = resampled_average_in_atlas.fusi.plot()
> viewer, _ = thresholded_zscore.fusi.plot(
>     viewer=viewer, contrast_limits=(-10, 10)
> )
> cf.plotting.plot_napari(atlas.annotation, viewer=viewer, layer_type="labels")
> ```

Finally, we overlay the z-map on the mean power Doppler image (in dB) with the atlas contours, giving a single figure that places the odour response in its anatomical context.

```python
plotter = cf.plotting.plot_stat_map(
    z_score,
    bg_volume=resampled_average_in_atlas.fusi.scale.db(),
    slice_coords=slice_coords,
    nrows=3,
    bg_kwargs={"vmin": -20, "vmax": 0},
    bg_color=bg_color,
    alpha=1 - adjusted_p_values,
    fontsize=20,
)
_ = plotter.add_contours(
    atlas.annotation,
    linewidths=0.6,
    slice_coords=slice_coords,
    alpha=0.4,
)
```

[![Example output from cell 31, image 0](<https://confusius.tools/shared-assets/5203d0e1d83f6849b0226bdff88f4420656ce07a9199d71c7efc3f381bd201cf.png#only-light>)](<https://confusius.tools/shared-assets/5203d0e1d83f6849b0226bdff88f4420656ce07a9199d71c7efc3f381bd201cf.png#only-light>)[![Example output from cell 31, image 0](<https://confusius.tools/shared-assets/00974b351d555f2c2d0bab2167583fe81f9823524309b3bf075ba55c38604d22.png#only-dark>)](<https://confusius.tools/shared-assets/00974b351d555f2c2d0bab2167583fe81f9823524309b3bf075ba55c38604d22.png#only-dark>)

---

**Total running time:** 121.9 s

[![Launch in Binder](<https://mybinder.org/badge_logo.svg>)](<https://mybinder.org/v2/gh/confusius-tools/confusius/v0.11.2?urlpath=lab/tree/docs/examples/07_glm/01_first_level.py>) [![Download .py](<https://img.shields.io/badge/download-.py-3776AB?logo=python&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/glm/first_level.py>) [![Download .ipynb](<https://img.shields.io/badge/download-.ipynb-F37626?logo=jupyter&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/glm/first_level.ipynb>)

## API used in this example

[`AtlasAccessor`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor> "<span class=\"doc doc-object-name doc-class-name\">AtlasAccessor</span> (<code>confusius.atlas._accessor.AtlasAccessor</code>)") [`AtlasAccessor.get_masks`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_masks> "<span class=\"doc doc-object-name doc-function-name\">get_masks</span> (<code>confusius.atlas._accessor.AtlasAccessor.get_masks</code>)") [`fetch_brainglobe_atlas`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_brainglobe_atlas> "<span class=\"doc doc-object-name doc-function-name\">fetch_brainglobe_atlas</span> (<code>confusius.datasets._brainglobe.fetch_brainglobe_atlas</code>)") [`fetch_khallaf_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_khallaf_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_khallaf_2026</span> (<code>confusius.datasets._khallaf_2026.fetch_khallaf_2026</code>)") [`fetch_template_pepe_mariani_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_template_pepe_mariani_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_template_pepe_mariani_2026</span> (<code>confusius.datasets._pepe_mariani_2026.fetch_template_pepe_mariani_2026</code>)") [`claron2021_hrf`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.claron2021_hrf> "<span class=\"doc doc-object-name doc-function-name\">claron2021_hrf</span> (<code>confusius.glm._hrf_models.claron2021_hrf</code>)") [`FirstLevelModel`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel> "<span class=\"doc doc-object-name doc-class-name\">FirstLevelModel</span> (<code>confusius.glm.first_level.FirstLevelModel</code>)") [`FirstLevelModel.compute_contrast`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel.compute_contrast> "<span class=\"doc doc-object-name doc-function-name\">compute_contrast</span> (<code>confusius.glm.first_level.FirstLevelModel.compute_contrast</code>)") [`FirstLevelModel.fit`](<https://confusius.tools/0.11.2/api/glm/index.md#confusius.glm.FirstLevelModel.fit> "<span class=\"doc doc-object-name doc-function-name\">fit</span> (<code>confusius.glm.first_level.FirstLevelModel.fit</code>)") [`load`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load> "<span class=\"doc doc-object-name doc-function-name\">load</span> (<code>confusius.io.loadsave.load</code>)") [`VolumePlotter`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter> "<span class=\"doc doc-object-name doc-class-name\">VolumePlotter</span> (<code>confusius.plotting.image.VolumePlotter</code>)") [`VolumePlotter.add_contours`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter.add_contours> "<span class=\"doc doc-object-name doc-function-name\">add_contours</span> (<code>confusius.plotting.image.VolumePlotter.add_contours</code>)") [`plot_stat_map`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_stat_map> "<span class=\"doc doc-object-name doc-function-name\">plot_stat_map</span> (<code>confusius.plotting.image.plot_stat_map</code>)") [`plot_contrast_matrix`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_contrast_matrix> "<span class=\"doc doc-object-name doc-function-name\">plot_contrast_matrix</span> (<code>confusius.plotting.matrix.plot_contrast_matrix</code>)") [`plot_design_matrix`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_design_matrix> "<span class=\"doc doc-object-name doc-function-name\">plot_design_matrix</span> (<code>confusius.plotting.matrix.plot_design_matrix</code>)") [`RegistrationDiagnostics`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.RegistrationDiagnostics> "<span class=\"doc doc-object-name doc-class-name\">RegistrationDiagnostics</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-dataclass\"><code>dataclass</code></small>   </span> (<code>confusius.registration.diagnostics.RegistrationDiagnostics</code>)") [`resample_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span> (<code>confusius.registration.resampling.resample_like</code>)") [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span> (<code>confusius.registration.volume.register_volume</code>)") [`compute_compcor_confounds`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.compute_compcor_confounds> "<span class=\"doc doc-object-name doc-function-name\">compute_compcor_confounds</span> (<code>confusius.signal.confounds.compute_compcor_confounds</code>)") [`adjust_pvalues`](<https://confusius.tools/0.11.2/api/stats/index.md#confusius.stats.adjust_pvalues> "<span class=\"doc doc-object-name doc-function-name\">adjust_pvalues</span> (<code>confusius.stats.thresholding.adjust_pvalues</code>)") [`apply_statistical_threshold`](<https://confusius.tools/0.11.2/api/stats/index.md#confusius.stats.apply_statistical_threshold> "<span class=\"doc doc-object-name doc-function-name\">apply_statistical_threshold</span> (<code>confusius.stats.thresholding.apply_statistical_threshold</code>)") [`FUSIAccessor`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIAccessor> "<span class=\"doc doc-object-name doc-class-name\">FUSIAccessor</span> (<code>confusius.xarray.accessors.FUSIAccessor</code>)") [`FUSIAccessor.scale`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIAccessor.scale> "<span class=\"doc doc-object-name doc-attribute-name\">scale</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span> (<code>confusius.xarray.accessors.FUSIAccessor.scale</code>)")

[^/0.11.2/examples/_built/glm/first_level/#collection]: See [The ConfUSIus Dataset Collection](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection/index.md>) for available studies, formats, licenses, and reproducible subset downloads.
