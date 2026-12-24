# Transforms 101

A VoxelData array stores values on a voxel grid positioned in world space by a [voxel-to-world affine](<https://confusius.tools/voxeldata/latest/user-guide/voxeldata/#voxel-to-world-affine>). The [`.vd`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor>) accessor lets you translate, rotate, zoom, and flip that grid by updating its affine. **The data values are not resampled**: resampling occurs when plotting (e.g., [`plot_volume`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_volume> "<span class=\"doc doc-object-name doc-function-name\">plot_volume</span>")) or when requested explicitly (e.g., [`resample_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span>")).

In this example, we'll transform one `z` slice of the mouse fUSI template from Pepe, Mariani et al. (2026)[^/0.11.2/examples/_built/io/transforms_101/#collection], keeping the full template as a fixed background.

```python
from collections.abc import Mapping

import matplotlib as mpl
import matplotlib.pyplot as plt
import numpy as np
import xarray as xr
from matplotlib.patches import Rectangle
from mpl_toolkits.mplot3d.art3d import Poly3DCollection

import confusius as cf

# Adapt background color to the current Matplotlib style.
bg_color = mpl.colors.to_hex(mpl.rcParams["figure.facecolor"])

# Keep notebook output compact for large DataArray displays.
xr.set_options(display_expand_data=False, display_expand_attrs=False)

template = cf.datasets.fetch_template_pepe_mariani_2026().fusi.scale.power()

# World coordinates are lazily derived from the voxel-to-world affine. Read the z value
# of the first voxel of each plane in a 0.6 mm band.
slice_coords = template.sel(z=slice(5.8, 6.4)).z.values[:, 0, 0]

# Pass a list so the plane keeps its k dimension and stays a VoxelData array.
plane = template.sel(z=[slice_coords[3]])
plane
```

```
If you use this template in your work, please cite the following source:

Pepe, C., Mariani, J.-C., Urosevic, M., Gini, S., Stuefer, A., Ricci, F., Galbusera, A., Iurilli, G., & Gozzi, A. 
(2026). Structural and dynamic embedding of the mouse functional connectome revealed by functional ultrasound 
imaging (fUSI). bioRxiv. https://doi.org/10.64898/2026.02.05.704055
```

xarray.DataArray

'pepe-mariani-2026-fusi-template'

- k: 1
- j: 91
- i: 116

- [ ]

  dask.array\<chunksize=(1, 91, 116), meta=np.ndarray\>

  <table>     <tr>         <td>             <table style="border-collapse: collapse;">                 <thead>                     <tr>                         <td> </td>                         <th> Array </th>                         <th> Chunk </th>                     </tr>                 </thead>                 <tbody>                      <tr>                         <th> Bytes </th>                         <td> 82.47 kiB </td>                         <td> 82.47 kiB </td>                     </tr>                      <tr>                         <th> Shape </th>                         <td> (1, 91, 116) </td>                         <td> (1, 91, 116) </td>                     </tr>                     <tr>                         <th> Dask graph </th>                         <td colspan="2"> 1 chunks in 6 graph layers </td>                     </tr>                     <tr>                         <th> Data type </th>                         <td colspan="2"> float64 numpy.ndarray </td>                     </tr>                 </tbody>             </table>         </td>         <td>                  </td>     </tr> </table>
- [x] Coordinates: (6)☐ ☐

  - k

    (k)

    int64

    39

    ☐ ☐

    ```
    array([39])
    ```
  - j

    (j)

    int64

    0 1 2 3 4 5 6 ... 85 86 87 88 89 90

    ☐ ☐

    ```
    array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
           18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35,
           36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53,
           54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71,
           72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89,
           90])
    ```
  - i

    (i)

    int64

    0 1 2 3 4 5 ... 111 112 113 114 115

    ☐ ☐

    ```
    array([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,  10,  11,  12,  13,
            14,  15,  16,  17,  18,  19,  20,  21,  22,  23,  24,  25,  26,  27,
            28,  29,  30,  31,  32,  33,  34,  35,  36,  37,  38,  39,  40,  41,
            42,  43,  44,  45,  46,  47,  48,  49,  50,  51,  52,  53,  54,  55,
            56,  57,  58,  59,  60,  61,  62,  63,  64,  65,  66,  67,  68,  69,
            70,  71,  72,  73,  74,  75,  76,  77,  78,  79,  80,  81,  82,  83,
            84,  85,  86,  87,  88,  89,  90,  91,  92,  93,  94,  95,  96,  97,
            98,  99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111,
           112, 113, 114, 115])
    ```
  - z

    (k, j, i)

    float64

    6.13 6.13 6.13 ... 6.13 6.13 6.13

    ☐ ☐

    **units**

    mm

    ```
    [10556 values with dtype=float64]
    ```
  - y

    (k, j, i)

    float64

    0.7195 0.7195 0.7195 ... 9.72 9.72

    ☐ ☐

    **units**

    mm

    ```
    [10556 values with dtype=float64]
    ```
  - x

    (k, j, i)

    float64

    \-0.5957 -0.4857 ... 11.94 12.05

    ☐ ☐

    **units**

    mm

    ```
    [10556 values with dtype=float64]
    ```
- [ ] Indexes: (4)☐ ☐

  - k

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([39], dtype='int64', name='k'))
    ```
  - j

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
           18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35,
           36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53,
           54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71,
           72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89,
           90],
          dtype='int64', name='j'))
    ```
  - i

    PandasIndex

    ☐ ☐

    ```
    PandasIndex(Index([  0,   1,   2,   3,   4,   5,   6,   7,   8,   9,
           ...
           106, 107, 108, 109, 110, 111, 112, 113, 114, 115],
          dtype='int64', name='i', length=116))
    ```
  - z  
    y  
    x

    VoxelToWorldIndex

    ☐ ☐

    ```
    <voxeldata.index.VoxelToWorldIndex object at 0x7f5112d21450>
    ```
- [ ] Attributes: (4)

  **sform\_code**

  5

  **qform\_code**

  1

  **citation**

  Pepe, C., Mariani, J.-C., Urosevic, M., Gini, S., Stuefer, A., Ricci, F., Galbusera, A., Iurilli, G., & Gozzi, A. (2026). Structural and dynamic embedding of the mouse functional connectome revealed by functional ultrasound imaging (fUSI). bioRxiv. https://doi.org/10.64898/2026.02.05.704055

  **scaling**

  |x|^0.5

Before any transform, the selected plane aligns with the fourth `z` panel. In the composite plots, the template appears red, while the plane appears cyan. Where they overlap, the color is white.

```python
# Options shared by the six-panel composites. The figure is wide, so use a large font.
# Normalize each panel's slices independently so the untouched plane maps to the same
# intensities as the template slice and their overlap is white.
panel_kwargs = {
    "slice_coords": slice_coords,
    "bg_color": bg_color,
    "fontsize": 20,
    "normalize_strategy": "per_slice",
}

_ = template.fusi.plot.composite(plane, **panel_kwargs)
```

[![Example output from cell 4, image 0](<https://confusius.tools/shared-assets/d0e37556832ac1d9734f5347b5029891841180932a3bffa7f151c8b6c1ba02e4.png#only-light>)](<https://confusius.tools/shared-assets/d0e37556832ac1d9734f5347b5029891841180932a3bffa7f151c8b6c1ba02e4.png#only-light>)[![Example output from cell 4, image 0](<https://confusius.tools/shared-assets/eee2fadfee5e71262fd1dd523350b863373b37b40aa74aacb58f5fd29412967d.png#only-dark>)](<https://confusius.tools/shared-assets/eee2fadfee5e71262fd1dd523350b863373b37b40aa74aacb58f5fd29412967d.png#only-dark>)

## Rotate

[`.vd.rotate()`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.rotate>) takes an angle in degrees and a world-axis name. By default, it rotates about the **geometry center**: the midpoint of the array's bounding box, available as [`.vd.geometry_center`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.geometry_center>). Here, a 30° rotation about `z` turns the plane in place. The yellow dot marks the fixed point.

```python
rotated_about_center = plane.vd.rotate(30, "z")

center = plane.vd.geometry_center
plotter = template.fusi.plot.composite(rotated_about_center, **panel_kwargs)
_ = plotter.axes.ravel()[3].plot(
    center["x"],
    center["y"],
    "o",
    color="yellow",
    markersize=15,
)
```

[![Example output from cell 6, image 0](<https://confusius.tools/shared-assets/0c4479fbf3dc80f54d5745a264fe677d0554ce13c11002e85c3126559c1a9b54.png#only-light>)](<https://confusius.tools/shared-assets/0c4479fbf3dc80f54d5745a264fe677d0554ce13c11002e85c3126559c1a9b54.png#only-light>)[![Example output from cell 6, image 0](<https://confusius.tools/shared-assets/59c8c2b0cfef1af81c4eda727eb1899defd873f33480a22480c9151478f63691.png#only-dark>)](<https://confusius.tools/shared-assets/59c8c2b0cfef1af81c4eda727eb1899defd873f33480a22480c9151478f63691.png#only-dark>)

The composite plots only show the transformed plane sliced along the red template's `z` axis. When transforms change the plane's `z` position, each template panel will only show narrow intersections of the transformed plane. To help visualize the full 3D geometry, we can plot the original and transformed planes in 3D. The 3D views will show the original plane in red, the transformed plane in cyan, and the transformation center in yellow. Rotation axes are also drawn as yellow arrows.

As in the composite plots, `+x` points right, `+y` down, and `+z` toward the viewer. Positive rotations follow the right-hand rule in `(z, y, x)` world coordinates: with your right thumb along `+z`, your fingers curl from `+y` toward `+x`.

> [!NOTE]
>
> **Code for `plot_plane_in_3d` helper**
>
> ```python
> def plot_plane_in_3d(before, after, center=None, axis=None, thickness=5):
>     """Show a plane before (red) and after (cyan) a transform."""
>     box = template.vd.bounding_box
>     template_min = np.array([box[dim][0] for dim in "zyx"])
>     template_max = np.array([box[dim][1] for dim in "zyx"])
>
>     fig = plt.figure(figsize=(7, 4), layout="constrained", facecolor=bg_color)
>     ax = fig.add_subplot(projection="3d", facecolor=bg_color)
>     ax.computed_zorder = False  # Keep the pivot and arrows in front of the slabs.
>
>     # Draw voxel-edge corners, including on cropped arrays. Thicken thin planes
>     # for visibility unless a smaller thickness is requested.
>     k = before.k.item()
>     j_min, j_max = before.j.values[[0, -1]]
>     i_min, i_max = before.i.values[[0, -1]]
>     corners = np.array(
>         [
>             [kk, jj, ii, 1]
>             for kk in (k - thickness / 2, k + thickness / 2)
>             for jj in (j_min - 0.5, j_max + 0.5)
>             for ii in (i_min - 0.5, i_max + 0.5)
>         ]
>     )
>     faces = [
>         [0, 1, 3, 2],
>         [4, 5, 7, 6],
>         [0, 1, 5, 4],
>         [2, 3, 7, 6],
>         [0, 2, 6, 4],
>         [1, 3, 7, 5],
>     ]
>
>     world_corners = []
>     for array, color in ((before, "red"), (after, "cyan")):
>         # Apply the affine, then reorder world (z, y, x) for display as (z, x, y).
>         world = (array.vd.voxel_to_world @ corners.T)[:3].T[:, [0, 2, 1]]
>         world_corners.append(world)
>         ax.add_collection3d(
>             Poly3DCollection(
>                 [world[face] for face in faces],
>                 facecolor=color,
>                 edgecolor=color,
>                 alpha=0.35,
>             )
>         )
>
>     # Expand the template bounds to contain both slabs, including enlarged zooms.
>     all_corners = np.concatenate(world_corners)
>     limits_min = np.minimum(template_min[[0, 2, 1]], all_corners.min(axis=0))
>     limits_max = np.maximum(template_max[[0, 2, 1]], all_corners.max(axis=0))
>     extent = limits_max - limits_min
>     padding = 0.02 * extent
>     limits_min -= padding
>     limits_max += padding
>
>     # Mark the fixed point and positive world axes.
>     if center is not None:
>         if isinstance(center, Mapping):
>             center = [center[name] for name in "zyx"]
>         center = np.asarray(center, dtype=float)[[0, 2, 1]]
>
>         arrow_length = 0.15 * np.linalg.norm(limits_max - limits_min)
>
>         for name in axis or "":
>             direction = np.zeros(3)
>             direction["zxy".index(name)] = 1
>
>             ax.quiver(
>                 *center,
>                 *direction,
>                 length=arrow_length,
>                 normalize=True,
>                 color="yellow",
>                 linewidth=2.5,
>                 arrow_length_ratio=0.25,
>             )
>             ax.text(
>                 *(center + 1.1 * arrow_length * direction),
>                 f"+{name}",
>                 color="yellow",
>             )
>
>         ax.plot(*center, "o", color="yellow", markersize=8)
>
>     # Match the composite panels: x right, y down, +z toward the viewer.
>     for setter, low, high in zip(
>         (ax.set_xlim, ax.set_ylim, ax.set_zlim), limits_min, limits_max
>     ):
>         setter(low, high)
>     ax.invert_zaxis()
>     ax.set_box_aspect(limits_max - limits_min, zoom=0.85)
>     ax.set_proj_type("ortho")
>     ax.view_init(elev=25, azim=20)
>     ax.set_zlabel("y (mm)")
>
>     # Put the world x and z labels on the front edges, away from the slabs.
>     ax.xaxis.set_tick_params(labelcolor="none")
>     ax.yaxis.set_tick_params(labelcolor="none")
>     z_min, x_min, _ = limits_min
>     z_max, x_max, y_max = limits_max
>     gap = 0.02 * max(limits_max - limits_min)
>
>     for x in ax.get_yticks():
>         if x_min <= x <= x_max:
>             ax.text(z_max, x, y_max + gap, f"{x:g}", ha="center", va="top")
>     for z in ax.get_xticks()[::2]:
>         if z_min <= z <= z_max:
>             ax.text(z, x_max + gap, y_max, f"{z:g}", ha="left", va="center")
>     ax.text(
>         z_max, (x_min + x_max) / 2, y_max + 4 * gap, "x (mm)", ha="center", va="top"
>     )
>     ax.text(
>         (z_min + z_max) / 2, x_max + 5 * gap, y_max, "z (mm)", ha="left", va="center"
>     )
>     return ax
> ```

```python
_ = plot_plane_in_3d(plane, rotated_about_center, center=center, axis="z")
```

[![Example output from cell 9, image 0](<https://confusius.tools/shared-assets/a4617f7089f0c9c89d0fdf031aef2094e978cbdc88398bf6229d14fbe57a858b.png#only-light>)](<https://confusius.tools/shared-assets/a4617f7089f0c9c89d0fdf031aef2094e978cbdc88398bf6229d14fbe57a858b.png#only-light>)[![Example output from cell 9, image 0](<https://confusius.tools/shared-assets/ebc5f5ccd2836a5f7d54c378fac3088e8ffa9b897ad1d67931cc7bc7a5cd0df1.png#only-dark>)](<https://confusius.tools/shared-assets/ebc5f5ccd2836a5f7d54c378fac3088e8ffa9b897ad1d67931cc7bc7a5cd0df1.png#only-dark>)

### Rotate about a given point

To rotate about a given point rather than the geometry center, pass its world position as `center`. Here, we select a point slightly offset from the top-left corner (yellow dot), so the plane swings around that point instead of turning in place.

The first sampled voxel's world position is available as [`.vd.origin`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.origin>); passing `center="origin"` uses it directly.

```python
first_voxel = plane.vd.origin
pivot = {dim: first_voxel[dim] + offset for dim, offset in zip("zyx", (0.0, 2.5, 2.5))}
rotated_about_pivot = plane.vd.rotate(30, "z", center=pivot)

plotter = template.fusi.plot.composite(rotated_about_pivot, **panel_kwargs)
_ = plotter.axes.ravel()[3].plot(
    pivot["x"],
    pivot["y"],
    "o",
    color="yellow",
    markersize=15,
    clip_on=False,
)
```

[![Example output from cell 11, image 0](<https://confusius.tools/shared-assets/57da51fdce7695a477c438307ebcf231bd8b16bb0d3b9d2564edebb993d46fd2.png#only-light>)](<https://confusius.tools/shared-assets/57da51fdce7695a477c438307ebcf231bd8b16bb0d3b9d2564edebb993d46fd2.png#only-light>)[![Example output from cell 11, image 0](<https://confusius.tools/shared-assets/48095f9fc87976973f6077cf5d7cf372b6e078948a5027aeeefc815fea968bb7.png#only-dark>)](<https://confusius.tools/shared-assets/48095f9fc87976973f6077cf5d7cf372b6e078948a5027aeeefc815fea968bb7.png#only-dark>)

```python
_ = plot_plane_in_3d(plane, rotated_about_pivot, center=pivot, axis="z")
```

[![Example output from cell 12, image 0](<https://confusius.tools/shared-assets/588b26713d529e02863e003b9eed1acd32c497660cc24528afcaf41d0c69a637.png#only-light>)](<https://confusius.tools/shared-assets/588b26713d529e02863e003b9eed1acd32c497660cc24528afcaf41d0c69a637.png#only-light>)[![Example output from cell 12, image 0](<https://confusius.tools/shared-assets/45724b038656bfce7b66e264010198439ba954c3e5f84532508e05bbf7cef1e3.png#only-dark>)](<https://confusius.tools/shared-assets/45724b038656bfce7b66e264010198439ba954c3e5f84532508e05bbf7cef1e3.png#only-dark>)

### Rotate out of the plane

Rotating about `y` tilts the plane away from its original `z` position. It now intersects several `z` panels, each showing a narrow band that shifts along `x`.

```python
tilted = plane.vd.rotate(15, "y")

_ = template.fusi.plot.composite(tilted, **panel_kwargs)
```

[![Example output from cell 14, image 0](<https://confusius.tools/shared-assets/f7ee499e0c635590804ecaf287cf72a306fe487ff3c022a482e04a2b1e89d274.png#only-light>)](<https://confusius.tools/shared-assets/f7ee499e0c635590804ecaf287cf72a306fe487ff3c022a482e04a2b1e89d274.png#only-light>)[![Example output from cell 14, image 0](<https://confusius.tools/shared-assets/1f48a865bb92a6f64971b27ffc4f1360821a3af81aa9b389b996b094d9e11451.png#only-dark>)](<https://confusius.tools/shared-assets/1f48a865bb92a6f64971b27ffc4f1360821a3af81aa9b389b996b094d9e11451.png#only-dark>)

```python
_ = plot_plane_in_3d(plane, tilted, center=center, axis="y")
```

[![Example output from cell 15, image 0](<https://confusius.tools/shared-assets/e79d8361705509ab2a85594ff585c231a278cfd5fb2637227f4278d0cb255f8f.png#only-light>)](<https://confusius.tools/shared-assets/e79d8361705509ab2a85594ff585c231a278cfd5fb2637227f4278d0cb255f8f.png#only-light>)[![Example output from cell 15, image 0](<https://confusius.tools/shared-assets/fecd724b85eda9075611d263dadcbbb5d281c0019ea7fa5f63ec5ed75888f2d8.png#only-dark>)](<https://confusius.tools/shared-assets/fecd724b85eda9075611d263dadcbbb5d281c0019ea7fa5f63ec5ed75888f2d8.png#only-dark>)

A view sliced along `y` shows the full tilt. The yellow rectangle marks the [`.vd.bounding_box`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.bounding_box>) of the six `z` panels above: they cover only a small part of the tilted plane.

```python
plotter = template.fusi.plot.composite(
    tilted, slice_mode="y", slice_coords=[3], bg_color=bg_color
)

bounding_box = template.sel(z=slice_coords).vd.bounding_box
z_min, z_max = bounding_box["z"]
x_min, x_max = bounding_box["x"]
_ = plotter.axes.ravel()[0].add_patch(
    Rectangle(
        (x_min, z_min), x_max - x_min, z_max - z_min, fill=False, edgecolor="yellow"
    )
)
```

[![Example output from cell 17, image 0](<https://confusius.tools/shared-assets/15448cea87520fdbba50346fa41f258d001ced53ad0433ee94234fc3deb783a2.png#only-light>)](<https://confusius.tools/shared-assets/15448cea87520fdbba50346fa41f258d001ced53ad0433ee94234fc3deb783a2.png#only-light>)[![Example output from cell 17, image 0](<https://confusius.tools/shared-assets/e29542a4b0ff9f30b14dd7ac1a12ed3164a765fa3f825a3945edc851f5d87809.png#only-dark>)](<https://confusius.tools/shared-assets/e29542a4b0ff9f30b14dd7ac1a12ed3164a765fa3f825a3945edc851f5d87809.png#only-dark>)

### Rotate about multiple axes

`rotate` also accepts multiple angles and axes, applied in order about the fixed world axes. Here we rotate -10° about `z`, then 20° about `y`, then 30° about `x`. Changing the order changes the result, as rotations are not generally commutative. As before, the `z` panels show only narrow intersections of the transformed plane.

```python
rotated_about_point = plane.vd.rotate((-10, 20, 30), "zyx", center=pivot)

plotter = template.fusi.plot.composite(rotated_about_point, **panel_kwargs)
_ = plotter.axes.ravel()[3].plot(
    pivot["x"],
    pivot["y"],
    "o",
    color="yellow",
    markersize=15,
)
```

[![Example output from cell 19, image 0](<https://confusius.tools/shared-assets/bb01386861d48ce1a1128c79e0e0d4f1b15eb4284335684aaee50c5e32013f8a.png#only-light>)](<https://confusius.tools/shared-assets/bb01386861d48ce1a1128c79e0e0d4f1b15eb4284335684aaee50c5e32013f8a.png#only-light>)[![Example output from cell 19, image 0](<https://confusius.tools/shared-assets/33bbd30ca60c9c3515bb0f9272d72681687d3fc705acf742efcc4cf6bb1a94b5.png#only-dark>)](<https://confusius.tools/shared-assets/33bbd30ca60c9c3515bb0f9272d72681687d3fc705acf742efcc4cf6bb1a94b5.png#only-dark>)

The 3D view shows the shared pivot and all three fixed world axes. The axes indicate the successive rotations, not the path taken by the plane.

```python
_ = plot_plane_in_3d(plane, rotated_about_point, center=pivot, axis="zyx")
```

[![Example output from cell 21, image 0](<https://confusius.tools/shared-assets/c304917a543715308678d54862794ade29ea9cfa6db4c24f333c3346ffacfc92.png#only-light>)](<https://confusius.tools/shared-assets/c304917a543715308678d54862794ade29ea9cfa6db4c24f333c3346ffacfc92.png#only-light>)[![Example output from cell 21, image 0](<https://confusius.tools/shared-assets/2aab23f6140645c5c026f5dc1f1fd9bd457713e45808f75e8a7dc5e5fb9007c8.png#only-dark>)](<https://confusius.tools/shared-assets/2aab23f6140645c5c026f5dc1f1fd9bd457713e45808f75e8a7dc5e5fb9007c8.png#only-dark>)

## Translate

[`translate`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.translate>) shifts the grid by a `(z, y, x)` vector in world units (millimetres here). The vector `(-0.2, 1, 3)` moves the plane -0.2 mm along `z` (two panels), 1 mm along `y`, and 3 mm along `x`.

```python
translated = plane.vd.translate((-0.2, 1, 3))

_ = template.fusi.plot.composite(translated, **panel_kwargs)
```

[![Example output from cell 23, image 0](<https://confusius.tools/shared-assets/81d1e7f74da23e7648b464d9d700bc232956d5e20337f156f96378814ce3dcb0.png#only-light>)](<https://confusius.tools/shared-assets/81d1e7f74da23e7648b464d9d700bc232956d5e20337f156f96378814ce3dcb0.png#only-light>)[![Example output from cell 23, image 0](<https://confusius.tools/shared-assets/8938d3eb6e13fca80a84cc7683da3e02c50b9fb9e1045d995a80e961c84e93ac.png#only-dark>)](<https://confusius.tools/shared-assets/8938d3eb6e13fca80a84cc7683da3e02c50b9fb9e1045d995a80e961c84e93ac.png#only-dark>)

In 3D, the displacement along all three axes is easier to see. A translation has no fixed point.

```python
_ = plot_plane_in_3d(plane, translated)
```

[![Example output from cell 25, image 0](<https://confusius.tools/shared-assets/07cbc492774dd9f4a3df31abd39c64c731979f1e2095127ef8558c2643c57152.png#only-light>)](<https://confusius.tools/shared-assets/07cbc492774dd9f4a3df31abd39c64c731979f1e2095127ef8558c2643c57152.png#only-light>)[![Example output from cell 25, image 0](<https://confusius.tools/shared-assets/4112a20cbc38deaa04a420105e2a34e47395f7209478bc1ad8762f966d2d5dc6.png#only-dark>)](<https://confusius.tools/shared-assets/4112a20cbc38deaa04a420105e2a34e47395f7209478bc1ad8762f966d2d5dc6.png#only-dark>)

## Zoom

[`zoom`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.zoom>) scales the grid about its geometry center by default. A factor of 2 doubles its size along every axis, **including its thickness along `z`**, so the plane appears in several `z` panels. Its center stays fixed, while the brain appears twice as large.

```python
zoomed_about_center = plane.vd.zoom(2)

plotter = template.fusi.plot.composite(zoomed_about_center, **panel_kwargs)
_ = plotter.axes.ravel()[3].plot(
    center["x"],
    center["y"],
    "o",
    color="yellow",
    markersize=15,
)
```

[![Example output from cell 27, image 0](<https://confusius.tools/shared-assets/cb919149c4198c80ef4bb38cf65ed931c2a2030a9fc0adbe24a090f5ceed626a.png#only-light>)](<https://confusius.tools/shared-assets/cb919149c4198c80ef4bb38cf65ed931c2a2030a9fc0adbe24a090f5ceed626a.png#only-light>)[![Example output from cell 27, image 0](<https://confusius.tools/shared-assets/3b320f1d99d93abed63d346bc76bb9fafcecf301e7a82be5e14daa2727c08904.png#only-dark>)](<https://confusius.tools/shared-assets/3b320f1d99d93abed63d346bc76bb9fafcecf301e7a82be5e14daa2727c08904.png#only-dark>)

The 3D view shows the enlarged plane and its doubled thickness.

```python
_ = plot_plane_in_3d(plane, zoomed_about_center, center=center)
```

[![Example output from cell 29, image 0](<https://confusius.tools/shared-assets/4d37fb24f2fecbb2bf18d9ddbe84d94f0a1a60d03b4c60a4194e2eb9e5501137.png#only-light>)](<https://confusius.tools/shared-assets/4d37fb24f2fecbb2bf18d9ddbe84d94f0a1a60d03b4c60a4194e2eb9e5501137.png#only-light>)[![Example output from cell 29, image 0](<https://confusius.tools/shared-assets/74cc5879e43be668a64b08d1dd64504777e45c03a03190855d74e6c7030d0026.png#only-dark>)](<https://confusius.tools/shared-assets/74cc5879e43be668a64b08d1dd64504777e45c03a03190855d74e6c7030d0026.png#only-dark>)

### Zoom about a given point

Zooming about a given point rather than the geometry center is similar to rotating about a given point. The zoom factor is applied to the distance of each voxel from the fixed point. Here, we zoom about the same pivot as the rotation above. The plane expands away from it, leaving only the pivot fixed.

```python
zoomed_about_pivot = plane.vd.zoom(2, center=pivot)

plotter = template.fusi.plot.composite(zoomed_about_pivot, **panel_kwargs)
_ = plotter.axes.ravel()[3].plot(
    pivot["x"],
    pivot["y"],
    "o",
    color="yellow",
    markersize=15,
    clip_on=False,
)
```

[![Example output from cell 31, image 0](<https://confusius.tools/shared-assets/be418260d6af22fcd01739dba9125cc0cf95adca6291afac4a429a99a78369d0.png#only-light>)](<https://confusius.tools/shared-assets/be418260d6af22fcd01739dba9125cc0cf95adca6291afac4a429a99a78369d0.png#only-light>)[![Example output from cell 31, image 0](<https://confusius.tools/shared-assets/f1a02caebdfc1f8875774126bb588219b380be445e49b4e5ab84bf1e022af54a.png#only-dark>)](<https://confusius.tools/shared-assets/f1a02caebdfc1f8875774126bb588219b380be445e49b4e5ab84bf1e022af54a.png#only-dark>)

```python
_ = plot_plane_in_3d(plane, zoomed_about_pivot, center=pivot)
```

[![Example output from cell 32, image 0](<https://confusius.tools/shared-assets/85331305cd0e1b0fd6fcdeeb9822efb424c77108f4320557764140f2044a189f.png#only-light>)](<https://confusius.tools/shared-assets/85331305cd0e1b0fd6fcdeeb9822efb424c77108f4320557764140f2044a189f.png#only-light>)[![Example output from cell 32, image 0](<https://confusius.tools/shared-assets/1f06b893fa7b470dbe20194ba0c021b1e35eb1408e947bafdad0edc50f7c0529.png#only-dark>)](<https://confusius.tools/shared-assets/1f06b893fa7b470dbe20194ba0c021b1e35eb1408e947bafdad0edc50f7c0529.png#only-dark>)

## Flip

[`flip`](<https://confusius.tools/voxeldata/latest/api/accessors/#voxeldata.accessors.VoxelDataAccessor.flip>) reflects the array across a plane perpendicular to a world axis. Like rotation and zoom, it uses the geometry center by default. To make the reflection clearer, we'll keep only one half of the brain and reflect it along world `x` about the **original plane's** center. This moves it to the opposite hemisphere without changing its data values.

> [!WARNING]
>
> **Anatomical orientation**
>
> Flipping an axis can reverse anatomical left and right, depending on the coordinate convention. A single-axis flip also reverses the handedness of the coordinate system. Always verify anatomical orientation when flipping data, especially before atlas registration or comparing datasets.

We crop along `i` here because it follows the left-right direction in this template.

```python
hemisphere = plane.isel(i=slice(0, plane.sizes["i"] // 2))
_ = template.fusi.plot.composite(hemisphere, **panel_kwargs)
```

[![Example output from cell 34, image 0](<https://confusius.tools/shared-assets/e9881b46d184214ca21ca4730fbfd7ea4728ec4bce99737bebd515f611df5bc5.png#only-light>)](<https://confusius.tools/shared-assets/e9881b46d184214ca21ca4730fbfd7ea4728ec4bce99737bebd515f611df5bc5.png#only-light>)[![Example output from cell 34, image 0](<https://confusius.tools/shared-assets/dca4b16533e964b54be4d2a451aff6a79df467484854671204167e36137f4ac1.png#only-dark>)](<https://confusius.tools/shared-assets/dca4b16533e964b54be4d2a451aff6a79df467484854671204167e36137f4ac1.png#only-dark>)

```python
flipped = hemisphere.vd.flip("x", center=center)
_ = template.fusi.plot.composite(flipped, **panel_kwargs)
```

[![Example output from cell 35, image 0](<https://confusius.tools/shared-assets/fcd345e6e80090c394a34cb411d128253546a35bfbdcd61defc8288ce9098ca0.png#only-light>)](<https://confusius.tools/shared-assets/fcd345e6e80090c394a34cb411d128253546a35bfbdcd61defc8288ce9098ca0.png#only-light>)[![Example output from cell 35, image 0](<https://confusius.tools/shared-assets/0f6a554cfe7401f28e6ee1a6124b2aa25cd342239486c12f0768a49417d91c61.png#only-dark>)](<https://confusius.tools/shared-assets/0f6a554cfe7401f28e6ee1a6124b2aa25cd342239486c12f0768a49417d91c61.png#only-dark>)

The 3D view shows the original and reflected halves on opposite sides of the fixed point (yellow). Unlike reversing the array with `isel`, `flip` changes only its voxel-to-world affine; the voxel labels and values stay unchanged. The full plane's `center` is passed explicitly because the cropped hemisphere has a different geometry center.

```python
_ = plot_plane_in_3d(hemisphere, flipped, center=center)
```

[![Example output from cell 37, image 0](<https://confusius.tools/shared-assets/ae7557eea755f459289351ce0938682be378bbbcae3da486ad6e2eebe8c91f1e.png#only-light>)](<https://confusius.tools/shared-assets/ae7557eea755f459289351ce0938682be378bbbcae3da486ad6e2eebe8c91f1e.png#only-light>)[![Example output from cell 37, image 0](<https://confusius.tools/shared-assets/38f06e3ae60515583ff53be5e1355c7f039685834ce8e7e74068ae2dd86f94e2.png#only-dark>)](<https://confusius.tools/shared-assets/38f06e3ae60515583ff53be5e1355c7f039685834ce8e7e74068ae2dd86f94e2.png#only-dark>)

## Summary

Every transform returns a new DataArray with unchanged data values and voxel labels (`k`, `j`, `i`). Only the voxel-to-world affine changes, along with the world coordinates derived from it. Space transforms such as `sform` are re-expressed at the same time, so each voxel keeps its position in those reference spaces. The cells below confirm that the values are unchanged and compare the affines before and after zooming.

> [!WARNING]
>
> **Transform order matters!**
>
> Transforms are not always commutative:
>
> - **Translations** commute: their displacements add up.
> - **Rotations** about the same axis and pivot commute, but rotations about different axes generally do not.
> - **Zooms and flips** about the same pivot commute with each other when they scale or reflect along the fixed world axes.
> - **Mixed transforms** generally do not commute. However, a uniform zoom and rotation about the same fixed point do commute.

To place a transformed array on another voxel grid, use [`resample_like`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span>"). This is what [`plot_composite`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_composite> "<span class=\"doc doc-object-name doc-function-name\">plot_composite</span>") does internally to display the transformed plane on the template grid.

```python
np.array_equal(zoomed_about_center.values, plane.values)
```

```text
True
```

```python
plane.vd.voxel_to_world
```

```text
array([[ 0.1       ,  0.        ,  0.        ,  2.229563  ],
       [ 0.        ,  0.1       ,  0.        ,  0.71954763],
       [ 0.        ,  0.        ,  0.11      , -0.59572703],
       [ 0.        ,  0.        ,  0.        ,  1.        ]])
```

```python
zoomed_about_center.vd.voxel_to_world
```

```text
array([[ 0.2       ,  0.        ,  0.        , -1.67043706],
       [ 0.        ,  0.2       ,  0.        , -3.78045244],
       [ 0.        ,  0.        ,  0.22      , -6.92072699],
       [ 0.        ,  0.        ,  0.        ,  1.        ]])
```

---

**Total running time:** 24.5 s

[![Launch in Binder](<https://mybinder.org/badge_logo.svg>)](<https://mybinder.org/v2/gh/confusius-tools/confusius/v0.11.2?urlpath=lab/tree/docs/examples/01_io/05_transforms_101.py>) [![Download .py](<https://img.shields.io/badge/download-.py-3776AB?logo=python&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/io/transforms_101.py>) [![Download .ipynb](<https://img.shields.io/badge/download-.ipynb-F37626?logo=jupyter&logoColor=white>)](<https://confusius.tools/0.11.2/examples/_built/io/transforms_101.ipynb>)

## API used in this example

[`fetch_template_pepe_mariani_2026`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_template_pepe_mariani_2026> "<span class=\"doc doc-object-name doc-function-name\">fetch_template_pepe_mariani_2026</span> (<code>confusius.datasets._pepe_mariani_2026.fetch_template_pepe_mariani_2026</code>)") [`VolumePlotter`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter> "<span class=\"doc doc-object-name doc-class-name\">VolumePlotter</span> (<code>confusius.plotting.image.VolumePlotter</code>)") [`FUSIAccessor`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIAccessor> "<span class=\"doc doc-object-name doc-class-name\">FUSIAccessor</span> (<code>confusius.xarray.accessors.FUSIAccessor</code>)") [`FUSIAccessor.plot`](<https://confusius.tools/0.11.2/api/xarray/index.md#confusius.xarray.FUSIAccessor.plot> "<span class=\"doc doc-object-name doc-attribute-name\">plot</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span> (<code>confusius.xarray.accessors.FUSIAccessor.plot</code>)")

[^/0.11.2/examples/_built/io/transforms_101/#collection]: See [The ConfUSIus Dataset Collection](<https://confusius.tools/0.11.2/examples/_built/io/dataset_collection/index.md>) for available studies, formats, licenses, and reproducible subset downloads.
