# Atlases

A brain atlas ties every voxel of a template volume to a named region. In ConfUSIus an atlas is a plain [`xarray.Dataset`](<https://docs.xarray.dev/en/stable/generated/xarray.Dataset.html#xarray.Dataset>) on a common [VoxelData grid](<https://confusius.tools/0.11.2/user-guide/voxeldata/index.md#the-voxeldata-model>) (`k`/`j`/`i` voxel dims, derived world `z`/`y`/`x` coordinates), with three data variables ([`template`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.template> "<span class=\"doc doc-object-name doc-attribute-name\">template</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span>"), the anatomical template volume; [`annotation`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.annotation> "<span class=\"doc doc-object-name doc-attribute-name\">annotation</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span>"), integer region labels; and [`hemispheres`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.hemispheres> "<span class=\"doc doc-object-name doc-attribute-name\">hemispheres</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span>"), 1 = left, 2 = right), plus an [`.atlas`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor> "<span class=\"doc doc-object-name doc-class-name\">AtlasAccessor</span>") accessor that carries all atlas-aware operations. The structure hierarchy rides along in `Dataset.attrs["structures"]`, so a single object fully describes the atlas and its region tree.

## BrainGlobe Atlases

ConfUSIus does not ship its own atlases. It builds on the [BrainGlobe Atlas API](<https://brainglobe.info/documentation/brainglobe-atlasapi/index.html>), which packages dozens of community atlases behind one interface, and [`fetch_brainglobe_atlas`](<https://confusius.tools/0.11.2/api/datasets/index.md#confusius.datasets.fetch_brainglobe_atlas> "<span class=\"doc doc-object-name doc-function-name\">fetch_brainglobe_atlas</span>") fetches any of them by name:

```python
import confusius as cf

atlas = cf.datasets.fetch_brainglobe_atlas("allen_mouse_100um")
```

The first call downloads the atlas through BrainGlobe and caches it in BrainGlobe's own cache (`~/.brainglobe`, shared with other BrainGlobe tools); later calls read from the cache. Any name from the [BrainGlobe atlas list](<https://brainglobe.info/documentation/brainglobe-atlasapi/usage/atlas-details.html>) works, covering mouse, rat, human, zebrafish, and more, at several resolutions.

The returned object is the Dataset described above:

```pycon
>>> atlas
<xarray.Dataset> Size: 40MB
Dimensions:      (k: 132, j: 80, i: 114)
Coordinates:
  * k            (k) int64 1kB 0 1 2 3 4 5 6 7 ... 125 126 127 128 129 130 131
  * j            (j) int64 640B 0 1 2 3 4 5 6 7 8 ... 71 72 73 74 75 76 77 78 79
  * i            (i) int64 912B 0 1 2 3 4 5 6 7 ... 107 108 109 110 111 112 113
  * z            (k, j, i) float64 10MB 0.0 0.0 0.0 0.0 ... 13.1 13.1 13.1 13.1
  * y            (k, j, i) float64 10MB 0.0 0.0 0.0 0.0 0.0 ... 7.9 7.9 7.9 7.9
  * x            (k, j, i) float64 10MB 0.0 0.1 0.2 0.3 ... 11.0 11.1 11.2 11.3
Data variables:
    template     (k, j, i) float32 5MB 0.0 0.0 0.0 0.0 0.0 ... 1.0 1.0 1.0 1.0
    annotation   (k, j, i) int32 5MB 0 0 0 0 0 0 0 0 0 0 ... 0 0 0 0 0 0 0 0 0 0
    hemispheres  (k, j, i) int8 1MB 2 2 2 2 2 2 2 2 2 2 ... 1 1 1 1 1 1 1 1 1 1
Indexes:
  ┌ z        VoxelToWorldIndex
  │ y
  └ x
Attributes:
    name:           allen_mouse
    citation:       Wang et al 2020, https://doi.org/10.1016/j.cell.2020.04.007
    species:        Mus musculus
    orientation:    asr
    structures:     root (997)\n├── VS (73)\n│   ├── AQ (140)\n│   ├── V3 (12...
    world_to_base:  [[1. 0. 0. 0.]\n [0. 1. 0. 0.]\n [0. 0. 1. 0.]\n [0. 0. 0...
```

Coordinates are in millimeters, so an atlas plots and registers against fUSI recordings directly; convert a recording in other units with `.vd.convert_world_units("mm")` first.

`attrs["world_to_base"]` maps the atlas's current world space back to the original BrainGlobe space, which region meshes need. It starts as an identity affine and becomes the composed transform, possibly a displacement field, after resampling.

> [!TIP]
>
> **Building your own atlas**
>
> Because ConfUSIus leans on the BrainGlobe atlas format, a custom atlas (for example a coarse parcellation for functional connectivity) is best authored as a BrainGlobe atlas and then loaded with the same `fetch_brainglobe_atlas` call. BrainGlobe's [Adding a new atlas](<https://brainglobe.info/documentation/brainglobe-atlasapi/adding-a-new-atlas.html>) guide and the `atlas_scripts` in the [brainglobe-atlasapi](<https://github.com/brainglobe/brainglobe-atlasapi>) repository walk through packaging a template stack, an annotation stack, and a structure hierarchy into a distributable atlas.

## Exploring the Structure Hierarchy

Regions form a tree: `root` contains gray and white matter, which contain areas, which contain layers. [`show_tree`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.show_tree> "<span class=\"doc doc-object-name doc-function-name\">show_tree</span>") prints the whole hierarchy, and its `nid` argument restricts the printout to one branch, which is handy since the full Allen tree has well over a thousand nodes:

```pycon
>>> # Print just the hippocampus (HIP, id 1080) subtree.
>>> atlas.atlas.show_tree(nid=1080)
HIP (1080)
├── CA (375)
│   ├── CA1 (382)
│   ├── CA2 (423)
│   └── CA3 (463)
├── DG (726)
│   ├── DG-mo (10703)
│   ├── DG-po (10704)
│   └── DG-sg (632)
├── FC (982)
└── IG (19)
```

Indexing `structures` by acronym (or integer id) returns the BrainGlobe record for a region, including its full path from the root:

```pycon
>>> atlas.structures["HIP"]
{'acronym': 'HIP',
 'id': 1080,
 'name': 'Hippocampal region',
 'structure_id_path': [997, 8, 567, 688, 695, 1089, 1080],
 'rgb_triplet': [126, 208, 75],
 'mesh_filename': PosixPath('.../allen_mouse_100um_v1.2/meshes/1080.obj'),
 'mesh': None}
```

[`ancestors`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.ancestors> "<span class=\"doc doc-object-name doc-function-name\">ancestors</span>") returns the same path as tree nodes, from the root down to (but excluding) the region:

```pycon
>>> [node.tag for node in atlas.atlas.ancestors("HIP")]
['root (997)', 'grey (8)', 'CH (567)', 'CTX (688)', 'CTXpl (695)', 'HPF (1089)']
```

## Looking Up and Searching Regions

[`lookup`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.lookup> "<span class=\"doc doc-object-name doc-attribute-name\">lookup</span>     <span class=\"doc doc-labels\">       <small class=\"doc doc-label doc-label-property\"><code>property</code></small>   </span>") flattens the hierarchy into a [`pandas.DataFrame`](<https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html#pandas.DataFrame>) indexed by region id, with the acronym, full name, and RGB color of every structure:

```pycon
>>> atlas.atlas.lookup.head()
       acronym                           name      rgb_triplet
id
997       root                           root  [255, 255, 255]
8         grey  Basic cell groups and regions  [191, 218, 227]
567         CH                       Cerebrum  [176, 240, 255]
688        CTX                Cerebral cortex  [176, 255, 184]
695      CTXpl                 Cortical plate  [112, 255, 112]
```

Region acronyms are terse, so [`search`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.search> "<span class=\"doc doc-object-name doc-function-name\">search</span>") finds structures by substring or regex. By default it matches both the acronym and the name (case-insensitive):

```pycon
>>> atlas.atlas.search("visual").head()
       acronym                                  name    rgb_triplet
id
669        VIS                          Visual areas  [8, 133, 140]
402      VISal             Anterolateral visual area  [8, 133, 140]
1074    VISal1    Anterolateral visual area, layer 1  [8, 133, 140]
905   VISal2/3  Anterolateral visual area, layer 2/3  [8, 133, 140]
1114    VISal4    Anterolateral visual area, layer 4  [8, 133, 140]
```

Pass `field="acronym"` (or `"name"`) to match one column exactly with a regex, useful for pinning down a single area without its layer subdivisions:

```pycon
>>> atlas.atlas.search("VISp", field="acronym")
    acronym                 name    rgb_triplet
id
385    VISp  Primary visual area  [8, 133, 140]
```

[`search`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.search> "<span class=\"doc doc-object-name doc-function-name\">search</span>"), [`get_masks`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_masks> "<span class=\"doc doc-object-name doc-function-name\">get_masks</span>"), and [`get_meshes`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_meshes> "<span class=\"doc doc-object-name doc-function-name\">get_meshes</span>") are also exposed as free functions in `confusius.atlas` that take the Dataset as their first argument, so `cf.atlas.search_atlas(atlas, "visual")` is equivalent to `atlas.atlas.search("visual")`. Both forms validate the Dataset as an atlas before running.

## Plotting Annotations over the Template

The template and annotation volumes plot with the ordinary [`plot_volume`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.plot_volume> "<span class=\"doc doc-object-name doc-function-name\">plot_volume</span>") tools. Overlaying the region boundaries on a template slice with [`add_contours`](<https://confusius.tools/0.11.2/api/plotting/index.md#confusius.plotting.VolumePlotter.add_contours> "<span class=\"doc doc-object-name doc-function-name\">add_contours</span>") gives the familiar atlas view; contour colors come from each region's atlas color automatically:

```python
plotter = cf.plotting.plot_volume(
    atlas.atlas.template.sel(z=slice(6, 6)), show_colorbar=False
)
plotter.add_contours(atlas.atlas.annotation.sel(z=slice(6, 6)))
```

[![Coronal template slice with Allen region annotation contours](<https://confusius.tools/shared-assets/89612d28de37c4ec0ac365a83c9fce9a6500a4530759f072fe7e346a8efa06c1.png#only-light>)](<https://confusius.tools/shared-assets/89612d28de37c4ec0ac365a83c9fce9a6500a4530759f072fe7e346a8efa06c1.png#only-light>) [![Coronal template slice with Allen region annotation contours](<https://confusius.tools/shared-assets/8ee7c45bf07f9070abc7f95bb3058bdddeb72ba4cd60d4e9f536f2302cecc155.png#only-dark>)](<https://confusius.tools/shared-assets/8ee7c45bf07f9070abc7f95bb3058bdddeb72ba4cd60d4e9f536f2302cecc155.png#only-dark>)

## Region Surface Meshes

Many BrainGlobe atlases bundle a triangular surface mesh per region. [`get_meshes`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_meshes> "<span class=\"doc doc-object-name doc-function-name\">get_meshes</span>") takes one or more regions and returns a `(vertices, faces)` pair per region, keyed by acronym, in the atlas's world space (millimeters) and ready to hand to any 3D viewer:

```pycon
>>> atlas.atlas.get_meshes(["VISp", "AUDp"]).keys()
dict_keys(['VISp', 'AUDp'])
>>> vertices, faces = atlas.atlas.get_meshes("root")["root"]
```

napari's `add_surface` takes exactly that pair:

```python
import napari

napari.Viewer(ndisplay=3).add_surface(atlas.atlas.get_meshes("root")["root"])
```

[![Whole-brain surface mesh of the Allen mouse atlas in napari](<https://confusius.tools/shared-assets/9a8dde8157496defc3f6b56924781551513f478beb3674f23067a3b9810124b0.png>)](<https://confusius.tools/shared-assets/9a8dde8157496defc3f6b56924781551513f478beb3674f23067a3b9810124b0.png>)

Pass `sides="left"` or `sides="right"` to clip to one hemisphere, or a list of sides to choose one per region; single-hemisphere meshes come back under `_L`/`_R`-suffixed keys. Because meshes come back in the atlas's current world space, they stay aligned with the volumes after a resample (see below). All region meshes are downloaded together the first time an atlas is fetched, so they are available offline afterwards.

## Masks for Regional Analysis

[`get_masks`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.get_masks> "<span class=\"doc doc-object-name doc-function-name\">get_masks</span>") turns regions into integer voxel masks stacked along a `mask` dimension, automatically including every descendant in the hierarchy. Pass one region or many, and optionally restrict each to a hemisphere:

```pycon
>>> atlas.atlas.get_masks(["VISp", "AUDp", "MOp"])
<xarray.DataArray 'annotation' (mask: 3, k: 132, j: 80, i: 114)> Size: 14MB
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 ... 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
Coordinates:
  * mask     (mask) <U4 48B 'VISp' 'AUDp' 'MOp'
  * k        (k) int64 1kB 0 1 2 3 4 5 6 7 8 ... 124 125 126 127 128 129 130 131
  * j        (j) int64 640B 0 1 2 3 4 5 6 7 8 9 ... 71 72 73 74 75 76 77 78 79
  * i        (i) int64 912B 0 1 2 3 4 5 6 7 ... 106 107 108 109 110 111 112 113
  * z        (k, j, i) float64 10MB 0.0 0.0 0.0 0.0 0.0 ... 13.1 13.1 13.1 13.1
  * y        (k, j, i) float64 10MB 0.0 0.0 0.0 0.0 0.0 ... 7.9 7.9 7.9 7.9 7.9
  * x        (k, j, i) float64 10MB 0.0 0.1 0.2 0.3 0.4 ... 11.0 11.1 11.2 11.3
Indexes:
  ┌ z        VoxelToWorldIndex
  │ y
  └ x
Attributes:
    rgb_lookup:  {997: [255, 255, 255], 8: [191, 218, 227], 567: [176, 240, 2...
    roi_labels:  {997: 'root (root)', 8: 'Basic cell groups and regions (grey...
    cmap:        <matplotlib.colors.ListedColormap object at 0x7fa5782537d0>
    norm:        <matplotlib.colors.BoundaryNorm object at 0x7fa5782dbcb0>

>>> left_hip = atlas.atlas.get_masks("HIP", sides="left")
>>> left_hip.mask
<xarray.DataArray 'mask' (mask: 1)> Size: 20B
'HIP_L'
Coordinates:
  * mask     (mask) <U5 20B 'HIP_L'
```

These masks feed directly into signal extraction and connectivity; see the examples [Atlas-based region correlation matrix](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_correlation_matrix/index.md>) and [Atlas-based seed connectivity maps](<https://confusius.tools/0.11.2/examples/_built/connectivity/atlas_seed_map/index.md>) for more.

## Aligning an Atlas to a Recording

An atlas is only useful once it shares a grid with your data. After registering a recording to the atlas template (see [Registration](<https://confusius.tools/0.11.2/user-guide/registration/index.md>)), [`resample_like`](<https://confusius.tools/0.11.2/api/atlas/index.md#confusius.atlas.AtlasAccessor.resample_like> "<span class=\"doc doc-object-name doc-function-name\">resample_like</span>") warps the template, annotation, hemisphere map, and region meshes onto the recording's grid in one call, using an affine, B-spline, or displacement-field transform from [`register_volume`](<https://confusius.tools/0.11.2/api/registration/index.md#confusius.registration.register_volume> "<span class=\"doc doc-object-name doc-function-name\">register_volume</span>"):

```python
resampled = atlas.atlas.resample_like(recording, transform)
```

Resampling can be costly, so it is worth doing once and caching the result. [`save_atlas`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.save_atlas> "<span class=\"doc doc-object-name doc-function-name\">save_atlas</span>") / [`load_atlas`](<https://confusius.tools/0.11.2/api/io/index.md#confusius.io.load_atlas> "<span class=\"doc doc-object-name doc-function-name\">load_atlas</span>") write the whole atlas (arrays, structure hierarchy, and region meshes) to a Zarr store and read it back ready to use. The store is an ordinary VoxelData Dataset store, so `voxeldata.load_dataset` also reads its arrays with their geometry. The [Register a recording to an Allen fUSI template](<https://confusius.tools/0.11.2/examples/_built/registration/register_to_allen_fusi_template/index.md>) example walks through the full register → resample → save → reload workflow.

## API Reference

For full parameter documentation, see the [atlas API reference](<https://confusius.tools/0.11.2/api/atlas/index.md>) and the [I/O API reference](<https://confusius.tools/0.11.2/api/io/index.md>) for `save_atlas`/`load_atlas`.
