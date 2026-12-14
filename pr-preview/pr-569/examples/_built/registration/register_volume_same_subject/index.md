# Registration of two sessions from the same subject

This example shows how to align two power Doppler images acquired from the same subject in different sessions. We use `register_volume` with a rigid transform, which is appropriate when the imaged anatomy is the same but the probe placement differs slightly between the two recordings.

We pick two `susi` acquisitions from the [Cybis Pereira 2026 dataset](<https://doi.org/10.1016/j.celrep.2025.116791>)[^/pr-preview/pr-569/examples/_built/registration/register_volume_same_subject/#collection] using `fetch_cybis_pereira_2026`: subject `rat75`, slice `slice32`, recorded on consecutive days (sessions `20220523` and `20220524`).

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
- [x] Coordinates: (6)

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

    **units :**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - y

    (k, j, i)

    float64

    5.0 5.0 5.0 ... 15.94 15.94 15.94

    ☐ ☐

    **units :**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - x

    (k, j, i)

    float64

    \-6.985 -6.875 ... 6.875 6.985

    ☐ ☐

    **units :**

    mm

    ```
    [14336 values with dtype=float64]
    ```
- [ ] Indexes: (4)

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
    <voxeldata.index.VoxelToWorldIndex object at 0x7621e7f1bce0>
    ```
- [ ] Attributes: (22)

  **sform\_code :**

  5

  **qform\_code :**

  1

  **clutter\_filter\_window\_duration :**

  0.2

  **clutter\_filters :**

  \['svd:remove\_first\_60\_components'\]

  **IsHadamard :**

  True

  **manufacturer :**

  Iconeus

  **manufacturers\_model\_name :**

  Iconeus One

  **plane\_wave\_angles :**

  \[-3.0, -1.0, 1.0, 3.0\]

  **power\_doppler\_integration\_duration :**

  0.2

  **ProbeElevationAperture :**

  1.5

  **ProbeElevationFocus :**

  8

  **probe\_model :**

  IcoPrime light

  **probe\_number\_of\_elements :**

  128

  **probe\_pitch :**

  0.11

  **probe\_radius\_of\_curvature :**

  0

  **probe\_type :**

  linear

  **UltrafastSamplingFrequency :**

  500.0

  **probe\_center\_frequency :**

  15.625

  **pulse\_repetition\_frequency :**

  2000.0

  **transmit\_voltage :**

  15

  **units :**

  dB

  **scaling :**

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
- [x] Coordinates: (6)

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

    **units :**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - y

    (k, j, i)

    float64

    5.0 5.0 5.0 ... 15.94 15.94 15.94

    ☐ ☐

    **units :**

    mm

    ```
    [14336 values with dtype=float64]
    ```
  - x

    (k, j, i)

    float64

    \-6.985 -6.875 ... 6.875 6.985

    ☐ ☐

    **units :**

    mm

    ```
    [14336 values with dtype=float64]
    ```
- [ ] Indexes: (4)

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
    <voxeldata.index.VoxelToWorldIndex object at 0x7621e7f7f020>
    ```
- [ ] Attributes: (22)

  **sform\_code :**

  5

  **qform\_code :**

  1

  **clutter\_filter\_window\_duration :**

  0.2

  **clutter\_filters :**

  \['svd:remove\_first\_60\_components'\]

  **IsHadamard :**

  True

  **manufacturer :**

  Iconeus

  **manufacturers\_model\_name :**

  Iconeus One

  **plane\_wave\_angles :**

  \[-7.0, -5.0, -3.0, -1.0, 1.0, 3.0, 5.0, 7.0\]

  **power\_doppler\_integration\_duration :**

  0.2

  **ProbeElevationAperture :**

  1.5

  **ProbeElevationFocus :**

  8

  **probe\_model :**

  IcoPrime light

  **probe\_number\_of\_elements :**

  128

  **probe\_pitch :**

  0.11

  **probe\_radius\_of\_curvature :**

  0

  **probe\_type :**

  linear

  **UltrafastSamplingFrequency :**

  400.0

  **probe\_center\_frequency :**

  15.625

  **pulse\_repetition\_frequency :**

  3200.0

  **transmit\_voltage :**

  15

  **units :**

  dB

  **scaling :**

  10\*log10(x/max)

## Inspect the misalignment before registration

We visualize the alignment with `plot_composite`, which resamples `moving` onto `fixed`'s grid and draws the two as a red/cyan composite: matched anatomy appear in white, while any residual red/cyan fringe reveals the displacement that `register_volume` will correct.

```python
_ = cf.plotting.plot_composite(fixed, moving, bg_color=bg_color)
```

## Run the registration

A rigid transform captures the rotation and translation difference between the two sessions. `register_volume` returns three values:

1. the moving image, resampled onto the fixed grid (the default, `resample=True`);
2. the rigid transform matrix that maps fixed-world coordinates to moving-world coordinates;
3. a `RegistrationDiagnostics` dataclass holding the per-iteration metric values and the optimizer stop condition, which we use below to plot the convergence curve.

> [!TIP]
>
> **Watch registration progress live**
>
> Pass `show_progress=True` to `register_volume` to follow the optimization in real time. A live matplotlib window opens during the call and updates at every iteration with both the similarity-metric curve and a fixed/moving composite overlay. It is the fastest way to tell whether the optimizer is making progress, stuck in a local minimum, or diverging—and to decide which arguments to tweak from the warning above.

> [!WARNING]
>
> **Registration is sensitive to its arguments**
>
> The result depends heavily on the choice of `transform_type`, `metric`, `learning_rate`, `number_of_iterations`, `convergence_window_size`, `initialization`, and the multi-resolution settings (`use_multi_resolution`, `shrink_factors`, `smoothing_sigmas`). The default values are usually a good starting point and work well in many cases, but you should definitely try different arguments (start with the default!). If the result is not satisfactory, inspect the `RegistrationDiagnostics` convergence curve and the post-registration overlay, and sweep these arguments until you get a stable, well-converged result.

```python
registered, rigid_transform, diagnostics = cf.registration.register_volume(
    moving=moving, fixed=fixed, transform_type="rigid", show_progress=True
)
print(f"Rigid transform:\n{rigid_transform}")
```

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

## Inspect convergence with the registration diagnostics

`diagnostics.metric_values` holds the optimizer's similarity-metric value at each iteration. With the default `metric="correlation"`, SimpleITK minimizes the negative normalized cross-correlation, so a lower (more negative) value means a better fit. The curve typically drops sharply at the start and then plateaus.

```python
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(diagnostics.metric_values, color="#d93a54")
ax.set_xlabel("Iteration")
ax.set_ylabel(f"Similarity metric ({diagnostics.metric})")
_ = ax.set_title(diagnostics.stop_condition)
```

The resulting rigid transform is encoded in physical units and can be reused, composed with other transforms, or applied to additional volumes from the same session with `resample_volume`.

## Refine with a B-spline transform

A rigid transform only models a single global rotation and translation. Any residual local mismatch—e.g. small elastic tissue deformation between sessions—needs a nonrigid model. `register_volume` with `transform_type="bspline"` fits a local displacement field on top of an initial transform, here the rigid transform found above.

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
[31m---------------------------------------------------------------------------[39m
[31mRuntimeError[39m                              Traceback (most recent call last)
[36mFile [39m[32m~/work/confusius/confusius/src/confusius/registration/volume.py:960[39m, in [36mregister_volume[39m[34m(moving, fixed, fixed_mask, moving_mask, transform_type, metric, fixed_intensity_scaling, moving_intensity_scaling, number_of_histogram_bins, metric_sampling_percentage, metric_sampling_seed, learning_rate, number_of_iterations, convergence_minimum_value, convergence_window_size, initialization, optimizer_weights, mesh_size, use_multi_resolution, shrink_factors, smoothing_sigmas, resample, resample_interpolation, fill_value, sitk_threads, show_progress, plot_metric, plot_composite, max_composite_slices, progress_plotter, abort_event)[39m
[32m    959[39m     [38;5;28;01mwith[39;00m set_sitk_thread_count(sitk_threads):
[32m--> [39m[32m960[39m         sitk_optimized_transform = [30;43mregistration[39;49m[30;43m.[39;49m[30;43mExecute[39;49m[30;43m([39;49m
[32m    961[39m [30;43m            [39;49m[30;43mfixed_reg[39;49m[30;43m,[39;49m[30;43m [39;49m[30;43mmoving_reg[39;49m
[32m    962[39m [30;43m        [39;49m[30;43m)[39;49m
[32m    963[39m [38;5;28;01mexcept[39;00m [38;5;167;01mRuntimeError[39;00m [38;5;28;01mas[39;00m exc:

[36mFile [39m[32m~/work/confusius/confusius/.venv/lib/python3.14/site-packages/SimpleITK/SimpleITK.py:10980[39m, in [36mImageRegistrationMethod.Execute[39m[34m(self, fixed, moving)[39m
[32m  10978[39m 
[32m  10979[39m         """
[32m> [39m[32m10980[39m         val = _SimpleITK.ImageRegistrationMethod_Execute(self, fixed, moving)
[32m  10981[39m 

[31mRuntimeError[39m: Exception thrown in SimpleITK ImageRegistrationMethod_Execute: /tmp/SimpleITK-build/ITK/Modules/Numerics/Optimizersv4/src/itkObjectToObjectOptimizerBase.cxx:130:
ITK ERROR: GradientDescentOptimizerv4Template(0x2c9a16b0): m_Scales values must be > epsilon.[1.0258420133087374e-17, 7.470693395073533e-12, 1.5822012851346596e-7, 0.00001618482718278704, 0.000005456764864615055, 0.0000033552920841115025, 9.023248521808773e-8, 1.1327898676569632e-8, 1.5554956104751595e-14, 3.214565266355797e-12, 0.0000023410075740432375, 0.00001864731821449904, 0.0013425247571614523, 0.00045263640087224016, 0.00030109118514378493, 0.00038624038538899474, 0.0000484890994616962, 6.658302892759974e-11, 1.8649066061420773e-10, 0.00013581184786792656, 0.0010818105727522906, 0.0014478608769780798, 0.0010845724758381564, 0.003216854404425146, 0.00437130939712752, 0.0005487796309072296, 7.535592624169746e-10, 2.7869229199820156e-10, 0.0002029576979161684, 0.0016166614833242506, 0.0016201779605359, 0.0005462480426655658, 0.0012377451943103774, 0.002142247358275557, 0.00026894040384307, 3.6929674669385117e-10, 6.49212639985166e-10, 0.00047278918948763076, 0.003766006809420794, 0.0011766122440055864, 0.00039669848061121886, 0.00028575774046606713, 0.0023587719194744497, 0.00029612316717133604, 4.066228826056811e-10, 3.8064480451293004e-10, 0.00027720462842233037, 0.0022080761181803702, 0.0021869162759421807, 0.0007373256298411504, 0.0008553233092141211, 0.0042994385354847234, 0.0005397568733436979, 7.411696215784367e-10, 5.011535223455051e-10, 0.0003649651178688067, 0.002907133135985461, 0.00196321128553704, 0.0010140206473042805, 0.0030075968716963236, 0.0040904236848480794, 0.000513516888440791, 7.051380662705869e-10, 2.917410298517194e-10, 0.00021246044290620868, 0.0016923556894024915, 0.0022838694799703825, 0.0007700137043740547, 0.0003855993821764117, 0.0010264773556032823, 0.00012886524680970644, 1.769519035684938e-10, 1.0803299178302552e-11, 0.00000786750402573503, 0.00006266867854185856, 0.00010077753819144799, 0.00003397746070038191, 0.0000022232026520438742, 9.771809300130797e-7, 1.2267651209011593e-7, 1.684538133348916e-13, 2.8206635983573084e-11, 0.00002054148632973367, 0.00016362340576628125, 0.0007285919767562696, 0.0003454060716384262, 0.001024478370619296, 0.000010015126984537656, 6.877649152706249e-7, 9.444075427413825e-13, 1.0574049431282606e-9, 0.0007700552873770845, 0.006133882754459585, 0.05417952169738451, 0.018266794389650884, 0.04053902463400739, 0.02221919009737436, 0.0027894248228474403, 3.830311465241456e-9, 1.1322641301643895e-8, 0.008245715000669217, 0.06568132167895199, 0.04935982323274575, 0.020682749031142547, 0.061345270877386365, 0.08336067640698423, 0.010465203231978672, 1.437034172669492e-8, 1.121705642372322e-8, 0.008168822799634238, 0.0650688361164055, 0.05098935699461655, 0.018786018275588068, 0.05571954569908603, 0.06430698269289717, 0.008073178771137179, 1.1085722387823974e-8, 1.2380456261580024e-8, 0.009016068883042311, 0.07181758289470726, 0.057350396084394385, 0.0193358645594917, 0.012863949342690043, 0.07935847970491172, 0.009962762468937805, 1.3680412893274874e-8, 9.624976759424319e-9, 0.00700939057697328, 0.0558333676609264, 0.05529832032193272, 0.018644000828500505, 0.04035063588125101, 0.08199010226174844, 0.01029313964525432, 1.4134071825132224e-8, 1.2672157739414192e-8, 0.009228500522063393, 0.07350970914648593, 0.0660502449064515, 0.02226904567063544, 0.05831746407916316, 0.07800419832650853, 0.009792744296471373, 1.3446951661210095e-8, 1.313329893549103e-8, 0.00956432665800394, 0.07618473544331178, 0.06629795294518118, 0.022352561206955817, 0.038059750920194875, 0.034534785546514506, 0.004335540027921477, 5.953366637069545e-9, 4.863318593748201e-10, 0.0003541712398601216, 0.0028211543975016065, 0.0033905576682714315, 0.0011431370719457371, 0.0005118174921348673, 0.0010388948749210163, 0.00013042415766432127, 1.7909252917315134e-10, 3.6573474553514086e-10, 0.00026634637601376796, 0.002121584604799644, 0.0008747480228141129, 0.0009115839141841084, 0.0027037683462139976, 0.0001320407846689452, 0.000016576564706883623, 2.276218572383591e-11, 1.371059377414208e-8, 0.009984741699347948, 0.07953355547491969, 0.045908157192293284, 0.020316046074533387, 0.06025762570164797, 0.029508401284475936, 0.00370452148186925, 5.08688063170601e-9, 1.4263602628826614e-8, 0.010387470469935618, 0.0827414953477163, 0.06872944407595599, 0.023172346010413344, 0.0666092672286899, 0.07791820873692346, 0.009781949056201947, 1.3432128127832249e-8, 1.4164081400407674e-8, 0.010314994122368077, 0.08216418430818412, 0.06938008289350542, 0.02339171091305117, 0.06109652439153552, 0.08364658476265396, 0.010501096523357664, 1.4419628764602556e-8, 1.3851063286422409e-8, 0.010087038640008737, 0.08034840273386419, 0.06491841728011201, 0.022895241586559267, 0.06790754917616902, 0.056581028353257394, 0.007103252832310306, 9.753864144989398e-9, 1.3727145649217737e-8, 0.009996795604818264, 0.07962957097419666, 0.05365001732410089, 0.021795258626741858, 0.0646449870994885, 0.08009570988816216, 0.010055315265160406, 1.3807502188887563e-8, 1.2883955312718538e-8, 0.009382742132372964, 0.07473832216818269, 0.06370017003771254, 0.0216452663285548, 0.06420010822250993, 0.07771471244095075, 0.009756401877530785, 1.3397047902078698e-8, 1.2260080967745983e-8, 0.008928405559668265, 0.07111929985417906, 0.025692337736905355, 0.02246619201419433, 0.06663498322292331, 0.06905401485728348, 0.008669127106615162, 1.1904051573272271e-8, 5.442711543093895e-10, 0.0003963655388917035, 0.003157253489877232, 0.0006853517836421165, 0.0008319330116085762, 0.0024675228555026264, 0.0035315060148672544, 0.0004433496674151647, 6.08787625392111e-10, 6.765823060814273e-10, 0.0004927211524462871, 0.003924775050947067, 0.0017494842594982108, 0.000902730356168345, 0.0026775085915804577, 0.0007312923493556228, 0.0000918073531533432, 1.260656872708845e-10, 1.3229687565923475e-8, 0.00963452169097837, 0.07674387464963565, 0.0560830739694315, 0.018908582963526644, 0.05235520024924468, 0.056419583025482715, 0.0070829847846065365, 9.726032982368933e-9, 8.876877585501552e-9, 0.006464587256398587, 0.05149373160177096, 0.06704386507873239, 0.022604047804649058, 0.05800846413125191, 0.0837076544134305, 0.010508763283444283, 1.4430156411322603e-8, 1.4168412310870984e-8, 0.01031814810821252, 0.08218930741258335, 0.04771190963547291, 0.023172451363712095, 0.06872975655506669, 0.07274562649332413, 0.009132576633296745, 1.2540439412130684e-8, 1.2907085964478006e-8, 0.00939958703265042, 0.07487250038240507, 0.05894518972682268, 0.019873554200291247, 0.0575792150687897, 0.061249547048479, 0.0076893444889955045, 1.0558658586154493e-8, 1.2419410995951976e-8, 0.009044437673188467, 0.07204355476386484, 0.06038836343788698, 0.020360124709270726, 0.05685832586690605, 0.08039349710894277, 0.010092699844073141, 1.3858836994764206e-8, 1.3807238292352067e-8, 0.010055123082295453, 0.08009417905373915, 0.0640229316156203, 0.023219497925799647, 0.06886929719788831, 0.08009417905373757, 0.010055123082298237, 1.3807238292352067e-8, 9.005793507235632e-9, 0.0065584702931412485, 0.05224155782860496, 0.0686468225991277, 0.023144489922317567, 0.06514287980776602, 0.06435457124118447, 0.008079153096812381, 1.1093926060812017e-8, 2.337265388073363e-10, 0.00017021138226622546, 0.0013558203929121796, 0.003510681709258684, 0.0011836372662852755, 0.0017377083130782954, 0.0008654233005661752, 0.00010864631997343348, 1.4918819163850356e-10, 3.9188654755726866e-10, 0.00028539142923183954, 0.0022732881583066534, 0.00162486977867048, 0.0005478299037542753, 0.0011054677692421213, 0.0013436482988478673, 0.00016868328240395985, 2.3162822147696054e-10, 1.0936072386883716e-8, 0.007964196138184351, 0.06343888048809408, 0.06091280564020392, 0.020536942030259457, 0.05801669371954379, 0.07051678392621145, 0.008852764958988804, 1.2156214730962668e-8, 1.4019113538882855e-8, 0.010209421258506846, 0.08132324265166803, 0.062491458002786014, 0.021069189588314458, 0.061415702123210965, 0.08319040345837524, 0.010443826953751711, 1.4340988792552439e-8, 1.3468981899231919e-8, 0.009808787820165015, 0.07813199316791246, 0.06751734816175187, 0.02276368409994164, 0.06271305888411247, 0.06956967564120971, 0.008733863804242256, 1.1992945066027235e-8, 1.4077565566440847e-8, 0.010251988954842285, 0.08166231604383796, 0.06554669127234042, 0.02265214562121714, 0.06718652375442, 0.07546541511622204, 0.009474022287452954, 1.300929707514405e-8, 1.2139397424888686e-8, 0.008840517753625321, 0.0704192286948075, 0.059586936491526965, 0.022798752509934347, 0.06762136146807703, 0.07462494979050868, 0.009368509222754517, 1.2864411327867244e-8, 1.1337063964830356e-8, 0.00825621830713582, 0.06576498586703636, 0.060776452519026636, 0.02049097015101619, 0.052130493336921345, 0.07579958891359574, 0.009515974882549792, 1.3066904473571733e-8, 6.411849261822459e-9, 0.004669430058980998, 0.03719438978140812, 0.06474034533189044, 0.022029321633697384, 0.06533922066304637, 0.07659113094834281, 0.009615346056313668, 1.3203356455486258e-8, 1.7103824392352946e-10, 0.0001245586233641138, 0.0009921729053697637, 0.0017269705700265275, 0.0008157555084919189, 0.0024195401956870364, 0.0038052629879850443, 0.0004777174590806318, 6.55979915886595e-10, 3.665686376841627e-10, 0.00026695365807765, 0.002126421915885511, 0.0017494837702968578, 0.0008244813927633838, 0.002445421268530504, 0.003057543127010145, 0.000383847775640362, 5.270823303370511e-10, 1.281855781162799e-8, 0.009335116393679234, 0.07435895889124523, 0.04724447144760968, 0.02226496083063744, 0.06603812922417839, 0.08256836183130445, 0.01036573507246386, 1.4233756568520067e-8, 1.4047673862336963e-8, 0.010230220317373362, 0.08148891775393886, 0.05842665149149633, 0.02260404701829327, 0.06704386274641051, 0.07867848423475823, 0.009877394989944884, 1.3563190148294238e-8, 1.2775569611771551e-8, 0.00930381023164905, 0.07410958935826271, 0.06713704438074672, 0.02263546349637056, 0.05943994107311263, 0.07989800552213122, 0.010030495212594416, 1.3773420420313488e-8, 1.2040082853262542e-8, 0.008768191904104557, 0.06984311644891084, 0.041996877532711745, 0.020717494165169048, 0.06144832534346895, 0.08102071108784914, 0.01017144106885801, 1.3966960867549275e-8, 

The above exception was the direct cause of the following exception:

[31mRuntimeError[39m                              Traceback (most recent call last)
[36mCell[39m[36m [39m[32mIn[9][39m[32m, line 2[39m
[32m      1[39m registered_bspline, bspline_transform, diagnostics_bspline = (
[32m----> [39m[32m2[39m     cf.registration.register_volume(
[32m      3[39m         moving=moving,
[32m      4[39m         fixed=fixed,
[32m      5[39m         transform_type=[33m"bspline"[39m,

[36mFile [39m[32m~/work/confusius/confusius/src/confusius/registration/volume.py:964[39m, in [36mregister_volume[39m[34m(moving, fixed, fixed_mask, moving_mask, transform_type, metric, fixed_intensity_scaling, moving_intensity_scaling, number_of_histogram_bins, metric_sampling_percentage, metric_sampling_seed, learning_rate, number_of_iterations, convergence_minimum_value, convergence_window_size, initialization, optimizer_weights, mesh_size, use_multi_resolution, shrink_factors, smoothing_sigmas, resample, resample_interpolation, fill_value, sitk_threads, show_progress, plot_metric, plot_composite, max_composite_slices, progress_plotter, abort_event)[39m
[32m    960[39m         sitk_optimized_transform = registration.Execute(
[32m    961[39m             fixed_reg, moving_reg
[32m    962[39m         )
[32m    963[39m [38;5;28;01mexcept[39;00m [38;5;167;01mRuntimeError[39;00m [38;5;28;01mas[39;00m exc:
[32m--> [39m[32m964[39m     [38;5;28;01mraise[39;00m _translate_registration_runtime_error(
[32m    965[39m         exc,
[32m    966[39m         transform_type=transform_type,
[32m    967[39m         learning_rate=requested_learning_rate,
[32m    968[39m     ) [38;5;28;01mfrom[39;00m[38;5;250m [39m[34;01mexc[39;00m
[32m    969[39m executed = [38;5;28;01mTrue[39;00m
[32m    970[39m aborted = effective_abort_event.is_set()

[31mRuntimeError[39m: SimpleITK could not compute valid optimizer scales for this registration. Some transform parameters have near-zero world effect, so the gradient-descent optimizer cannot choose a stable step size. This is most common for `transform_type='bspline'`, especially when the control-point grid is too fine for the image extent or overlap. Retry with a fixed `learning_rate` such as `0.1` or `0.01` instead of `"auto"`. If that still fails, use a coarser `mesh_size` or run affine/rigid registration first and pass the result as `initialization`.
```

## Check the alignment after B-spline refinement

Comparing the rigid-only result against the B-spline-refined result shows the extra local correction the B-spline step adds on top of rigid, especially in deeper vessels where the brain might have contracted slightly between sessions.

```python
print(f"Rigid final metric: {diagnostics.final_metric_value:.4f}")
print(f"Rigid + B-spline final metric: {diagnostics_bspline.final_metric_value:.4f}")
```

```text
Rigid final metric: -0.8197
```

```text
[31m---------------------------------------------------------------------------[39m
[31mNameError[39m                                 Traceback (most recent call last)
[36mCell[39m[36m [39m[32mIn[10][39m[32m, line 2[39m
[32m      1[39m print(f"Rigid final metric: {diagnostics.final_metric_value:.4f}")
[32m----> [39m[32m2[39m print(f"Rigid + B-spline final metric: {diagnostics_bspline.final_metric_value:.4f}")

[31mNameError[39m: name 'diagnostics_bspline' is not defined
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
[31m---------------------------------------------------------------------------[39m
[31mNameError[39m                                 Traceback (most recent call last)
[36mCell[39m[36m [39m[32mIn[11][39m[32m, line 5[39m
[32m      1[39m fig, axes = plt.subplots([32m1[39m, [32m2[39m, figsize=([32m10[39m, [32m4[39m))
[32m      2[39m 
[32m      3[39m for ax, moving_view, title in [
[32m      4[39m     (axes[[32m0[39m], registered, [33m"Rigid"[39m),
[32m----> [39m[32m5[39m     (axes[[32m1[39m], registered_bspline, [33m"Rigid + B-spline"[39m),
[32m      6[39m ]:
[32m      7[39m     cf.plotting.plot_composite(fixed, moving_view, axes=ax, bg_color=bg_color)
[32m      8[39m     ax.set_title(title)

[31mNameError[39m: name 'registered_bspline' is not defined
```

## Inspect B-spline convergence

```python
fig, ax = plt.subplots(figsize=(7, 3))
ax.plot(diagnostics_bspline.metric_values, color="#d93a54")
ax.set_xlabel("Iteration")
ax.set_ylabel(f"Similarity metric ({diagnostics_bspline.metric})")
_ = ax.set_title(diagnostics_bspline.stop_condition)
```

```text
[31m---------------------------------------------------------------------------[39m
[31mNameError[39m                                 Traceback (most recent call last)
[36mCell[39m[36m [39m[32mIn[12][39m[32m, line 2[39m
[32m      1[39m fig, ax = plt.subplots(figsize=([32m7[39m, [32m3[39m))
[32m----> [39m[32m2[39m ax.plot(diagnostics_bspline.metric_values, color=[33m"#d93a54"[39m)
[32m      3[39m ax.set_xlabel([33m"Iteration"[39m)
[32m      4[39m ax.set_ylabel(f"Similarity metric ({diagnostics_bspline.metric})")
[32m      5[39m _ = ax.set_title(diagnostics_bspline.stop_condition)

[31mNameError[39m: name 'diagnostics_bspline' is not defined
```

## Visualize the deformation

To see the deformation directly, sample the B-spline transform onto `fixed`'s grid with `sample_displacement_field_like`, which returns one displacement vector per voxel of the reference grid. Sampling `bspline_transform` includes the rigid pre-affine it was initialized with, stored in `bspline_transform.vd.transforms["bspline_initialization"]`, giving the *combined* rigid + B-spline warp; removing that frame leaves only the *local* B-spline deformation.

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
[31m---------------------------------------------------------------------------[39m
[31mNameError[39m                                 Traceback (most recent call last)
[36mCell[39m[36m [39m[32mIn[13][39m[32m, line 3[39m
[32m      1[39m [38;5;66;03m# Combined rigid + B-spline field.[39;00m
[32m      2[39m composite_field = cf.registration.sample_displacement_field_like(
[32m----> [39m[32m3[39m     bspline_transform, fixed
[32m      4[39m )
[32m      5[39m 
[32m      6[39m [38;5;66;03m# Local-only field: drop the rigid pre-affine, stored as a space transform, before[39;00m

[31mNameError[39m: name 'bspline_transform' is not defined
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
[31m---------------------------------------------------------------------------[39m
[31mNameError[39m                                 Traceback (most recent call last)
[36mCell[39m[36m [39m[32mIn[14][39m[32m, line 4[39m
[32m      1[39m fig, axes = plt.subplots([32m1[39m, [32m2[39m, figsize=([32m8[39m, [32m3[39m))
[32m      2[39m 
[32m      3[39m for ax, background, field, title in [
[32m----> [39m[32m4[39m     (axes[[32m0[39m], fixed, composite_inverse_field, [33m"Approximate inverse combined warp"[39m),
[32m      5[39m     (axes[[32m1[39m], fixed, local_inverse_field, [33m"Approximate inverse local B-spline warp"[39m),
[32m      6[39m ]:
[32m      7[39m     cf.plotting.plot_volume(background, axes=ax, show_colorbar=[38;5;28;01mFalse[39;00m, bg_color=bg_color)

[31mNameError[39m: name 'composite_inverse_field' is not defined
```

---

**Total running time:** 21.8 s

[Launch in Binder](<https://mybinder.org/v2/gh/confusius-tools/confusius/feat/voxeldata-integration?urlpath=lab/tree/docs/examples/04_registration/01_register_volume_same_subject.py>) [Download .py](<https://confusius.tools/pr-preview/pr-569/examples/_built/registration/register_volume_same_subject.py>) [Download .ipynb](<https://confusius.tools/pr-preview/pr-569/examples/_built/registration/register_volume_same_subject.ipynb>)

[^/pr-preview/pr-569/examples/_built/registration/register_volume_same_subject/#collection]: See [The ConfUSIus Dataset Collection](<https://confusius.tools/pr-preview/pr-569/examples/_built/io/dataset_collection/index.md>) for available studies, formats, licenses, and reproducible subset downloads.
