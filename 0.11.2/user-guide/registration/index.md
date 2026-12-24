# Registration

> [!NOTE]
>
> **Coming soon**
>
> This page is currently under construction. The `registration` module provides tools for motion correction and spatial alignment:
>
> **Motion correction:**
>
> - [`register_volumewise`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volumewise> "<span class=\"doc doc-object-name doc-function-name\">register_volumewise</span>"): Register each frame in a 4D series to a reference volume.
> - [`extract_motion_parameters`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.extract_motion_parameters> "<span class=\"doc doc-object-name doc-function-name\">extract_motion_parameters</span>"): Extract rigid-body motion parameters from transformation matrices.
> - [`compute_framewise_displacement`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.compute_framewise_displacement> "<span class=\"doc doc-object-name doc-function-name\">compute_framewise_displacement</span>"): Compute frame-to-frame displacement from motion parameters.
> - [`create_motion_dataframe`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.create_motion_dataframe> "<span class=\"doc doc-object-name doc-function-name\">create_motion_dataframe</span>"): Create a DataFrame with motion parameters for visualization.
>
> **Volume registration:**
>
> - [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>"): Register a 3D volume to a reference using rigid, affine, or deformable transforms.
> - [`resample_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_volume> "<span class=\"doc doc-object-name doc-function-name\">resample_volume</span>"): Resample a volume onto a target grid (sizes, spacing, origin, direction).
> - [`resample_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span>"): Resample a volume onto the grid of a reference.
> - [`initialize_single_slice_rigid_transform`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.initialize_single_slice_rigid_transform> "<span class=\"doc doc-object-name doc-function-name\">initialize_single_slice_rigid_transform</span>"): Build a rigid initializer for single-slice volumes.
>
> **Affine utilities:**
>
> - [`compose_affine`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.compose_affine> "<span class=\"doc doc-object-name doc-function-name\">compose_affine</span>"): Compose multiple affine transformations into one.
> - [`decompose_affine`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.decompose_affine> "<span class=\"doc doc-object-name doc-function-name\">decompose_affine</span>"): Decompose an affine matrix into translation, rotation, and scaling components.
>
> **Displacement fields:**
>
> - [`invert_displacement_field`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.invert_displacement_field> "<span class=\"doc doc-object-name doc-function-name\">invert_displacement_field</span>"): Invert a dense displacement field.
> - [`sample_displacement_field`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.sample_displacement_field> "<span class=\"doc doc-object-name doc-function-name\">sample_displacement_field</span>") / [`sample_displacement_field_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.sample_displacement_field_like> "<span class=\"doc doc-object-name doc-function-name\">sample_displacement_field_like</span>"): Sample a registration transform as a displacement field on an explicit grid, or on the grid of a reference.
>
> Moving, fixed, and transform arrays must use the same [world units](<https://confusius.tools/0.11.2/user-guide/voxeldata/index.md#world-units>): convert one with `.vd.convert_world_units()` first. B-spline transforms keep their affine initialization in `.vd.transforms["bspline_initialization"]`.
>
> Please refer to the [API Reference](<https://confusius.tools/0.11.2/api/registration/index.md>) for more information.
