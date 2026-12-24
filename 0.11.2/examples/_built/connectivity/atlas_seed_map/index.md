# Atlas-based seed connectivity maps

This example computes voxel-wise seed-based functional connectivity maps: register a single-slice fUSI recording to an Allen-space template, bring an [Allen Mouse Brain Atlas](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas> "<span class=\"doc doc-object-name doc-module-name\">atlas</span>") into the recording's native space, pick four atlas regions of interest as seeds, and correlate each seed's signal against every voxel with [`SeedBasedMaps`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps> "<span class=\"doc doc-object-name doc-class-name\">SeedBasedMaps</span>"). Each resulting map is displayed with [`plot_stat_map`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_stat_map> "<span class=\"doc doc-object-name doc-function-name\">plot_stat_map</span>"), using the resampled Allen template volume as background.

We use an awake freely-running acquisition from subject `CR022`, session `20201007`, in the [Nunez-Elizalde 2022 dataset](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_nunez_elizalde_2022> "<span class=\"doc doc-object-name doc-function-name\">fetch_nunez_elizalde_2022</span>")[^/0.11.2/examples/_built/connectivity/atlas_seed_map/#collection], and the [Pepe, Mariani 2026 fUSI template](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_template_pepe_mariani_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_template_pepe_mariani_2026</span>"), which carries the affine transform required to bring it into Allen Common Coordinate Framework (CCF) space. For the full registration workflow, see [Register a recording to an Allen fUSI template](<https://confusius.tools/0.11.2/examples/_built/registration/register_to_allen_fusi_template/index.md>).

## Fetch the recording and register to the Allen atlas

The recording is a single coronal slice imaged for approximately 4 minutes at 3.33 Hz. Registration works on a static anatomical image, so we use the temporal mean, converted to decibels for a more stable dynamic range.

```python
from pathlib import Path

import matplotlib as mpl
import matplotlib.pyplot as plt
import numpy as np
import xarray as xr

import confusius as cf

# Adapt background color to the current Matplotlib style.
bg_color = mpl.colors.to_hex(mpl.rcParams["figure.facecolor"])

xr.set_options(display_expand_data=False)

template = cf.datasets.fetch_template_pepe_mariani_2026().compute()

bids_root = cf.datasets.fetch_nunez_elizalde_2022(
    subjects="CR022", sessions="20201007", tasks="spontaneous", acqs="slice02"
)
```

```
If you use this template in your work, please cite the following source:

Pepe, C., Mariani, J.-C., Urosevic, M., Gini, S., Stuefer, A., Ricci, F., Galbusera, A., Iurilli, G., & Gozzi, A. 
(2026). Structural and dynamic embedding of the mouse functional connectome revealed by functional ultrasound 
imaging (fUSI). bioRxiv. https://doi.org/10.64898/2026.02.05.704055
```

```
If you use this dataset in your work, please cite the following source:

Nunez-Elizalde, A. O., Krumin, M., Reddy, C. B., Montaldo, G., Urban, A., Harris, K. D., & Carandini, M. (2022). 
Neural correlates of blood flow measured by ultrasound. Neuron, 110(10), 1631–1640.e4. 
https://doi.org/10.1016/j.neuron.2022.02.012
```

```python
data_path = (
    Path(bids_root)
    / "sub-CR022"
    / "ses-20201007"
    / "fusi"
    / "sub-CR022_ses-20201007_task-spontaneous_acq-slice02_pwd.nii.gz"
)
# The recording's timepoints are not perfectly uniformly spaced so we resample to a
# uniform grid before any time-domain processing (filtering below requires it).
data = cf.timing.resample_to_uniform_time(cf.load(data_path))
moving = data.mean(dim="time").fusi.scale.db().compute()
```

```text
/tmp/ipykernel_33609/3634357438.py:10: UserWarning: Time coordinate is non-uniform; using the median step to build a uniform target grid.
  data = cf.timing.resample_to_uniform_time(cf.load(data_path))
```

We don't describe the registration process here to keep the notebook focused on seed-based connectivity, but the key steps are:

- Get an initial affine transform using napari's "Transform" tool.
- Use [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>") to refine the alignment.
- Resample the Allen atlas into the recording's native space with [`resample_like`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span>").

For the full walkthrough, see [Register a recording to an Allen fUSI template](<https://confusius.tools/0.11.2/examples/_built/registration/register_to_allen_fusi_template/index.md>).

> [!NOTE]
>
> **Registration and atlas resampling**
>
> ```python
> napari_affine = np.array(
>     [
>         [1.0, 0.0, 0.0, 5.594638656430411],
>         [0.0, 1.0, 0.0, -2.50293925701927],
>         [0.0, 0.0, 1.0, 5.6650243788545875],
>         [0.0, 0.0, 0.0, 1.0],
>     ]
> )
> initialization = np.linalg.inv(napari_affine)
>
> # Crop the template to a thin band around the recording's expected location to improve
> # registration speed and visualization.
> target_z = napari_affine[0, 3] + moving.vd.origin["z"]
> fixed = template.sel(z=slice(target_z - 1.0, target_z + 1.0))
>
> registered, affine, diagnostics = cf.registration.register_volume(
>     moving=moving,
>     fixed=fixed,
>     transform_type="affine",
>     metric="correlation",
>     convergence_window_size=100,
>     number_of_iterations=500,
>     learning_rate=1,
>     initialization=initialization,
>     show_progress=False,
> )
>
> world_to_sform = template.vd.transforms["sform"]
> subject_to_atlas = world_to_sform @ np.linalg.inv(affine)
>
> atlas = cf.datasets.fetch_brainglobe_atlas("allen_mouse_100um", check_latest=False)
> atlas_native = atlas.atlas.resample_like(moving, subject_to_atlas)
> ```

## Choose seed regions

We pick one seed from each of four functional systems, to contrast their connectivity patterns: the primary somatosensory barrel field cortex (`"SSp-bfd"`), a classic resting-state seed with a strong, well-documented bilateral (interhemispheric) correlation signature; the retrosplenial cortex (`"RSP"`), a default-mode-like hub expected to correlate broadly across much of cortex; the hippocampus (`"HIP"`), which should instead correlate with a more localized, hippocampal-formation-restricted network; and the ventral posteromedial thalamic nucleus (`"VPM"`), a somatosensory relay nucleus expected to correlate with `"SSp-bfd"` through the thalamocortical pathway. All seeds are taken from the right hemisphere only, so that any left-hemisphere correlation in the resulting maps reflects genuine interhemispheric connectivity rather than the seed leaking into its own mask.

[`get_masks`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_masks> "<span class=\"doc doc-object-name doc-function-name\">get_masks</span>") returns a stacked `(mask, k, j, i)` integer DataArray—one layer per requested region—which [`SeedBasedMaps`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps> "<span class=\"doc doc-object-name doc-class-name\">SeedBasedMaps</span>") accepts directly as `seed_masks`.

```python
seed_masks = atlas_native.atlas.get_masks(
    ["SSp-bfd", "RSP", "HIP", "VPM"], sides="right"
)
```

## Smooth and compute nuisance regressors

We lightly smooth the recording spatially with [`smooth_volume`](<https://confusius.tools/0.11.2/api/spatial/index.md#confusius.spatial.smooth_volume> "<span class=\"doc doc-object-name doc-function-name\">smooth_volume</span>") (0.1 mm FWHM) to improve the voxel-wise SNR before extracting confound signals and fitting the seed-based maps.

As in the correlation-matrix example, we regress out an [aCompCor](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.compute_compcor_confounds> "<span class=\"doc doc-object-name doc-function-name\">compute_compcor_confounds</span>") component extracted from white-matter voxels (the Allen ontology's `"fiber tracts"` division) together with a `low_cutoff` high-pass cosine filter for slow drift. Both are passed to `SeedBasedMaps` via `clean_kwargs`, which cleans the full voxel-wise recording *before* extracting the seed signals, so seeds and voxels are preprocessed consistently.

```python
data = cf.spatial.smooth_volume(data, fwhm=0.1)

white_matter = atlas_native.atlas.get_masks("fiber tracts").isel(mask=0)
acompcor = cf.signal.compute_compcor_confounds(
    data, noise_mask=white_matter, n_components=1, variance_threshold=0.95
)
```

## Compute the seed-based correlation maps

[`SeedBasedMaps`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps> "<span class=\"doc doc-object-name doc-class-name\">SeedBasedMaps</span>") extracts each seed's average signal, correlates it against every voxel in the recording, and returns one Pearson r map per seed, stacked along a `region` dimension.

```python
mapper = cf.connectivity.SeedBasedMaps(
    seed_masks=seed_masks,
    clean_kwargs={"low_cutoff": 0.01, "filter_method": "cosine", "confounds": acompcor},
)
mapper.fit(data)
mapper.maps_
```

xarray.DataArray

'sub-CR022\_ses-20201007\_task-spontaneous\_acq-slice02\_pwd'

- region: 4
- k: 1
- j: 125
- i: 80

- [ ]

  dask.array\<chunksize=(4, 1, 125, 80), meta=np.ndarray\>

  <table>     <tr>         <td>             <table style="border-collapse: collapse;">                 <thead>                     <tr>                         <td> </td>                         <th> Array </th>                         <th> Chunk </th>                     </tr>                 </thead>                 <tbody>                      <tr>                         <th> Bytes </th>                         <td> 156.25 kiB </td>                         <td> 156.25 kiB </td>                     </tr>                      <tr>                         <th> Shape </th>                         <td> (4, 1, 125, 80) </td>                         <td> (4, 1, 125, 80) </td>                     </tr>                     <tr>                         <th> Dask graph </th>                         <td colspan="2"> 1 chunks in 54 graph layers </td>                     </tr>                     <tr>                         <th> Data type </th>                         <td colspan="2"> float32 numpy.ndarray </td>                     </tr>                 </tbody>             </table>         </td>         <td>                  </td>     </tr> </table>
- [x] Coordinates: (7)☐ ☐

  - region

    (region)

    \<U9

    'SSp-bfd\_R' 'RSP\_R' 'HIP\_R' 'VPM\_R'

    ☐ ☐

    ```
    array(['SSp-bfd_R', 'RSP_R', 'HIP_R', 'VPM_R'], dtype='<U9')
    ```
  - k

    (k)

    int64

    0

    ☐ ☐

    ```
    array([0])
    ```
  - j

    (j)

    int64

    0 1 2 3 4 5 ... 120 121 122 123 124

    ☐ ☐

    ```
    array([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,  10,  11,  12,  13,
            14,  15,  16,  17,  18,  19,  20,  21,  22,  23,  24,  25,  26,  27,
            28,  29,  30,  31,  32,  33,  34,  35,  36,  37,  38,  39,  40,  41,
            42,  43,  44,  45,  46,  47,  48,  49,  50,  51,  52,  53,  54,  55,
            56,  57,  58,  59,  60,  61,  62,  63,  64,  65,  66,  67,  68,  69,
            70,  71,  72,  73,  74,  75,  76,  77,  78,  79,  80,  81,  82,  83,
            84,  85,  86,  87,  88,  89,  90,  91,  92,  93,  94,  95,  96,  97,
            98,  99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111,
           112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124])
    ```
  - i

    (i)

    int64

    0 1 2 3 4 5 6 ... 74 75 76 77 78 79

    ☐ ☐

    ```
    array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
           18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35,
           36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53,
           54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71,
           72, 73, 74, 75, 76, 77, 78, 79])
    ```
  - z

    (k, j, i)

    float64

    0.4 0.4 0.4 0.4 ... 0.4 0.4 0.4 0.4

    ☐ ☐

    **units**

    mm

    ```
    [10000 values with dtype=float64]
    ```
  - y

    (k, j, i)

    float64

    2.996 2.996 2.996 ... 8.988 8.988

    ☐ ☐

    **units**

    mm

    ```
    [10000 values with dtype=float64]
    ```
  - x

    (k, j, i)

    float64

    \-3.95 -3.85 -3.75 ... 3.85 3.95

    ☐ ☐

    **units**

    mm

    ```
    [10000 values with dtype=float64]
    ```
- [ ] Indexes: (5)☐ ☐

  - k

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([0], dtype='int64', name='k'))
    ```
  - j

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,
           ...
           115, 116, 117, 118, 119, 120, 121, 122, 123, 124],
          dtype='int64', name='j', length=125))
    ```
  - i

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
           18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35,
           36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53,
           54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71,
           72, 73, 74, 75, 76, 77, 78, 79],
          dtype='int64', name='i'))
    ```
  - z  
    y  
    x

    VoxelToWorldIndex

    ☐ ☐

    ```
    <voxeldata.index.VoxelToWorldIndex object at 0x7f349c41fc40>
    ```
  - region

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index(['SSp-bfd_R', 'RSP_R', 'HIP_R', 'VPM_R'], dtype='str', name='region'))
    ```
- [ ] Attributes: (27)

  **sform\_code**

  2

  **qform\_code**

  2

  **manufacturer**

  Verasonics

  **manufacturers\_model\_name**

  Vantage 128

  **software\_version**

  Alan Urban Technology & Consulting (AUTC)

  **probe\_manufacturer**

  Vermon

  **probe\_type**

  linear

  **probe\_model**

  L22-XTech

  **probe\_center\_frequency**

  15000000.0

  **probe\_number\_of\_elements**

  128

  **probe\_pitch**

  0.1

  **probe\_focal\_width**

  0.4

  **probe\_focal\_depth**

  8.0

  **power\_doppler\_integration\_duration**

  0.3

  **clutter\_filter\_window\_duration**

  0.4

  **clutter\_filter\_window\_stride**

  0.3

  **clutter\_filters**

  \['highpass:15Hz', 'svd:remove\_first\_15\_components'\]

  **task\_name**

  spontaneous

  **task\_description**

  Spontaneous activity without explicit visual stimulation.

  **depth**

  \[0.0, 5.991680000000001\]

  **transmit\_frequency**

  15625000.0

  **compound\_sampling\_frequency**

  500.0

  **plane\_wave\_angles**

  \[-10.0, -7.9, -5.8, -3.6999999999999993, -1.5999999999999996, 0.5000000000000018, 2.6000000000000014, 4.700000000000002, 6.8000000000000025, 8.900000000000002\]

  **transmit\_voltage**

  25.0

  **long\_name**

  Pearson r

  **cmap**

  berlin

  **norm**

  \<matplotlib.colors.Normalize object at 0x7f347b798590\>

## Plot the seed maps

Each seed's map is plotted with [`plot_stat_map`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_stat_map> "<span class=\"doc doc-object-name doc-function-name\">plot_stat_map</span>") over the resampled Allen template volume, with `vmax=0.8` fixing the colormap to a shared range so the four seeds are directly comparable. `mapper.maps_` stacks all four seed maps along a `region` dimension, so a single `plot_stat_map` call with `slice_mode="region"` plots one panel per seed as long as the background is broadcast to the same `region` dimension first. We outline each seed's own ROI with [`VolumePlotter.add_contours`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter.add_contours> "<span class=\"doc doc-object-name doc-function-name\">add_contours</span>"), leaving `colors` unset so each region is drawn in its canonical Allen color (read from the atlas mask's `attrs["cmap"]`/`attrs["norm"]`, the same convention used by [`get_masks`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_masks> "<span class=\"doc doc-object-name doc-function-name\">get_masks</span>") elsewhere).

```python
# The default diverging colormap follows `bg_color`: coolwarm on a light background,
# berlin (black midpoint) on a dark one, where coolwarm's white midpoint would read
# as a washed-out hole.

# Broadcast the shared background and brain outline across a "region" dimension
# matching mapper.maps_, so plot_stat_map can slice both by region in one call.
bg_by_region = atlas_native.template.expand_dims(region=mapper.maps_.region)

fig, axes = plt.subplots(2, 2, figsize=(8, 6), constrained_layout=True)

plotter = cf.plotting.plot_stat_map(
    mapper.maps_,
    bg_volume=bg_by_region,
    slice_mode="region",
    vmax=0.8,
    threshold=0.2,
    cbar_label="Pearson correlation",
    show_axes=False,
    figure=fig,
    axes=axes,
    bg_color=bg_color,
)
plotter.add_contours(seed_masks.rename(mask="region"), linewidths=1.5)

_ = fig.suptitle("Seed-based connectivity maps", fontsize=16)
```

[![Example output from cell 14, image 0](<https://confusius.tools/shared-assets/0fc4510ad96df2603798fbdeb620c3af1c7010c4f1b0a8d082c47127534bcece.png#only-light>)](<https://confusius.tools/shared-assets/0fc4510ad96df2603798fbdeb620c3af1c7010c4f1b0a8d082c47127534bcece.png#only-light>)[![Example output from cell 14, image 0](<https://confusius.tools/shared-assets/e101930fe4c86203f925a3e75af948c0d47332752255d6a0c7569d61e8a33d58.png#only-dark>)](<https://confusius.tools/shared-assets/e101930fe4c86203f925a3e75af948c0d47332752255d6a0c7569d61e8a33d58.png#only-dark>)

---

**Total running time:** 13.0 s

[![Launch in Binder](<https://mybinder.org/badge_logo.svg>)](<https://mybinder.org/v2/gh/confusius-tools/confusius/v0.11.2?urlpath=lab/tree/docs/examples/06_connectivity/02_atlas_seed_map.py>) [![Download .py](<https://img.shields.io/badge/download-.py-3776AB?logo=python&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_seed_map.py>) [![Download .ipynb](<https://img.shields.io/badge/download-.ipynb-F37626?logo=jupyter&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_seed_map.ipynb>)

## API used in this example

[`AtlasAccessor`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor> "<span class=\"doc doc-object-name doc-class-name\">AtlasAccessor</span> (<code>confusius.atlas._accessor.AtlasAccessor</code>)") [`AtlasAccessor.get_masks`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_masks> "<span class=\"doc doc-object-name doc-function-name\">get_masks</span> (<code>confusius.atlas._accessor.AtlasAccessor.get_masks</code>)") [`AtlasAccessor.resample_like`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span> (<code>confusius.atlas._accessor.AtlasAccessor.resample_like</code>)") [`SeedBasedMaps`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps> "<span class=\"doc doc-object-name doc-class-name\">SeedBasedMaps</span> (<code>confusius.connectivity.seed.SeedBasedMaps</code>)") [`SeedBasedMaps.fit`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps.fit> "<span class=\"doc doc-object-name doc-function-name\">fit</span> (<code>confusius.connectivity.seed.SeedBasedMaps.fit</code>)") [`fetch_brainglobe_atlas`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_brainglobe_atlas> "<span class=\"doc doc-object-name doc-function-name\">fetch_brainglobe_atlas</span> (<code>confusius.datasets._brainglobe.fetch_brainglobe_atlas</code>)") [`fetch_nunez_elizalde_2022`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_nunez_elizalde_2022> "<span class=\"doc doc-object-name doc-function-name\">fetch_nunez_elizalde_2022</span> (<code>confusius.datasets._nunez_elizalde_2022.fetch_nunez_elizalde_2022</code>)") [`fetch_template_pepe_mariani_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_template_pepe_mariani_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_template_pepe_mariani_2026</span> (<code>confusius.datasets._pepe_mariani_2026.fetch_template_pepe_mariani_2026</code>)") [`load`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load> "<span class=\"doc doc-object-name doc-function-name\">load</span> (<code>confusius.io.loadsave.load</code>)") [`VolumePlotter`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter> "<span class=\"doc doc-object-name doc-class-name\">VolumePlotter</span> (<code>confusius.plotting.image.VolumePlotter</code>)") [`VolumePlotter.add_contours`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter.add_contours> "<span class=\"doc doc-object-name doc-function-name\">add_contours</span> (<code>confusius.plotting.image.VolumePlotter.add_contours</code>)") [`plot_stat_map`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_stat_map> "<span class=\"doc doc-object-name doc-function-name\">plot_stat_map</span> (<code>confusius.plotting.image.plot_stat_map</code>)") [`RegistrationDiagnostics`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.RegistrationDiagnostics> "<span class=\"doc doc-object-name doc-class-name\">RegistrationDiagnostics</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-dataclass\"><code>dataclass</code></small>   </span> (<code>confusius.registration.diagnostics.RegistrationDiagnostics</code>)") [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span> (<code>confusius.registration.volume.register_volume</code>)") [`compute_compcor_confounds`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.compute_compcor_confounds> "<span class=\"doc doc-object-name doc-function-name\">compute_compcor_confounds</span> (<code>confusius.signal.confounds.compute_compcor_confounds</code>)") [`smooth_volume`](<https://confusius.tools/0.11.2/api/spatial/index.md#confusius.spatial.smooth_volume> "<span class=\"doc doc-object-name doc-function-name\">smooth_volume</span> (<code>confusius.spatial.smooth.smooth_volume</code>)") [`resample_to_uniform_time`](<https://confusius.tools/0.11.2/api/timing/index.md#confusius.timing.resample_to_uniform_time> "<span class=\"doc doc-object-name doc-function-name\">resample_to_uniform_time</span> (<code>confusius.timing.resample_to_uniform_time</code>)")

[^/0.11.2/examples/_built/connectivity/atlas_seed_map/#collection]: See [The ConfUSIus Dataset Collection](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection/index.md>) for available studies, formats, licenses, and reproducible subset downloads.
