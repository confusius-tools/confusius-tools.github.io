# `confusius.xarray`

## xarray

Xarray extensions for fUSI data analysis.

Geometry (affines, space transforms, world units) lives on VoxelData's [`.vd`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor>) accessor; `.fusi` adds fUSI analysis.

Modules:

- **`accessors`** –

  Xarray accessor for fUSI-specific operations.
- **`affine`** –

  Deprecated geometry API, forwarding to VoxelData.
- **`connectivity`** –

  Xarray accessor for connectivity analysis.
- **`create`** –

  ConfUSIus constructor defaults layered on the standalone VoxelData model.
- **`extract`** –

  Deprecated `.fusi.extract` accessor, forwarding to VoxelData's `.vd` accessor.
- **`iq`** –

  Xarray accessor for IQ processing.
- **`plotting`** –

  Xarray accessor for plotting.
- **`registration`** –

  Xarray accessor for registration.
- **`scale`** –

  Xarray accessor for scaling operations.

Classes:

- **`FUSIAccessor`** –

  Xarray accessor for fUSI-specific operations.
- **`FUSIConnectivityAccessor`** –

  Xarray accessor for seed-based functional connectivity analysis.
- **`FUSIIQAccessor`** –

  Accessor for IQ processing operations on fUSI data.
- **`FUSIPlotAccessor`** –

  Accessor for plotting fUSI data.
- **`FUSIRegistrationAccessor`** –

  Accessor for registration operations on fUSI data.
- **`FUSIScaleAccessor`** –

  Accessor for scaling operations on fUSI data.

Functions:

- **`create_voxeldata`** –

  Build a VoxelData array from a raw array.
- **`db_scale`** –

  Convert data to decibel scale relative to maximum value.
- **`log_scale`** –

  Apply natural logarithm to data.
- **`power_scale`** –

  Apply power scaling to data.

### FUSIAccessor

Xarray accessor for fUSI-specific operations.

Provides convenient methods for functional ultrasound imaging data analysis.

Parameters:

- #### **`xarray_obj`**

  (`DataArray`) –

  The `DataArray` to wrap.

Examples:

```pycon
>>> import xarray as xr
>>> import numpy as np
>>> from confusius import xarray as cxr  # Registers the accessor
>>> data = xr.DataArray([1, 10, 100, 1000])
>>> data.fusi.scale.db(factor=20)
<xarray.DataArray (dim_0: 4)>
array([-60., -40., -20.,   0.])
```

Methods:

- **`flip`** –

  Mirror in world space. Deprecated: use `.vd.flip()`.
- **`rotate`** –

  Rotate in world space. Deprecated: use `.vd.rotate()`.
- **`save`** –

  Save the DataArray to file, dispatching by extension.
- **`to_nifti`** –

  Convert the VoxelData array to a NIfTI image and fUSI-BIDS metadata.
- **`translate`** –

  Translate in world space. Deprecated: use `.vd.translate()`.
- **`zoom`** –

  Scale in world space. Deprecated: use `.vd.zoom()`.

Attributes:

- **`affine`** (`FUSIAffineAccessor`) –

  Deprecated geometry accessor; use `.vd` instead.
- **`connectivity`** (`FUSIConnectivityAccessor`) –

  Access connectivity analysis operations.
- **`direction`** (`ndarray`) –

  World direction matrix. Deprecated: use `.vd.direction`.
- **`extract`** (`FUSIExtractAccessor`) –

  Deprecated extraction accessor; use `.vd.extract_with_*()` instead.
- **`iq`** (`FUSIIQAccessor`) –

  Access IQ processing operations.
- **`origin`** (`dict[str, float]`) –

  Origin of every dimension. Deprecated: use `.vd.origin`.
- **`plot`** (`FUSIPlotAccessor`) –

  Access plotting operations.
- **`register`** (`FUSIRegistrationAccessor`) –

  Access registration operations.
- **`scale`** (`FUSIScaleAccessor`) –

  Access scaling operations.
- **`spacing`** (`dict[str, float | None]`) –

  Spacing of every dimension. Deprecated: use `.vd.spacing` and `.vd.dt`.

#### affine

```python
affine: FUSIAffineAccessor
```

Deprecated geometry accessor; use `.vd` instead.

Returns:

- `FUSIAffineAccessor` –

  Accessor forwarding to `.vd` with a `FutureWarning`.

#### connectivity

```python
connectivity: FUSIConnectivityAccessor
```

Access connectivity analysis operations.

Returns:

- `FUSIConnectivityAccessor` –

  Accessor for seed-based functional connectivity maps.

Examples:

```pycon
>>> import confusius as cf
>>> import numpy as np
>>> data = cf.load("recording.zarr", variable="power_doppler")
>>> seed_masks = cf.load("seed_masks.zarr", variable="masks")
>>> mapper = data.fusi.connectivity.seed_map(seed_masks=seed_masks)
```

#### direction

```python
direction: ndarray
```

World direction matrix. Deprecated: use `.vd.direction`.

Returns:

- `(3, 3) numpy.ndarray` –

  Unit world directions of the voxel axes, as columns.

#### extract

```python
extract: FUSIExtractAccessor
```

Deprecated extraction accessor; use `.vd.extract_with_*()` instead.

Returns:

- `FUSIExtractAccessor` –

  Accessor forwarding to `.vd` with a `FutureWarning`.

#### iq

```python
iq: FUSIIQAccessor
```

Access IQ processing operations.

Returns:

- `FUSIIQAccessor` –

  Accessor for IQ processing methods.

Examples:

```pycon
>>> import confusius as cf
>>> iq = cf.load("output.zarr", variable="iq")
>>> pwd = iq.fusi.iq.process_to_power_doppler()
>>> velocity = iq.fusi.iq.process_to_axial_velocity()
```

#### origin

```python
origin: dict[str, float]
```

Origin of every dimension. Deprecated: use `.vd.origin`.

Returns:

- `dict[str, float]` –

  First coordinate value of each nonspatial dimension, followed by `.vd.origin`.

#### plot

```python
plot: FUSIPlotAccessor
```

Access plotting operations.

Returns:

- `FUSIPlotAccessor` –

  Accessor for plotting methods.

Examples:

```pycon
>>> import confusius as cf
>>> data = cf.load("output.zarr", variable="iq")
>>> viewer, layers = data.fusi.plot.napari()
```

#### register

```python
register: FUSIRegistrationAccessor
```

Access registration operations.

Returns:

- `FUSIRegistrationAccessor` –

  Accessor for registration methods.

Examples:

```pycon
>>> import confusius as cf
>>> data = cf.load("output.zarr", variable="power_doppler")
>>> registered = data.fusi.register.volumewise(reference_time=0)
```

#### scale

```python
scale: FUSIScaleAccessor
```

Access scaling operations.

Returns:

- `FUSIScaleAccessor` –

  Accessor for scaling transformations.

Examples:

```pycon
>>> data = xr.DataArray([1, 10, 100, 1000])
>>> data.fusi.scale.db(factor=10)
<xarray.DataArray (dim_0: 4)>
array([-30., -20., -10.,   0.])
```

#### spacing

```python
spacing: dict[str, float | None]
```

Spacing of every dimension. Deprecated: use `.vd.spacing` and `.vd.dt`.

Returns:

- `dict[str, float | None]` –

  `.vd.spacing` for `k`/`j`/`i`, and the regular coordinate step of other dimensions such as `time`, or `None` when it is not uniform.

#### flip

```python
flip(
    axis: str,
    *,
    center: TransformCenter = "geometry",
    inplace: bool = False,
) -> DataArray
```

Mirror in world space. Deprecated: use `.vd.flip()`.

Parameters:

- ##### **`axis`**

  (`str`) –

  World axis to mirror.
- ##### **`center`**

  (`TransformCenter`, default: `"geometry"` ) –

  Mirror center.
- ##### **`inplace`**

  (`bool`, default: `False` ) –

  Whether to modify the array in place.

Returns:

- `DataArray` –

  Mirrored array.

#### rotate

```python
rotate(
    angle: ArrayLike,
    axis: str | ArrayLike,
    *,
    center: TransformCenter = "geometry",
    degrees: bool = True,
    inplace: bool = False,
) -> DataArray
```

Rotate in world space. Deprecated: use `.vd.rotate()`.

Parameters:

- ##### **`angle`**

  (`ArrayLike`) –

  Rotation angle.
- ##### **`axis`**

  (`str or ArrayLike`) –

  World axis name or rotation axis vector.
- ##### **`center`**

  (`TransformCenter`, default: `"geometry"` ) –

  Rotation center.
- ##### **`degrees`**

  (`bool`, default: `True` ) –

  Whether `angle` is in degrees rather than radians.
- ##### **`inplace`**

  (`bool`, default: `False` ) –

  Whether to modify the array in place.

Returns:

- `DataArray` –

  Rotated array.

#### save

```python
save(path: str | Path, **kwargs: Any) -> None
```

Save the DataArray to file, dispatching by extension.

Supported formats:

- **NIfTI** (`.nii`, `.nii.gz`): saved via [`save_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save_nifti> "<span class=\"doc doc-object-name doc-function-name\">save_nifti</span>").
- **Zarr** (`.zarr`): saved via [`voxeldata.io.save`](<https://confusius.tools/voxeldata/latest/api/io/#voxeldata.io.save>).

This is a convenience wrapper around [`save`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save> "<span class=\"doc doc-object-name doc-function-name\">save</span>").

Parameters:

- ##### **`path`**

  (`str or Path`) –

  Output path. The extension determines the format.
- ##### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Additional keyword arguments forwarded to the underlying saver.

Raises:

- `ValueError` –

  If the array is not valid VoxelData, the file extension is not supported, or, for Zarr, an attribute is named like persisted geometry metadata.

Examples:

```pycon
>>> import numpy as np
>>> import confusius as cf
>>> data = cf.xarray.create_voxeldata(
...     np.zeros((10, 1, 32, 64)),
...     dims=("time", "k", "j", "i"),
...     dt=0.5,
...     spacing=(0.4, 0.1, 0.1),
... )
>>> data.fusi.save("recording.nii.gz")
```

#### to\_nifti

```python
to_nifti(
    nifti_version: NiftiVersion = 1,
    *,
    qform: str | None = None,
    sform: str | None = None,
    qform_code: int | None = None,
    sform_code: int | None = None,
    copy: bool = False,
) -> tuple[Nifti1Image | Nifti2Image, dict[str, Any]]
```

Convert the VoxelData array to a NIfTI image and fUSI-BIDS metadata.

Builds the same image and metadata as [`save_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save_nifti> "<span class=\"doc doc-object-name doc-function-name\">save_nifti</span>") without writing files. Pass the metadata as `sidecar` to [`convert_from_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.convert_from_nifti> "<span class=\"doc doc-object-name doc-function-name\">convert_from_nifti</span>") to preserve timing and named extra dimensions. This is a convenience wrapper around [`convert_to_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.convert_to_nifti> "<span class=\"doc doc-object-name doc-function-name\">convert_to_nifti</span>").

Parameters:

- ##### **`nifti_version`**

  (`(1, 2)`, default: `1` ) –

  NIfTI format version to use. Version 2 is a simple extension to support larger files and arrays with dimension sizes greater than 32,767.
- ##### **`qform`**

  (`str`, default: `None` ) –

  Key in `data.vd.transforms` to write into the NIfTI qform. If not provided, `"qform"` is used if present; otherwise qform falls back to the coordinate-defining voxel geometry (`voxel_to_world`) directly.

  If the coordinate-defining affine contains shear, qform writing is disabled because the NIfTI qform cannot represent shear. In that case, the geometry is written to sform instead.
- ##### **`sform`**

  (`str`, default: `None` ) –

  Key in `data.vd.transforms` to write into the NIfTI sform. If not provided, `"sform"` is used if present; otherwise sform also falls back to `voxel_to_world` directly (like qform), unless disabled via `sform_code=0` or `attrs["sform_code"] = 0`.
- ##### **`qform_code`**

  (`int`, default: `None` ) –

  NIfTI qform code to write. Takes precedence over `attrs["qform_code"]`. If not provided, the value from `attrs["qform_code"]` is used if present; otherwise defaults to `2` (`NIFTI_XFORM_ALIGNED_ANAT`).
- ##### **`sform_code`**

  (`int`, default: `None` ) –

  NIfTI sform code to write. Takes precedence over `attrs["sform_code"]`. If not provided, the value from `attrs["sform_code"]` is used if present; otherwise defaults to `2` (`NIFTI_XFORM_ALIGNED_ANAT`).
- ##### **`copy`**

  (`bool`, default: `False` ) –

  Whether to copy the data into the returned image. If not copied, the image's data shares memory with a NumPy-backed array, so editing it in place (e.g. through `img.dataobj` or `img.get_fdata()`) also modifies the array.

Returns:

- **`img`** ( `Nifti1Image or Nifti2Image` ) –

  In-memory NIfTI image with spacings, qform/sform, and units in the header.
- **`metadata`** ( `dict[str, Any]` ) –

  JSON-serializable sidecar metadata using fUSI-BIDS field names and units.

Examples:

```pycon
>>> import numpy as np
>>> import confusius as cf
>>> data = cf.xarray.create_voxeldata(
...     np.random.rand(10, 1, 32, 64),
...     dims=("time", "k", "j", "i"),
...     dt=0.5,
...     spacing=(0.4, 0.1, 0.1),
... )
>>> img, metadata = data.fusi.to_nifti()
```

#### translate

```python
translate(
    translation: ArrayLike, *, inplace: bool = False
) -> DataArray
```

Translate in world space. Deprecated: use `.vd.translate()`.

Parameters:

- ##### **`translation`**

  (`ArrayLike`) –

  World translation.
- ##### **`inplace`**

  (`bool`, default: `False` ) –

  Whether to modify the array in place.

Returns:

- `DataArray` –

  Translated array.

#### zoom

```python
zoom(
    zoom: ArrayLike,
    *,
    center: TransformCenter = "geometry",
    inplace: bool = False,
) -> DataArray
```

Scale in world space. Deprecated: use `.vd.zoom()`.

Parameters:

- ##### **`zoom`**

  (`ArrayLike`) –

  Scale factor, scalar or per world axis.
- ##### **`center`**

  (`TransformCenter`, default: `"geometry"` ) –

  Scaling center.
- ##### **`inplace`**

  (`bool`, default: `False` ) –

  Whether to modify the array in place.

Returns:

- `DataArray` –

  Scaled array.

### FUSIConnectivityAccessor

Xarray accessor for seed-based functional connectivity analysis.

Parameters:

- #### **`xarray_obj`**

  (`DataArray`) –

  The DataArray to wrap.

Examples:

```pycon
>>> import numpy as np
>>> import confusius as cf
>>>
>>> data = cf.load("recording.zarr", variable="power_doppler")
>>> seed_masks = cf.load("seed_masks.zarr", variable="masks")
>>> mapper = data.fusi.connectivity.seed_map(seed_masks=seed_masks)
```

Methods:

- **`seed_map`** –

  Fit a seed-based correlation map.

#### seed\_map

```python
seed_map(
    *,
    seed_masks: DataArray | None = None,
    seed_signals: DataArray | None = None,
    labels_reduction: Literal[
        "mean", "sum", "median", "min", "max", "var", "std"
    ] = "mean",
    clean_kwargs: dict | None = None,
) -> SeedBasedMaps
```

Fit a seed-based correlation map.

Convenience wrapper around [`SeedBasedMaps`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps> "<span class=\"doc doc-object-name doc-class-name\">SeedBasedMaps</span>") that constructs the estimator, calls [`SeedBasedMaps.fit`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps.fit> "<span class=\"doc doc-object-name doc-function-name\">fit</span>") on the wrapped DataArray, and returns the fitted estimator.

Parameters:

- ##### **`seed_masks`**

  (`DataArray`, default: `None` ) –

  Integer label map defining the seed region(s). See [`SeedBasedMaps`](<https://confusius.tools/0.11.2/api/connectivity/index.md#confusius.connectivity.SeedBasedMaps> "<span class=\"doc doc-object-name doc-class-name\">SeedBasedMaps</span>") for accepted formats. Mutually exclusive with `seed_signals`.
- ##### **`seed_signals`**

  (`DataArray`, default: `None` ) –

  Pre-computed `(time, ...)` seed signals used directly for correlation. When provided, seed extraction from the data is skipped. Mutually exclusive with `seed_masks`.
- ##### **`labels_reduction`**

  (`('mean', 'sum', 'median', 'min', 'max', 'var', 'std')`, default: `"mean"` ) –

  Aggregation function applied across voxels within each seed region. Ignored when `seed_signals` is provided.
- ##### **`clean_kwargs`**

  (`dict`, default: `None` ) –

  Keyword arguments forwarded to [`clean`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.clean> "<span class=\"doc doc-object-name doc-function-name\">clean</span>"). If not provided, no cleaning is applied.

Returns:

- `SeedBasedMaps` –

  Fitted estimator. Access `maps_` and `seed_signals_` on the returned object.

Examples:

```pycon
>>> import numpy as np
>>> import confusius as cf
>>>
>>> data = cf.load("recording.zarr", variable="power_doppler")
>>> seed_masks = cf.load("seed_masks.zarr", variable="masks")
>>> mapper = data.fusi.connectivity.seed_map(seed_masks=seed_masks)
```

### FUSIIQAccessor

Accessor for IQ processing operations on fUSI data.

This accessor provides methods to process beamformed IQ data into derived quantities such as power Doppler and axial velocity.

Parameters:

- #### **`xarray_obj`**

  (`DataArray`) –

  The DataArray to wrap. Must contain complex beamformed IQ data with dimensions `(time, k, j, i)`.

Examples:

```pycon
>>> import confusius as cf
>>> iq = cf.load("iq_data.zarr")
>>> pwd = iq.fusi.iq.process_to_power_doppler(low_cutoff=40)
```

Methods:

- **`process_to_axial_velocity`** –

  Process beamformed IQ into axial velocity volumes.
- **`process_to_bmode`** –

  Process beamformed IQ into B-mode volumes.
- **`process_to_power_doppler`** –

  Process beamformed IQ into power Doppler volumes.

#### process\_to\_axial\_velocity

```python
process_to_axial_velocity(
    *,
    clutter_window_width: int | None = None,
    clutter_window_stride: int | None = None,
    filter_method: Literal[
        "svd_indices",
        "svd_energy",
        "svd_cumulative_energy",
        "butterworth",
    ] = "svd_indices",
    clutter_mask: DataArray | None = None,
    low_cutoff: float | None = None,
    high_cutoff: float | None = None,
    butterworth_order: int = 4,
    butterworth_padtype: str | None = "odd",
    butterworth_padlen: int | None = None,
    velocity_window_width: int | None = None,
    velocity_window_stride: int | None = None,
    lag: int = 1,
    spatial_kernel: int
    | tuple[int, int, int]
    | list[int] = 1,
) -> DataArray
```

Process beamformed IQ into axial velocity volumes.

This method computes axial velocity volumes from beamformed IQ data using nested sliding windows. A first sliding window is used for clutter filtering. Inside each clutter-filtered window, axial velocity volumes are computed using a second sliding window.

Parameters:

- ##### **`clutter_window_width`**

  (`int`, default: `None` ) –

  Width of the sliding temporal window for clutter filtering, in volumes. If not provided, uses the chunk size of the IQ data along the temporal dimension.
- ##### **`clutter_window_stride`**

  (`int`, default: `None` ) –

  Stride of the sliding temporal window for clutter filtering, in volumes. If not provided, equals `clutter_window_width`.
- ##### **`filter_method`**

  (`('svd_indices', 'svd_energy', 'svd_cumulative_energy', 'butterworth')`, default: `"svd_indices"` ) –

  Clutter filtering method to apply before velocity computation.

  - `"svd_indices"`: Static SVD filter using singular vector indices.
  - `"svd_energy"`: Adaptive SVD filter using singular vector energies.
  - `"svd_cumulative_energy"`: Adaptive SVD filter using cumulative energies.
  - `"butterworth"`: Butterworth frequency-domain filter.
- ##### **`clutter_mask`**

  (`(k, j, i) xarray.DataArray`, default: `None` ) –

  Boolean mask to define clutter regions. Only used by SVD-based clutter filters to compute clutter vectors from masked voxels. If not provided, all voxels are used. The mask must be on the same voxel grid as the IQ data.
- ##### **`low_cutoff`**

  (`int or float`, default: `None` ) –

  Low cutoff for clutter filtering. Interpretation depends on `filter_method`. If not provided, uses method-specific defaults.
- ##### **`high_cutoff`**

  (`int or float`, default: `None` ) –

  High cutoff for clutter filtering. Interpretation depends on `filter_method`. If not provided, uses method-specific defaults.
- ##### **`butterworth_order`**

  (`int`, default: `4` ) –

  Order of Butterworth filter. Effective order is doubled due to forward-backward filtering.
- ##### **`butterworth_padtype`**

  (`('odd', 'even', 'constant', None)`, default: `"odd"` ) –

  Butterworth padding extension type. Pass `None` to disable padding.
- ##### **`butterworth_padlen`**

  (`int`, default: `None` ) –

  Butterworth padding length in samples. If not provided, uses SciPy's default. Ignored when padding is disabled.
- ##### **`velocity_window_width`**

  (`int`, default: `None` ) –

  Width of the sliding temporal window for velocity estimation, in volumes. If not provided, equals `clutter_window_width`.
- ##### **`velocity_window_stride`**

  (`int`, default: `None` ) –

  Stride of the sliding temporal window for velocity estimation, in volumes. If not provided, equals `velocity_window_width`.
- ##### **`lag`**

  (`int`, default: `1` ) –

  Temporal lag in volumes for autocorrelation computation. Must be positive.
- ##### **`spatial_kernel`**

  (`int or tuple[int, int, int] or list[int]`, default: `1` ) –

  Size of the median filter kernel applied spatially to denoise. A scalar uses the same kernel size on all spatial axes; a length-3 sequence specifies `(k, j, i)` sizes directly. Values must be positive. Sizes are clipped to the volume, and even sizes are rounded up to the next odd size, or down when that would exceed the volume. If all sizes are `1`, no spatial filtering is applied.

Returns:

- `(clutter_windows * velocity_windows, k, j, i) xarray.DataArray` –

  Axial velocity volumes with updated time coordinates, where `clutter_windows` is the number of clutter filter sliding windows and `velocity_windows` is the number of velocity sliding windows per clutter window. Velocity values are in meters per second.

Examples:

```pycon
>>> import confusius as cf
>>> iq = cf.load("iq_data.zarr")
>>> velocity = iq.fusi.iq.process_to_axial_velocity(
...     clutter_window_width=50,
...     velocity_window_width=25,
... )
```

#### process\_to\_bmode

```python
process_to_bmode(
    *,
    bmode_window_width: int | None = None,
    bmode_window_stride: int | None = None,
) -> DataArray
```

Process beamformed IQ into B-mode volumes.

This method computes B-mode volumes from beamformed IQ data using a single sliding temporal window. Unlike power Doppler, no clutter filtering is applied; the mean magnitude (not squared magnitude) of the IQ data within each window is computed.

Parameters:

- ##### **`bmode_window_width`**

  (`int`, default: `None` ) –

  Width of the sliding temporal window for B-mode integration, in volumes. If not provided, uses the chunk size of the IQ data along the temporal dimension.
- ##### **`bmode_window_stride`**

  (`int`, default: `None` ) –

  Stride of the sliding temporal window, in volumes. If not provided, equals `bmode_window_width`.

Returns:

- `(windows, k, j, i) xarray.DataArray` –

  B-mode volumes with updated time coordinates, where `windows` is the number of sliding windows.

Examples:

```pycon
>>> import confusius as cf
>>> iq = cf.load("iq_data.zarr")
>>> bmode = iq.fusi.iq.process_to_bmode(bmode_window_width=50)
```

#### process\_to\_power\_doppler

```python
process_to_power_doppler(
    *,
    clutter_window_width: int | None = None,
    clutter_window_stride: int | None = None,
    filter_method: Literal[
        "svd_indices",
        "svd_energy",
        "svd_cumulative_energy",
        "butterworth",
    ] = "svd_indices",
    clutter_mask: DataArray | None = None,
    low_cutoff: float | None = None,
    high_cutoff: float | None = None,
    butterworth_order: int = 4,
    butterworth_padtype: str | None = "odd",
    butterworth_padlen: int | None = None,
    doppler_window_width: int | None = None,
    doppler_window_stride: int | None = None,
) -> DataArray
```

Process beamformed IQ into power Doppler volumes.

This method computes power Doppler volumes from beamformed IQ data using nested sliding windows. A first sliding window is used for clutter filtering. Inside each clutter-filtered window, power Doppler volumes are computed using a second sliding window.

Parameters:

- ##### **`clutter_window_width`**

  (`int`, default: `None` ) –

  Width of the sliding temporal window for clutter filtering, in volumes. If not provided, uses the chunk size of the IQ data along the temporal dimension.
- ##### **`clutter_window_stride`**

  (`int`, default: `None` ) –

  Stride of the sliding temporal window for clutter filtering, in volumes. If not provided, equals `clutter_window_width`.
- ##### **`filter_method`**

  (`('svd_indices', 'svd_energy', 'svd_cumulative_energy', 'butterworth')`, default: `"svd_indices"` ) –

  Clutter filtering method to apply before power Doppler computation.

  - `"svd_indices"`: Static SVD filter using singular vector indices.
  - `"svd_energy"`: Adaptive SVD filter using singular vector energies.
  - `"svd_cumulative_energy"`: Adaptive SVD filter using cumulative energies.
  - `"butterworth"`: Butterworth frequency-domain filter.
- ##### **`clutter_mask`**

  (`(k, j, i) xarray.DataArray`, default: `None` ) –

  Boolean mask to define clutter regions. Only used by SVD-based clutter filters to compute clutter vectors from masked voxels. If not provided, all voxels are used. The mask must be on the same voxel grid as the IQ data.
- ##### **`low_cutoff`**

  (`int or float`, default: `None` ) –

  Low cutoff for clutter filtering. Interpretation depends on `filter_method`. If not provided, uses method-specific defaults.
- ##### **`high_cutoff`**

  (`int or float`, default: `None` ) –

  High cutoff for clutter filtering. Interpretation depends on `filter_method`. If not provided, uses method-specific defaults.
- ##### **`butterworth_order`**

  (`int`, default: `4` ) –

  Order of Butterworth filter. Effective order is doubled due to forward-backward filtering.
- ##### **`butterworth_padtype`**

  (`('odd', 'even', 'constant', None)`, default: `"odd"` ) –

  Butterworth padding extension type. Pass `None` to disable padding.
- ##### **`butterworth_padlen`**

  (`int`, default: `None` ) –

  Butterworth padding length in samples. If not provided, uses SciPy's default. Ignored when padding is disabled.
- ##### **`doppler_window_width`**

  (`int`, default: `None` ) –

  Width of the sliding temporal window for power Doppler integration, in volumes. If not provided, equals `clutter_window_width`.
- ##### **`doppler_window_stride`**

  (`int`, default: `None` ) –

  Stride of the sliding temporal window for power Doppler integration, in volumes. If not provided, equals `doppler_window_width`.

Returns:

- `(clutter_windows * doppler_windows, k, j, i) xarray.DataArray` –

  Power Doppler volumes with updated time coordinates, where `clutter_windows` is the number of clutter filter sliding windows and `doppler_windows` is the number of power Doppler sliding windows per clutter window.

Examples:

```pycon
>>> import confusius as cf
>>> iq = cf.load("iq_data.zarr")
>>> pwd = iq.fusi.iq.process_to_power_doppler(
...     clutter_window_width=50,
...     doppler_window_width=25,
...     low_cutoff=40,
... )
```

### FUSIPlotAccessor

Accessor for plotting fUSI data.

This accessor provides convenient plotting methods for functional ultrasound imaging data, with specialized support for napari visualization.

Parameters:

- #### **`xarray_obj`**

  (`DataArray`) –

  The VoxelData array to wrap.

Examples:

```pycon
>>> import confusius as cf
>>> data = cf.load("output.zarr", variable="iq")
>>> viewer, layers = data.fusi.plot.napari()
```

Methods:

- **`carpet`** –

  Plot voxel intensities across time as a raster image.
- **`composite`** –

  Plot a red/cyan composite of this volume against `other`.
- **`contours`** –

  Plot mask contours as a grid of 2D slice panels.
- **`draw_napari_labels`** –

  Open napari to interactively paint integer labels over fUSI data.
- **`extract_labels_from_layer`** –

  Convert a napari Labels layer to an integer label map DataArray.
- **`napari`** –

  Display data in napari viewer.
- **`stat_map`** –

  Plot this statistical map, optionally over `bg_volume`.
- **`volume`** –

  Plot 2D slices of a volume as a matplotlib subplot grid.

#### carpet

```python
carpet(
    mask: DataArray | None = None,
    detrend_order: int | None = None,
    standardize: bool = True,
    cmap: str | Colormap = "gray",
    vmin: float | None = None,
    vmax: float | None = None,
    decimation_threshold: int | None = 800,
    figsize: tuple[float, float] = (10, 5),
    title: str | None = None,
    fontsize: float | None = None,
    bg_color: str = "white",
    fg_color: str | None = None,
    ax: Axes | None = None,
) -> tuple[Figure | SubFigure, Axes]
```

Plot voxel intensities across time as a raster image.

A carpet plot (also known as "grayplot" or "Power plot") displays voxel intensities as a 2D raster image with time on the x-axis and voxels on the y-axis. Each row represents one voxel's time series, typically standardized to z-scores.

Parameters:

- ##### **`mask`**

  (`DataArray`, default: `None` ) –

  Boolean VoxelData mask on the same voxel grid as `data`. `True` values indicate voxels to include. If not provided, all non-zero voxels from the data are included.
- ##### **`detrend_order`**

  (`int`, default: `None` ) –

  Polynomial order for detrending:

  - `0`: Remove mean (constant detrending).
  - `1`: Remove linear trend using least squares regression (default).
  - `2+`: Remove polynomial trend of specified order.

  If not provided, no detrending is applied.
- ##### **`standardize`**

  (`bool`, default: `True` ) –

  Whether to standardize each voxel's time series to z-scores.
- ##### **`cmap`**

  (`str`, default: `"gray"` ) –

  Matplotlib colormap name.
- ##### **`vmin`**

  (`float`, default: `None` ) –

  Minimum value for colormap. If not provided, uses `mean - 2*std`.
- ##### **`vmax`**

  (`float`, default: `None` ) –

  Maximum value for colormap. If not provided, uses `mean + 2*std`.
- ##### **`decimation_threshold`**

  (`int or None`, default: `800` ) –

  If the number of timepoints exceeds this value, data is downsampled along the time axis to improve plotting performance. Set to `None` to disable downsampling.
- ##### **`figsize`**

  (`tuple[float, float]`, default: `(10, 5)` ) –

  Figure size in inches `(width, height)`.
- ##### **`title`**

  (`str`, default: `None` ) –

  Plot title.
- ##### **`fontsize`**

  (`float`, default: `None` ) –

  Base font size for text elements. Title uses `fontsize` directly; axis labels and colorbar label use `0.9 * fontsize`; tick labels use `0.85 * fontsize`. If not provided, uses the active Matplotlib defaults.
- ##### **`bg_color`**

  (`str`, default: `"white"` ) –

  Background color for the figure and axes. Any matplotlib-compatible color string (e.g. `"black"`, `"white"`, `"#1a1a2e"`).
- ##### **`fg_color`**

  (`str`, default: `None` ) –

  Color for text, labels, ticks, and spines. If not provided, derived automatically from `bg_color` using the WCAG relative luminance formula (white on dark backgrounds, black on light ones).
- ##### **`ax`**

  (`Axes`, default: `None` ) –

  Axes to plot on. If not provided, creates new figure and axes.

Returns:

- **`figure`** ( `Figure or SubFigure` ) –

  Figure object containing the carpet plot.
- **`axes`** ( `Axes` ) –

  Axes object with the carpet plot.

> [!NOTE]
>
> **Notes**
>
> Complex-valued data is converted to magnitude before processing.
>
> This function was inspired by Nilearn's `nilearn.plotting.plot_carpet`.

**References**

1. Power, Jonathan D. “A Simple but Useful Way to Assess fMRI Scan Qualities.” NeuroImage, vol. 154, July 2017, pp. 150–58. DOI.org (Crossref), [https://doi.org/10.1016/j.neuroimage.2016.08.009](<https://doi.org/10.1016/j.neuroimage.2016.08.009>).

Examples:

```pycon
>>> import confusius as cf
>>> data = cf.load("output.zarr", variable="iq")
>>> fig, ax = data.fusi.plot.carpet()
```

```pycon
>>> # With linear detrending.
>>> fig, ax = data.fusi.plot.carpet(detrend_order=1)
```

```pycon
>>> # With mask.
>>> mask = np.abs(data.isel(time=0)) > threshold
>>> fig, ax = data.fusi.plot.carpet(mask=mask)
```

#### composite

```python
composite(
    other: DataArray,
    resample: bool = True,
    resample_kwargs: dict[str, Any] | None = None,
    rtol: float = 1e-05,
    atol: float = 1e-08,
    normalize_strategy: Literal[
        "per_volume", "per_slice", "shared"
    ] = "per_volume",
    slice_coords: list[Hashable] | None = None,
    slice_mode: str = "z",
    transpose: bool = False,
    alpha: float | NDArray[floating] | None = None,
    show_titles: bool = True,
    show_axis_labels: bool = True,
    show_axis_ticks: bool = True,
    show_axes: bool = True,
    fontsize: float | None = None,
    yincrease: bool = False,
    xincrease: bool = True,
    bg_color: str = "black",
    fg_color: str | None = None,
    figure: Figure | None = None,
    axes: NDArray[Any] | None = None,
    nrows: int | None = None,
    ncols: int | None = None,
    dpi: int | None = None,
    resample_interpolation: Literal[
        "linear", "nearest", "bspline"
    ] = "linear",
    resample_fill_value: float | None = None,
) -> VolumePlotter
```

Plot a red/cyan composite of this volume against `other`.

Self drives the red channel; `other` drives the cyan channel. See [`confusius.plotting.plot_composite`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_composite> "<span class=\"doc doc-object-name doc-function-name\">plot_composite</span>") for full details.

Parameters:

- ##### **`other`**

  (`DataArray`) –

  Second volume, plotted in cyan. When `resample=True`, resampled onto this DataArray's grid before blending.
- ##### **`resample`**

  (`bool`, default: `True` ) –

  Whether to resample `other` onto this DataArray's grid using an identity transform before blending. When `False`, the two arrays must already share dims and shape, and their coordinates must match within `rtol`/`atol`; once validated, `other`'s coordinates are replaced with this DataArray's so the two volumes share an exact coordinate frame downstream.
- ##### **`resample_kwargs`**

  (`dict`, default: `None` ) –

  Extra keyword arguments forwarded to [`resample_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span>") when `resample=True`. Ignored when `resample=False`.
- ##### **`rtol`**

  (`float`, default: `1e-5` ) –

  Relative tolerance used to validate that this DataArray and `other` share coordinates when `resample=False`. Widen to accept acquisitions on slightly offset grids known to be equivalent. Ignored when `resample=True`.
- ##### **`atol`**

  (`float`, default: `1e-8` ) –

  Absolute tolerance used to validate that this DataArray and `other` share coordinates when `resample=False`. Ignored when `resample=True`.
- ##### **`normalize_strategy`**

  (`('per_volume', 'per_slice', 'shared')`, default: `"per_volume"` ) –

  Intensity normalisation strategy.

  - `"per_volume"`: rescale each input to `[0, 1]` independently over its full volume.
  - `"per_slice"`: rescale each 2D slice independently.
  - `"shared"`: rescale both volumes together using a shared `[min, max]` range, preserving the absolute-intensity relationship between the two inputs.
- ##### **`slice_coords`**

  (`list[Hashable]`, default: `None` ) –

  Coordinate values along `slice_mode` at which to extract slices. Slices are selected by nearest-neighbour lookup. If not provided, all coordinate values from this DataArray are used.
- ##### **`slice_mode`**

  (`str`, default: `"z"` ) –

  World dimension (`"z"`, `"y"`, `"x"`) or extra non-voxel dimension to slice. Native voxel dimensions (`"k"`, `"j"`, `"i"`) are not valid slice modes. After slicing, each panel must be 2D.
- ##### **`transpose`**

  (`bool`, default: `False` ) –

  Whether to swap the row/column display dims of each slice panel.
- ##### **`alpha`**

  (`float or ndarray`, default: `None` ) –

  Opacity of the composite image, either a single value or a per-voxel array matching the shape of the displayed slices. If not provided, the image is fully opaque.
- ##### **`show_titles`**

  (`bool`, default: `True` ) –

  Whether to display subplot titles showing the slice coordinate.
- ##### **`show_axis_labels`**

  (`bool`, default: `True` ) –

  Whether to display axis labels (with units when available).
- ##### **`show_axis_ticks`**

  (`bool`, default: `True` ) –

  Whether to display axis tick labels.
- ##### **`show_axes`**

  (`bool`, default: `True` ) –

  Whether to show axis decorations. When `False`, overrides `show_axis_labels` and `show_axis_ticks`.
- ##### **`fontsize`**

  (`float`, default: `None` ) –

  Base font size for all text elements. Subplot titles use `fontsize` directly; axis labels use `0.9 * fontsize`; tick labels use `0.85 * fontsize`. If not provided, uses the active Matplotlib defaults.
- ##### **`yincrease`**

  (`bool`, default: `False` ) –

  Whether the y-axis increases upward (`True`) or downward (`False`).
- ##### **`xincrease`**

  (`bool`, default: `True` ) –

  Whether the x-axis increases to the right (`True`) or left (`False`).
- ##### **`bg_color`**

  (`str`, default: `"black"` ) –

  Background color for the figure and axes. Any matplotlib-compatible color string (e.g. `"black"`, `"white"`, `"#1a1a2e"`).
- ##### **`fg_color`**

  (`str`, default: `None` ) –

  Color for text, labels, ticks, and spines. If not provided, derived automatically from `bg_color` using the WCAG relative luminance formula (white on dark backgrounds, black on light ones).
- ##### **`figure`**

  (`Figure`, default: `None` ) –

  Existing figure to draw into. If not provided, a new figure is created.
- ##### **`axes`**

  (`ndarray`, default: `None` ) –

  Existing 2D array of `matplotlib.axes.Axes` to draw into. If not provided, new axes are created inside `figure`.
- ##### **`nrows`**

  (`int`, default: `None` ) –

  Number of rows in the subplot grid. If not provided, computed automatically.
- ##### **`ncols`**

  (`int`, default: `None` ) –

  Number of columns in the subplot grid. If not provided, computed automatically.
- ##### **`dpi`**

  (`int`, default: `None` ) –

  Figure resolution in dots per inch. Ignored when `figure` is provided.
- ##### **`resample_interpolation`**

  (`('linear', 'nearest', 'bspline')`, default: `"linear"` ) –

  Interpolation method used when resampling oblique (non-axis-aligned) voxel-to-world data onto an axis-aligned world grid for display. Distinct from `resample_kwargs`, which controls resampling `other` onto this DataArray's grid for compositing.
- ##### **`resample_fill_value`**

  (`float`, default: `None` ) –

  Value assigned to voxels outside this DataArray's/`other`'s field of view after display resampling. If not provided, defaults to each array's own minimum value.

Returns:

- `VolumePlotter` –

  Object managing the figure, axes, and coordinate mapping for overlays.

Examples:

```pycon
>>> import confusius as cf
>>> fixed = cf.load("fixed.zarr", variable="power_doppler")
>>> moving = cf.load("moving.zarr", variable="power_doppler")
>>> plotter = fixed.fusi.plot.composite(moving)
```

```pycon
>>> # Same-grid comparison without resampling, with joint scaling.
>>> plotter = fixed.fusi.plot.composite(
...     registered_moving, resample=False, normalize_strategy="shared"
... )
```

#### contours

```python
contours(
    colors: dict[int | str, str] | str | None = None,
    linewidths: float = 1.5,
    linestyles: str = "solid",
    slice_mode: str = "z",
    slice_coords: list[Hashable] | None = None,
    transpose: bool = False,
    fontsize: float | None = None,
    yincrease: bool = False,
    xincrease: bool = True,
    bg_color: str = "black",
    fg_color: str | None = None,
    figure: Figure | None = None,
    axes: NDArray[Any] | None = None,
    **kwargs,
) -> VolumePlotter
```

Plot mask contours as a grid of 2D slice panels.

Displays contour lines for each labeled region across a grid of subplots. See [`confusius.plotting.plot_contours`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_contours> "<span class=\"doc doc-object-name doc-function-name\">plot_contours</span>") for full details.

Parameters:

- ##### **`colors`**

  (`dict[int | str, str] or str`, default: `None` ) –

  Color specification for contour lines. A `dict` maps each label (integer index or region acronym string) to a color; a `str` applies one color to all regions. If not provided, colors are derived from `attrs["cmap"]` and `attrs["norm"]` when present, otherwise from the `tab10`/`tab20` colormap.
- ##### **`linewidths`**

  (`float`, default: `1.5` ) –

  Width of contour lines in points.
- ##### **`linestyles`**

  (`str`, default: `"solid"` ) –

  Line style for contour lines (e.g. `"solid"`, `"dashed"`).
- ##### **`slice_mode`**

  (`str`, default: `"z"` ) –

  World dimension (`"z"`, `"y"`, `"x"`) or extra non-voxel dimension to slice. Native voxel dimensions (`"k"`, `"j"`, `"i"`) are not valid slice modes. After slicing, each panel must be 2D.
- ##### **`slice_coords`**

  (`list[Hashable]`, default: `None` ) –

  Coordinate values along `slice_mode` at which to extract slices. Slices are selected by nearest-neighbour lookup. If not provided, all coordinate values along `slice_mode` are used.
- ##### **`transpose`**

  (`bool`, default: `False` ) –

  Whether to swap the row/column display dims of each slice panel.
- ##### **`fontsize`**

  (`float`, default: `None` ) –

  Base font size for text elements. Subplot titles use `fontsize` directly; axis labels use `0.9 * fontsize`; tick labels use `0.85 * fontsize`. If not provided, uses the active Matplotlib defaults.
- ##### **`yincrease`**

  (`bool`, default: `False` ) –

  Whether the y-axis increases upward (`True`) or downward (`False`).
- ##### **`xincrease`**

  (`bool`, default: `True` ) –

  Whether the x-axis increases to the right (`True`) or left (`False`).
- ##### **`bg_color`**

  (`str`, default: `"black"` ) –

  Background color for the figure and axes. Any matplotlib-compatible color string (e.g. `"black"`, `"white"`, `"#1a1a2e"`).
- ##### **`fg_color`**

  (`str`, default: `None` ) –

  Color for text, labels, ticks, and spines. If not provided, derived automatically from `bg_color` using the WCAG relative luminance formula (white on dark backgrounds, black on light ones).
- ##### **`figure`**

  (`Figure`, default: `None` ) –

  Existing figure to draw into. If not provided, a new figure is created.
- ##### **`axes`**

  (`ndarray`, default: `None` ) –

  Existing 2D array of [`matplotlib.axes.Axes`](<https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.html#matplotlib.axes.Axes>) to draw into. If not provided, new axes are created inside `figure`.
- ##### **`**kwargs`**

  –

  Additional keyword arguments passed to [`matplotlib.axes.Axes.plot`](<https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.plot.html#matplotlib.axes.Axes.plot>).

Returns:

- `VolumePlotter` –

  Object managing the figure, axes, and coordinate mapping for overlays.

Examples:

```pycon
>>> import confusius as cf
>>> mask = cf.load("output.zarr", variable="roi_mask")
>>> plotter = mask.fusi.plot.contours(colors={1: "red", 2: "blue"})
```

```pycon
>>> # Overlay contours on an existing volume plot.
>>> volume = cf.load("output.zarr", variable="power_doppler")
>>> plotter = volume.fusi.plot.volume(slice_mode="z")
>>> plotter.add_contours(mask, colors="yellow")
```

#### draw\_napari\_labels

```python
draw_napari_labels(
    labels_layer_name: str = "labels",
    viewer: Viewer | None = None,
    **plot_kwargs,
) -> tuple[Viewer, Labels]
```

Open napari to interactively paint integer labels over fUSI data.

Displays the data as an image layer and adds an empty Labels layer on top. The user paints integer labels directly on the image using napari's brush tool. After painting, pass the returned Labels layer to [`extract_labels_from_layer`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIPlotAccessor.extract_labels_from_layer> "<span class=\"doc doc-object-name doc-function-name\">extract_labels_from_layer</span>") to obtain an integer label map on the same voxel grid as the data. Oblique or sheared input requires interpolation for display and nearest-neighbor interpolation back to the original grid; boundaries and thin regions can change. Prefer an existing axis-aligned scanner frame when available.

Parameters:

- ##### **`labels_layer_name`**

  (`str`, default: `"labels"` ) –

  Name assigned to the Labels layer added to the viewer.
- ##### **`viewer`**

  (`Viewer`, default: `None` ) –

  Existing napari viewer to add layers to. If not provided, a new viewer is created.
- ##### **`**plot_kwargs`**

  –

  Additional keyword arguments forwarded to [`plot_napari`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_napari> "<span class=\"doc doc-object-name doc-function-name\">plot_napari</span>") for the image layer (e.g. `colormap`, `contrast_limits`).

Returns:

- **`viewer`** ( `Viewer` ) –

  The napari viewer instance with the image and Labels layers.
- **`labels_layer`** ( `Labels` ) –

  The empty Labels layer initialised to zeros. After painting labels in the viewer, pass it to [`extract_labels_from_layer`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIPlotAccessor.extract_labels_from_layer> "<span class=\"doc doc-object-name doc-function-name\">extract_labels_from_layer</span>") to convert the paintings to an integer label map.

Examples:

```pycon
>>> import confusius as cf
>>> pwd = cf.load("output.zarr", variable="power_doppler").compute()
>>> # Display time-averaged image with an interactive Labels layer.
>>> viewer, labels_layer = pwd.mean("time").fusi.plot.draw_napari_labels()
>>> # … paint labels in the viewer …
>>> # Convert painted labels to an integer label map.
>>> label_map = pwd.mean("time").fusi.plot.extract_labels_from_layer(labels_layer)
```

#### extract\_labels\_from\_layer

```python
extract_labels_from_layer(
    labels_layer: Labels,
) -> DataArray
```

Convert a napari Labels layer to an integer label map DataArray.

Extracts painted labels onto the data's original voxel grid, using nearest-neighbor resampling when the display grid differs. Label IDs are preserved, but boundaries and thin regions can change. Drawing on an existing axis-aligned grid avoids this interpolation round trip.

Parameters:

- ##### **`labels_layer`**

  (`Labels`) –

  A Labels layer populated by the user (e.g. via [`draw_napari_labels`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIPlotAccessor.draw_napari_labels> "<span class=\"doc doc-object-name doc-function-name\">draw_napari_labels</span>")). Integer values identify distinct regions; zero is the background.

Returns:

- `DataArray` –

  Integer VoxelData array on the same voxel grid as the data. Zero values indicate background (unlabelled) voxels.

Examples:

```pycon
>>> import confusius as cf
>>> pwd = cf.load("output.zarr", variable="power_doppler").compute()
>>> viewer, labels_layer = pwd.mean("time").fusi.plot.draw_napari_labels()
>>> # … paint labels in the viewer …
>>> label_map = pwd.mean("time").fusi.plot.extract_labels_from_layer(labels_layer)
>>> # Use the label map for region-based analysis.
>>> from voxeldata.extract import extract_with_labels
>>> signals = extract_with_labels(pwd, label_map)
```

#### napari

```python
napari(
    show_colorbar: bool = True,
    show_scale_bar: bool = True,
    dim_order: tuple[str, ...] | None = None,
    viewer: Viewer | None = None,
    layer_type: Literal["image", "labels", "auto"] = "auto",
    resample_interpolation: Literal[
        "linear", "nearest", "bspline"
    ]
    | None = None,
    resample_fill_value: float | None = None,
    **layer_kwargs,
) -> tuple[Viewer, list[Image | Labels]]
```

Display data in napari viewer.

Parameters:

- ##### **`show_colorbar`**

  (`bool`, default: `True` ) –

  Whether to show the colorbar. Only applies to image layers.
- ##### **`show_scale_bar`**

  (`bool`, default: `True` ) –

  Whether to show the scale bar.
- ##### **`dim_order`**

  (`tuple[str, ...]`, default: `None` ) –

  Dimension ordering for the spatial axes (last three dimensions), given as world axis names, e.g. `("y", "z", "x")` to slice along depth. If not provided, singleton spatial dimensions (e.g. the elevation axis of a single-slice acquisition) are placed first so the canvas always shows the two axes that actually vary; otherwise the `(z, y, x)` order is used.
- ##### **`viewer`**

  (`Viewer`, default: `None` ) –

  Existing napari viewer to add the layer to. If not provided, a new viewer is created.
- ##### **`layer_type`**

  (`('image', 'labels', 'auto')`, default: `"image"` ) –

  Type of layer to create. Use "image" for fUSI data and "labels" for ROI masks, segmentations, or other label data. "auto" picks "labels" for integer or boolean data and "image" otherwise.
- ##### **`resample_interpolation`**

  (`('linear', 'nearest', 'bspline')`, default: `"linear"` ) –

  Interpolation method used when resampling oblique (non-axis-aligned) voxel-to-world data onto an axis-aligned world grid for display. If not provided, defaults to `"nearest"` for labels layers (including those inferred with `layer_type="auto"`) and `"linear"` for image layers.
- ##### **`resample_fill_value`**

  (`float`, default: `None` ) –

  Value assigned to voxels outside this DataArray's field of view after resampling oblique data. If not provided, defaults to its own minimum value.
- ##### **`**layer_kwargs`**

  –

  Additional keyword arguments passed to the layer creation method. For image layers, if `data.attrs` contains `"cmap"` and `"colormap"` is not in `layer_kwargs`, the attribute is used as the colormap. Multipose layer names append `" [pose {pose}]"` to `data.name` (or an explicit `name`), using each pose's coordinate value.

Returns:

- **`viewer`** ( `Viewer` ) –

  The napari viewer instance with the layer added.
- **`layers`** ( `list of napari.layers.Image or napari.layers.Labels` ) –

  Layers added to the viewer, one per pose in pose order. Always a list, even for input without a `pose` dimension.

> [!NOTE]
>
> **Notes**
>
> The layer's `scale` and `translate` come from the array's voxel-to-world geometry (`.vd.spacing` and `.vd.origin`), and its `units` from `.vd.world_units`. See [`plot_napari`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_napari> "<span class=\"doc doc-object-name doc-function-name\">plot_napari</span>").

Examples:

```pycon
>>> import confusius as cf
>>> data = cf.load("output.zarr", variable="iq")
>>> viewer, layers = data.fusi.plot.napari()
```

```pycon
>>> # Custom contrast limits
>>> viewer, layers = data.fusi.plot.napari(contrast_limits=(0, 100))
```

```pycon
>>> # Different dimension ordering (e.g., depth, elevation, lateral)
>>> viewer, layers = data.fusi.plot.napari(dim_order=("y", "z", "x"))
```

```pycon
>>> # Add a second dataset as a new layer in an existing viewer
>>> viewer, layers = data1.fusi.plot.napari()
>>> viewer, layers = data2.fusi.plot.napari(viewer=viewer)
```

```pycon
>>> # Display ROI labels (e.g., segmentation mask)
>>> roi_mask = cf.load("output.zarr", variable="roi_mask")
>>> viewer, layers = roi_mask.fusi.plot.napari(layer_type="labels")
```

```pycon
>>> # Overlay labels on existing image
>>> viewer, layers = data.fusi.plot.napari()
>>> viewer, layers = roi_mask.fusi.plot.napari(viewer=viewer, layer_type="labels")
```

#### stat\_map

```python
stat_map(
    bg_volume: DataArray | None = None,
    slice_coords: list[Hashable] | None = None,
    slice_mode: str = "z",
    transpose: bool = False,
    bg_kwargs: dict[str, Any] | None = None,
    cmap: str | Colormap | None = None,
    norm: Normalize | None = None,
    vmin: float | None = None,
    vmax: float | None = None,
    auto_range: bool = True,
    alpha: float | DataArray | None = None,
    threshold: float | None = None,
    threshold_mode: Literal["lower", "upper"] = "lower",
    show_colorbar: bool = True,
    cbar_label: str | None = None,
    cbar_kwargs: dict[str, Any] | None = None,
    show_titles: bool = True,
    show_axis_labels: bool = True,
    show_axis_ticks: bool = True,
    show_axes: bool = True,
    fontsize: float | None = None,
    yincrease: bool = False,
    xincrease: bool = True,
    bg_color: str = "black",
    fg_color: str | None = None,
    figure: Figure | None = None,
    axes: NDArray[Any] | Axes | None = None,
    nrows: int | None = None,
    ncols: int | None = None,
    dpi: int | None = None,
    resample_interpolation: Literal[
        "linear", "nearest", "bspline"
    ] = "linear",
    resample_fill_value: float | None = None,
) -> VolumePlotter
```

Plot this statistical map, optionally over `bg_volume`.

Self is the statistical map. See [`confusius.plotting.plot_stat_map`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_stat_map> "<span class=\"doc doc-object-name doc-function-name\">plot_stat_map</span>") for full details.

Parameters:

- ##### **`bg_volume`**

  (`DataArray`, default: `None` ) –

  Background anatomical volume, plotted underneath this DataArray. When `alpha` is not provided, this DataArray fully covers `bg_volume` wherever it has a value; `bg_volume` only shows through where this DataArray is masked out by `threshold`. Lower `alpha` to blend the two layers instead. Must share `slice_mode` and, after squeezing, the same display dimensions as this DataArray. If not provided, this DataArray is plotted on its own.
- ##### **`slice_coords`**

  (`list[Hashable]`, default: `None` ) –

  Coordinate values along `slice_mode` at which to extract slices. Slices are selected by nearest-neighbour lookup. If not provided, all coordinate values from `bg_volume` (or this DataArray when `bg_volume` is not provided) along `slice_mode` are used.
- ##### **`slice_mode`**

  (`str`, default: `"z"` ) –

  World dimension (`"z"`, `"y"`, `"x"`) or extra non-voxel dimension to slice. Native voxel dimensions (`"k"`, `"j"`, `"i"`) are not valid slice modes. After slicing, each panel must be 2D.
- ##### **`transpose`**

  (`bool`, default: `False` ) –

  Whether to swap the row/column display dims of each slice panel.
- ##### **`bg_kwargs`**

  (`dict`, default: `None` ) –

  Additional keyword arguments forwarded to [`plot_volume`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_volume> "<span class=\"doc doc-object-name doc-function-name\">plot_volume</span>") for the background layer (e.g. `cmap`, `vmin`, `vmax`, `norm`, `alpha`, `roi_labels`). Ignored when `bg_volume` is not provided. Layout and text styling (`slice_coords`, `slice_mode`, `show_titles`, `fontsize`, etc.) are controlled by this method's own parameters instead, so that both layers share consistent styling.
- ##### **`cmap`**

  (`str or Colormap`, default: `None` ) –

  Colormap for this DataArray. If not provided, the default depends on `auto_range` and the sign of this DataArray (see below); an explicit `cmap` is always used as-is regardless of `auto_range`.
- ##### **`norm`**

  (`Normalize`, default: `None` ) –

  Normalization instance (e.g. `TwoSlopeNorm`, `BoundaryNorm`, `LogNorm`) for cases `vmin`/`vmax`/`auto_range` can't express. When provided, `vmin`, `vmax`, and `auto_range`'s range computation are bypassed entirely; `cmap` still follows the usual rules above.
- ##### **`vmin`**

  (`float`, default: `None` ) –

  Lower bound of the colormap. If not provided, defaults to the minimum value of this DataArray, computed over the full array rather than just the displayed slices. Ignored when `norm` is provided, when `auto_range=True` and this DataArray has only non-negative values, or when `auto_range=True`, this DataArray spans both signs and `vmax` is given on its own (see `auto_range`).
- ##### **`vmax`**

  (`float`, default: `None` ) –

  Upper bound of the colormap. If not provided, defaults to the maximum value of this DataArray, computed over the full array rather than just the displayed slices. Ignored when `norm` is provided, when `auto_range=True` and this DataArray has only non-positive values, or when `auto_range=True`, this DataArray spans both signs and `vmin` is given on its own (see `auto_range`).
- ##### **`auto_range`**

  (`bool`, default: `True` ) –

  Whether to pick the colormap range and default colormap automatically based on the sign of this DataArray:

  - Both positive and negative values: diverging, symmetric `[-m, m]` range where `m = max(|vmin|, |vmax|)` over the bounds actually provided, falling back to the largest magnitude in this DataArray when neither is given, with `cmap` defaulting to `"coolwarm"` — the right choice for diverging statistics where the sign is meaningful (e.g. t-statistics, correlation coefficients, PCA/ICA component maps).
  - Only non-negative values: sequential `[0, vmax]` range, with `cmap` defaulting to `"viridis"` — the right choice for non-diverging statistics where only magnitude matters (e.g. R², F-statistics).
  - Only non-positive values: sequential `[vmin, 0]` range, with `cmap` defaulting to `"viridis_r"` (reversed, so that values near zero map to the same end of the colormap in both the non-negative and non-positive cases).

  Set to `False` to use the resolved `vmin`/`vmax` directly with no zero-anchoring (`cmap` then defaults to `"coolwarm"` regardless of sign).
- ##### **`alpha`**

  (`float or DataArray`, default: `None` ) –

  Opacity of this DataArray's overlay: a single scalar value, or a 3D DataArray sharing this DataArray's dims, shape, and coordinates (for independent per-slice, per-voxel opacity, e.g. to fade out low-magnitude voxels instead of masking them out with `threshold`). A per-voxel opacity must be a DataArray, not a bare array, so it can be validated and aligned against this DataArray; note it is validated against self, not `bg_volume`. If not provided, the colormap's own alpha channel is respected.
- ##### **`threshold`**

  (`float`, default: `None` ) –

  Threshold applied to the absolute value of this DataArray. See `threshold_mode` for the masking direction. If not provided, no thresholding is applied.
- ##### **`threshold_mode`**

  (`('lower', 'upper')`, default: `"lower"` ) –

  Controls how `threshold` is applied:

  - `"lower"`: set pixels below `threshold` (in absolute value) to NaN.
  - `"upper"`: set pixels above `threshold` (in absolute value) to NaN.
- ##### **`show_colorbar`**

  (`bool`, default: `True` ) –

  Whether to add a shared colorbar to the figure.
- ##### **`cbar_label`**

  (`str`, default: `None` ) –

  Label for the colorbar.
- ##### **`cbar_kwargs`**

  (`dict`, default: `None` ) –

  Additional keyword arguments forwarded to [`matplotlib.figure.Figure.colorbar`](<https://matplotlib.org/stable/api/_as_gen/matplotlib.figure.Figure.colorbar.html#matplotlib.figure.Figure.colorbar>) (e.g. `shrink`, `fraction`, `pad`, `aspect`). Useful to shrink the colorbar when it spans a multi-panel grid, since the defaults are sized for a single axes.
- ##### **`show_titles`**

  (`bool`, default: `True` ) –

  Whether to display subplot titles showing the slice coordinate.
- ##### **`show_axis_labels`**

  (`bool`, default: `True` ) –

  Whether to display axis labels (with units when available).
- ##### **`show_axis_ticks`**

  (`bool`, default: `True` ) –

  Whether to display axis tick labels.
- ##### **`show_axes`**

  (`bool`, default: `True` ) –

  Whether to show all axis decorations (spines, ticks, labels). When `False`, overrides `show_axis_labels` and `show_axis_ticks`.
- ##### **`fontsize`**

  (`float`, default: `None` ) –

  Base font size for all text elements. Subplot titles use `fontsize` directly; axis labels and the colorbar label use `0.9 * fontsize`; tick labels use `0.85 * fontsize`. If not provided, uses the active Matplotlib defaults.
- ##### **`yincrease`**

  (`bool`, default: `False` ) –

  Whether the y-axis increases upward (`True`) or downward (`False`).
- ##### **`xincrease`**

  (`bool`, default: `True` ) –

  Whether the x-axis increases to the right (`True`) or left (`False`).
- ##### **`bg_color`**

  (`str`, default: `"black"` ) –

  Background color for the figure and axes. Any matplotlib-compatible color string (e.g. `"black"`, `"white"`, `"#1a1a2e"`).
- ##### **`fg_color`**

  (`str`, default: `None` ) –

  Color for text, labels, ticks, and spines. If not provided, derived automatically from `bg_color` using the WCAG relative luminance formula (white on dark backgrounds, black on light ones).
- ##### **`figure`**

  (`Figure`, default: `None` ) –

  Existing figure to draw into. If not provided, a new figure is created.
- ##### **`axes`**

  (`ndarray or Axes`, default: `None` ) –

  Existing axes to draw into: either a single [`matplotlib.axes.Axes`](<https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.html#matplotlib.axes.Axes>) or a 2D array of them. Must contain exactly as many elements as there are slices. A single `Axes` is wrapped automatically and limits the plot to one slice. If not provided, new axes are created inside `figure`.
- ##### **`nrows`**

  (`int`, default: `None` ) –

  Number of rows in the subplot grid. If not provided, computed automatically.
- ##### **`ncols`**

  (`int`, default: `None` ) –

  Number of columns in the subplot grid. If not provided, computed automatically.
- ##### **`dpi`**

  (`int`, default: `None` ) –

  Figure resolution in dots per inch. Ignored when `figure` is provided.
- ##### **`resample_interpolation`**

  (`('linear', 'nearest', 'bspline')`, default: `"linear"` ) –

  Interpolation method used when resampling oblique (non-axis-aligned) voxel-to-world data/`bg_volume` onto an axis-aligned world grid for display. Applied to both, since they share one `VolumePlotter`.
- ##### **`resample_fill_value`**

  (`float`, default: `None` ) –

  Value assigned to voxels outside this DataArray's/`bg_volume`'s field of view after display resampling. If not provided, defaults to each array's own minimum value.

Returns:

- `VolumePlotter` –

  Object managing the figure, axes, and coordinate mapping for overlays.

Examples:

```pycon
>>> import confusius as cf
>>> anatomical = cf.load("output.zarr", variable="power_doppler")
>>> t_map = cf.load("output.zarr", variable="t_stat")
>>> plotter = t_map.fusi.plot.stat_map(bg_volume=anatomical, slice_mode="z")
```

```pycon
>>> # Blend the overlay with the background instead of fully covering it.
>>> plotter = t_map.fusi.plot.stat_map(bg_volume=anatomical, alpha=0.6)
```

```pycon
>>> # Non-diverging statistic (e.g. R²): sequential range and colormap
>>> # picked automatically since r2_map has only non-negative values.
>>> r2_map = cf.load("output.zarr", variable="r2")
>>> plotter = r2_map.fusi.plot.stat_map(anatomical)
```

#### volume

```python
volume(
    slice_coords: list[Hashable] | None = None,
    slice_mode: str | None = None,
    transpose: bool = False,
    nrows: int | None = None,
    ncols: int | None = None,
    threshold: float | None = None,
    threshold_mode: Literal["lower", "upper"] = "lower",
    cmap: str | Colormap | None = None,
    norm: Normalize | None = None,
    vmin: float | None = None,
    vmax: float | None = None,
    alpha: float | DataArray | None = None,
    show_colorbar: bool = True,
    cbar_label: str | None = None,
    cbar_kwargs: dict[str, Any] | None = None,
    show_titles: bool = True,
    show_axis_labels: bool = True,
    show_axis_ticks: bool = True,
    show_axes: bool = True,
    fontsize: float | None = None,
    yincrease: bool = False,
    xincrease: bool = True,
    bg_color: str = "black",
    fg_color: str | None = None,
    figure: Figure | None = None,
    axes: NDArray[Any] | None = None,
    dpi: int | None = None,
    resample_interpolation: Literal[
        "linear", "nearest", "bspline"
    ] = "linear",
    resample_fill_value: float | None = None,
) -> VolumePlotter
```

Plot 2D slices of a volume as a matplotlib subplot grid.

See [`confusius.plotting.plot_volume`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_volume> "<span class=\"doc doc-object-name doc-function-name\">plot_volume</span>") for full details.

Parameters:

- ##### **`slice_coords`**

  (`list[Hashable]`, default: `None` ) –

  Coordinate values along `slice_mode` at which to extract slices. Slices are selected by nearest-neighbour lookup. If not provided, all coordinate values along `slice_mode` are used.
- ##### **`slice_mode`**

  (`str`, default: `None` ) –

  World dimension (`"z"`, `"y"`, `"x"`) or extra non-voxel dimension to slice. Native voxel dimensions (`"k"`, `"j"`, `"i"`) are not valid slice modes. If not provided, planar data is sliced along its singleton world dimension and full 3D data is sliced along `"z"`. After slicing, each panel must be 2D.
- ##### **`transpose`**

  (`bool`, default: `False` ) –

  Whether to swap the row/column display dims of each slice panel.
- ##### **`nrows`**

  (`int`, default: `None` ) –

  Number of rows in the subplot grid. If not provided, computed automatically together with `ncols` to produce a near-square layout.
- ##### **`ncols`**

  (`int`, default: `None` ) –

  Number of columns in the subplot grid. If not provided, computed automatically together with `nrows`.
- ##### **`threshold`**

  (`float`, default: `None` ) –

  Threshold applied to `|data|`. See `threshold_mode` for the masking direction. If not provided, no thresholding is applied.
- ##### **`threshold_mode`**

  (`('lower', 'upper')`, default: `"lower"` ) –

  Controls how `threshold` is applied:

  - `"lower"`: set pixels where `|data| < threshold` to NaN.
  - `"upper"`: set pixels where `|data| > threshold` to NaN.
- ##### **`cmap`**

  (`str or Colormap`, default: `None` ) –

  Colormap. When not provided, falls back to `data.attrs["cmap"]` if present, otherwise `"gray"`.
- ##### **`norm`**

  (`Normalize`, default: `None` ) –

  Normalization instance (e.g. `BoundaryNorm` for integer label maps). When not provided, falls back to `data.attrs["norm"]` if present. When a norm is active, `vmin` and `vmax` are ignored.
- ##### **`vmin`**

  (`float`, default: `None` ) –

  Lower bound of the colormap. Defaults to the 2nd percentile. Ignored when `norm` is provided explicitly (that is, not just inherited from data attributes).
- ##### **`vmax`**

  (`float`, default: `None` ) –

  Upper bound of the colormap. Defaults to the 98th percentile. Ignored when `norm` is provided explicitly (that is, not just inherited from data attributes).
- ##### **`alpha`**

  (`float or DataArray`, default: `None` ) –

  Opacity of the image: a single scalar value, or a 3D DataArray sharing this DataArray's dims, shape, and coordinates (for independent per-slice, per-voxel opacity). A per-voxel opacity must be a DataArray, not a bare array, so it can be validated and aligned against this DataArray. If not provided, the colormap's own alpha channel is respected.
- ##### **`show_colorbar`**

  (`bool`, default: `True` ) –

  Whether to add a shared colorbar to the figure.
- ##### **`cbar_label`**

  (`str`, default: `None` ) –

  Label for the colorbar.
- ##### **`cbar_kwargs`**

  (`dict`, default: `None` ) –

  Additional keyword arguments forwarded to [`matplotlib.figure.Figure.colorbar`](<https://matplotlib.org/stable/api/_as_gen/matplotlib.figure.Figure.colorbar.html#matplotlib.figure.Figure.colorbar>) (e.g. `shrink`, `fraction`, `pad`, `aspect`). Useful to shrink the colorbar when it spans a multi-panel grid, since the defaults are sized for a single axes.
- ##### **`show_titles`**

  (`bool`, default: `True` ) –

  Whether to display subplot titles showing the slice coordinate.
- ##### **`show_axis_labels`**

  (`bool`, default: `True` ) –

  Whether to display axis labels (with units when available).
- ##### **`show_axis_ticks`**

  (`bool`, default: `True` ) –

  Whether to display axis tick labels.
- ##### **`show_axes`**

  (`bool`, default: `True` ) –

  Whether to show all axis decorations (spines, ticks, labels). When `False`, overrides `show_axis_labels` and `show_axis_ticks`.
- ##### **`fontsize`**

  (`float`, default: `None` ) –

  Base font size for all text elements. Subplot titles use `fontsize` directly; axis labels and colorbar label use `0.9 * fontsize`; tick labels use `0.85 * fontsize`. If not provided, uses the active Matplotlib defaults.
- ##### **`yincrease`**

  (`bool`, default: `False` ) –

  Whether the y-axis increases upward (`True`) or downward (`False`).
- ##### **`xincrease`**

  (`bool`, default: `True` ) –

  Whether the x-axis increases to the right (`True`) or left (`False`).
- ##### **`bg_color`**

  (`str`, default: `"black"` ) –

  Background color for the figure and axes. Any matplotlib-compatible color string (e.g. `"black"`, `"white"`, `"#1a1a2e"`).
- ##### **`fg_color`**

  (`str`, default: `None` ) –

  Color for text, labels, ticks, and spines. If not provided, derived automatically from `bg_color` using the WCAG relative luminance formula (white on dark backgrounds, black on light ones).
- ##### **`figure`**

  (`Figure`, default: `None` ) –

  Existing figure to draw into. If not provided, a new figure is created.
- ##### **`axes`**

  (`ndarray`, default: `None` ) –

  Existing 2D array of `matplotlib.axes.Axes` to draw into. If not provided, new axes are created inside `figure`.
- ##### **`dpi`**

  (`int`, default: `None` ) –

  Figure resolution in dots per inch. Ignored when `figure` is provided.
- ##### **`resample_interpolation`**

  (`('linear', 'nearest', 'bspline')`, default: `"linear"` ) –

  Interpolation method used when resampling oblique (non-axis-aligned) voxel-to-world data onto an axis-aligned world grid for display.
- ##### **`resample_fill_value`**

  (`float`, default: `None` ) –

  Value assigned to voxels outside this DataArray's field of view after resampling oblique data. If not provided, defaults to its own minimum value.

Returns:

- `VolumePlotter` –

  Object managing the figure, axes, and coordinate mapping for overlays.

Raises:

- `ValueError` –

  If `slice_mode` is not a dimension of the data.
- `ValueError` –

  If the data is not 3D after squeezing unitary dimensions.
- `ValueError` –

  If `axes` is provided but does not contain enough elements for all slices.

Examples:

```pycon
>>> import confusius as cf
>>> data = cf.load("output.zarr", variable="power_doppler")
>>> plotter = data.fusi.plot.volume(slice_mode="z")
```

```pycon
>>> # dB-scale data with upper threshold to suppress far-field noise.
>>> plotter = data.fusi.scale.db().fusi.plot.volume(
...     slice_mode="z",
...     threshold=-60,
...     threshold_mode="upper",
...     cmap="hot",
...     bg_color="black",
... )
```

### FUSIRegistrationAccessor

Accessor for registration operations on fUSI data.

Parameters:

- #### **`xarray_obj`**

  (`DataArray`) –

  The VoxelData array to wrap.

Examples:

```pycon
>>> import confusius as cf
>>> data = cf.load("output.zarr", variable="power_doppler")
>>> registered = data.fusi.register.volumewise(reference_time=0)
```

Methods:

- **`to_volume`** –

  Register this volume to a fixed reference volume.
- **`volumewise`** –

  Register all volumes to a reference time point or a reference volume.

#### to\_volume

```python
to_volume(
    fixed: DataArray,
    *,
    fixed_mask: DataArray | None = None,
    moving_mask: DataArray | None = None,
    transform: Literal[
        "translation", "rigid", "affine", "bspline"
    ] = "rigid",
    metric: Literal[
        "correlation", "mattes_mi"
    ] = "correlation",
    number_of_histogram_bins: int = 50,
    metric_sampling_percentage: float | None = None,
    metric_sampling_seed: int | None = None,
    learning_rate: float | Literal["auto"] = "auto",
    number_of_iterations: int = 100,
    convergence_minimum_value: float = 1e-06,
    convergence_window_size: int = 10,
    initialization: Literal[
        "center_geometry", "center_moments"
    ]
    | NDArray[floating]
    | None = "center_geometry",
    optimizer_weights: list[float] | None = None,
    mesh_size: tuple[int, int, int] = (10, 10, 10),
    use_multi_resolution: bool = False,
    shrink_factors: Sequence[int] = (6, 2, 1),
    smoothing_sigmas: Sequence[int] = (6, 2, 1),
    resample: bool = False,
    resample_interpolation: Literal[
        "linear", "bspline"
    ] = "linear",
    fill_value: float | None = None,
    sitk_threads: int = -1,
    show_progress: bool = False,
    plot_metric: bool = True,
    plot_composite: bool = True,
    progress_plotter: Callable[..., RegistrationProgress]
    | None = None,
    abort_event: Event | None = None,
) -> tuple[
    DataArray,
    NDArray[floating] | DataArray | None,
    RegistrationDiagnostics,
]
```

Register this volume to a fixed reference volume.

Parameters:

- ##### **`fixed`**

  (`DataArray`) –

  Reference volume to register to.
- ##### **`fixed_mask`**

  (`DataArray`, default: `None` ) –

  Boolean mask for the fixed volume.
- ##### **`moving_mask`**

  (`DataArray`, default: `None` ) –

  Boolean mask for this moving volume.
- ##### **`transform`**

  (`('translation', 'rigid', 'affine', 'bspline')`, default: `"translation"` ) –

  Type of transform to use for registration.
- ##### **`metric`**

  (`('correlation', 'mattes_mi')`, default: `"correlation"` ) –

  Similarity metric for registration.
- ##### **`number_of_histogram_bins`**

  (`int`, default: `50` ) –

  Number of histogram bins (only used when `metric="mattes_mi"`).
- ##### **`metric_sampling_percentage`**

  (`float`, default: `None` ) –

  Percentage of voxels randomly sampled when computing the metric, in `(0, 1]`. If not provided, all voxels are used without random sampling.
- ##### **`metric_sampling_seed`**

  (`int`, default: `None` ) –

  Seed for random metric sampling. Only used when `metric_sampling_percentage < 1`. If not provided, SimpleITK's default `sitkWallClock` seed is used.
- ##### **`learning_rate`**

  (`float or 'auto'`, default: `"auto"` ) –

  Optimizer step size in normalised units (after `SetOptimizerScalesFromPhysicalShift`). `"auto"` re-estimates the rate at every iteration. A float uses that value directly; if registration diverges or fails to converge, reduce it.
- ##### **`number_of_iterations`**

  (`int`, default: `100` ) –

  Maximum number of optimizer iterations.
- ##### **`convergence_minimum_value`**

  (`float`, default: `1e-6` ) –

  Convergence threshold for early stopping.
- ##### **`convergence_window_size`**

  (`int`, default: `10` ) –

  Window size for convergence check.
- ##### **`initialization`**

  (`('center_geometry', 'center_moments')`, default: `"center_geometry"` ) –

  Initial transform mapping `fixed` to `moving` coordinates, applied before optimization:

  - `"center_geometry"`: aligns image centers.
  - `"center_moments"`: aligns centers of mass.
  - `(N+1, N+1)` homogeneous affine matrix: uses a precomputed affine transform, held fixed while optimizing the requested `transform` type.
  - `None`: uses the identity transform.

  For `transform="bspline"`, centering modes are ignored but affine initialization is supported.
- ##### **`optimizer_weights`**

  (`list of float`, default: `None` ) –

  Per-parameter weights applied on top of auto-estimated scales via `SetOptimizerWeights()`. If not provided, no additional weighting is applied. The weight for each parameter is multiplied into the effective step size: `0` freezes a parameter, values in `(0, 1)` slow it down, `1` leaves it unchanged. For the 3D Euler transform the order is `[angleX, angleY, angleZ, tx, ty, tz]`; to disable rotations around x and y use `[0, 0, 1, 1, 1, 1]`.
- ##### **`mesh_size`**

  (`tuple of int`, default: `(10, 10, 10)` ) –

  BSpline mesh size. Only used when `transform="bspline"`.
- ##### **`use_multi_resolution`**

  (`bool`, default: `False` ) –

  Whether to use a multi-resolution pyramid during registration.
- ##### **`shrink_factors`**

  (`sequence of int`, default: `(6, 2, 1)` ) –

  Downsampling factor at each pyramid level, from coarsest to finest. Only used when `use_multi_resolution=True`.
- ##### **`smoothing_sigmas`**

  (`sequence of int`, default: `(6, 2, 1)` ) –

  Gaussian smoothing sigma (in voxels) at each pyramid level, from coarsest to finest. Only used when `use_multi_resolution=True`.
- ##### **`resample`**

  (`bool`, default: `False` ) –

  Whether to resample the moving volume into the fixed volume's space. When `False` (the default), only the transform is estimated and the moving volume is returned unchanged.
- ##### **`resample_interpolation`**

  (`('linear', 'bspline')`, default: `"linear"` ) –

  Interpolation method used for the final resample step.
- ##### **`fill_value`**

  (`float`, default: `None` ) –

  Fill value for voxels outside the moving image's field of view after resampling. If not provided, defaults to the minimum of the moving image. See [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>").
- ##### **`sitk_threads`**

  (`int`, default: `-1` ) –

  Number of threads SimpleITK may use internally.
- ##### **`show_progress`**

  (`bool`, default: `False` ) –

  Whether to display a live progress plot during registration.
- ##### **`plot_metric`**

  (`bool`, default: `True` ) –

  Whether to include the optimizer metric curve in the progress plot. Ignored when `show_progress=False`.
- ##### **`plot_composite`**

  (`bool`, default: `True` ) –

  Whether to include a fixed/moving composite overlay in the progress plot. Ignored when `show_progress=False`.
- ##### **`progress_plotter`**

  (`callable`, default: `None` ) –

  Custom progress reporter factory. If not provided, the default [`MatplotlibRegistrationProgressPlotter`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.MatplotlibRegistrationProgressPlotter> "<span class=\"doc doc-object-name doc-class-name\">MatplotlibRegistrationProgressPlotter</span>") is used. See [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>").
- ##### **`abort_event`**

  (`Event`, default: `None` ) –

  Cooperative cancellation flag.

Returns:

- **`registered`** ( `DataArray` ) –

  Registered volume. When `resample=True`, resampled onto the fixed grid; otherwise the moving volume, unchanged.
- **`affine`** ( `(N+1, N+1) numpy.ndarray or xarray.DataArray or None` ) –

  Estimated registration transform. For linear transforms, a homogeneous affine matrix. For `transform="bspline"`, a DataArray encoding the B-spline control-point grid.
- **`diagnostics`** ( `RegistrationDiagnostics` ) –

  Per-iteration metric values and optimizer stop condition. See [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>").

Examples:

```pycon
>>> moving.fusi.register.to_volume(fixed)
>>> moving.fusi.register.to_volume(fixed, resample=True)
>>> moving.fusi.register.to_volume(fixed, show_progress=True)
```

#### volumewise

```python
volumewise(
    *,
    reference_time: int | None = None,
    fixed: DataArray | None = None,
    n_jobs: int = -1,
    transform: Literal[
        "translation", "rigid", "affine"
    ] = "rigid",
    metric: Literal[
        "correlation", "mattes_mi"
    ] = "correlation",
    fixed_intensity_scaling: Literal["none", "db", "sqrt"]
    | float
    | None = None,
    moving_intensity_scaling: Literal["none", "db", "sqrt"]
    | float = "none",
    number_of_histogram_bins: int = 50,
    learning_rate: float | Literal["auto"] = 0.01,
    number_of_iterations: int = 100,
    convergence_minimum_value: float = 1e-06,
    convergence_window_size: int = 10,
    initialization: Literal[
        "center_geometry", "center_moments"
    ]
    | None = "center_geometry",
    optimizer_weights: list[float] | None = None,
    use_multi_resolution: bool = False,
    shrink_factors: Sequence[int] = (6, 2, 1),
    smoothing_sigmas: Sequence[int] = (6, 2, 1),
    resample_interpolation: Literal[
        "linear", "bspline"
    ] = "linear",
    fill_value: float | None = None,
    show_progress: bool = True,
    progress_reporter: VolumewiseProgressReporter
    | None = None,
    abort_event: Event | None = None,
    keep_diagnostics: bool = False,
) -> DataArray
```

Register all volumes to a reference time point or a reference volume.

Parameters:

- ##### **`reference_time`**

  (`int`, default: `None` ) –

  Index of the time point to use as registration target. If not provided, and `fixed` is not provided either, the first time point (`0`) is used. Cannot be combined with `fixed`.
- ##### **`fixed`**

  (`DataArray`, default: `None` ) –

  Spatial-only VoxelData array on the same voxel grid to register every frame to, for example the mean of a few low-motion frames. Must have no `time` dimension. If not provided, the frame at `reference_time` is used. Cannot be combined with `reference_time`.
- ##### **`n_jobs`**

  (`int`, default: `-1` ) –

  Number of parallel jobs. -1 uses all available CPUs. Use 1 for serial processing.
- ##### **`transform`**

  (`('translation', 'rigid', 'affine')`, default: `"translation"` ) –

  Type of transform to use for registration.
- ##### **`metric`**

  (`('correlation', 'mattes_mi')`, default: `"correlation"` ) –

  Similarity metric for registration.
- ##### **`fixed_intensity_scaling`**

  (`('none', 'db', 'sqrt')`, default: `"none"` ) –

  Intensity transform applied to `fixed`, only for the registration optimizer. Only allowed together with `fixed`; the reference frame selected by `reference_time` always uses `moving_intensity_scaling`. If not provided, `fixed` is scaled with `moving_intensity_scaling` too.
- ##### **`moving_intensity_scaling`**

  (`('none', 'db', 'sqrt')`, default: `"none"` ) –

  Intensity transform applied to every frame, only for the registration optimizer. Floats apply power scaling with that exponent; `"sqrt"` is an alias for `0.5`. Returned/resampled data keeps the original input intensities.
- ##### **`number_of_histogram_bins`**

  (`int`, default: `50` ) –

  Number of histogram bins (only used when `metric="mattes_mi"`).
- ##### **`learning_rate`**

  (`float or 'auto'`, default: `0.01` ) –

  Optimizer step size in normalised units (after `SetOptimizerScalesFromPhysicalShift`). `"auto"` re-estimates the rate at every iteration. A float uses that value directly; if registration diverges or fails to converge, reduce it.
- ##### **`number_of_iterations`**

  (`int`, default: `100` ) –

  Maximum number of optimizer iterations.
- ##### **`convergence_minimum_value`**

  (`float`, default: `1e-6` ) –

  Convergence threshold for early stopping.
- ##### **`convergence_window_size`**

  (`int`, default: `10` ) –

  Window size for convergence check.
- ##### **`initialization`**

  (`('center_geometry', 'center_moments')`, default: `"center_geometry"` ) –

  Initial transform mapping `fixed` to `moving` coordinates, applied before optimization:

  - `"center_geometry"`: aligns image centers.
  - `"center_moments"`: aligns centers of mass.
  - `None`: uses the identity transform.
- ##### **`optimizer_weights`**

  (`list of float`, default: `None` ) –

  Per-parameter weights applied on top of auto-estimated scales via `SetOptimizerWeights()`. If not provided, no additional weighting is applied. The weight for each parameter is multiplied into the effective step size: `0` freezes a parameter, values in `(0, 1)` slow it down, `1` leaves it unchanged. For the 3D Euler transform the order is `[angleX, angleY, angleZ, tx, ty, tz]`; to disable rotations around x and y use `[0, 0, 1, 1, 1, 1]`.
- ##### **`use_multi_resolution`**

  (`bool`, default: `False` ) –

  Whether to use a multi-resolution pyramid during registration.
- ##### **`shrink_factors`**

  (`sequence of int`, default: `(6, 2, 1)` ) –

  Downsampling factor at each pyramid level, from coarsest to finest. Only used when `use_multi_resolution=True`.
- ##### **`smoothing_sigmas`**

  (`sequence of int`, default: `(6, 2, 1)` ) –

  Gaussian smoothing sigma (in voxels) at each pyramid level, from coarsest to finest. Only used when `use_multi_resolution=True`.
- ##### **`resample_interpolation`**

  (`('linear', 'bspline')`, default: `"linear"` ) –

  Interpolation method used for the final resample step.
- ##### **`fill_value`**

  (`float`, default: `None` ) –

  Fill value for voxels outside each moving volume's field of view after resampling. If not provided, defaults to that volume's minimum value.
- ##### **`show_progress`**

  (`bool`, default: `True` ) –

  Whether to display a progress bar while registering volumes.
- ##### **`progress_reporter`**

  (`VolumewiseProgressReporter`, default: `None` ) –

  Thread-safe reporter notified whenever one frame completes. If not provided, no per-frame callback is used.
- ##### **`abort_event`**

  (`Event`, default: `None` ) –

  Cooperative cancellation flag shared across frames.
- ##### **`keep_diagnostics`**

  (`bool`, default: `False` ) –

  Whether to keep per-frame registration diagnostics on the result. See [`register_volumewise`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volumewise> "<span class=\"doc doc-object-name doc-function-name\">register_volumewise</span>") for the full description.

Returns:

- `DataArray` –

  Registered data with the same coordinates as the input, its attributes, and motion metadata added in `attrs["reference_time"]` and `attrs["motion_params"]`. See [`register_volumewise`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volumewise> "<span class=\"doc doc-object-name doc-function-name\">register_volumewise</span>").

Examples:

```pycon
>>> data.fusi.register.volumewise(reference_time=0)
>>> data.fusi.register.volumewise(reference_time=0, transform="translation")
>>> fixed = data.isel(time=slice(0, 10)).mean("time")
>>> data.fusi.register.volumewise(fixed=fixed)
```

### FUSIScaleAccessor

Accessor for scaling operations on fUSI data.

This accessor provides various scaling transformations commonly used in functional ultrasound imaging analysis.

Parameters:

- #### **`xarray_obj`**

  (`DataArray`) –

  The DataArray to wrap.

Examples:

```pycon
>>> import xarray as xr
>>> data = xr.DataArray([1, 10, 100, 1000])
>>> data.fusi.scale.db(factor=20)
<xarray.DataArray (dim_0: 4)>
array([-60., -40., -20.,   0.])
```

Methods:

- **`db`** –

  Convert data to decibel scale relative to maximum value.
- **`log`** –

  Apply natural logarithm to data.
- **`power`** –

  Apply power scaling to data.

#### db

```python
db(factor: int | None = None) -> DataArray
```

Convert data to decibel scale relative to maximum value.

Parameters:

- ##### **`factor`**

  (`int`, default: `None` ) –

  Scaling factor for decibel conversion. Use 10 for power quantities, 20 for amplitude quantities. If not provided, defaults to 20 for complex-valued (typically beamformed IQ signals) data and 10 otherwise (typically power Doppler signals).

Returns:

- `DataArray` –

  Data in decibel scale. Values are in range `[factor * log(min/max), 0]` dB.

> [!NOTE]
>
> **Notes**
>
> Warnings are suppressed for zero/negative values, which are set to `-inf`.
>
> If the input data is backed by Dask (lazily loaded), the global maximum is computed eagerly when this method is called. This avoids re-triggering a full array scan on each frame access (e.g. during napari playback), at the cost of a one-time upfront computation.

Examples:

```pycon
>>> data = xr.DataArray([1, 10, 100, 1000])
>>> data.fusi.scale.db(factor=20)
<xarray.DataArray (dim_0: 4)>
array([-60., -40., -20.,   0.])
```

#### log

```python
log() -> DataArray
```

Apply natural logarithm to data.

Returns:

- `DataArray` –

  Natural logarithm of the data.

Examples:

```pycon
>>> import numpy as np
>>> data = xr.DataArray([1, np.e, np.e**2])
>>> data.fusi.scale.log()
<xarray.DataArray (dim_0: 3)>
array([0., 1., 2.])
```

#### power

```python
power(exponent: float = 0.5) -> DataArray
```

Apply power scaling to data.

Parameters:

- ##### **`exponent`**

  (`float`, default: `0.5` ) –

  Power exponent to apply. Default is 0.5 (square root). Use 2.0 for squaring, etc.

Returns:

- `DataArray` –

  Power-scaled data.

Examples:

```pycon
>>> data = xr.DataArray([1, 4, 9, 16])
>>> data.fusi.scale.power(exponent=0.5)  # Square root
<xarray.DataArray (dim_0: 4)>
array([1., 2., 3., 4.])
```

### create\_voxeldata

```python
create_voxeldata(
    data: ArrayLike | Array,
    *,
    dims: Sequence[str],
    extra_coords: Mapping[str, ArrayLike | DataArray]
    | None = None,
    time: ArrayLike | DataArray | None = None,
    pose: ArrayLike | DataArray | None = None,
    k: ArrayLike | DataArray | None = None,
    j: ArrayLike | DataArray | None = None,
    i: ArrayLike | DataArray | None = None,
    dt: float | None = None,
    t0: float | ArrayLike = 0.0,
    volume_acquisition_reference: VolumeAcquisitionReference = "start",
    volume_acquisition_duration: float | None = None,
    spacing: Sequence[float] | None = None,
    origin: Sequence[float] | None = None,
    direction: ArrayLike | None = None,
    voxel_to_world: ArrayLike | None = None,
    transforms: Mapping[str, ArrayLike] | None = None,
    units: str = "mm",
    name: str | None = None,
    attrs: dict[str, Any] | None = None,
) -> DataArray
```

Build a VoxelData array from a raw array.

Parameters:

- #### **`data`**

  (`ArrayLike or Array`) –

  Raw array.
- #### **`dims`**

  (`sequence[str]`) –

  Input dimension names. Core dimensions are:

  - `i`/`j`/`k`: native voxel dimensions,
  - `pose`: probe pose dimension,
  - `time`: time dimension.

  Any other extra dimensions are allowed. The returned DataArray will have spatial dimensions reordered to trailing `(k, j, i)`. Leading dimensions retain their relative order; canonicalization is optional.
- #### **`extra_coords`**

  (`mapping[str, ArrayLike or DataArray]`, default: `None` ) –

  Coordinates for dimensions other than `time`, `k`, `j`, and `i`.
- #### **`time`**

  (`ArrayLike or DataArray`, default: `None` ) –

  Floating coordinates for the `time` dimension. A named DataArray may depend on `time` and any additional nonspatial dimensions, independently of geometry. Select all timestamp dependencies before using a shared-time analysis. For sequential probe acquisitions, a 2D `(n_time, npose)` array supplies timestamps per pose, including when every pose has the same affine. Its pose axis must match the length of `pose` in `dims`. Select a pose before selecting by time label.
- #### **`pose`**

  (`ArrayLike or DataArray`, default: `None` ) –

  Unique labels for the `pose` dimension, of any type and in any order. If not provided, `0, 1, ..., npose - 1` are used. Saving poses as NIfTI chunks requires non-negative integers.
- #### **`k`**

  (`ArrayLike or DataArray`, default: `None` ) –

  Integer native voxel coordinates for the corresponding voxel dimensions. If not provided, dense zero-based coordinates are generated.
- #### **`j`**

  (`ArrayLike or DataArray`, default: `None` ) –

  Integer native voxel coordinates for the corresponding voxel dimensions. If not provided, dense zero-based coordinates are generated.
- #### **`i`**

  (`ArrayLike or DataArray`, default: `None` ) –

  Integer native voxel coordinates for the corresponding voxel dimensions. If not provided, dense zero-based coordinates are generated.
- #### **`dt`**

  (`float`, default: `None` ) –

  Time spacing in seconds, used when `time` is not provided. For multi-pose arrays, `dt` is shared across poses.
- #### **`t0`**

  (`float or ArrayLike`, default: `0.0` ) –

  First time coordinate value when `dt` is used. For multi-pose arrays, a 1D `t0` with one value per pose generates a pose-dependent `(time, pose)` time coordinate using the shared `dt`.
- #### **`volume_acquisition_reference`**

  (`('start', 'center', 'end')`, default: `"start"` ) –

  Time reference stored on generated `time` coordinates.
- #### **`volume_acquisition_duration`**

  (`float`, default: `None` ) –

  Acquisition duration stored on generated `time` coordinates. If not provided, it defaults to `dt` for a plain 1D `time` coordinate, or to the smallest nonzero gap between `t0` values for a pose-dependent `(time, pose)` coordinate—`dt` there is the repetition period between successive samples of the *same* pose, not one pose's own acquisition time. Poses sharing the same `t0` (e.g. a stacked-linear-probe pose acquired simultaneously with another) don't count toward the gap.
- #### **`spacing`**

  (`sequence[float]`, default: `None` ) –

  World spacing in `k/j/i` order. Mutually exclusive with `voxel_to_world`. Describes a single grid, so it cannot be used with a `pose` dimension.
- #### **`origin`**

  (`sequence[float]`, default: `None` ) –

  World origin in `z/y/x` order. If not provided, ConfUSIus probe defaults are used.
- #### **`direction`**

  (`ArrayLike`, default: `None` ) –

  3x3 direction matrix in world `z/y/x` row and voxel `k/j/i` column order.
- #### **`voxel_to_world`**

  (`ArrayLike`, default: `None` ) –

  4x4 homogeneous affine in world `z/y/x` row and voxel `k/j/i` column order, or an `(npose, 4, 4)` stack with one affine per pose. Mutually exclusive with `spacing`, `origin`, and `direction`.
- #### **`transforms`**

  (`mapping[str, ArrayLike]`, default: `None` ) –

  Space transforms stored on the VoxelData index, keyed by target space name: each entry maps world space to the space named by its key.
- #### **`units`**

  (`str`, default: `"mm"` ) –

  Physical unit shared by every derived world coordinate.
- #### **`name`**

  (`str`, default: `None` ) –

  DataArray name.
- #### **`attrs`**

  (`dict`, default: `None` ) –

  DataArray attributes.

Returns:

- `DataArray` –

  VoxelData array with native voxel dimensions and world coordinates.

Raises:

- `TypeError` –

  If voxel coordinates `k`, `j`, or `i` do not have an integer dtype.
- `ValueError` –

  If `dims` uses world `z`/`y`/`x` names instead of native voxel names, if a stacked `voxel_to_world` has missing or incompatible geometry dimensions, or if dimensions, coordinates, geometry, timing, or VoxelData validation otherwise fail.

### db\_scale

```python
db_scale(
    data: DataArray, factor: int | None = None
) -> DataArray
```

Convert data to decibel scale relative to maximum value.

Parameters:

- #### **`data`**

  (`DataArray`) –

  Input `DataArray`.
- #### **`factor`**

  (`int`, default: `None` ) –

  Scaling factor for decibel conversion. Use 10 for power quantities, 20 for amplitude quantities. If not provided, defaults to 20 for complex-valued (typically beamformed IQ signals) data and 10 otherwise (typically power Doppler signals).

Returns:

- `DataArray` –

  Data in decibel scale. Values are in range `[factor * log(min/max), 0]` dB.

> [!NOTE]
>
> **Notes**
>
> Warnings are suppressed for zero/negative values, which are set to `-inf`.
>
> If the input data is backed by Dask (lazily loaded), the global maximum is computed eagerly when this function is called. This avoids re-triggering a full array scan on each frame access (e.g. during napari playback), at the cost of a one-time upfront computation.

Examples:

```pycon
>>> import xarray as xr
>>> import numpy as np
>>> data = xr.DataArray([1, 10, 100, 1000])
>>> db_scale(data, factor=20)
```

### log\_scale

```python
log_scale(data: DataArray) -> DataArray
```

Apply natural logarithm to data.

Parameters:

- #### **`data`**

  (`DataArray`) –

  Input data array.

Returns:

- `DataArray` –

  Natural logarithm of the data.

> [!NOTE]
>
> **Notes**
>
> Warnings are suppressed for zero/negative values, which are set to `-inf/nan`.

Examples:

```pycon
>>> import xarray as xr
>>> import numpy as np
>>> data = xr.DataArray([1, np.e, np.e**2])
>>> log_scale(data)
```

### power\_scale

```python
power_scale(
    data: DataArray, exponent: float = 0.5
) -> DataArray
```

Apply power scaling to data.

Parameters:

- #### **`data`**

  (`DataArray`) –

  Input data array.
- #### **`exponent`**

  (`float`, default: `0.5` ) –

  Power exponent to apply. Default is 0.5 (square root). Use 2.0 for squaring, etc.

Returns:

- `DataArray` –

  Power-scaled data.

Examples:

```pycon
>>> import xarray as xr
>>> data = xr.DataArray([1, 4, 9, 16])
>>> power_scale(data, exponent=0.5)  # Square root
```
