# Functional Connectivity

Computing functional connectivity (FC) measures from fUSI data using brain region parcellations or data-driven approaches.

- [![Atlas-based region correlation matrix](<https://confusius.tools/shared-assets/2f28c3b2aa13f5af902e09f110744522d3d9977ccf635e3233eeed0e4598430d.png#only-light>)![Atlas-based region correlation matrix](<https://confusius.tools/shared-assets/ca09a3c23778700e4892b85ca21146783d193774690778d358509bbc429543ec.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_correlation_matrix/index.md>)This example shows an end-to-end regional functional connectivity (FC) analysis: briefly register a single-slice fUSI recording to an Allen-space template, bring the Allen Mouse Brain Atlas into the recording's native space, extract region-averaged signals, and visualize their pairwise correlation with `plot_matrix`.

  ---

  **[Atlas-based region correlation matrix](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_correlation_matrix/index.md>)**
- [![Atlas-based seed connectivity maps](<https://confusius.tools/shared-assets/0fc4510ad96df2603798fbdeb620c3af1c7010c4f1b0a8d082c47127534bcece.png#only-light>)![Atlas-based seed connectivity maps](<https://confusius.tools/shared-assets/e101930fe4c86203f925a3e75af948c0d47332752255d6a0c7569d61e8a33d58.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_seed_map/index.md>)This example computes voxel-wise seed-based functional connectivity maps: register a single-slice fUSI recording to an Allen-space template, bring an Allen Mouse Brain Atlas into the recording's native space, pick four atlas regions of interest as seeds, and correlate each seed's signal against every voxel with `SeedBasedMaps`. Each resulting map is displayed with `plot_stat_map`, using the resampled Allen template volume as background.

  ---

  **[Atlas-based seed connectivity maps](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_seed_map/index.md>)**
