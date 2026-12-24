# Signal Processing

> [!NOTE]
>
> **Coming soon**
>
> This page is currently under construction. The signal processing modules provide:
>
> **Extraction** (from VoxelData, also available as `.vd` methods; see VoxelData's [Signal Extraction guide](<https://confusius.tools/voxeldata/latest/user-guide/extraction/>)):
>
> - [`extract_with_mask`](<https://confusius.tools/voxeldata/latest/api/extract/#voxeldata.extract.extract_with_mask>): Flatten the mask dimensions into a voxel array using a boolean mask.
> - [`extract_with_labels`](<https://confusius.tools/voxeldata/latest/api/extract/#voxeldata.extract.extract_with_labels>): Reduce signals within each region of an integer label map, averaging by default.
> - [`unmask`](<https://confusius.tools/voxeldata/latest/api/extract/#voxeldata.extract.unmask>): Reconstruct a full spatial volume from a flat voxel array.
>
> **Preprocessing:**
>
> - [`censor_samples`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.censor_samples> "<span class=\"doc doc-object-name doc-function-name\">censor_samples</span>") / [`interpolate_samples`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.interpolate_samples> "<span class=\"doc doc-object-name doc-function-name\">interpolate_samples</span>"): Mark or interpolate corrupted samples (e.g., motion outliers).
> - [`regress_confounds`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.regress_confounds> "<span class=\"doc doc-object-name doc-function-name\">regress_confounds</span>"): Remove nuisance signals via least-squares regression.
> - [`compute_compcor_confounds`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.compute_compcor_confounds> "<span class=\"doc doc-object-name doc-function-name\">compute_compcor_confounds</span>"): Compute CompCor confounds from high-variance voxels.
> - [`filter_butterworth`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.filter_butterworth> "<span class=\"doc doc-object-name doc-function-name\">filter_butterworth</span>"): Apply low-pass, high-pass, or band-pass Butterworth filters.
> - [`filter_cosine`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.filter_cosine> "<span class=\"doc doc-object-name doc-function-name\">filter_cosine</span>"): Apply a cosine high-pass filter.
> - [`standardize`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.standardize> "<span class=\"doc doc-object-name doc-function-name\">standardize</span>"): Scale signals to unit variance or percent signal change.
> - [`detrend`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.detrend> "<span class=\"doc doc-object-name doc-function-name\">detrend</span>"): Remove linear or polynomial trends from time series.
> - [`clean`](<https://confusius.tools/0.11.2/api/signal/index.md#confusius.signal.clean> "<span class=\"doc doc-object-name doc-function-name\">clean</span>"): Apply full preprocessing pipeline in one step.
>
> Please refer to the [signal](<https://confusius.tools/0.11.2/api/signal/index.md>) and [extraction](<https://confusius.tools/voxeldata/latest/api/extract/>) API references for more information.
