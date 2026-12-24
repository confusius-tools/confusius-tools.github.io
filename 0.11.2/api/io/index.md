# `confusius.io`

## io

Loading and saving utilities for fUSI data.

Modules:

- **`atlas`** –

  Zarr save/load for atlas Datasets.
- **`autc`** –

  Utilities for loading and converting AUTC DAT files.
- **`echoframe`** –

  Utilities for loading EchoFrame DAT files.
- **`iconeus_raw`** –

  Utilities for loading Iconeus RAW beamformed IQ files.
- **`loadsave`** –

  Generic file loading and saving dispatcher.
- **`nifti`** –

  Utilities for loading and saving NIfTI files.
- **`scan`** –

  Utilities for loading Iconeus SCAN files.
- **`utils`** –

  Miscellaneous I/O utility functions.

Classes:

- **`AUTCDAT`** –

  Beamformed IQ data stored in AUTC DAT format.
- **`AUTCDATsLoader`** –

  Load a beamformed IQ acquisition from a set of AUTC DAT files.
- **`EchoFrameMetadata`** –

  Metadata extracted from an EchoFrame MAT file.
- **`IconeusRawMetadata`** –

  Metadata extracted from an Iconeus HRAW file.

Functions:

- **`check_path`** –

  Resolve full path and check its type.
- **`convert_autc_dats_to_zarr`** –

  Convert AUTC DAT files to a Zarr store readable by `confusius.io.load`.
- **`convert_from_nifti`** –

  Convert an in-memory NiBabel NIfTI image to a VoxelData array.
- **`convert_to_nifti`** –

  Convert a VoxelData array to a NiBabel NIfTI image and fUSI-BIDS metadata.
- **`load`** –

  Load a VoxelData array from file, dispatching by extension.
- **`load_atlas`** –

  Load an atlas Dataset from a Zarr store.
- **`load_bps`** –

  Load a BPS file and return its brain-to-lab affine.
- **`load_echoframe_dat`** –

  Load an EchoFrame DAT file as a lazy, ConfUSIus-ordered DataArray.
- **`load_echoframe_metadata`** –

  Load acquisition metadata from an EchoFrame MAT file.
- **`load_iconeus_raw`** –

  Load an Iconeus RAW file as a lazy, ConfUSIus-ordered DataArray.
- **`load_iconeus_raw_metadata`** –

  Load acquisition metadata from an Iconeus HRAW file.
- **`load_nifti`** –

  Load a NIfTI file as a lazy VoxelData array.
- **`load_scan`** –

  Load an Iconeus SCAN file as a lazy VoxelData array.
- **`save`** –

  Save a VoxelData array to file, dispatching by extension.
- **`save_atlas`** –

  Save an atlas Dataset to a Zarr store, bundling its region meshes.
- **`save_nifti`** –

  Save a VoxelData array to NIfTI format.

### AUTCDAT

Beamformed IQ data stored in AUTC DAT format.

Parameters:

- #### **`path`**

  (`str or Path`) –

  Path to the AUTC DAT file.
- #### **`n_header_items`**

  (`int`, default: `10` ) –

  Number of header items to read from each block.
- #### **`header_dtype`**

  (`dtype_like`, default: `numpy.int32` ) –

  Data type used for header fields.
- #### **`data_dtype`**

  (`dtype_like`, default: `numpy.complex64` ) –

  Data type used for data fields.

Attributes:

- **`path`** (`Path`) –

  Resolved path to the AUTC DAT file.
- **`shape`** (`tuple[int, int, int, int]`) –

  Shape of the data in the AUTC DAT file in the format `(blocks, x, z, frames)`.
- **`n_blocks`** (`int`) –

  Number of frame blocks in the AUTC DAT file.
- **`n_frames_per_block`** (`int`) –

  Number of frames per block in the AUTC DAT file.
- **`acquisition_block_indices`** (`ndarray`) –

  Array of acquisition block indices contained in the AUTC DAT file.

#### acquisition\_block\_indices

```python
acquisition_block_indices: NDArray
```

Acquisition-wide frame indices contained in this AUTC DAT file.

Returns:

- `ndarray` –

  Array of acquisition block indices.

#### n\_blocks

```python
n_blocks: int
```

Number of frame blocks in this AUTC DAT file.

Returns:

- `int` –

  Number of blocks.

#### n\_frames\_per\_block

```python
n_frames_per_block: int
```

Number of frames per block in this AUTC DAT file.

Returns:

- `int` –

  Number of frames per block.

#### shape

```python
shape: tuple[int, int, int, int]
```

Shape of the data in this AUTC DAT file.

Returns:

- `tuple[int, int, int, int]` –

  Tuple of the form `(blocks, x, z, frames)`.

### AUTCDATsLoader

Load a beamformed IQ acquisition from a set of AUTC DAT files.

Parameters:

- #### **`root`**

  (`str or Path`) –

  Path to the root directory containing the AUTC DAT files.
- #### **`pattern`**

  (`str`, default: `"bf*part*.dat"` ) –

  Glob pattern used to search for AUTC DAT files inside `root`.
- #### **`show_progress`**

  (`bool`, default: `True` ) –

  Whether to show progress during file indexing. If `False`, no progress bars are displayed.
- #### **`progress`**

  (`Progress`, default: `None` ) –

  External `rich.progress.Progress` instance to add tasks to. If provided and `show_progress` is `True`, a task will be added to this `rich.progress.Progress` instance instead of creating a new progress bar with `rich.progress.track`.
- #### **`track_kwargs`**

  (`dict`, default: `None` ) –

  Additional keyword arguments to pass to `rich.progress.track` if using internal progress tracking (only used if `show_progress` is `True` and `progress` is `None`).

Attributes:

- **`root`** (`Path`) –

  Resolved path to the root directory.
- **`pattern`** (`str`) –

  Glob pattern used for file searching.
- **`dats`** (`dict[Path, AUTCDAT]`) –

  Dictionary mapping AUTC DAT file paths to `AUTCDAT` instances.
- **`block_index_to_file`** (`dict[int, Path]`) –

  Mapping from block indices to their corresponding file paths.

#### blocks

```python
blocks: NDArray
```

List of all blocks available in the acquisition.

Returns:

- `ndarray` –

  Sorted array of all available block indices.

#### dtype

```python
dtype: dtype
```

Data type of the arrays in the AUTC DAT files.

Returns:

- `dtype` –

  Data type of the stored arrays.

#### shape

```python
shape: tuple[int, int, int, int]
```

Shape of the complete dataset across all AUTC DAT files.

Returns:

- `tuple[int, int, int, int]` –

  Shape in the format `(n_blocks, n_x, n_z, n_frames)`.

### EchoFrameMetadata

Bases: `TypedDict`

Metadata extracted from an EchoFrame MAT file.

Uses fUSI-BIDS compliant field names for consistency with the BIDS specification.

Attributes:

- **`lateral_coords`** (`ndarray`) –

  Lateral coordinates in millimeters, cropped if the sequence uses ROI cropping.
- **`axial_coords`** (`ndarray`) –

  Axial (depth) coordinates in millimeters, cropped if the sequence uses ROI cropping.
- **`transmit_frequency`** (`float`) –

  Central frequency of the ultrasound probe in hertz.
- **`probe_number_of_elements`** (`int`) –

  Number of probe transducer elements.
- **`probe_pitch`** (`float`) –

  Inter-element pitch of the probe in millimeters.
- **`beamforming_sound_velocity`** (`float`) –

  Speed of sound in meters per second used during beamforming.
- **`plane_wave_angles`** (`ndarray`) –

  Angles at which tilted plane waves are emitted in degrees.
- **`compound_sampling_frequency`** (`float`) –

  Sampling frequency of the compounded frames in hertz.
- **`pulse_repetition_frequency`** (`float`) –

  Single plane wave pulse repetition frequency in hertz.
- **`beamforming_method`** (`str`) –

  Beamforming method used (e.g. `"DAS"`).
- **`n_volumes_per_block`** (`int`) –

  Number of volumes per acquisition block.

### IconeusRawMetadata

Bases: `TypedDict`

Metadata extracted from an Iconeus HRAW file.

Attributes:

- **`size_x`** (`int`) –

  Number of lateral samples.
- **`size_y`** (`int`) –

  Number of elevation samples.
- **`size_z`** (`int`) –

  Number of axial (depth) samples.
- **`n_compound`** (`int`) –

  Number of compounded images per frame.
- **`n_frames_per_block`** (`int`) –

  Number of frames per acquisition block.
- **`n_blocks`** (`int`) –

  Number of acquisition blocks.
- **`lateral_spacing`** (`float`) –

  Lateral voxel spacing in millimeters.
- **`elevation_spacing`** (`float`) –

  Elevation voxel spacing in millimeters.
- **`axial_spacing`** (`float`) –

  Axial (depth) voxel spacing in millimeters.
- **`depth_near`** (`float`) –

  Near imaging depth in millimeters.
- **`depth_far`** (`float`) –

  Far imaging depth in millimeters.
- **`transmit_frequency`** (`float`) –

  Central transmit frequency in hertz.
- **`pulse_repetition_frequency`** (`float`) –

  Pulse repetition frequency in hertz.
- **`beamforming_sound_velocity`** (`float`) –

  Speed of sound in meters per second used during beamforming.
- **`frame_rate`** (`float`) –

  Frame rate of the stored (compounded) frames in hertz.
- **`plane_wave_angles`** (`ndarray`) –

  Angles at which tilted plane waves are emitted in degrees.
- **`receive_aperture`** (`ndarray`) –

  Receive aperture samples.
- **`compound`** (`bool`) –

  Whether the stored frames are compounded images.
- **`is_legacy_format`** (`bool`) –

  Whether the payload is preceded by the legacy 117-byte header.
- **`acquisition_mode`** (`str`) –

  Iconeus acquisition mode (e.g. `"2Dscan"`).

### check\_path

```python
check_path(
    path: Path | str | Any,
    label: str = "path",
    type: Literal["file", "dir"] | None = None,
) -> Path
```

Resolve full path and check its type.

Parameters:

- #### **`path`**

  (`str or Path`) –

  Path to check validity.
- #### **`label`**

  (`str`, default: `"path"` ) –

  Name of the variable passed to `check_path`, used in the error message.
- #### **`type`**

  (`('file', 'dir')`, default: `"file"` ) –

  Type of path to check for. If `"file"`, checks that the path is a file. If `"dir"`, checks that the path is a directory. If not provided, no type check is performed, meaning the path may not exist.

Returns:

- `Path` –

  If successful, the path resolved to its full path.

Raises:

- `TypeError` –

  If `path` cannot be cast to pathlib.Path.
- `ValueError` –

  If type is not `None` and the path is not of the correct type.

### convert\_autc\_dats\_to\_zarr

```python
convert_autc_dats_to_zarr(
    dats_root: str | Path,
    output_path: str | Path,
    spacing: Sequence[float],
    origin: Sequence[float] | None = None,
    dats_pattern: str = "bf*part*.dat",
    frames_per_chunk: int | None = None,
    chunks_per_shard: int | None = None,
    batch_size: int = 100,
    overwrite: bool = False,
    zarr_kwargs: dict[str, Any] | None = None,
    transmit_frequency: float | None = None,
    probe_n_elements: int | None = None,
    probe_pitch: float | None = None,
    beamforming_sound_velocity: float | None = None,
    plane_wave_angles: ArrayLike | None = None,
    compound_sampling_frequency: float | None = None,
    pulse_repetition_frequency: float | None = None,
    beamforming_method: str | None = None,
    skip_first_blocks: int = 0,
    skip_last_blocks: int = 0,
    block_times: ArrayLike | None = None,
    show_progress: bool = True,
    progress: Optional[Progress] = None,
    track_kwargs: dict[str, Any] | None = None,
) -> Group
```

Convert AUTC DAT files to a Zarr store readable by `confusius.io.load`.

Beamformed IQ data is converted to a Zarr group with an `iq` array of shape `(time, k, j, i)` chunked along the first dimension. Voxel-to-world geometry is stored as `attrs["voxel_to_world"]` on the `iq` array rather than dense `z`/`y`/`x` coordinate arrays, matching [`confusius.io.save`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save> "<span class=\"doc doc-object-name doc-function-name\">save</span>")'s Zarr convention. Load the result with [`confusius.io.load`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load> "<span class=\"doc doc-object-name doc-function-name\">load</span>") to get a VoxelData array.

Parameters:

- #### **`dats_root`**

  (`str or Path`) –

  Path to the directory containing AUTC DAT files.
- #### **`output_path`**

  (`str or Path`) –

  Path where the Zarr group will be saved.
- #### **`spacing`**

  (`sequence[float]`) –

  World voxel spacing in `(k, j, i)` order (elevation, axial/depth, lateral), in millimeters. AUTC's own file data carries no physical calibration for any axis (see the Notes section for the elevation placeholder), so this must always be supplied explicitly.
- #### **`origin`**

  (`sequence[float]`, default: `None` ) –

  World position of voxel index 0 in `(z, y, x)` order (elevation, depth, lateral), in millimeters in the probe-relative coordinate system (origin at the center of the probe face). If not provided, defaults to the same probe-centered/surface-referenced convention as [`create_voxeldata`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.create_voxeldata> "<span class=\"doc doc-object-name doc-function-name\">create_voxeldata</span>"): elevation and lateral centered on the probe, depth referenced to the probe surface.
- #### **`dats_pattern`**

  (`str`, default: `"bf*part*.dat"` ) –

  Glob pattern used to search for AUTC DAT files inside `dats_root`.
- #### **`frames_per_chunk`**

  (`int`, default: `None` ) –

  Number of frames to include in each Zarr chunk. If not provided, defaults to the number of frames per block in the AUTC DAT files.
- #### **`chunks_per_shard`**

  (`int`, default: `None` ) –

  Number of chunks to bundle into each shard. If provided, enables Zarr sharding to reduce the number of files on disk. If not provided, sharding is disabled.
- #### **`batch_size`**

  (`int`, default: `100` ) –

  Number of blocks to process in each batch.
- #### **`overwrite`**

  (`bool`, default: `False` ) –

  Whether to overwrite existing Zarr group at the output path.
- #### **`zarr_kwargs`**

  (`dict`, default: `None` ) –

  Additional keyword arguments to pass to `zarr.create_array` for the main data array.
- #### **`transmit_frequency`**

  (`float`, default: `None` ) –

  Central frequency of the ultrasound probe in hertz.
- #### **`probe_n_elements`**

  (`int`, default: `None` ) –

  Number of probe transducers.
- #### **`probe_pitch`**

  (`float`, default: `None` ) –

  Inter-element pitch of the probe in millimeters.
- #### **`beamforming_sound_velocity`**

  (`float`, default: `None` ) –

  Speed of sound in meters per second.
- #### **`plane_wave_angles`**

  (`array_like`, default: `None` ) –

  Angles at which tilted plane waves are emitted in degrees.
- #### **`compound_sampling_frequency`**

  (`float`, default: `None` ) –

  Sampling frequency of the compounded frames in hertz.
- #### **`pulse_repetition_frequency`**

  (`float`, default: `None` ) –

  Pulse repetition frequency in hertz.
- #### **`beamforming_method`**

  (`str`, default: `None` ) –

  Beamforming method used (e.g. `"DAS"`).
- #### **`skip_first_blocks`**

  (`int`, default: `0` ) –

  Number of blocks to skip from the beginning of the acquisition. This is useful when the first blocks are known to be corrupted or unusable.
- #### **`skip_last_blocks`**

  (`int`, default: `0` ) –

  Number of blocks to skip from the end of the acquisition. This is useful when the last blocks are known to be corrupted or unusable.
- #### **`block_times`**

  (`(n_blocks_after_skip,) array_like`, default: `None` ) –

  Start time of each IQ block in seconds, for the retained blocks only. If provided, individual volume times will be computed and stored as a time coordinate. Requires `compound_sampling_frequency` to be provided. If not provided, time coordinate will be computed based on `compound_sampling_frequency` or set to frame indices.
- #### **`show_progress`**

  (`bool`, default: `True` ) –

  Whether to show progress during conversion. If `False`, no progress bars are displayed.
- #### **`progress`**

  (`Progress`, default: `None` ) –

  External `rich.progress.Progress` instance to add tasks to. If provided and `show_progress` is `True`, a task will be added to this `rich.progress.Progress` instance instead of creating a new progress bar with `rich.progress.track`.
- #### **`track_kwargs`**

  (`dict`, default: `None` ) –

  Additional keyword arguments to pass to `rich.progress.track` if using internal progress tracking (only used if `show_progress` is `True` and `progress` is `None`).

Returns:

- `Group` –

  The created Zarr group containing the `iq` data array and coordinate arrays.

Raises:

- `ValueError` –

  If `spacing` or `origin` does not have length 3, or if `block_times` is provided without `compound_sampling_frequency`.

> [!NOTE]
>
> **Notes**
>
> Load the output with [`confusius.io.load`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load> "<span class=\"doc doc-object-name doc-function-name\">load</span>"), which rebuilds the `VoxelToWorldIndex` and world coordinates from `attrs["voxel_to_world"]`::
>
> ```text
> import confusius as cf
> iq = cf.io.load("output.zarr")
> ```
>
> The group also follows Xarray conventions, but [`xarray.open_zarr`](<https://docs.xarray.dev/en/stable/generated/xarray.open_zarr.html#xarray.open_zarr>) returns plain `k`/`j`/`i` arrays that are not VoxelData.
>
> Metadata attributes (e.g., `transmit_frequency`, `beamforming_sound_velocity`) are stored on the `iq` DataArray (accessible via `iq.attrs`), consistent with how reduction functions return DataArrays with attributes.
>
> The group contains:
>
> - `iq`: The main data array with dimensions `(time, k, j, i)`. Voxel-to-world geometry is stored as `attrs["voxel_to_world"]`/`attrs["voxel_to_world_units"]` rather than dense `z`/`y`/`x` coordinate arrays.
> - `time`: Time coordinate array.
> - `k`: Elevation voxel coordinate array (always `[0]` for 2D data).
> - `j`: Axial (depth) voxel coordinate array.
> - `i`: Lateral voxel coordinate array.
>
> Spatial coordinates (`z`, `y`, `x`) follow the ConfUSIus probe-relative coordinate system: world distances in millimeters along each voxel axis, with the origin at the center of the probe face. Unlike EchoFrame data (where coordinates are embedded in the metadata file), AUTC's own file data carries no physical calibration for any axis, so `spacing` must always be supplied by the caller -- there is no meaningful default.
>
> Correctly computing elevation (`spacing[0]`) spacing requires the elevation beam width, which itself needs the elevation aperture and elevation focus; that computation isn't implemented here, so pass `spacing[0]` explicitly if that information is known, or an intentional placeholder (e.g. `0.4`) otherwise.

### convert\_from\_nifti

```python
convert_from_nifti(
    img: Nifti1Image | Nifti2Image,
    chunks: int | tuple[int, ...] | str | None = "auto",
    *,
    coordinate_affine: Literal[
        "auto", "sform", "qform"
    ] = "auto",
    sidecar: dict[str, Any] | None = None,
) -> DataArray
```

Convert an in-memory NiBabel NIfTI image to a VoxelData array.

This is the image-based counterpart to `load_nifti`, which opens the file, reads its BIDS JSON sidecars, and delegates to this function. It reads directly from an already-constructed `nibabel.Nifti1Image`/`nibabel.Nifti2Image` instance instead of a path, and never looks for a sidecar on disk: sidecar metadata is used only when passed through `sidecar`. Useful for interoperating with libraries such as `nilearn` that hand back NIfTI images rather than file paths.

An image backed by a file on disk (e.g. from `nibabel.load`, whose `img.dataobj` is a NiBabel `ArrayProxy`) stays lazy, including images with slope/intercept scaling. Voxel data is read when the returned array is computed, so the file must remain available until then.

Parameters:

- #### **`img`**

  (`Nifti1Image or Nifti2Image`) –

  In-memory NiBabel NIfTI image.
- #### **`chunks`**

  (`int or tuple[int, ...] or str or None`, default: `"auto"` ) –

  How to chunk the array. Must be one of the following forms.

  - A blocksize like `1000`.
  - A blockshape like `(1000, 1000)`.
  - Explicit sizes of all blocks along all dimensions like `((1000, 1000,   500), (400, 400))`.
  - A size in bytes, like `"100 MiB"` which will choose a uniform block-like shape.
  - The word `"auto"` to use the disk-order chunking described in `load_nifti` for file-backed images. Dask chooses chunk sizes for in-memory arrays.
  - `-1` or `None` as a blocksize indicate the size of the corresponding dimension.
- #### **`coordinate_affine`**

  (`('auto', 'sform', 'qform')`, default: `"auto"` ) –

  Header affine to use as the primary coordinate-defining geometry.

  - `"auto"` prefers sform when both sform and qform are valid, and falls back to qform when only qform is valid.
  - `"sform"` forces the sform to define the in-memory coordinate geometry.
  - `"qform"` forces the qform to define the in-memory coordinate geometry.

  The non-selected valid header affine is still preserved in `data_array.vd.transforms` as a world-to-world transform.
- #### **`sidecar`**

  (`dict[str, Any]`, default: `None` ) –

  Metadata using fUSI-BIDS field names and units, as returned by `convert_to_nifti` or read from a BIDS JSON sidecar. Entries override header-derived attributes and feed timing and extra-dimension reconstruction. When `SliceTiming` is supplied without `SliceEncodingDirection`, the header's slice axis gives the order of increasing slice index. If no sidecar is provided, only the NIfTI header is used.

Returns:

- `DataArray` –

  VoxelData array with voxel-space dimensions in ConfUSIus order (`k`, `j`, `i` plus optional `time`) and world coordinates `z`, `y`, `x`. Extra NIfTI axes precede these dimensions in their original file order.

Raises:

- `TypeError` –

  If `img` is not a `nibabel.Nifti1Image` or `nibabel.Nifti2Image`.
- `ValueError` –

  If the chunk specification or reconstructed VoxelData geometry is invalid, or if `coordinate_affine` is `"sform"` or `"qform"` and that form's code is zero in the header.

> [!NOTE]
>
> **Notes**
>
> When both `sform_code` and `qform_code` are 0, the header stores no orientation. Following the [NIfTI-1 standard](<https://github.com/NIFTI-Imaging/nifti_clib/blob/master/niftilib/nifti1.h>) ("method 1"), the voxel-to-world affine is then built from the voxel sizes alone: the first voxel sits at the origin and no axis is rotated or flipped. A warning is emitted. NiBabel's `img.affine`, used by nilearn and other NiBabel-based tools, follows SPM instead: it puts the central voxel at the origin and negates the x axis ([NiBabel's fall-back affine](<https://nipy.org/nibabel/nifti_images.html#the-fall-back-header-affine>)). World coordinates from ConfUSIus and from those tools therefore differ for such images.

Examples:

```pycon
>>> import nibabel as nib
>>> import numpy as np
>>> import confusius as cf
>>> img = nib.Nifti1Image(np.random.rand(64, 64, 32).astype(np.float32), np.eye(4))
>>> da = cf.io.convert_from_nifti(img)
>>> print(da.dims)
('k', 'j', 'i')
```

### convert\_to\_nifti

```python
convert_to_nifti(
    data_array: DataArray,
    nifti_version: NiftiVersion = 1,
    *,
    qform: str | None = None,
    sform: str | None = None,
    qform_code: int | None = None,
    sform_code: int | None = None,
    copy: bool = False,
) -> tuple[Nifti1Image | Nifti2Image, dict[str, Any]]
```

Convert a VoxelData array to a NiBabel NIfTI image and fUSI-BIDS metadata.

This is the no-file-I/O counterpart to `save_nifti`: it builds the same NIfTI header geometry, dtype, and pixdim as `save_nifti`, but returns the `nibabel.Nifti1Image`/`nibabel.Nifti2Image` object directly instead of writing a file and a BIDS JSON sidecar. Useful for interoperating with libraries such as `nilearn` that expect NIfTI image objects rather than file paths. The returned metadata carries sidecar-only information such as `SliceTiming` and extra-dimension names. Pass it as `sidecar` to `convert_from_nifti` to preserve that information.

Parameters:

- #### **`data_array`**

  (`DataArray`) –

  VoxelData array to convert.
- #### **`nifti_version`**

  (`(1, 2)`, default: `1` ) –

  NIfTI format version to use. Version 2 is a simple extension to support larger files and arrays with dimension sizes greater than 32,767.
- #### **`qform`**

  (`str`, default: `None` ) –

  Key in `data_array.vd.transforms` to write into the NIfTI qform. When not provided, `"qform"` is used if present; otherwise qform falls back to the coordinate-defining voxel geometry (`voxel_to_world`) directly.

  If the coordinate-defining affine contains shear, qform writing is disabled because the NIfTI qform cannot represent shear. In that case, the geometry is written to sform instead.
- #### **`sform`**

  (`str`, default: `None` ) –

  Key in `data_array.vd.transforms` to write into the NIfTI sform. When not provided, `"sform"` is used if present; otherwise sform also falls back to `voxel_to_world` directly (like qform), unless disabled via `sform_code=0` or `attrs["sform_code"] = 0`.
- #### **`qform_code`**

  (`int`, default: `None` ) –

  NIfTI qform code to write. When provided, takes precedence over `data_array.attrs["qform_code"]`. When not provided, the value from `attrs["qform_code"]` is used if present; otherwise defaults to `2` (`NIFTI_XFORM_ALIGNED_ANAT`).
- #### **`sform_code`**

  (`int`, default: `None` ) –

  NIfTI sform code to write. When provided, takes precedence over `data_array.attrs["sform_code"]`. When not provided, the value from `attrs["sform_code"]` is used if present; otherwise defaults to `2` (`NIFTI_XFORM_ALIGNED_ANAT`).
- #### **`copy`**

  (`bool`, default: `False` ) –

  Whether to copy the data into the returned image. If not copied, the image's data shares memory with a NumPy-backed `data_array`, so editing it in place (e.g. through `img.dataobj` or `img.get_fdata()`) also modifies `data_array`.

Returns:

- **`img`** ( `Nifti1Image or Nifti2Image` ) –

  In-memory NIfTI image with spacings, qform/sform, and units written to the header.
- **`metadata`** ( `dict[str, Any]` ) –

  JSON-serializable sidecar metadata using fUSI-BIDS field names and units.

Raises:

- `ValueError` –

  If the input is not valid VoxelData, has a `pose` dimension or any other geometry dimension (one affine per label), uses world units that a NIfTI header cannot declare (anything but `"m"`, `"mm"`, or `"um"`), exceeds NIfTI's dimension limit, or requests an invalid affine or transform code.

Examples:

```pycon
>>> import confusius as cf
>>> import numpy as np
>>> da = cf.xarray.create_voxeldata(
...     np.random.rand(10, 1, 32, 64),
...     dims=("time", "k", "j", "i"),
...     dt=0.5,
...     spacing=(0.4, 0.1, 0.1),
... )
>>> img, metadata = cf.io.convert_to_nifti(da)
```

### load

```python
load(
    path: str | Path,
    variable: str | None = None,
    **kwargs: Any,
) -> DataArray
```

Load a VoxelData array from file, dispatching by extension.

Supported formats:

- **NIfTI** (`.nii`, `.nii.gz`): loaded via [`load_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_nifti> "<span class=\"doc doc-object-name doc-function-name\">load_nifti</span>").
- **SCAN** (`.scan`): loaded via [`load_scan`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_scan> "<span class=\"doc doc-object-name doc-function-name\">load_scan</span>").
- **EchoFrame DAT** (`.dat`): loaded via [`load_echoframe_dat`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_echoframe_dat> "<span class=\"doc doc-object-name doc-function-name\">load_echoframe_dat</span>"). If no metadata path is provided, [`load_echoframe_dat`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_echoframe_dat> "<span class=\"doc doc-object-name doc-function-name\">load_echoframe_dat</span>") looks for `ScanParameters.mat` next to the DAT file.
- **Iconeus RAW** (`.raw`): loaded via [`load_iconeus_raw`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_iconeus_raw> "<span class=\"doc doc-object-name doc-function-name\">load_iconeus_raw</span>"). If no metadata path is provided, [`load_iconeus_raw`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_iconeus_raw> "<span class=\"doc doc-object-name doc-function-name\">load_iconeus_raw</span>") looks for the matching `.hraw` sidecar next to the RAW file.
- **Zarr** (`.zarr`): loaded via [`voxeldata.io.load_array`](<https://confusius.tools/voxeldata/latest/api/io/#voxeldata.io.load_array>). The store must have been written by [`save`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save> "<span class=\"doc doc-object-name doc-function-name\">save</span>") or VoxelData; for other Zarr stores, use [`xarray.open_zarr`](<https://docs.xarray.dev/en/stable/generated/xarray.open_zarr.html#xarray.open_zarr>) and build a VoxelData array with [`create_voxeldata`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.create_voxeldata> "<span class=\"doc doc-object-name doc-function-name\">create_voxeldata</span>").

Atlas-derived masks and annotations get their colormap and normalization back, since saving drops them.

Parameters:

- #### **`path`**

  (`str or Path`) –

  Local file path, or HTTP(S) URL to a Zarr store. URL query parameters apply to every metadata and chunk request. For local NIfTI files, a `{chunk}` placeholder in the filename loads matching integer chunks in numeric order along `pose`; see [`load_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_nifti> "<span class=\"doc doc-object-name doc-function-name\">load_nifti</span>").
- #### **`variable`**

  (`str`, default: `None` ) –

  Zarr only. Name of the variable to extract as a DataArray. Required for datasets with multiple data variables; a single variable is selected automatically. Omitting it for several variables loads the first one with a `FutureWarning`; ConfUSIus 0.12.0 will raise instead.
- #### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Additional keyword arguments forwarded to the underlying loader. Zarr defaults to storage-aligned Dask chunks (`chunks={}`); pass `chunks=None` for backend lazy indexing without Dask arrays.

Returns:

- `DataArray` –

  Loaded VoxelData array.

Raises:

- `ValueError` –

  If the file extension is not supported, or the Zarr store wasn't written by ConfUSIus or VoxelData or holds invalid geometry (as do unmigrated per-pose stores written by earlier versions).
- `KeyError` –

  If `variable` is not in the Zarr store.

Warns:

- `FutureWarning` –

  If a Zarr store keeps space transforms in the legacy `attrs["affines"]` format. They are loaded onto the index, without their former `world_to_` prefix. Upgrade the store with the migration script linked from the changelog.

> [!NOTE]
>
> **Notes**
>
> Gzip-compressed NIfTI files (`.nii.gz`) do not support true random access. Repeated lazy partial reads, such as per-frame loops, may decompress the file again for each independent Dask computation. If the file fits in memory, use `.compute()` for eager processing, or `.persist()` before many downstream Dask operations. For larger repeated random-access workloads, prefer Zarr or uncompressed `.nii`.

### load\_atlas

```python
load_atlas(path: str | Path, **kwargs: Any) -> Dataset
```

Load an atlas Dataset from a Zarr store.

The serialized structures are rebuilt into a [`StructuresDict`](<https://brainglobe.info/documentation/brainglobe-atlasapi/api/brainglobe_atlasapi.structure_class.StructuresDict.html#brainglobe_atlasapi.structure_class.StructuresDict>) in `attrs["structures"]`. The `cmap`/`norm` colormap objects dropped on save are rebuilt into `annotation.attrs` from `rgb_lookup`, and each ROI's `mesh_filename` is re-pointed at the meshes bundled under the store's `meshes/` subdirectory, so `get_meshes` works on the loaded atlas without the BrainGlobe cache. See the warning on [`save_atlas`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save_atlas> "<span class=\"doc doc-object-name doc-function-name\">save_atlas</span>") for meshes that were not bundled.

Parameters:

- #### **`path`**

  (`str or Path`) –

  Path to the Zarr store; must end with the `.zarr` suffix.
- #### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Additional keyword arguments forwarded to [`xarray.open_zarr`](<https://docs.xarray.dev/en/stable/generated/xarray.open_zarr.html#xarray.open_zarr>) by [`voxeldata.io.load_dataset`](<https://confusius.tools/voxeldata/latest/api/io/#voxeldata.io.load_dataset>).

Returns:

- `Dataset` –

  The loaded atlas Dataset, with `attrs["structures"]` rebuilt into a `StructuresDict`, `attrs["world_to_base"]` restored to a numpy affine or displacement-field DataArray, `cmap`/`norm` restored on `annotation.attrs`, and `mesh_filename` paths pointing at the bundled meshes.

Raises:

- `ValueError` –

  If `path` does not end with the `.zarr` suffix, or if the store was written by a ConfUSIus version older than 0.11 and has not been upgraded with the migration script linked from the changelog.

### load\_bps

```python
load_bps(bps_path: str | Path) -> NDArray[float64]
```

Load a BPS file and return its brain-to-lab affine.

BPS files are HDF5 sidecars produced by Iconeus' Brain Positioning System (BPS). They store a `BrainToLab` affine that maps Iconeus brain space coordinates `(x_brain, y_brain, z_brain, 1)` to Iconeus laboratory space coordinates `(x_lab, y_lab, z_lab, 1)` in meters.

Since SCAN files loaded by ConfUSIus have their laboratory space modified (see [World Space](<https://confusius.tools/0.11.2/user-guide/voxeldata/index.md#world-space>)), the `BrainToLab` affine is also modified to match the ConfUSIus-modified Iconeus laboratory space.

The Iconeus brain space isn't modified, as its units and intent are not declared by the BPS format.

Parameters:

- #### **`bps_path`**

  (`str or Path`) –

  Path to the BPS file (`.bps`).

Returns:

- `(4, 4) numpy.ndarray` –

  Affine mapping Iconeus brain space coordinates to the ConfUSIus-modified Iconeus laboratory space coordinates in millimeters.

**References**

1. Nouhoum, M., Ferrier, J., Osmanski, B.-F., Ialy-Radio, N., Pezet, S., Tanter, M., & Deffieux, T. (2021). A functional ultrasound brain GPS for automatic vascular-based neuronavigation. Scientific Reports, 11(1), 15197. https://doi.org/10.1038/s41598-021-94764-7

### load\_echoframe\_dat

```python
load_echoframe_dat(
    dat_path: str | Path,
    meta_path: str | Path | None = None,
    dat_dtype: DTypeLike = complex64,
    header_dtype: DTypeLike = uint64,
    n_header_items: int = 5,
) -> DataArray
```

Load an EchoFrame DAT file as a lazy, ConfUSIus-ordered DataArray.

Beamformed IQ data is loaded as a VoxelData array with voxel dimensions `(time, k, j, i)` and a voxel-to-world index deriving world coordinates `z`, `y`, `x`. Coordinates and acquisition metadata (e.g. `transmit_frequency`, `beamforming_sound_velocity`) are attached from the EchoFrame sequence parameter file. The `time` coordinate is computed from frame indices and the compound sampling frequency; callers with acquisition timestamps for each block should override it (e.g. via `data.assign_coords(time=...)`). Each chunk reopens a read-only memory map on its worker; in-place processing requires a copy.

Parameters:

- #### **`dat_path`**

  (`str or Path`) –

  Path to the EchoFrame DAT file containing beamformed IQ data.
- #### **`meta_path`**

  (`str or Path`, default: `None` ) –

  Path to the EchoFrame sequence parameter file (MAT v7.3 / HDF5 format). If not provided, looks for `ScanParameters.mat` next to `dat_path`, matching the filename EchoFrame's storage writer uses by convention.
- #### **`dat_dtype`**

  (`dtype_like`, default: `numpy.complex64` ) –

  Data type of the beamformed IQ data in the DAT file.
- #### **`header_dtype`**

  (`dtype_like`, default: `numpy.uint64` ) –

  Data type of the DAT file header.
- #### **`n_header_items`**

  (`int`, default: `5` ) –

  Number of items in the DAT file header.

Returns:

- `DataArray` –

  Lazy VoxelData array with dimensions `(time, k, j, i)`, where `k` is a singleton elevation dimension. Data is wrapped in a Dask array, chunked so that each chunk corresponds to one acquisition block's volumes; the size of each block is available in `data.chunks[0]`.

Raises:

- `ValueError` –

  If `meta_path` is not provided and no `ScanParameters.mat` file exists next to `dat_path`.

> [!NOTE]
>
> **Notes**
>
> Acquisition metadata is stored in `da.attrs`.

### load\_echoframe\_metadata

```python
load_echoframe_metadata(
    meta_path: str | Path,
) -> EchoFrameMetadata
```

Load acquisition metadata from an EchoFrame MAT file.

Parameters:

- #### **`meta_path`**

  (`str or Path`) –

  Path to the EchoFrame sequence parameter file (MAT v7.3 / HDF5 format).

Returns:

- `EchoFrameMetadata` –

  Dictionary containing the extracted metadata fields.

Raises:

- `FileNotFoundError` –

  If `meta_path` does not exist or is not a file.

### load\_iconeus\_raw

```python
load_iconeus_raw(
    raw_path: str | Path,
    meta_path: str | Path | None = None,
) -> DataArray
```

Load an Iconeus RAW file as a lazy, ConfUSIus-ordered DataArray.

Beamformed IQ data is loaded as a VoxelData array with voxel dimensions `(time, k, j, i)` and a voxel-to-world index deriving world coordinates `z`, `y`, `x`. Coordinates and acquisition metadata are attached from the HRAW sidecar. Acquisition blocks are preserved as Dask chunks: each chunk holds one block's frames, given by the per-block frame counts in `data.chunks[0]`. The `time` coordinate is theoretical: it is computed from frame indices and the HRAW frame rate, because RAW/HRAW files store no measured per-frame timestamps. Callers with acquisition timestamps should override it (e.g. via `data.assign_coords(time=...)`). Each chunk reopens a read-only memory map on its worker; in-place processing requires a copy.

Only compounded acquisitions stored as a single compound image per frame are supported. This is the layout used by standard Iconeus fUSI acquisitions.

Parameters:

- #### **`raw_path`**

  (`str or Path`) –

  Path to the Iconeus RAW file containing beamformed IQ data.
- #### **`meta_path`**

  (`str or Path`, default: `None` ) –

  Path to the Iconeus HRAW metadata sidecar. If not provided, looks for a file with the same stem and the `.hraw` suffix next to `raw_path`.

Returns:

- `DataArray` –

  Lazy VoxelData array with dimensions `(time, k, j, i)`, where `k` is elevation, `j` is depth, and `i` is lateral.

Raises:

- `ValueError` –

  If the acquisition is not compounded, if the compound axis is not singleton, if the HRAW dimensions are invalid, or if the payload is truncated.

> [!NOTE]
>
> **Notes**
>
> Acquisition metadata is stored in `da.attrs`, including the BIDS-compatible `transmit_frequency` (hertz), `pulse_repetition_frequency` (hertz), `beamforming_sound_velocity` (meters per second), `compound_sampling_frequency` (hertz), `plane_wave_angles` (degrees), `receive_aperture`, and `depth` (near and far imaging depth in millimeters), plus the Iconeus-specific `iconeus_acquisition_mode` and `iconeus_legacy_format`.
>
> Blocks are assumed to be contiguous, so the uniform `time` coordinate does not represent acquisition gaps between them. Pass explicit acquisition timestamps when block timing is known to differ. The theoretical timing is also exposed as `volume_acquisition_duration = 1 / frame_rate`.

### load\_iconeus\_raw\_metadata

```python
load_iconeus_raw_metadata(
    meta_path: str | Path,
) -> IconeusRawMetadata
```

Load acquisition metadata from an Iconeus HRAW file.

Parameters:

- #### **`meta_path`**

  (`str or Path`) –

  Path to the Iconeus HRAW metadata sidecar.

Returns:

- `IconeusRawMetadata` –

  Dictionary containing the extracted metadata fields.

Raises:

- `ValueError` –

  If `meta_path` is not a file, a required field is missing, or the stored dimensions are invalid, or the depth bounds are non-finite or reversed.

### load\_nifti

```python
load_nifti(
    path: str | Path,
    chunks: int | tuple[int, ...] | str | None = "auto",
    *,
    coordinate_affine: Literal[
        "auto", "sform", "qform"
    ] = "auto",
) -> DataArray
```

Load a NIfTI file as a lazy VoxelData array.

Loads NIfTI files using nibabel's proxy arrays for memory-efficient access, wrapping the data in Dask arrays for chunked, parallel processing. The data is transposed to ConfUSIus conventions with voxel-space dimensions `(time, k, j, i)` and derived world coordinates `z`, `y`, `x`.

A BIDS-style JSON sidecar file is loaded automatically when present. For files inside a BIDS dataset, matching sidecars are inherited from the dataset root to the recording folder before conversion to ConfUSIus attributes.

Parameters:

- #### **`path`**

  (`str or Path`) –

  Path to the NIfTI file (`.nii` or `.nii.gz`). A single `{chunk}` placeholder in the filename loads all matching integer chunk indices in numeric order and stacks them with [stack\_poses](<https://confusius.tools/0.11.2/api/multipose/index.md#confusius.multipose.stack_poses> "<span class=\"doc doc-object-name doc-function-name\">stack_poses</span>"). Chunk indices become integer `pose` labels, even when only one file matches. Each chunk must satisfy `stack_poses`' single-pose input requirements.
- #### **`chunks`**

  (`int or tuple[int, ...] or str or None`, default: `"auto"` ) –

  How to chunk the array. Must be one of the following forms.

  - A blocksize like `1000`.
  - A blockshape like `(1000, 1000)`.
  - Explicit sizes of all blocks along all dimensions like `((1000, 1000,   500), (400, 400))`.
  - A size in bytes, like `"100 MiB"` which will choose a uniform block-like shape.
  - The word `"auto"` to group voxels in disk order up to Dask's configured chunk-size target. For 2D and 3D images, chunks contain complete rows or planes when they fit. For 4D through 7D files, each chunk holds at least one complete spatial volume, even when it exceeds the target.
  - `-1` or `None` as a blocksize indicate the size of the corresponding dimension.
- #### **`coordinate_affine`**

  (`('auto', 'sform', 'qform')`, default: `"auto"` ) –

  Header affine to use as the primary coordinate-defining geometry.

  - `"auto"` prefers sform when both sform and qform are valid, and falls back to qform when only qform is valid.
  - `"sform"` forces the sform to define the in-memory coordinate geometry.
  - `"qform"` forces the qform to define the in-memory coordinate geometry.

  The non-selected valid header affine is still preserved in `data_array.vd.transforms` as a world-to-world transform.

Returns:

- `DataArray` –

  Lazy VoxelData array with voxel-space dimensions in ConfUSIus order (`k`, `j`, `i` plus optional `time`) and world coordinates `z`, `y`, `x`. Data is wrapped in a Dask array for out-of-core computation.

Raises:

- `FileNotFoundError` –

  If no files match a `{chunk}` filename template.
- `ValueError` –

  If `{chunk}` occurs outside the filename or more than once, or the loaded chunks cannot be stacked with `stack_poses`. If `coordinate_affine` is `"sform"` or `"qform"` and that header form is not valid: only `"auto"` falls back to the other form or to `pixdim`.

> [!NOTE]
>
> **Notes**
>
> Gzip-compressed `.nii.gz` files do not support random access: each independent Dask computation may decompress the file again. Use `.compute()` if the file fits in memory, `.persist()` before many chunked operations, or prefer Zarr or uncompressed `.nii` for larger random-access workloads.
>
> Each valid header form (`sform_code > 0`, `qform_code > 0`) gets a `"sform"` or `"qform"` entry in `da.vd.transforms`: a 4×4 affine in `(z, y, x)` convention mapping loaded world coordinates to that form's world space. Since these affines act on world positions rather than voxel indices, they survive slicing and downsampling. The form defining the loaded geometry gets an identity entry, which keeps it recoverable by [`save_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save_nifti> "<span class=\"doc doc-object-name doc-function-name\">save_nifti</span>") after [`set_world_space`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.set_world_space>) re-anchors the world space. The raw codes are kept in `da.attrs["sform_code"]` and `da.attrs["qform_code"]` (only when \> 0) so a save/load roundtrip reproduces them.
>
> With `coordinate_affine="auto"`, if neither form is valid, a warning is emitted, coordinates are built from `pixdim` only (origin 0, step = voxel size), and `da.vd.transforms` stays empty.
>
> Transforms stored in the JSON sidecar (`ConfUSIusAffines`) are relative to the world space of the form `coordinate_affine="auto"` selects. They are re-expressed relative to the loaded world space, whichever header form defines it.
>
> Processing-window durations and strides in the JSON sidecar are converted from milliseconds to the loaded time coordinate's units, or to seconds without a time coordinate or declared time units.

Examples:

```pycon
>>> import confusius as cf
>>> da = cf.io.load_nifti("brain.nii.gz")
>>> print(da.dims)
('time', 'k', 'j', 'i')
>>> da = cf.io.load_nifti("brain.nii.gz", coordinate_affine="qform")
```

### load\_scan

```python
load_scan(
    path: str | Path,
    bps_path: str | Path | None = None,
    chunks: int | tuple[int, ...] | str | None = "auto",
) -> DataArray
```

Load an Iconeus SCAN file as a lazy VoxelData array.

SCAN files (`.scan`) come in two on-disk formats. `load_scan` sniffs the format automatically and dispatches accordingly:

- **v1**: an HDF5 container produced by IcoScan/NeuroScan, holding power Doppler data and spatial/temporal metadata for 2D, 3D, or 3D+t fUSI volumes. The returned DataArray wraps an open `h5py` handle via a Dask array; keep it in scope (or call `.compute()`) before the handle is garbage-collected.
- **v2**: a flat binary file (variable-length header + little-endian `float64` payload). Each Dask chunk opens its own read-only memory map.

When a `bps_path` is provided, the returned VoxelData array includes a `brain` affine (see [`load_bps`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_bps> "<span class=\"doc doc-object-name doc-function-name\">load_bps</span>")).

Parameters:

- #### **`path`**

  (`str or Path`) –

  Path to the SCAN file (`.scan`).
- #### **`bps_path`**

  (`str or Path`, default: `None` ) –

  Path to the corresponding BPS file (`.bps`). If provided, a `brain` affine is added to `da.vd.transforms`.
- #### **`chunks`**

  (`int or tuple[int, ...] or str or None`, default: `"auto"` ) –

  Dask chunk specification. Accepted forms:

  - A blocksize like `1000`.
  - A blockshape like `(1000, 1000)`.
  - Explicit sizes of all blocks like `((1000, 1000, 500), (400, 400))`.
  - A size in bytes like `"100 MiB"`.
  - `"auto"` to let Dask choose based on heuristics.
  - `-1` or `None` for the full dimension size (no chunking).

Returns:

- `DataArray` –

  Lazy VoxelData array with dimensions and coordinates:

  - v1 `2Dscan` → `(time, k, j, i)`.
  - v1 `3Dscan` → `(pose, k, j, i)`.
  - v1 `4Dscan`/`4DscanCustom` → `(time, pose, k, j, i)`.
  - v2 single-pose → `(time, k, j, i)`.
  - v2 multi-pose → `(pose, time, k, j, i)`.
  - v2 dim6 payloads prepend a `dim6` dimension.

  World coordinates `z`, `y`, `x` are in millimeters. The `time` coordinate is in seconds. For v1/v2 multi-pose time series, `time` is pose-dependent (`(time, pose)`-shaped), holding each pose's own acquisition timestamps directly.

Raises:

- `ValueError` –

  If `path` does not exist or is not a file, if the file is neither an HDF5-based SCAN (v1) nor a binary SCAN v2 file, if a v2 file's `probe_to_lab` affine cannot be built, or if a v1 `acquisitionMode` is not one of `"2Dscan"`, `"3Dscan"`, `"4Dscan"`, or `"4DscanCustom"`.

> [!NOTE]
>
> **Notes**
>
> Both formats use the same world coordinate system: the Iconeus laboratory space, reordered to ConfUSIus `(z, y, x)` conventions (millimeters) and rotated by 90° about the y-axis so that typical coronal recordings have `z` elevation, `y` depth, and `x` lateral. This space is shared across poses and scans, while each pose retains its own voxel-to-world geometry.
>
> `da.vd.transforms` contains `lab` (identity) and `probe` (relative to the first probe pose). These can be applied with `da.vd.apply_affine(...)`. If `bps_path` is provided, `brain` is also stored, mapping world coordinates to native Iconeus brain coordinates.
>
> Provenance metadata (`iconeus_*`, `software_version`, `device_serial_number`) are preserved in `da.attrs`. Acquisition datetimes use ISO 8601, with SCAN v1 timestamps assumed to be UTC. SCAN v2 additionally exposes acquisition parameters such as probe specifications, transmit frequency, plane-wave angles, and processing settings.
>
> SCAN v1 uses HDF5-backed Dask arrays, which cannot be pickled for process-based parallelism; call `.compute()` first. SCAN v2 uses read-only memory-mapped chunks, which must be copied before in-place modification.

### save

```python
save(
    data_array: DataArray, path: str | Path, **kwargs: Any
) -> None
```

Save a VoxelData array to file, dispatching by extension.

Supported formats:

- **NIfTI** (`.nii`, `.nii.gz`): saved via [`save_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save_nifti> "<span class=\"doc doc-object-name doc-function-name\">save_nifti</span>").
- **Zarr** (`.zarr`): saved via [`voxeldata.io.save`](<https://confusius.tools/voxeldata/latest/api/io/#voxeldata.io.save>).

Parameters:

- #### **`data_array`**

  (`DataArray`) –

  VoxelData array to save.
- #### **`path`**

  (`str or Path`) –

  Output path. The extension determines the format. For NIfTI, a `{chunk}` placeholder in the filename saves one file and JSON sidecar per pose, using non-negative integer `pose` labels as chunk indices.
- #### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Additional keyword arguments forwarded to the underlying saver.

Raises:

- `ValueError` –

  If the file extension is not supported, if `data_array` is not valid VoxelData, or, for Zarr, if an attribute is named like persisted geometry metadata (for example `voxel_to_world`). See [`save_nifti`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save_nifti> "<span class=\"doc doc-object-name doc-function-name\">save_nifti</span>") for NIfTI-specific errors.

### save\_atlas

```python
save_atlas(
    ds: Dataset, path: str | Path, **kwargs: Any
) -> None
```

Save an atlas Dataset to a Zarr store, bundling its region meshes.

The store is a VoxelData Dataset store: `voxeldata.load_dataset` reads its variables with their geometry, and [`load_atlas`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_atlas> "<span class=\"doc doc-object-name doc-function-name\">load_atlas</span>") additionally restores the atlas metadata described below.

The in-memory `attrs["structures"]` [`StructuresDict`](<https://brainglobe.info/documentation/brainglobe-atlasapi/api/brainglobe_atlasapi.structure_class.StructuresDict.html#brainglobe_atlasapi.structure_class.StructuresDict>) is serialized to a flat JSON list for storage. Meshes already downloaded into the BrainGlobe cache are copied into a `meshes/` subdirectory of the store (as plain sibling files) and their `mesh_filename` is stored as a basename, so a loaded atlas can render them without the BrainGlobe cache. The non-serializable `cmap`/`norm` matplotlib objects in `annotation.attrs` are stripped before writing (the caller's in-memory Dataset is left untouched); [`load_atlas`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_atlas> "<span class=\"doc doc-object-name doc-function-name\">load_atlas</span>") rebuilds the `StructuresDict`, the `cmap`/`norm` from `rgb_lookup`, and re-points the bundled mesh paths on load.

> [!WARNING]
>
> **Undownloaded meshes are not bundled**
>
> A region whose mesh was never accessed before `save_atlas` keeps its partial BrainGlobe-cache path instead of being bundled. `get_meshes` on the loaded atlas can still trigger BrainGlobe's lazy download from that path.

Parameters:

- #### **`ds`**

  (`Dataset`) –

  Atlas Dataset to save.
- #### **`path`**

  (`str or Path`) –

  Output Zarr store path; must end with the `.zarr` suffix. Must be a filesystem path (the meshes are written as sibling files); zarr store objects are not supported.
- #### **`**kwargs`**

  (`Any`, default: `{}` ) –

  Additional keyword arguments forwarded to [`xarray.Dataset.to_zarr`](<https://docs.xarray.dev/en/stable/generated/xarray.Dataset.to_zarr.html#xarray.Dataset.to_zarr>) by [`voxeldata.io.save`](<https://confusius.tools/voxeldata/latest/api/io/#voxeldata.io.save>).

Returns:

- `None` –

  The Dataset is written to `path`.

Raises:

- `ValueError` –

  If `path` does not end with the `.zarr` suffix, or if `ds` is not a well-formed atlas Dataset (see [`validate_atlas`](<https://confusius.tools/0.11.2/api/validation/index.md#confusius.validation.validate_atlas> "<span class=\"doc doc-object-name doc-function-name\">validate_atlas</span>")).
- `TypeError` –

  If `ds` is not a well-formed atlas Dataset (see [`validate_atlas`](<https://confusius.tools/0.11.2/api/validation/index.md#confusius.validation.validate_atlas> "<span class=\"doc doc-object-name doc-function-name\">validate_atlas</span>")).

### save\_nifti

```python
save_nifti(
    data_array: DataArray,
    path: str | Path,
    nifti_version: NiftiVersion = 1,
    *,
    qform: str | None = None,
    sform: str | None = None,
    qform_code: int | None = None,
    sform_code: int | None = None,
) -> None
```

Save a VoxelData array to NIfTI format.

Saves the DataArray to a NIfTI file and always writes a BIDS-style JSON sidecar alongside it. The data is transposed to NIfTI convention `(x, y, z, time)` before saving.

Parameters:

- #### **`data_array`**

  (`DataArray`) –

  VoxelData array to save.
- #### **`path`**

  (`str or Path`) –

  Output path for the NIfTI file, with `.nii` or `.nii.gz` extension. If `.nii.gz` is used, the file will be saved in compressed format. A single `{chunk}` placeholder in the filename saves each pose to a separate file and JSON sidecar, using its non-negative integer `pose` label as the chunk index. Without a placeholder, select a single pose before saving.
- #### **`nifti_version`**

  (`(1, 2)`, default: `1` ) –

  NIfTI format version to use. Version 2 is a simple extension to support larger files and arrays with dimension sizes greater than 32,767.
- #### **`qform`**

  (`str`, default: `None` ) –

  Key in `data_array.vd.transforms` to write into the NIfTI qform. When not provided, `"qform"` is used if present; otherwise qform falls back to the coordinate-defining voxel geometry (`voxel_to_world`) directly.

  If the coordinate-defining affine contains shear, qform writing is disabled because the NIfTI qform cannot represent shear. In that case, the geometry is written to sform instead.
- #### **`sform`**

  (`str`, default: `None` ) –

  Key in `data_array.vd.transforms` to write into the NIfTI sform. When not provided, `"sform"` is used if present; otherwise sform also falls back to `voxel_to_world` directly (like qform), unless disabled via `sform_code=0` or `attrs["sform_code"] = 0`.
- #### **`qform_code`**

  (`int`, default: `None` ) –

  NIfTI qform code to write. When provided, takes precedence over `data_array.attrs["qform_code"]`. When not provided, the value from `attrs["qform_code"]` is used if present; otherwise defaults to `2` (`NIFTI_XFORM_ALIGNED_ANAT`).
- #### **`sform_code`**

  (`int`, default: `None` ) –

  NIfTI sform code to write. When provided, takes precedence over `data_array.attrs["sform_code"]`. When not provided, the value from `attrs["sform_code"]` is used if present; otherwise defaults to `2` (`NIFTI_XFORM_ALIGNED_ANAT`).

Raises:

- `ValueError` –

  If the array is not valid VoxelData, the output extension is unsupported, or a `pose` dimension is present without a `{chunk}` template. Also raised if the template does not contain exactly one filename placeholder, has no `pose` dimension, or pose labels are not unique non-negative integers, and for any other geometry dimension (one affine per label), since a NIfTI file stores a single affine.

> [!NOTE]
>
> **Notes**
>
> Time coordinates are automatically converted to seconds for BIDS compliance. If the time coordinate has a "units" attribute, values are converted from "ms" or "us" to "s". If no units are specified, seconds are assumed. Known time-valued processing metadata stored in `data_array.attrs` uses the time coordinate's units internally and is converted to milliseconds in JSON, including ConfUSIus-prefixed B-mode and axial-velocity integration durations. Missing time units default to seconds.
>
> The array's world units (`.vd.world_units`) are written to the `xyzt_units` header field.

Examples:

```pycon
>>> import confusius as cf
>>> import numpy as np
>>> da = cf.xarray.create_voxeldata(
...     np.random.rand(10, 1, 32, 64),
...     dims=("time", "k", "j", "i"),
...     dt=0.5,
...     spacing=(0.4, 0.1, 0.1),
... )
>>> cf.io.save_nifti(da, "output.nii.gz")
>>> da = da.vd.assign_transforms(template=np.eye(4))
>>> cf.io.save_nifti(da, "output.nii.gz", sform="template")
```
