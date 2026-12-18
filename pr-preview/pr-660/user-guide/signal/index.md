# Signal Processing

> [!NOTE]
>
> **Coming soon**
>
> This page is currently under construction. The signal processing modules provide:
>
> **Extraction** (from VoxelData, also available as `.vd` methods; see VoxelData's [Signal Extraction guide](<https://confusius.tools/voxeldata/latest/user-guide/extraction/>)):
>
> - `extract_with_mask`: Flatten the mask dimensions into a voxel array using a boolean mask.
> - `extract_with_labels`: Reduce signals within each region of an integer label map, averaging by default.
> - `unmask`: Reconstruct a full spatial volume from a flat voxel array.
>
> **Preprocessing:**
>
> - `censor_samples` / `interpolate_samples`: Mark or interpolate corrupted samples (e.g., motion outliers).
> - `regress_confounds`: Remove nuisance signals via least-squares regression.
> - `compute_compcor_confounds`: Compute CompCor confounds from high-variance voxels.
> - `filter_butterworth`: Apply low-pass, high-pass, or band-pass Butterworth filters.
> - `filter_cosine`: Apply a cosine high-pass filter.
> - `standardize`: Scale signals to unit variance or percent signal change.
> - `detrend`: Remove linear or polynomial trends from time series.
> - `clean`: Apply full preprocessing pipeline in one step.
>
> Please refer to the [signal](<https://confusius.tools/pr-preview/pr-660/api/signal/index.md>) and [extraction](<https://confusius.tools/voxeldata/latest/api/extract/>) API references for more information.
