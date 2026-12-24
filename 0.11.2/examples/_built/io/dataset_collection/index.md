# The ConfUSIus Dataset Collection

ConfUSIus provides access to public fUSI datasets and brain templates from several studies. The [datasets user guide](<https://confusius.tools/0.11.2/user-guide/datasets/index.md>) describes the available data, fetchers, and source publications; the [collection repository](<https://github.com/confusius-tools/confusius-datasets>) documents preparation recipes, provenance, and per-source licenses.

This example introduces the collection's organization and access conventions. The other [gallery examples](<https://confusius.tools/0.11.2/examples/index.md>) demonstrate how to use these data for registration, decomposition, connectivity, and statistical analysis.

## Browse the collection

The public S3 bucket contains two prefixes, `datasets/` and `templates/`, with immutable releases under `<identifier>/<version>/`. The `last_versions.conf` catalog lists the latest published versions; each release's `manifest.json` records its file paths, sizes, and SHA-256 checksums. The [online explorer](<https://confusius-datasets.s3.amazonaws.com/index.html>) shows this layout in your browser.

Fetchers resolve the latest published release on the first download, then reuse the cached version. Pass `refresh=True` to check for a newer release without overwriting an earlier one. Set `data_dir` for a particular fetch, or the `CONFUSIUS_DATA` environment variable to choose the download-cache directory for all fetchers (for example, `export CONFUSIUS_DATA=/path/to/cache`). `data_dir` takes priority; otherwise the platform cache directory is used by default.

[`list_datasets`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.list_datasets> "<span class=\"doc doc-object-name doc-function-name\">list_datasets</span>") prints the available fetchers, full dataset/template sizes, and whether their metadata is cached locally, without downloading data.

```python
from pathlib import Path

import matplotlib as mpl
import xarray as xr

import confusius as cf

xr.set_options(display_expand_data=False)
bg_color = mpl.colors.to_hex(mpl.rcParams["figure.facecolor"])
cf.datasets.list_datasets()
```

```
                     Available Datasets                     
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━┓
┃ Fetch function                      ┃     Size ┃ On disk ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━┩
│ fetch_nunez_elizalde_2022           │ 6.983 GB │    ✓    │
│ fetch_pereira_2025                  │ 29.96 GB │    ✗    │
│ fetch_cybis_pereira_2026            │ 12.88 GB │    ✓    │
│ fetch_pepe_mariani_2026             │ 37.56 GB │    ✓    │
│ fetch_landemard_2026                │ 42.04 GB │    ✓    │
│ fetch_khallaf_2026                  │ 24.02 GB │    ✓    │
│ fetch_sample_beamformed_iq          │ 84.61 GB │    ✗    │
│ fetch_template_brunner_grillet_2021 │ 16.34 MB │    ✗    │
│ fetch_template_pepe_mariani_2026    │ 5.508 MB │    ✓    │
└─────────────────────────────────────┴──────────┴─────────┘
```

## Data formats

Datasets follow fUSI-BIDS, the functional ultrasound extension of [BIDS](<https://bids.neuroimaging.io/>); see the [current specification draft](<https://docs.google.com/document/d/1W3z01mf1E8cfg_OY7ZGqeUeOKv659jCHQBXavtmT-T8/edit?usp=sharing>). Images are stored as [NIfTI](<https://nifti.nimh.nih.gov/>) files with acquisition, processing, and timing metadata in JSON sidecars. [`confusius.load`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load> "<span class=\"doc doc-object-name doc-function-name\">load</span>") loads both automatically, merging matching sidecars according to the BIDS inheritance principle: more specific metadata overrides less specific metadata.

Templates are reference NIfTI volumes for spatial alignment; their fetchers return VoxelData arrays directly. The [gallery](<https://confusius.tools/0.11.2/examples/index.md>) shows how to use collection datasets and templates in analysis workflows.

Each dataset and template retains its own license. Fetchers print source citations by default (`print_citation=False` disables this); citations and per-source licenses are also listed on the [citing page](<https://confusius.tools/0.11.2/citing/index.md>).

## A small structural preview

As a quick view of the collection, fetch one structural ultrasound image from [Cybis Pereira et al. (2026)](<https://doi.org/10.1016/j.celrep.2025.116791>). Dataset fetchers accept study-specific filters such as subject, session, acquisition, and datatype. Matching JSON sidecars and supporting BIDS metadata are included, and downloaded files are verified against the release manifest.

For a fuller introduction to downloading, loading, and manipulating recordings, see [ConfUSIus and Xarray 101](<https://confusius.tools/0.11.2/examples/_built/io/confusius_xarray_101/index.md>).

```python
bids_root = Path(
    cf.datasets.fetch_cybis_pereira_2026(
        datasets="rawdata",
        subjects="rat75",
        sessions="20220523",
        acqs="slice32",
        datatypes="susi",
    )
)
image_path = (
    bids_root
    / "sub-rat75"
    / "ses-20220523"
    / "susi"
    / "sub-rat75_ses-20220523_acq-slice32_rec-minframe2d_pwd.nii.gz"
)
assert image_path.with_suffix("").with_suffix(".json").is_file()
image = cf.load(image_path).compute()
assert {"k", "j", "i"}.issubset(image.dims)
print("Release:", bids_root.name, "\nVoxel dimensions:", dict(image.sizes))
```

```
If you use this dataset in your work, please cite the following source:

Cybis Pereira, F., Castedo, S. H., Meur-Diebolt, S. L., Ialy-Radio, N., Bhattacharya, S., Ferrier, J., Osmanski, B.
F., Cocco, S., Monasson, R., Pezet, S., & Tanter, M. (2026). A vascular code for speed in the spatial navigation 
system. Cell Reports, 45(1). https://doi.org/10.1016/j.celrep.2025.116791
```

```text
Release: 1.0.0 
Voxel dimensions: {'k': 1, 'j': 112, 'i': 128}
```

This is a static anatomical reference, with vessels that can serve as alignment landmarks. Display it in the source's metric `qform` space, as in [two-session registration](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject/index.md>).

```python
image_qform = image.vd.set_world_space("qform")
plotter = image_qform.fusi.scale.db().fusi.plot.volume(
    cmap="gray",
    cbar_label="Power Doppler (dB)",
    bg_color=bg_color,
)
```

[![Example output from cell 8, image 0](<https://confusius.tools/shared-assets/374400937c468418d3bfd73ea9ac3a0f27c75beec690afd6e8434e984362cba9.png#only-light>)](<https://confusius.tools/shared-assets/374400937c468418d3bfd73ea9ac3a0f27c75beec690afd6e8434e984362cba9.png#only-light>)[![Example output from cell 8, image 0](<https://confusius.tools/shared-assets/90d5c3f8ba6fd30895e9ec13d892a60a79cc7dcf208ab4540820d3ef09ea3534.png#only-dark>)](<https://confusius.tools/shared-assets/90d5c3f8ba6fd30895e9ec13d892a60a79cc7dcf208ab4540820d3ef09ea3534.png#only-dark>)

## Explore the data further

The worked analysis examples show how to answer scientific questions with these recordings, including the preprocessing, models, and visualizations:

- [Lagged GLM](<https://confusius.tools/0.11.2/examples/_built/glm/first_level_continuous/index.md>): how does vascular activity relate to locomotion speed? Reproduce the Cybis Pereira analysis with a continuous behavioral regressor at different temporal lags.
- [PCA](<https://confusius.tools/0.11.2/examples/_built/decomposition/pca_single_recording/index.md>): which spatial patterns explain the dominant variance in a recording? Extract component maps and time courses.
- [Task GLM](<https://confusius.tools/0.11.2/examples/_built/glm/first_level/index.md>): which regions respond to olfactory stimulation in the Khallaf recordings? Fit and visualize a stimulus contrast.
- [Regional connectivity](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_correlation_matrix/index.md>): how do atlas-defined regional signals covary in the Nunez-Elizalde recordings?

Beyond these examples, the ConfUSIus dataset collection can support further analyses and cross-study meta-analyses, taking each study's acquisition and processing differences into account. See the [citing page](<https://confusius.tools/0.11.2/citing/index.md>) for source references and licenses.

---

**Total running time:** 4.9 s

[![Launch in Binder](<https://mybinder.org/badge_logo.svg>)](<https://mybinder.org/v2/gh/confusius-tools/confusius/v0.11.2?urlpath=lab/tree/docs/examples/01_io/04_dataset_collection.py>) [![Download .py](<https://img.shields.io/badge/download-.py-3776AB?logo=python&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection.py>) [![Download .ipynb](<https://img.shields.io/badge/download-.ipynb-F37626?logo=jupyter&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection.ipynb>)

## API used in this example

[`fetch_cybis_pereira_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_cybis_pereira_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_cybis_pereira_2026</span> (<code>confusius.datasets._cybis_pereira_2026.fetch_cybis_pereira_2026</code>)") [`list_datasets`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.list_datasets> "<span class=\"doc doc-object-name doc-function-name\">list_datasets</span> (<code>confusius.datasets._registry.list_datasets</code>)") [`load`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load> "<span class=\"doc doc-object-name doc-function-name\">load</span> (<code>confusius.io.loadsave.load</code>)") [`VolumePlotter`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter> "<span class=\"doc doc-object-name doc-class-name\">VolumePlotter</span> (<code>confusius.plotting.image.VolumePlotter</code>)") [`FUSIAccessor`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIAccessor> "<span class=\"doc doc-object-name doc-class-name\">FUSIAccessor</span> (<code>confusius.xarray.accessors.FUSIAccessor</code>)") [`FUSIAccessor.scale`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIAccessor.scale> "<span class=\"doc doc-object-name doc-attribute-name\">scale</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span> (<code>confusius.xarray.accessors.FUSIAccessor.scale</code>)")
