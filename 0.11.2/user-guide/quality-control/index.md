# Quality Control

Quality control (QC) in fUSI aims to identify problematic time points, assess spatial signal quality across the brain, and flag acquisitions that may need to be discarded or corrected before downstream analysis.

ConfUSIus provides three QC metrics, divided into two categories:

| Metric | Function | Type | Best for |
| --- | --- | --- | --- |
| DVARS | [`compute_dvars`](<https://confusius.tools/0.11.2/api/qc/index.md#confusius.qc.compute_dvars> "<span class=\"doc doc-object-name doc-function-name\">compute_dvars</span>") | Temporal | Identifying outlier volumes |
| Coefficient of variation | [`compute_cv`](<https://confusius.tools/0.11.2/api/qc/index.md#confusius.qc.compute_cv> "<span class=\"doc doc-object-name doc-function-name\">compute_cv</span>") | Spatial | Mapping temporal variability |
| Temporal SNR | [`compute_tsnr`](<https://confusius.tools/0.11.2/api/qc/index.md#confusius.qc.compute_tsnr> "<span class=\"doc doc-object-name doc-function-name\">compute_tsnr</span>") | Spatial | — see note below |

> [!NOTE]
>
> **Example dataset setup (Landemard *et al.*, 2026)**
>
> The figures on this page are generated using the Landemard *et al.* (2026) dataset[^/0.11.2/user-guide/quality-control/#landemard2026] obtained with [`fetch_landemard_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_landemard_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_landemard_2026</span>"). The code below loads the power Doppler and the per-session Allen region map for subject `ALD001`, acquisition `ref20`. The scans table maps the acquisition to the anatomy session key used by the region-map derivative. You can run this code in a Jupyter notebook to follow along and generate the same figures as you read through the guide.
>
> ```python
> import csv
> from pathlib import Path
>
> import numpy as np
>
> import confusius as cf
> from confusius.datasets import fetch_landemard_2026
>
> subject, acq = "ALD001", "ref20"
> bids_root = fetch_landemard_2026(
>     datasets=["rawdata", "atlas_mapping"],
>     subjects=subject,
>     acqs=acq,
>     datatypes=["fusi"],
> )
>
> fusi_path = (
>     bids_root
>     / f"sub-{subject}/fusi"
>     / f"sub-{subject}_task-awake_acq-{acq}_pwd.nii.gz"
> )
> pwd = cf.load(fusi_path)
>
> scans_path = bids_root / f"sub-{subject}/sub-{subject}_scans.tsv"
> with scans_path.open(newline="") as file:
>     scan = next(
>         row
>         for row in csv.DictReader(file, delimiter="\t")
>         if Path(row["filename"]).name == fusi_path.name
>     )
> session = f"{scan['acq_time'].split('T')[0]}_{int(scan['experiment_id'])}"
>
> region_matches_path = (
>     bids_root
>     / f"derivatives/atlas_mapping/sub-{subject}"
>     / f"AnatomyRegionMatches_{subject}.npz"
> )
> with np.load(region_matches_path, allow_pickle=True) as region_matches:
>     region_map = region_matches[session]
> brain_mask = pwd.isel(time=0, drop=True).copy(data=(region_map != 0)[None])
> signals = pwd.vd.extract_with_mask(brain_mask)
> ```

## DVARS

DVARS (temporal **D**erivative of **VAR**iance**S**) quantifies changes in signal intensity between consecutive time points, computed as the root mean square of temporal differences across brain voxels[^/0.11.2/user-guide/quality-control/#power2012]. Large DVARS values indicate abrupt signal changes, which may arise from motion, acquisition artifacts, or strong physiological fluctuations. DVARS is sensitive to both global and strong local changes, making it a useful metric for identifying potentially problematic time points that warrant further inspection or exclusion from further analysis.

Mathematically, raw DVARS is defined as

\\\[ \\mathrm{DVARS}\_t = \\sqrt{\\frac{1}{N} \\sum\_{i=1}^{N} (x\_{i,t} - x\_{i,t-1})^2}, \\\]

where \\(x\_{i,t}\\) is the signal intensity at voxel \\(i\\) and time point \\(t\\), and \\(N\\) is the number of included voxels.

For a recording with \\(T\\) time points, DVARS is defined for \\(T-1\\) consecutive pairs. Since there is no preceding frame for \\(t=0\\), its DVARS is undefined. ConfUSIus returns `NaN` at that position to preserve the input time coordinates and length.

By default, ConfUSIus computes **relative DVARS**[^/0.11.2/user-guide/quality-control/#afyouni2018]: raw DVARS divided by the square root of its median squared value. This empirical normalization puts the median near 1 and assumes background fluctuations dominate the recording; frequent artifacts or a changing baseline can compromise the estimate.

Nichols originally called the measure *standardized DVARS*[^/0.11.2/user-guide/quality-control/#nichols2017]; Afyouni and Nichols subsequently used the name *relative DVARS*.

> [!WARNING]
>
> **DVARS normalization changed in ConfUSIus 0.9.0**
>
> ConfUSIus 0.8.0 and earlier used a mean-SD AR(1)-based normalization, which has been removed. The default is now median-based relative DVARS, following recommendations by Afyouni and Nichols[^/0.11.2/user-guide/quality-control/#afyouni2018]. The median is less sensitive to unusually large DVARS values, and their simulations found it reliable under heterogeneous voxel variances. **Existing outlier thresholds must be adjusted for the new normalization**.

### Usage

DVARS is computed from any `(time, ...)` DataArray—spatial dimensions are flattened internally. Using brain-masked signals is recommended to exclude background voxels that inflate the variance estimate:

```python
from confusius.qc import compute_dvars

# Compute median-based relative DVARS (default).
dvars = compute_dvars(signals)
# Alternative model-based baseline, using the mean expected difference variance.
dvars_ar1 = compute_dvars(signals, baseline_estimator="ar1")
# Raw DVARS in native intensity units.
dvars_raw = compute_dvars(signals, variant="raw", normalization_factor=None)
# Each result has dims (time,).
```

For relative DVARS, `baseline_estimator` selects one of two denominators:

- `"median"` (default): square root of median squared raw DVARS. No AR(1) fit.
- `"ar1"`: RMS of expected voxelwise difference SDs, `sqrt(mean(2 * (1 - rho) * sigma**2))`.

The AR(1) estimator uses robust temporal SDs, but its autocorrelation estimates remain sensitive to artifacts. Raw DVARS ignores `baseline_estimator` and scales intensities to a median of 1000 by default; set `normalization_factor=None` to retain native units. Both variants exclude zero-IQR features by default, using lower quantile interpolation. This follows [Nipype's FSL-compatible convention](<https://github.com/nipy/nipype/blob/master/nipype/algorithms/confounds.py>), which [fMRIPrep also uses through Nipype](<https://github.com/nipreps/fmriprep/blob/master/fmriprep/workflows/bold/confounds.py>); it does not imply identical DVARS normalization across these tools. Mostly constant features with isolated transients can also have zero IQR; set `remove_zero_variance=False` to retain them.

All variants preserve Dask laziness, with data-dependent validation at computation time. Relative DVARS and unnormalized raw DVARS process full-time spatial chunks; each chunk must fit in memory. Raw intensity normalization requires the exact global median and gathers the full recording into memory when computed.

### Sample Masks

Creating a boolean mask of good samples is straightforward: simply threshold the DVARS time series. The threshold below is illustrative: you should review the DVARS plot on your own dataset to determine an appropriate threshold for your paradigm.

```python
import confusius as cf

threshold = 2.5
# The first frame has no preceding frame, so its DVARS is NaN. Thresholding will produce
# a False value for that frame.
sample_mask = (dvars < threshold).compute()  # True means keep.
cleaned = cf.signal.clean(signals, sample_mask=sample_mask)
```

### Visualizing and Thresholding

DVARS is a time series and is best examined as a line plot. Flagged frames can be marked for quick visual inspection. The threshold below is illustrative, not calibrated for fUSI; changing the estimator requires reviewing the threshold:

```python
import matplotlib.pyplot as plt

threshold = 2.5
flagged = dvars > threshold
flagged_dvars = dvars.where(flagged, drop=True)

fig, ax = plt.subplots(figsize=(10, 3))
dvars.plot(ax=ax, linewidth=0.8, label="relative DVARS")
if flagged_dvars.size > 0:
    ax.plot(
        flagged_dvars["time"].values,
        flagged_dvars.values,
        marker="o",
        linestyle="",
        color="red",
        ms=3,
        label="Flagged frames",
    )
ax.axhline(threshold, color="red", linestyle="--", label=f"Threshold ({threshold})")
ax.legend()
```

[![DVARS time series with threshold](<https://confusius.tools/shared-assets/de14eecfb03b77ebbd87174dec35c5d1f308e3b1ce87c6772164308c09340050.png#only-light>)](<https://confusius.tools/shared-assets/de14eecfb03b77ebbd87174dec35c5d1f308e3b1ce87c6772164308c09340050.png#only-light>) [![DVARS time series with threshold](<https://confusius.tools/shared-assets/ec4462f4b511f4867c31823eb593c9f17b215ed8676ea7e081db43b54c5e7054.png#only-dark>)](<https://confusius.tools/shared-assets/ec4462f4b511f4867c31823eb593c9f17b215ed8676ea7e081db43b54c5e7054.png#only-dark>)

```python
print(f"{flagged.sum().item()} outlier frames detected out of {len(dvars)} total.")
```

Simply dropping flagged frames introduces discontinuities in the time series and can bias downstream connectivity estimates. The recommended approach is to pass the outlier mask to the scrubbing step in the signal cleaning pipeline—see [Signal Processing](<https://confusius.tools/0.11.2/user-guide/signal/index.md>) for details.

## Carpet Plot

A carpet plot (also known as a grayplot or Power plot) displays the voxel intensity time series as a 2D raster image—time on the *x*-axis, voxels on the *y*-axis—making it easy to spot global signal disturbances, motion spikes, and scanner drift that DVARS alone may not fully characterize.

```python
from confusius.plotting import plot_carpet

fig, ax = plot_carpet(pwd, mask=brain_mask)
```

[![Carpet plot](<https://confusius.tools/shared-assets/ec0aee6f51d922d809f3335784a377cabe492a59cc6851af7d1ba0292432a684.png#only-light>)](<https://confusius.tools/shared-assets/ec0aee6f51d922d809f3335784a377cabe492a59cc6851af7d1ba0292432a684.png#only-light>) [![Carpet plot](<https://confusius.tools/shared-assets/09ddb604cbc95d1175063fa028c35a2a4881680f02bcbb52f64a0ed5110c76a8.png#only-dark>)](<https://confusius.tools/shared-assets/09ddb604cbc95d1175063fa028c35a2a4881680f02bcbb52f64a0ed5110c76a8.png#only-dark>)

Vertical streaks across voxels correspond to time points where many voxels change simultaneously. Horizontal banding can reveal spatially structured noise such as pulsatility or drift confined to specific voxel groups.

## Coefficient of Variation

The coefficient of variation (CV) is a voxel-wise spatial metric defined as the ratio of temporal standard deviation to temporal mean:

\\\[\\text{CV} = \\frac{\\sigma\_t}{\\bar{x}}\\\]

CV quantifies how variable the signal is relative to its mean. In fUSI:

- **High CV** typically indicates voxels affected by motion, pulsatility artifacts, or other sources of noise.
- **Low CV** indicates temporally stable voxels with little variation relative to their mean signal level.

> [!WARNING]
>
> **CV is not a signal-to-noise ratio**
>
> Low CV does not imply good signal quality. Regions with **no signal**—gel layers, shadow zones behind the skull—also exhibit low CV. CV is therefore best used as a **detector of high-variance regions** (artifacts, motion) rather than as a positive indicator of signal quality. Compare CV against the mean power Doppler image to distinguish reliable vascular signal from noisy background.

### Usage

```python
from confusius.qc import compute_cv

# Compute CV on the full spatial DataArray directly.
cv = compute_cv(pwd)
# cv has dims (k, j, i) — the time dimension is reduced.
```

### Visualizing

Comparing CV to the mean power Doppler image helps interpret the map: motion artifacts appear as regions of elevated CV, while vascular structure appears with low CV.

```python
mean_pwd = pwd.mean("time").fusi.scale.db()

plotter = mean_pwd.fusi.plot.volume(slice_mode="z", vmin=-20, vmax=0)
plotter = cv.fusi.plot.volume(slice_mode="z", vmin=0, vmax=1)
```

[![Mean power Doppler](<https://confusius.tools/shared-assets/5ee03ea347f7e12e7872899c3bbc7156ba0cef36cf20c282bd41808287bcc61c.png#only-light>)](<https://confusius.tools/shared-assets/5ee03ea347f7e12e7872899c3bbc7156ba0cef36cf20c282bd41808287bcc61c.png#only-light>) [![Mean power Doppler](<https://confusius.tools/shared-assets/725f9ca041cd0ca9175ea51119bae88dd4fedbf7f18077ed9a7a06c018557283.png#only-dark>)](<https://confusius.tools/shared-assets/725f9ca041cd0ca9175ea51119bae88dd4fedbf7f18077ed9a7a06c018557283.png#only-dark>)

[![Coefficient of variation spatial map](<https://confusius.tools/shared-assets/84a48348a84490400af562786c65493fac21ee9577c52adf48b73662e3fbf41e.png#only-light>)](<https://confusius.tools/shared-assets/84a48348a84490400af562786c65493fac21ee9577c52adf48b73662e3fbf41e.png#only-light>) [![Coefficient of variation spatial map](<https://confusius.tools/shared-assets/ff78a5fbf0ac09312f7099237ce13f28d01998d0b90f769f404c5e8090cd0ce0.png#only-dark>)](<https://confusius.tools/shared-assets/ff78a5fbf0ac09312f7099237ce13f28d01998d0b90f769f404c5e8090cd0ce0.png#only-dark>)

## Temporal SNR

> [!WARNING]
>
> **tSNR is misleading for power Doppler: use CV instead**
>
> The temporal signal-to-noise ratio is well-established in fMRI, where higher tSNR reliably indicates a better signal. **This interpretation does not hold for fUSI power Doppler data.**
>
> Power Doppler signals are non-negative and scale with cerebral blood volume. As a consequence, the temporal mean and temporal standard deviation are intrinsically positively correlated across voxels: regions with more blood have both a higher mean *and* a higher standard deviation. The ratio mean/std is therefore roughly constant across the vasculature. Paradoxically, regions with **very low vascular signal**—noise regions, gel layers, shadow zones behind the skull—can exhibit disproportionately high tSNR, because their mean remains relatively large compared to their near-zero temporal standard deviation. This behavior is the opposite of what a signal-quality metric should indicate[^/0.11.2/user-guide/quality-control/#lemeurdiebolt2025].
>
> **Recommendation:** use [CV](<https://confusius.tools/0.11.2/user-guide/quality-control/index.md#coefficient-of-variation>) and average power Doppler images instead of tSNR for assessing spatial signal quality in fUSI data. CV is the mathematical inverse of tSNR but correctly highlights regions with high temporal variability, regardless of their absolute signal level.

The tSNR function is provided for completeness and for compatibility with workflows that report it:

\\\[\\text{tSNR} = \\frac{\\bar{x}}{\\sigma\_t} = \\frac{1}{\\text{CV}}\\\]

```python
from confusius.qc import compute_tsnr

tsnr = compute_tsnr(pwd)
```

Comparing tSNR to the mean power Doppler image makes the paradox concrete: low-signal regions—gel layers, shadow zones—appear bright in tSNR because their mean signal, though small in absolute terms, remains large relative to their near-zero temporal variability.

[![Mean power Doppler](<https://confusius.tools/shared-assets/5ee03ea347f7e12e7872899c3bbc7156ba0cef36cf20c282bd41808287bcc61c.png#only-light>)](<https://confusius.tools/shared-assets/5ee03ea347f7e12e7872899c3bbc7156ba0cef36cf20c282bd41808287bcc61c.png#only-light>) [![Mean power Doppler](<https://confusius.tools/shared-assets/725f9ca041cd0ca9175ea51119bae88dd4fedbf7f18077ed9a7a06c018557283.png#only-dark>)](<https://confusius.tools/shared-assets/725f9ca041cd0ca9175ea51119bae88dd4fedbf7f18077ed9a7a06c018557283.png#only-dark>)

[![tSNR spatial map](<https://confusius.tools/shared-assets/14ac7fa787a35a18b7c6ce5ab950ce74d95007ff2eb04765d357266ab8788a89.png#only-light>)](<https://confusius.tools/shared-assets/14ac7fa787a35a18b7c6ce5ab950ce74d95007ff2eb04765d357266ab8788a89.png#only-light>) [![tSNR spatial map](<https://confusius.tools/shared-assets/602e7601a6531c9c0d7d93413c71e49c6ca3fa37fd38055eb7ad61e3c16b16a1.png#only-dark>)](<https://confusius.tools/shared-assets/602e7601a6531c9c0d7d93413c71e49c6ca3fa37fd38055eb7ad61e3c16b16a1.png#only-dark>)

## API Reference

For full parameter documentation, see the [QC API reference](<https://confusius.tools/0.11.2/api/qc/index.md>).

[^/0.11.2/user-guide/quality-control/#power2012]: Power, Jonathan D., et al. "Spurious but Systematic Correlations in Functional Connectivity MRI Networks Arise from Subject Motion." NeuroImage, vol. 59, no. 3, Feb. 2012, pp. 2142–54. DOI.org (Crossref), [https://doi.org/10.1016/j.neuroimage.2011.10.018](<https://doi.org/10.1016/j.neuroimage.2011.10.018>).

[^/0.11.2/user-guide/quality-control/#afyouni2018]: Afyouni, Soroosh, and Thomas E. Nichols. "Insight and Inference for DVARS." NeuroImage, 172, 2018, pp. 291–312. [https://doi.org/10.1016/j.neuroimage.2017.12.098](<https://doi.org/10.1016/j.neuroimage.2017.12.098>).

[^/0.11.2/user-guide/quality-control/#nichols2017]: Nichols, Thomas E. "Notes on Creating a Standardized Version of DVARS." arXiv, 2017. DOI.org (Datacite), [https://doi.org/10.48550/ARXIV.1704.01469](<https://doi.org/10.48550/ARXIV.1704.01469>).

[^/0.11.2/user-guide/quality-control/#lemeurdiebolt2025]: Le Meur-Diebolt, Samuel, et al. "Robust Functional Ultrasound Imaging in the Awake and Behaving Brain: A Systematic Framework for Motion Artifact Removal." bioRxiv, 17 June 2025. DOI.org (Crossref), [https://doi.org/10.1101/2025.06.16.659882](<https://doi.org/10.1101/2025.06.16.659882>).

[^/0.11.2/user-guide/quality-control/#landemard2026]: Landemard, A., Krumin, M., Harris, K. D., & Carandini, M. "Brainwide blood volume reflects opposing neural populations." *Nature*, 2026. DOI.org (Crossref), [https://doi.org/10.1038/s41586-026-10350-9](<https://doi.org/10.1038/s41586-026-10350-9>); the fUSI-BIDS re-export is hosted in the [ConfUSIus dataset collection](<https://github.com/confusius-tools/confusius-datasets>).
