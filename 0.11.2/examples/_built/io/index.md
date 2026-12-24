# Getting Started

First steps with ConfUSIus: loading a recording, working with Xarray-backed data, and building simple summaries and visualizations.

- [![ConfUSIus and Xarray 101](<https://confusius.tools/shared-assets/204584da150c29c30305878403a53ffe829abc620e64c59653058b5aaae1a1af.png#only-light>)![ConfUSIus and Xarray 101](<https://confusius.tools/shared-assets/da5de260c44e1595d7d58aa007b60a48c2e11a8a61ffeb755b4fc76d0de41081.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/io/confusius_xarray_101/index.md>)This example demonstrates how to use ConfUSIus to load and handle fUSI data as DataArray instances. We will use a small subset of the Nunez-Elizalde 2022 dataset\[^collection\] and use a few basic Xarray operations to inspect, subset, and summarize the data.

  ---

  **[ConfUSIus and Xarray 101](<https://confusius.tools/0.11.2/examples/_built/io/confusius_xarray_101/index.md>)**
- [![Create a VoxelData array from a MAT file](<https://confusius.tools/shared-assets/dd1845b94729cd5f24b88f05895f8aae8968fb0382cf24282c9127907cd59737.png#only-light>)![Create a VoxelData array from a MAT file](<https://confusius.tools/shared-assets/65063d58421aba6e828377f232ce8d39b28710be1786c5be4e774805076126be.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/io/create_voxeldata_from_mat/index.md>)This example downloads a power Doppler MAT file from the public dataset accompanying Rabut *et al.* (2024)^1 and wraps it in a VoxelData array with `create_voxeldata`.

  ---

  **[Create a VoxelData array from a MAT file](<https://confusius.tools/0.11.2/examples/_built/io/create_voxeldata_from_mat/index.md>)**
- [![The ConfUSIus Dataset Collection](<https://confusius.tools/shared-assets/374400937c468418d3bfd73ea9ac3a0f27c75beec690afd6e8434e984362cba9.png#only-light>)![The ConfUSIus Dataset Collection](<https://confusius.tools/shared-assets/90d5c3f8ba6fd30895e9ec13d892a60a79cc7dcf208ab4540820d3ef09ea3534.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection/index.md>)ConfUSIus provides access to public fUSI datasets and brain templates from several studies. The datasets user guide describes the available data, fetchers, and source publications; the collection repository documents preparation recipes, provenance, and per-source licenses.

  ---

  **[The ConfUSIus Dataset Collection](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection/index.md>)**
- [![Transforms 101](<https://confusius.tools/shared-assets/0c4479fbf3dc80f54d5745a264fe677d0554ce13c11002e85c3126559c1a9b54.png#only-light>)![Transforms 101](<https://confusius.tools/shared-assets/59c8c2b0cfef1af81c4eda727eb1899defd873f33480a22480c9151478f63691.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/io/transforms_101/index.md>)A VoxelData array stores values on a voxel grid positioned in world space by a voxel-to-world affine. The `.vd` accessor lets you translate, rotate, zoom, and flip that grid by updating its affine. **The data values are not resampled**: resampling occurs when plotting (e.g., `plot_volume`) or when requested explicitly (e.g., `resample_like`).

  ---

  **[Transforms 101](<https://confusius.tools/0.11.2/examples/_built/io/transforms_101/index.md>)**
