# GLM

Fit voxel-wise General Linear Models to fUSI recordings to map stimulus-driven activation.

- [![First-level GLM analysis of fUSI data](<https://confusius.tools/shared-assets/5203d0e1d83f6849b0226bdff88f4420656ce07a9199d71c7efc3f381bd201cf.png#only-light>)![First-level GLM analysis of fUSI data](<https://confusius.tools/shared-assets/00974b351d555f2c2d0bab2167583fe81f9823524309b3bf075ba55c38604d22.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/glm/first_level/index.md>)The General Linear Model (GLM) is the workhorse of task-based neuroimaging analysis. It treats every voxel independently and asks a simple question: how much of this voxel's time course can be explained by the experimental paradigm, once we account for nuisance signals such as slow drifts and physiological noise? Fitting that model voxel-by-voxel turns a fUSI recording into a statistical map that highlights where the brain responded to the stimulus.

  ---

  **[First-level GLM analysis of fUSI data](<https://confusius.tools/0.11.2/examples/_built/glm/first_level/index.md>)**
- [![Lagged first-level GLM analysis of fUSI data with a continuous regressor](<https://confusius.tools/shared-assets/e60333b8dd55e120280ef9a1e990559930490700b250823611e1eb9c8324b3c1.png#only-light>)![Lagged first-level GLM analysis of fUSI data with a continuous regressor](<https://confusius.tools/shared-assets/3789fb555afcdaa439b79aa32856a80e96459edaf785fff12781e1ad87e9c91e.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/glm/first_level_continuous/index.md>)This example reproduces the lagged-GLM analysis reported by Cybis Pereira *et al.* 2026\[^collection\], which uses functional ultrasound imaging of a freely moving rat exploring an open field with its body position tracked from video. Unlike the block-design task in the First-level GLM analysis of fUSI data example, the regressor of interest is a *continuous* variable measured throughout the recording, the animal's locomotion speed, and we ask at every voxel how much of the power Doppler time course tracks it at different lags.

  ---

  **[Lagged first-level GLM analysis of fUSI data with a continuous regressor](<https://confusius.tools/0.11.2/examples/_built/glm/first_level_continuous/index.md>)**
