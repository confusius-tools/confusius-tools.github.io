# Registration of two sessions from the same subject

This example shows how to align two power Doppler images acquired from the same subject in different sessions. We use [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>") with a rigid transform, which is appropriate when the imaged anatomy is the same but the probe placement differs slightly between the two recordings.

We pick two `susi` acquisitions from the [Cybis Pereira 2026 dataset](<https://doi.org/10.1016/j.celrep.2025.116791>)[^/0.11.2/examples/_built/registration/register_volume_same_subject/#collection] using [`fetch_cybis_pereira_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_cybis_pereira_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_cybis_pereira_2026</span>"): subject `rat75`, slice `slice32`, recorded on consecutive days (sessions `20220523` and `20220524`).

## Fetch and load both recordings

Each recording is a single power Doppler image of one slice. We convert it to decibels for both display and registration, which is usually more stable on the log-compressed dynamic range. We also set the coordinate system to the NIfTI `qform`'s space, because the `sform` coordinate system is currently unusable as it is a custom non-metric space.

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

sessions = ["20220523", "20220524"]
acq = "slice32"
bids_root = cf.datasets.fetch_cybis_pereira_2026(
    datasets="rawdata",
    subjects="rat75",
    sessions=sessions,
    datatypes="susi",
    acqs=acq,
)
```

```
If you use this dataset in your work, please cite the following source:

Cybis Pereira, F., Castedo, S. H., Meur-Diebolt, S. L., Ialy-Radio, N., Bhattacharya, S., Ferrier, J., Osmanski, B.
F., Cocco, S., Monasson, R., Pezet, S., & Tanter, M. (2026). A vascular code for speed in the spatial navigation 
system. Cell Reports, 45(1). https://doi.org/10.1016/j.celrep.2025.116791
```

```python
def _load_angio_for_registration(session: str) -> xr.DataArray:
    """Load an angio acquisition and scale its intensity for registration."""
    path = (
        Path(bids_root)
        / "sub-rat75"
        / f"ses-{session}"
        / "susi"
        / f"sub-rat75_ses-{session}_acq-{acq}_rec-minframe2d_pwd.nii.gz"
    )
    angio = cf.load(path).fusi.scale.db().compute()
    return angio.vd.set_world_space("qform")


fixed = _load_angio_for_registration(sessions[0])

fixed
```

xarray.DataArray

'sub-rat75\_ses-20220523\_acq-slice32\_rec-minframe2d\_pwd'

- k: 1
- j: 112
- i: 128

- [ ]

  \-19.87 -18.5 -16.81 -17.79 -14.17 ... -21.8 -21.61 -22.72 -22.63

  ```
  array([[[-19.86943521, -18.49816633, -16.81460287, ..., -20.34940616,
           -20.95297252, -21.0594714 ],
          [-20.37608604, -18.82660631, -16.94106874, ..., -19.85784515,
           -21.06570853, -21.44495125],
          [-20.51718032, -20.88758297, -19.33940193, ..., -20.89870803,
           -22.26240509, -22.35662323],
          ...,
          [-15.87173364, -16.1433349 , -15.9975841 , ..., -20.36189552,
           -20.24644136, -20.41257363],
          [-19.52239672, -18.86263447, -18.68976199, ..., -20.05567394,
           -20.46102047, -20.02077658],
          [-21.18090479, -21.5516875 , -22.47616461, ..., -21.60698958,
           -22.72244543, -22.63380267]]], shape=(1, 112, 128))
  ```
- [x] Coordinates: (6)☐ ☐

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

    0 1 2 3 4 5 ... 107 108 109 110 111

    ☐ ☐

    ```
    array([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,  10,  11,  12,  13,
            14,  15,  16,  17,  18,  19,  20,  21,  22,  23,  24,  25,  26,  27,
            28,  29,  30,  31,  32,  33,  34,  35,  36,  37,  38,  39,  40,  41,
            42,  43,  44,  45,  46,  47,  48,  49,  50,  51,  52,  53,  54,  55,
            56,  57,  58,  59,  60,  61,  62,  63,  64,  65,  66,  67,  68,  69,
            70,  71,  72,  73,  74,  75,  76,  77,  78,  79,  80,  81,  82,  83,
            84,  85,  86,  87,  88,  89,  90,  91,  92,  93,  94,  95,  96,  97,
            98,  99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111])
    ```
  - i

    (i)

    int64

    0 1 2 3 4 5 ... 123 124 125 126 127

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
           112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125,
           126, 127])
    ```
  - z

    (k, j, i)

    float64

    1.776e-15 1.776e-15 ... 1.776e-15

    ☐ ☐

    **units**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - y

    (k, j, i)

    float64

    5.0 5.0 5.0 ... 15.94 15.94 15.94

    ☐ ☐

    **units**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - x

    (k, j, i)

    float64

    \-6.985 -6.875 ... 6.875 6.985

    ☐ ☐

    **units**

    mm

    ```
    [14336 values with dtype=float64]
    ```
- [ ] Indexes: (4)☐ ☐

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
           102, 103, 104, 105, 106, 107, 108, 109, 110, 111],
          dtype='int64', name='j', length=112))
    ```
  - i

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,
           ...
           118, 119, 120, 121, 122, 123, 124, 125, 126, 127],
          dtype='int64', name='i', length=128))
    ```
  - z  
    y  
    x

    VoxelToWorldIndex

    ☐ ☐

    ```
    <voxeldata.index.VoxelToWorldIndex object at 0x7fb54ce08180>
    ```
- [ ] Attributes: (22)

  **sform\_code**

  5

  **qform\_code**

  1

  **clutter\_filter\_window\_duration**

  0.2

  **clutter\_filters**

  \['svd:remove\_first\_60\_components'\]

  **IsHadamard**

  True

  **manufacturer**

  Iconeus

  **manufacturers\_model\_name**

  Iconeus One

  **plane\_wave\_angles**

  \[-3.0, -1.0, 1.0, 3.0\]

  **power\_doppler\_integration\_duration**

  0.2

  **ProbeElevationAperture**

  1.5

  **ProbeElevationFocus**

  8

  **probe\_model**

  IcoPrime light

  **probe\_number\_of\_elements**

  128

  **probe\_pitch**

  0.11

  **probe\_radius\_of\_curvature**

  0

  **probe\_type**

  linear

  **UltrafastSamplingFrequency**

  500.0

  **probe\_center\_frequency**

  15.625

  **pulse\_repetition\_frequency**

  2000.0

  **transmit\_voltage**

  15

  **units**

  dB

  **scaling**

  10\*log10(x/max)

```python
moving = _load_angio_for_registration(sessions[1])

moving
```

xarray.DataArray

'sub-rat75\_ses-20220524\_acq-slice32\_rec-minframe2d\_pwd'

- k: 1
- j: 112
- i: 128

- [ ]

  \-22.22 -22.53 -23.2 -20.78 -20.63 ... -25.88 -25.99 -25.86 -25.84

  ```
  array([[[-22.22170345, -22.53014493, -23.1997532 , ..., -19.9998522 ,
           -21.87579216, -22.24978228],
          [-22.7455659 , -21.95198542, -20.08606197, ..., -22.08711121,
           -23.75721916, -23.68565874],
          [-22.5436206 , -22.84849361, -19.73018955, ..., -22.7340935 ,
           -24.03095053, -24.51766265],
          ...,
          [-24.44969569, -23.36497407, -23.45954239, ..., -24.8960767 ,
           -25.14390549, -25.16290915],
          [-25.51832687, -25.14719523, -24.78346509, ..., -25.87028958,
           -26.06853857, -26.2992882 ],
          [-24.93807723, -24.42417414, -24.06650479, ..., -25.98793503,
           -25.85946308, -25.83676812]]], shape=(1, 112, 128))
  ```
- [x] Coordinates: (6)☐ ☐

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

    0 1 2 3 4 5 ... 107 108 109 110 111

    ☐ ☐

    ```
    array([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,  10,  11,  12,  13,
            14,  15,  16,  17,  18,  19,  20,  21,  22,  23,  24,  25,  26,  27,
            28,  29,  30,  31,  32,  33,  34,  35,  36,  37,  38,  39,  40,  41,
            42,  43,  44,  45,  46,  47,  48,  49,  50,  51,  52,  53,  54,  55,
            56,  57,  58,  59,  60,  61,  62,  63,  64,  65,  66,  67,  68,  69,
            70,  71,  72,  73,  74,  75,  76,  77,  78,  79,  80,  81,  82,  83,
            84,  85,  86,  87,  88,  89,  90,  91,  92,  93,  94,  95,  96,  97,
            98,  99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111])
    ```
  - i

    (i)

    int64

    0 1 2 3 4 5 ... 123 124 125 126 127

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
           112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125,
           126, 127])
    ```
  - z

    (k, j, i)

    float64

    1.776e-15 1.776e-15 ... 1.776e-15

    ☐ ☐

    **units**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - y

    (k, j, i)

    float64

    5.0 5.0 5.0 ... 15.94 15.94 15.94

    ☐ ☐

    **units**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - x

    (k, j, i)

    float64

    \-6.985 -6.875 ... 6.875 6.985

    ☐ ☐

    **units**

    mm

    ```
    [14336 values with dtype=float64]
    ```
- [ ] Indexes: (4)☐ ☐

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
           102, 103, 104, 105, 106, 107, 108, 109, 110, 111],
          dtype='int64', name='j', length=112))
    ```
  - i

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,
           ...
           118, 119, 120, 121, 122, 123, 124, 125, 126, 127],
          dtype='int64', name='i', length=128))
    ```
  - z  
    y  
    x

    VoxelToWorldIndex

    ☐ ☐

    ```
    <voxeldata.index.VoxelToWorldIndex object at 0x7fb54a8698c0>
    ```
- [ ] Attributes: (22)

  **sform\_code**

  5

  **qform\_code**

  1

  **clutter\_filter\_window\_duration**

  0.2

  **clutter\_filters**

  \['svd:remove\_first\_60\_components'\]

  **IsHadamard**

  True

  **manufacturer**

  Iconeus

  **manufacturers\_model\_name**

  Iconeus One

  **plane\_wave\_angles**

  \[-7.0, -5.0, -3.0, -1.0, 1.0, 3.0, 5.0, 7.0\]

  **power\_doppler\_integration\_duration**

  0.2

  **ProbeElevationAperture**

  1.5

  **ProbeElevationFocus**

  8

  **probe\_model**

  IcoPrime light

  **probe\_number\_of\_elements**

  128

  **probe\_pitch**

  0.11

  **probe\_radius\_of\_curvature**

  0

  **probe\_type**

  linear

  **UltrafastSamplingFrequency**

  400.0

  **probe\_center\_frequency**

  15.625

  **pulse\_repetition\_frequency**

  3200.0

  **transmit\_voltage**

  15

  **units**

  dB

  **scaling**

  10\*log10(x/max)

## Inspect the misalignment before registration

We visualize the alignment with [`plot_composite`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_composite> "<span class=\"doc doc-object-name doc-function-name\">plot_composite</span>"), which resamples `moving` onto `fixed`'s grid and draws the two as a red/cyan composite: matched anatomy appear in white, while any residual red/cyan fringe reveals the displacement that [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>") will correct.

```python
_ = cf.plotting.plot_composite(fixed, moving, bg_color=bg_color)
```

[![Example output from cell 7, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_07_0_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_07_0_light.png#only-light>)[![Example output from cell 7, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_07_0_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_07_0_dark.png#only-dark>)

## Run the registration

A rigid transform captures the rotation and translation difference between the two sessions. [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>") returns three values:

1. the moving image, resampled onto the fixed grid (the default, `resample=True`);
2. the rigid transform matrix that maps fixed-world coordinates to moving-world coordinates;
3. a [`RegistrationDiagnostics`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.RegistrationDiagnostics> "<span class=\"doc doc-object-name doc-class-name\">RegistrationDiagnostics</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-dataclass\"><code>dataclass</code></small>   </span>") dataclass holding the per-iteration metric values and the optimizer stop condition, which we use below to plot the convergence curve.

> [!TIP]
>
> **Watch registration progress live**
>
> Pass `show_progress=True` to [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>") to follow the optimization in real time. A live matplotlib window opens during the call and updates at every iteration with both the similarity-metric curve and a fixed/moving composite overlay. It is the fastest way to tell whether the optimizer is making progress, stuck in a local minimum, or diverging—and to decide which arguments to tweak from the warning above.

> [!WARNING]
>
> **Registration is sensitive to its arguments**
>
> The result depends heavily on the choice of `transform_type`, `metric`, `learning_rate`, `number_of_iterations`, `convergence_window_size`, `initialization`, and the multi-resolution settings (`use_multi_resolution`, `shrink_factors`, `smoothing_sigmas`). The default values are usually a good starting point and work well in many cases, but you should definitely try different arguments (start with the default!). If the result is not satisfactory, inspect the [`RegistrationDiagnostics`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.RegistrationDiagnostics> "<span class=\"doc doc-object-name doc-class-name\">RegistrationDiagnostics</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-dataclass\"><code>dataclass</code></small>   </span>") convergence curve and the post-registration overlay, and sweep these arguments until you get a stable, well-converged result.

```python
registered, rigid_transform, diagnostics = cf.registration.register_volume(
    moving=moving, fixed=fixed, transform_type="rigid", show_progress=True
)
print(f"Rigid transform:\n{rigid_transform}")
```

[![Example output from cell 9, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_09_0_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_09_0_light.png#only-light>)[![Example output from cell 9, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_09_0_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_09_0_dark.png#only-dark>)

```text
Rigid transform:
[[ 1.00000000e+00 -1.19034059e-20 -6.54108347e-21  1.24629613e-19]
 [ 1.15250165e-20  9.98481665e-01 -5.50850618e-02 -1.77089580e-01]
 [ 7.18685176e-21  5.50850618e-02  9.98481665e-01  8.54466682e-01]
 [ 0.00000000e+00  0.00000000e+00  0.00000000e+00  1.00000000e+00]]
```

## Check the alignment after registration

Plotting the same fixed/moving overlay before and after registration makes the correction obvious: the red/cyan fringe in the first panel should be replaced by a more uniformly desaturated gray in the second.

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4))

for ax, moving_view, title in [
    (axes[0], moving, "Before"),
    (axes[1], registered, "After"),
]:
    cf.plotting.plot_composite(fixed, moving_view, axes=ax, bg_color=bg_color)
    ax.set_title(title)

_ = fig.suptitle("Fixed (red) / moving (cyan)")
```

[![Example output from cell 11, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_11_0_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_11_0_light.png#only-light>)[![Example output from cell 11, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_11_0_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_11_0_dark.png#only-dark>)

## Inspect convergence with the registration diagnostics

`diagnostics.metric_values` holds the optimizer's similarity-metric value at each iteration. With the default `metric="correlation"`, SimpleITK minimizes the negative normalized cross-correlation, so a lower (more negative) value means a better fit. The curve typically drops sharply at the start and then plateaus.

```python
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(diagnostics.metric_values, color="#d93a54")
ax.set_xlabel("Iteration")
ax.set_ylabel(f"Similarity metric ({diagnostics.metric})")
_ = ax.set_title(diagnostics.stop_condition)
```

[![Example output from cell 13, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_13_0_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_13_0_light.png#only-light>)[![Example output from cell 13, image 0](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_13_0_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_13_0_dark.png#only-dark>)

The resulting rigid transform is encoded in physical units and can be reused, composed with other transforms, or applied to additional volumes from the same session with [`resample_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_volume> "<span class=\"doc doc-object-name doc-function-name\">resample_volume</span>").

## Refine with a B-spline transform

A rigid transform only models a single global rotation and translation. Any residual local mismatch—e.g. small elastic tissue deformation between sessions—needs a nonrigid model. [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>") with `transform_type="bspline"` fits a local displacement field on top of an initial transform, here the rigid transform found above.

> [!WARNING]
>
> **B-spline registration may need different parameters than rigid**
>
> Successful non-linear registration is often very dependent on the choice of parameters. If the B-spline fails to converge, or if deformations are unrealistic, try adjusting the `learning_rate`, `mesh_size`, and multi-resolution settings. The default values are usually a good starting point, but you may need to experiment to find the right combination for your data. Here, we use a non-default mesh size of `(6, 6, 6)` to allow less local deformations that the default `(10, 10, 10)` mesh would allow.

```python
registered_bspline, bspline_transform, diagnostics_bspline = (
    cf.registration.register_volume(
        moving=moving,
        fixed=fixed,
        transform_type="bspline",
        mesh_size=(6, 6, 6),
        initialization=rigid_transform,
        show_progress=True,
    )
)
bspline_transform
```

```text
---------------------------------------------------------------------------
RuntimeError                              Traceback (most recent call last)
File ~/work/confusius/confusius/src/confusius/registration/volume.py:972, in register_volume(moving, fixed, fixed_mask, moving_mask, transform_type, metric, fixed_intensity_scaling, moving_intensity_scaling, number_of_histogram_bins, metric_sampling_percentage, metric_sampling_seed, learning_rate, number_of_iterations, convergence_minimum_value, convergence_window_size, initialization, optimizer_weights, mesh_size, use_multi_resolution, shrink_factors, smoothing_sigmas, resample, resample_interpolation, fill_value, sitk_threads, show_progress, plot_metric, plot_composite, max_composite_slices, progress_plotter, abort_event)
    971     with set_sitk_thread_count(sitk_threads):
--> 972         sitk_optimized_transform = registration.Execute(
    973             fixed_reg, moving_reg
    974         )
    975 except RuntimeError as exc:

File ~/work/confusius/confusius/.venv/lib/python3.14/site-packages/SimpleITK/SimpleITK.py:12434, in ImageRegistrationMethod.Execute(self, fixed, moving)
  12432 
  12433         """
> 12434         val = _SimpleITK.ImageRegistrationMethod_Execute(self, fixed, moving)
  12435 

RuntimeError: Exception thrown in SimpleITK ImageRegistrationMethod_Execute: /tmp/SimpleITK-build/ITK/Modules/Numerics/Optimizersv4/src/itkObjectToObjectOptimizerBase.cxx:130:
ITK ERROR: GradientDescentOptimizerv4Template(0x43785e50): m_Scales values must be > epsilon.[6.900013496167804e-22, 5.02487242230713e-16, 1.5822012851346596e-7, 0.00001618482718278704, 0.000005456764864615055, 0.000011922093671941469, 0.00011137550468430933, 0.000013982219696666191, 1.9199748985255088e-11, 3.830544508179147e-13, 2.789594535710447e-7, 0.000017651514311705828, 0.0018056280912808337, 0.000608773131513204, 0.0006256902971807286, 0.00417522349111984, 0.000524162761829923, 7.197564959322988e-10, 1.6347587598089211e-10, 0.00011905132793036133, 0.0009483044909342951, 0.0019472998600529568, 0.0011818413553512002, 0.0035053550168283217, 0.0022442049101328194, 0.00028174028200153497, 3.868729580046684e-10, 7.569782639671469e-10, 0.0005512695191988332, 0.0043911426261222285, 0.0035373026555796548, 0.0011926126012027733, 0.00018629679231569417, 0.003101395445586948, 0.00038935305038007484, 5.34641923505193e-10, 7.469521328546636e-10, 0.0005439679878936187, 0.004332982208697379, 0.0026263694430968027, 0.000885488633071983, 0.001582484185164802, 0.0014755796672675883, 0.0001852461108585647, 2.5437154517472787e-10, 7.146608455807082e-10, 0.0005204518538108176, 0.004145664217812523, 0.0032407662834620507, 0.0010926344402884018, 0.0021790575867971017, 0.0030823938075438422, 0.00038696756105305053, 5.313662780294832e-10, 5.808843479674465e-10, 0.0004230291019653753, 0.0033696423564836386, 0.00196321128553704, 0.001134634399934443, 0.003365338645553033, 0.0022767459100867422, 0.0002858255197007428, 3.924826209182293e-10, 5.043729401152729e-11, 0.000036730965916228745, 0.0002925808602076394, 0.0008104507091968811, 0.0002732459793671683, 0.0006078443328572267, 0.00016972247745846233, 0.000021307171392963865, 2.925803994896881e-11, 4.71039326755918e-13, 3.430344509538162e-7, 0.0000027324441989898985, 0.000002180217899362516, 7.350672513269626e-7, 5.786526972486654e-7, 0.0000010779690953003015, 1.3532958400101706e-7, 1.8582843683920003e-13, 1.4544368069581454e-11, 0.000010591937943184113, 0.00008437018296085314, 0.0007285919767562696, 0.00047549061989932476, 0.0014103106329560154, 0.0021239259366437183, 0.0002666403097322671, 3.661383619984784e-10, 7.633113976417098e-10, 0.0005558816246332238, 0.0044278803960589065, 0.05417952169738451, 0.018266794389650884, 0.05177439586245886, 0.07962132687262274, 0.009995760630032801, 1.3725724469132233e-8, 7.359189583504644e-9, 0.0053593307715065945, 0.04268980050349204, 0.04962474370025045, 0.023019710414763802, 0.06827672514840082, 0.07550398931920994, 0.009478864940981801, 1.3015946787330536e-8, 1.4435541934449962e-8, 0.010512685291313127, 0.08373889520463214, 0.06745620482025276, 0.022743069432029094, 0.028369412362351222, 0.07987209118263797, 0.010027241894109746, 1.3768953110773792e-8, 1.4244344057652224e-8, 0.010373445413026722, 0.08262977862280466, 0.06089693789468483, 0.020531592170464758, 0.06089693789468929, 0.07049333452085685, 0.008849821091408739, 1.215217234576784e-8, 1.3628550643303831e-8, 0.00992499377862453, 0.07905763284112237, 0.06180126935051893, 0.020836490335791526, 0.041554531574573735, 0.0779413469107167, 0.009784853851383606, 1.3436116860170161e-8, 1.1077438763075829e-8, 0.008067146220042327, 0.06425893034948628, 0.0660502449064515, 0.02226904567063544, 0.06417685877284246, 0.06463638091323982, 0.008114531834340525, 1.1142506536223927e-8, 8.09690087574027e-9, 0.005896569115968362, 0.04696917767308805, 0.03648404012031983, 0.012300707693656642, 0.02736331374038478, 0.03907288104924981, 0.004905258194438894, 6.735677745457273e-9, 7.561783026866978e-11, 0.000055068694730880987, 0.000438650214416413, 0.00009814681683752156, 0.00007540693948489734, 0.00022365784750228703, 0.00041932937119812115, 0.000052643131988296815, 7.228715766423309e-11, 6.285243882347e-10, 0.0004577229674873921, 0.003645996674023036, 0.002065309833581678, 0.0007638636823176758, 0.0022656284440050888, 0.0027399680854254976, 0.00034397900903685954, 4.723363510254695e-10, 1.3100890839608871e-8, 0.009540725457923427, 0.07599673985840955, 0.05870135061129222, 0.01979134308347065, 0.056028500252055254, 0.07399230914687803, 0.009289086727715232, 1.2755351964793673e-8, 1.0361028610616913e-8, 0.007545420433272735, 0.06010311860651372, 0.05500652339253859, 0.01854562058545322, 0.05159459439634792, 0.061463250958870355, 0.007716173144305128, 1.0595498477446034e-8, 1.1923043653906615e-8, 0.00868295809198992, 0.06916418570355211, 0.06336276611990845, 0.02227466688834727, 0.0660669175026835, 0.05985978549717352, 0.007514872091394276, 1.0319081014996744e-8, 1.4373522775588608e-8, 0.010467519830927611, 0.08337912929808328, 0.0639440599671888, 0.023128368997232415, 0.06859900775042116, 0.08201602647898214, 0.010296394203802411, 1.4138540837322713e-8, 9.797967736240749e-9, 0.007135371278576846, 0.05683686814411289, 0.04399052977902483, 0.014906962125340307, 0.04421422066094788, 0.07904336809846012, 0.00992320296505152, 1.3626091579526181e-8, 1.4403104290405086e-8, 0.010489062572931774, 0.08355072821550096, 0.05219386928808136, 0.021283416222619537, 0.06312685665753755, 0.08118394551168014, 0.010191933721910813, 1.3995100448227367e-8, 1.2260080967745983e-8, 0.008928405559668265, 0.07111929985417906, 0.03574672154676887, 0.021125115175085415, 0.06265733393468549, 0.06810021960504958, 0.008549386461666782, 1.1739629158462342e-8, 2.4661575217928876e-10, 0.0001795979536110811, 0.0014305892167090363, 0.0009535558664342295, 0.0005635195797730907, 0.0016714055377184255, 0.002616382714007386, 0.0003284639474498106, 4.51031773140877e-10, 3.6526018506531055e-10, 0.00026600077726420115, 0.002118831734655363, 0.0034615763354757596, 0.001167081236659725, 0.0005491703177627393, 0.0005468223840886635, 0.00006864876375694018, 9.426536420721364e-11, 1.3692803541141686e-8, 0.009971785959916305, 0.07943035640860316, 0.0676866258400697, 0.022820756596112126, 0.04712234570383962, 0.03950137483982066, 0.004959051839059581, 6.8095447349278295e-9, 1.2807188292951772e-8, 0.009326836540368975, 0.0742930056405341, 0.05650128819980099, 0.01971122967805113, 0.058463733331856164, 0.07156474505725946, 0.008984327305748753, 1.2336870169637947e-8, 1.1002098573552058e-8, 0.008012279717145972, 0.06382189069606417, 0.04888931708983231, 0.020786514075840996, 0.06165303919024626, 0.0829650936897807, 0.010415541284535161, 1.4302148196347272e-8, 1.204008443207296e-8, 0.008768193053964474, 0.06984312560813215, 0.06416405037842701, 0.021633109314187774, 0.05156007259076253, 0.07319604393655371, 0.009189122600602253, 1.2618085766319264e-8, 1.1409265006025025e-8, 0.008308798724853005, 0.06618381568710975, 0.05990684297962294, 0.021923484601029355, 0.06502530681010031, 0.07942329792826812, 0.009970899829499091, 1.3691586746882185e-8, 1.4003106642115503e-8, 0.010197764233535998, 0.08123038850780433, 0.06668663390624367, 0.02248360620285955, 0.06273104726737853, 0.07699259046096998, 0.009665745783980531, 1.3272563072538258e-8, 1.0969964232502913e-8, 0.007988877879321505, 0.06363548313311927, 0.06886530446486248, 0.023218151763437767, 0.06080072943418278, 0.06219889177499738, 0.007808526409398054, 1.0722313785743065e-8, 5.610172667550218e-10, 0.00040856089745357394, 0.003254395735107308, 0.003521855136677389, 0.0011874044221200114, 0.001158515544686593, 0.001841272941106086, 0.0002311557003225925, 3.174125080822212e-10, 3.664702354367176e-10, 0.0002668819966097081, 0.002125851095777993, 0.0018703166069421382, 0.0006305830659300869, 0.0005120974468783867, 0.0030144202253899036, 0.0003784340728147995, 5.196484795635878e-10, 1.3738165677005986e-8, 0.010004820941196105, 0.07969349686784802, 0.03657161018786628, 0.012330232214517001, 0.03201818016006542, 0.0814038361987053, 0.010219539072871283, 1.4033006862138925e-8, 1.2421036775715947e-8, 0.009045621647481409, 0.07205298572241316, 0.05213049331055043, 0.022678931055244995, 0.06726596965900085, 0.08319040345837524, 0.010443826953751711, 1.4340988792552439e-8, 1.3468982687781567e-8, 0.009808788394580948, 0.07813199774342774, 0.06417643249630302, 0.021637283983772546, 0.05931100643038278, 0.07759783804015737, 0.009741729319562048, 1.3376900212129367e-8, 1.2391678290108883e-8, 0.009024241326632135, 0.07188268057225915, 0.06830316063087273, 0.02302862321997347, 0.060287577743207275, 0.06449813028301646, 0.008097175677881829, 1.1118673850305062e-8, 1.0204839255095848e-8, 0.007431675514874932, 0.059197082371447066, 0.06929583867649929, 0.023363307713053005, 0.0664265061456456, 0.06339368818143722, 0.007958522639672984, 1.0928281795993408e-8, 1.2734466149375764e-8, 0.009273876629644323, 0.0738711529652821, 0.066907555042212, 0.02291553281151262, 0.0679677331821405, 0.07464813177105568, 0.009371419517490416, 1.2868407612457852e-8, 8.842644785405317e-9, 0.006439657215387887, 0.051295151121733225, 0.0678287338657297, 0.02329506990146133, 0.06909344454458373, 0.05518361749621587, 0.006927820131330988, 9.512967928635195e-9, 2.1934795385772283e-10, 0.00015974017592406688, 0.0012724118986731712, 0.002511727968979421, 0.0011913381089251156, 0.003533522496865405, 0.0028221570825791194, 0.0003542971181947637, 4.865047097604561e-10, 6.332888031802787e-10, 0.000461192653265798, 0.003673634489266596, 0.002677507934527841, 0.0009027301346412797, 0.0021800113591741005, 0.004267082408045805, 0.0005356948447704338, 7.355918285429611e-10, 1.2383139388451995e-8, 0.009018022870641356, 0.0718331474016107, 0.053578152803631915, 0.019848468706385004, 0.05887078586415786, 0.08343725008232122, 0.010474816386636141, 1.4383542074081298e-8, 1.3820503913542651e-8, 0.01006478377268722, 0.08017113137542244, 0.06886930023297494, 0.023219498949095054, 0.06549022098808104, 0.07362286734977677, 0.009242706543968283, 1.2691664803053841e-8, 1.1093393424479123e-8, 0.008078765204333888, 0.06435148147995663, 0.06088112577119238, 0.022635463496366175, 0.06713704438075176, 0.07469886435584916, 0.009377788549428128, 1.2877153277713537e-8, 1.0095592973188849e-8, 0.007352116896036289, 0.05856335743239184, 0.062474157051607956, 0.02214478757127788, 0.0656816939584155, 0.08052136058316217, 0.010108751984018758, 1.3880879064335224e-8

The above exception was the direct cause of the following exception:

RuntimeError                              Traceback (most recent call last)
Cell In[9], line 2
      1 registered_bspline, bspline_transform, diagnostics_bspline = (
----> 2     cf.registration.register_volume(
      3         moving=moving,
      4         fixed=fixed,
      5         transform_type="bspline",

File ~/work/confusius/confusius/src/confusius/registration/volume.py:976, in register_volume(moving, fixed, fixed_mask, moving_mask, transform_type, metric, fixed_intensity_scaling, moving_intensity_scaling, number_of_histogram_bins, metric_sampling_percentage, metric_sampling_seed, learning_rate, number_of_iterations, convergence_minimum_value, convergence_window_size, initialization, optimizer_weights, mesh_size, use_multi_resolution, shrink_factors, smoothing_sigmas, resample, resample_interpolation, fill_value, sitk_threads, show_progress, plot_metric, plot_composite, max_composite_slices, progress_plotter, abort_event)
    972         sitk_optimized_transform = registration.Execute(
    973             fixed_reg, moving_reg
    974         )
    975 except RuntimeError as exc:
--> 976     raise _translate_registration_runtime_error(
    977         exc,
    978         transform_type=transform_type,
    979         learning_rate=requested_learning_rate,
    980     ) from exc
    981 executed = True
    982 aborted = effective_abort_event.is_set()

RuntimeError: SimpleITK could not compute valid optimizer scales for this registration. Some transform parameters have near-zero world effect, so the gradient-descent optimizer cannot choose a stable step size. This is most common for `transform_type='bspline'`, especially when the control-point grid is too fine for the image extent or overlap. Retry with a fixed `learning_rate` such as `0.1` or `0.01` instead of `"auto"`. If that still fails, use a coarser `mesh_size` or run affine/rigid registration first and pass the result as `initialization`.
```

[![Example output from cell 16, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_16_1_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_16_1_light.png#only-light>)[![Example output from cell 16, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_16_1_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_16_1_dark.png#only-dark>)

## Check the alignment after B-spline refinement

Comparing the rigid-only result against the B-spline-refined result shows the extra local correction the B-spline step adds on top of rigid, especially in deeper vessels where the brain might have contracted slightly between sessions.

```python
print(f"Rigid final metric: {diagnostics.final_metric_value:.4f}")
print(f"Rigid + B-spline final metric: {diagnostics_bspline.final_metric_value:.4f}")
```

```text
Rigid final metric: -0.8197
---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
Cell In[10], line 2
      1 print(f"Rigid final metric: {diagnostics.final_metric_value:.4f}")
----> 2 print(f"Rigid + B-spline final metric: {diagnostics_bspline.final_metric_value:.4f}")

NameError: name 'diagnostics_bspline' is not defined
```

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4))

for ax, moving_view, title in [
    (axes[0], registered, "Rigid"),
    (axes[1], registered_bspline, "Rigid + B-spline"),
]:
    cf.plotting.plot_composite(fixed, moving_view, axes=ax, bg_color=bg_color)
    ax.set_title(title)

_ = fig.suptitle("Fixed (red) / moving (cyan)")
```

```text
---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
Cell In[11], line 5
      1 fig, axes = plt.subplots(1, 2, figsize=(10, 4))
      2 
      3 for ax, moving_view, title in [
      4     (axes[0], registered, "Rigid"),
----> 5     (axes[1], registered_bspline, "Rigid + B-spline"),
      6 ]:
      7     cf.plotting.plot_composite(fixed, moving_view, axes=ax, bg_color=bg_color)
      8     ax.set_title(title)

NameError: name 'registered_bspline' is not defined
```

[![Example output from cell 19, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_19_1_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_19_1_light.png#only-light>)[![Example output from cell 19, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_19_1_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_19_1_dark.png#only-dark>)

## Inspect B-spline convergence

```python
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(diagnostics_bspline.metric_values, color="#d93a54")
ax.set_xlabel("Iteration")
ax.set_ylabel(f"Similarity metric ({diagnostics_bspline.metric})")
_ = ax.set_title(diagnostics_bspline.stop_condition)
```

```text
---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
Cell In[12], line 2
      1 fig, ax = plt.subplots(figsize=(7, 3))
----> 2 ax.plot(diagnostics_bspline.metric_values, color="#d93a54")
      3 ax.set_xlabel("Iteration")
      4 ax.set_ylabel(f"Similarity metric ({diagnostics_bspline.metric})")
      5 _ = ax.set_title(diagnostics_bspline.stop_condition)

NameError: name 'diagnostics_bspline' is not defined
```

[![Example output from cell 21, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_21_1_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_21_1_light.png#only-light>)[![Example output from cell 21, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_21_1_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_21_1_dark.png#only-dark>)

## Visualize the deformation

To see the deformation directly, sample the B-spline transform onto `fixed`'s grid with [`sample_displacement_field_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.sample_displacement_field_like> "<span class=\"doc doc-object-name doc-function-name\">sample_displacement_field_like</span>"), which returns one displacement vector per voxel of the reference grid. Sampling `bspline_transform` includes the rigid pre-affine it was initialized with, stored in `bspline_transform.vd.transforms["bspline_initialization"]`, giving the *combined* rigid + B-spline warp; removing that frame leaves only the *local* B-spline deformation.

The sampled field follows the pull convention (fixed-to-moving): at each fixed-grid point it indicates where to look in `moving`. That is correct for warping, but less intuitive to read as motion, so for the figure below we invert the field and plot the approximate moving-to-fixed displacement instead. The inverse is only approximate, because a B-spline transform has no closed-form inverse and must be inverted through its sampled displacement field.

```python
# Combined rigid + B-spline field.
composite_field = cf.registration.sample_displacement_field_like(
    bspline_transform, fixed
)

# Local-only field: drop the rigid pre-affine, stored as a space transform, before
# sampling.
local_bspline = bspline_transform.vd.drop_transforms("bspline_initialization")
local_field = cf.registration.sample_displacement_field_like(local_bspline, fixed)

# For display, invert the pull fields so the arrows show apparent motion toward
# `fixed`, rather than the fixed-to-moving lookup direction SimpleITK uses for
# resampling.
composite_inverse_field = cf.registration.invert_displacement_field(composite_field)
local_inverse_field = cf.registration.invert_displacement_field(local_field)
```

```text
---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
Cell In[13], line 3
      1 # Combined rigid + B-spline field.
      2 composite_field = cf.registration.sample_displacement_field_like(
----> 3     bspline_transform, fixed
      4 )
      5 
      6 # Local-only field: drop the rigid pre-affine, stored as a space transform, before

NameError: name 'bspline_transform' is not defined
```

A quiver plot draws the in-plane displacement as arrows over the anatomy, so the *direction* of the warp is easy to read. The field carries a leading `component` axis labeled by the native voxel dim names, so we use the `i` and `j` displacement components (lateral and axial), drop the degenerate `k` (elevation) of the single slice, and subsample the dense grid so the arrows stay legible. Displacements are still plotted against the world `x`/`y` coordinates attached to the `i`/`j` dims.

```python
fig, axes = plt.subplots(1, 2, figsize=(8, 3))

for ax, background, field, title in [
    (axes[0], fixed, composite_inverse_field, "Approximate inverse combined warp"),
    (axes[1], fixed, local_inverse_field, "Approximate inverse local B-spline warp"),
]:
    cf.plotting.plot_volume(background, axes=ax, show_colorbar=False, bg_color=bg_color)
    # Lateral (i/x) and axial (j/y) displacement of the single slice.
    disp_x = field.sel(component="i").squeeze(drop=True)
    disp_y = field.sel(component="j").squeeze(drop=True)
    # Subsample to roughly 20 arrows along the shorter axis so the field stays readable.
    step = max(1, min(disp_x.sizes["j"], disp_x.sizes["i"]) // 20)
    # x/y are (j, i)-shaped axis-aligned coordinates: x varies only along i, y only
    # along j, so a single row/column recovers the 1D axis values for the meshgrid.
    x_1d = disp_x["x"].isel(j=0).values
    y_1d = disp_x["y"].isel(i=0).values
    grid_x, grid_y = np.meshgrid(x_1d[::step], y_1d[::step])
    u = disp_x.values[::step, ::step]
    v = disp_y.values[::step, ::step]
    arrows = ax.quiver(grid_x, grid_y, u, v, np.hypot(u, v), angles="xy", cmap="autumn")
    fig.colorbar(arrows, ax=ax, label="displacement (mm)", shrink=0.75)
    ax.set_aspect("equal")
    ax.set_title(title)
    ax.set_xlabel("x (mm)")
    ax.set_ylabel("y (mm)")

# Arrow lengths are autoscaled per panel, so compare directions and patterns, not
# absolute length between the two.
fig.tight_layout()
```

```text
---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
Cell In[14], line 4
      1 fig, axes = plt.subplots(1, 2, figsize=(8, 3))
      2 
      3 for ax, background, field, title in [
----> 4     (axes[0], fixed, composite_inverse_field, "Approximate inverse combined warp"),
      5     (axes[1], fixed, local_inverse_field, "Approximate inverse local B-spline warp"),
      6 ]:
      7     cf.plotting.plot_volume(background, axes=ax, show_colorbar=False, bg_color=bg_color)

NameError: name 'composite_inverse_field' is not defined
```

[![Example output from cell 25, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_25_1_light.png#only-light>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_light/cell_25_1_light.png#only-light>)[![Example output from cell 25, image 1](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_25_1_dark.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject_output_dark/cell_25_1_dark.png#only-dark>)

---

**Total running time:** 28.0 s

[![Launch in Binder](<https://mybinder.org/badge_logo.svg>)](<https://mybinder.org/v2/gh/confusius-tools/confusius/v0.11.2?urlpath=lab/tree/docs/examples/04_registration/01_register_volume_same_subject.py>) [![Download .py](<https://img.shields.io/badge/download-.py-3776AB?logo=python&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject.py>) [![Download .ipynb](<https://img.shields.io/badge/download-.ipynb-F37626?logo=jupyter&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject.ipynb>)

## API used in this example

[`fetch_cybis_pereira_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_cybis_pereira_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_cybis_pereira_2026</span> (<code>confusius.datasets._cybis_pereira_2026.fetch_cybis_pereira_2026</code>)") [`load`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load> "<span class=\"doc doc-object-name doc-function-name\">load</span> (<code>confusius.io.loadsave.load</code>)") [`VolumePlotter`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter> "<span class=\"doc doc-object-name doc-class-name\">VolumePlotter</span> (<code>confusius.plotting.image.VolumePlotter</code>)") [`plot_composite`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_composite> "<span class=\"doc doc-object-name doc-function-name\">plot_composite</span> (<code>confusius.plotting.image.plot_composite</code>)") [`plot_volume`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_volume> "<span class=\"doc doc-object-name doc-function-name\">plot_volume</span> (<code>confusius.plotting.image.plot_volume</code>)") [`invert_displacement_field`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.invert_displacement_field> "<span class=\"doc doc-object-name doc-function-name\">invert_displacement_field</span> (<code>confusius.registration.bspline.invert_displacement_field</code>)") [`sample_displacement_field_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.sample_displacement_field_like> "<span class=\"doc doc-object-name doc-function-name\">sample_displacement_field_like</span> (<code>confusius.registration.bspline.sample_displacement_field_like</code>)") [`RegistrationDiagnostics`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.RegistrationDiagnostics> "<span class=\"doc doc-object-name doc-class-name\">RegistrationDiagnostics</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-dataclass\"><code>dataclass</code></small>   </span> (<code>confusius.registration.diagnostics.RegistrationDiagnostics</code>)") [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span> (<code>confusius.registration.volume.register_volume</code>)")

[^/0.11.2/examples/_built/registration/register_volume_same_subject/#collection]: See [The ConfUSIus Dataset Collection](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection/index.md>) for available studies, formats, licenses, and reproducible subset downloads.
