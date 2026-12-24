# Registration

Aligning fUSI recordings across sessions, subjects, or to a reference anatomy with ConfUSIus's volume registration tools.

- [![Registration of two sessions from the same subject](<https://confusius.tools/shared-assets/b0c681020682f5ea98aca6c8e2ef8d3d5c0b9ae50e27e4000172c3b390dda2cb.png#only-light>)![Registration of two sessions from the same subject](<https://confusius.tools/shared-assets/f50b67611a14f6f8e335cd05d167a87816bb39b40a91e8591cfa898041bc837e.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject/index.md>)This example shows how to align two power Doppler images acquired from the same subject in different sessions. We use `register_volume` with a rigid transform, which is appropriate when the imaged anatomy is the same but the probe placement differs slightly between the two recordings.

  ---

  **[Registration of two sessions from the same subject](<https://confusius.tools/0.11.2/examples/_built/registration/register_volume_same_subject/index.md>)**
- [![Motion correction of a single recording](<https://confusius.tools/shared-assets/e0e404688c1459c8d9b97980ee86803f8de27b8fece5ea4859748727dfcd023a.png#only-light>)![Motion correction of a single recording](<https://confusius.tools/shared-assets/06f5c4fac048ba1d2d7f51e571f3b76366fe65da1c2e700b455bacd39a6d6d65.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/volumewise_motion_correction/index.md>)This example shows how to correct volume-to-volume brain motion in one fUSI recording with `register_volumewise`. For this example, we use a short subset of an open-field 2D+t recording from the Cybis Pereira 2026 dataset\[^collection\]. After volumewise registration, we inspect three things that are useful in practice:

  ---

  **[Motion correction of a single recording](<https://confusius.tools/0.11.2/examples/_built/registration/volumewise_motion_correction/index.md>)**
- [![Register a recording to an Allen fUSI template](<https://confusius.tools/shared-assets/057dad93a66e09307fc0e1d41d9ace7d710c6089de7f56a3047eff2a50ce4009.png#only-light>)![Register a recording to an Allen fUSI template](<https://confusius.tools/shared-assets/2bd7238e9eefba1fed77375715e5aa41a4b418a5124e27039e15cc7eda510757.png#only-dark>)](<https://confusius.tools/0.11.2/examples/_built/registration/register_to_allen_fusi_template/index.md>)This example shows the full workflow for aligning a single-slice fUSI recording to one of ConfUSIus's Allen-space fUSI templates: fetch the recording and the template, initialize and refine the registration, inspect diagnostic overlays, resample the Allen Mouse Brain Atlas onto the recording's native grid, and save the aligned atlas for reuse.

  ---

  **[Register a recording to an Allen fUSI template](<https://confusius.tools/0.11.2/examples/_built/registration/register_to_allen_fusi_template/index.md>)**
