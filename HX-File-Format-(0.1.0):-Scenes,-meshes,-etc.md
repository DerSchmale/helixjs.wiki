# Introduction

`HX` is a custom binary format tailored for use with Helix. While such formats as GLTF are also supported, they cannot easily provide some of the specific functionality of the engine (GLTF is a _transmission_ format, after all). The binary encoding is **little endian**. It's made to be flexible and extensible while retaining backwards compatibility.

# Overview

The file is structured to make sequential parsing easier, and consists out of 3 main blocks.
* **Header**: Containing meta-information about the file as well as export options.
* **Object List**: A list of object definitions.
* **Link List**: A list defining parent-child relations between objects.

More information on each block can be found below.

# Data type values

Throughout the file format, some properties exist to define a data format. These are always written as `uint8` values. The values for each supported type are:

* **`uint8`:** 20
* **`uint16`:** 21
* **`uint32`:** 22
* **`float32`:** 30

# Header

The header block contains meta-data and export options. It looks as follows:
* 2 `char`: "HX" file format tag
* **Property List**: a series of property fields, that each look like this:
    * 1 `uint32`: Property type identifier
    * **Value**: The size and meaning of the data depends on the property type.

## Header property types

All optional properties are listed in _italics_.

* **`NULL` (0):** Value is empty. Signifies the end of the property list.
* **`VERSION` (10):** Value is a 0-ended `char string`. Currently "0.1.0"
* _**`GENERATOR` (11):**_ Value is 0-ended `char string` describing the exporter that generated the file.
* _**`PAD_ARRAYS` (12):**_ Value is a `bool` byte containing 0 or 1. If 1, vertex and index data start aligned with their own element size to allow more efficient parsing. For example: a list of `float32` elements (each 4 bytes), will start on the next offset that's a multiple of 4. The bytes before that must be padded with 0. Defaults to 0.
* _**`DEFAULT_SCENE_INDEX` (13):**_ Value is a `uint8`, signifying the index of the default scene (the index refers to Nth _scene_ listed, not Nth _object_ in the list). Defaults to 0
* _**`LIGHTING_MODE` (14):**_ Value is a `uint8`, defining how lights are assigned to materials. 0 = No Lighting, 1 = Fixed (all lights are assigned to `material.fixedLights`), 2 = Dynamic (multi-pass rendering or tiled rendering in WebGL 2). Defaults to 0.

Note the `NULL` (0) property type. The property list must always be closed with this type identifier; when the parser finds 0 where the next property type identifier would be, it knows it has reached the end.


# Object List

The object list is structured similarly to the header property list. It is a succession of Object fields:

* **1 `uint32`**: Object type identifier
* **Property List**: a series of property fields, that each look like this:
    1 uint32: Property type identifier
    Value: The size and meaning of the data depends on the property type.

The property list for each object follows the same logic as the header property list and is also closed with a NULL identifier. Which properties are supported for each object type is listed under the object type descriptions at the end of the document. The object list itself also ends with a `NULL`. That means there's two consecutive NULL markers at the end of the object list: one for the end of the last object's property list, and one to indicate the end of the object list!
Each object type maps to a concrete object in Helix. 

## Object types

* **`NULL` (0):** signifies the end of the object list
* **`SCENE` (1)** 
* **`SCENE_NODE` (2)** 
* **`ENTITY` (3)**
* **`MESH` (4)**
* **`BASIC_MATERIAL` (5)**
* **`MESH_INSTANCE` (6)**
* **`SKELETON` (7)**
* **`SKELETON_JOINT` (8)**
* **`DIR_LIGHT` (9)**
* **`SPOT_LIGHT` (10)**
* **`POINT_LIGHT` (11)**
* **`AMBIENT_LIGHT` (12)**
* **`LIGHT_PROBE` (13)**
* **`PERSPECTIVE_CAMERA` (14)**
* **`ORTHOGRAPHIC_CAMERA` (15)**
* **`TEXTURE_2D` (16)**
* **`TEXTURE_CUBE` (17)**
* **`BLEND_STATE` (18)**
* **`ANIMATION_CLIP` (19)**
* **`SKELETON_ANIMATION` (20)**
* **`SKELETON_POSE` (21)**
* **`KEY_FRAME` (22)**
* **`SKYBOX` (23)**
* **`ENTITY_PROXY` (24)**
* **`MORPH_TARGET` (25)**
* **`MORPH_ANIMATION` (26)**
* **`SPHERICAL_HARMONICS` (27)**

# Link List

The link list is a simple list of "links" until the end of the file. Each link field contains:
* `uint32`: parent index
* `uint32`: child index
* `uint8`: meta data

The indices are simply according to the order in which they appear in the object list. 
These links effect combining objects the way we'd do so in code in Helix. For example: we can link an Entity to be a child of another Entity or the Scene (`attach`). It can also assign a `Texture2D` child to a `Material` parent, a `Material` or a `Mesh` to a `MeshInstance`, a `SkeletonPose` value to a `KeyFrame`, etc. etc.
The meta data tag gives some more info about the link in question, and its concrete meaning depends on the type of parent and/or child. The various values and meanings will be listed per parent type in the object info list below.

# Detailed info per object

All optional properties are listed in _italics_.

## AMBIENT_LIGHT

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* _**`COLOR` (4)**_: 3 `float32` (rgb)
* _**`INTENSITY` (40)**_: `float32`

### Possible child objects:
_None_

## ANIMATION_CLIP

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* _**`LOOPING`(111)**_: `bool`, defaults to `1`
* _**`PLAYBACK_RATE`(112)**_: `float32`, defaults to `1`

### Possible child objects:
* **KEY_FRAME**

## BASIC_MATERIAL

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* _**`COLOR` (4)**_: 3 `float32` (rgb)
* _**`USE_VERTEX_COLORS` (60)**_: `bool`: The mesh requires a `hx_vertexColor` attribute for this to work.
* _**`ALPHA` (61)**_: `bool` (`uint8`: 0 or )`
* _**`EMISSIVE_COLOR (62)`**_: 3 `float32` (rgb)
* _**`SPECULAR_MAP_MODE` (63)**_: `uint8`: 1 = roughness, 2 = roughness/normal reflectance/metallicness, 3 = roughness shared with normal map, 4 = metallic/roughness
* _**`METALLICNESS` (64)**_: `float32`
* _**`SPECULAR_REFLECTANCE` (65)**_: `float32`: The minimum specular reflectance (the F0 factor in the fresnel equation).
* _**`ROUGHNESS` (66)**_: `float32`
* _**`ROUGHNESS_RANGE(67)`**_: `float32`
* _**`ALPHA_THRESHOLD` (68)**_: `float32`
* _**`LIGHTING_MODEL` (69)**_: `uint8`: 0 = unlit, 1 = GGX, 2 = GGX with geometrical attenuation, 3 = Blinn Phong. If omitted, it uses the `InitOptions`' default value.
* _**`CULL_MODE` (70)**_: `uint8`: 0 = none, 1 = front, 2 = back, 3 = all
* _**`BLEND_STATE` (71)**_: `uint8`: 0 = None, 2 = Add, 3 = Multiply, 4 = Alpha. If omitted, blend state can still be linked with a `BLEND_STATE` object
* _**`WRITE_DEPTH` (72)**_: `bool`
* _**`WRITE_COLOR` (73)**_: `bool`
* _**`COLOR_MAP_SCALE`**_: 2 `float32` (u, v)
* _**`COLOR_MAP_OFFSET`**_: 2 `float32` (u, v)
* _**`NORMAL_MAP_SCALE`**_: 2 `float32` (u, v)
* _**`NORMAL_MAP_OFFSET`**_: 2 `float32` (u, v)
* _**`SPECULAR_MAP_SCALE`**_: 2 `float32` (u, v)
* _**`SPECULAR_MAP_OFFSET`**_: 2 `float32` (u, v)
* _**`MASK_MAP_SCALE`**_: 2 `float32` (u, v)
* _**`MASK_MAP_OFFSET`**_: 2 `float32` (u, v)
* _**`EMISSION_MAP_SCALE`**_: 2 `float32` (u, v)
* _**`EMISSION_MAP_OFFSET`**_: 2 `float32` (u, v)

### Possible child objects:

* **`BLEND_STATE`**
* **`TEXTURE_2D`**, possible meta values:
    * 0: color map
    * 1: normal map
    * 2: specular/roughness map
    * 3: occlusion map
    * 4: emission map
    * 5: alpha mask map

## BLEND_STATE
### Property types:
* _**`COLOR_ALPHA` (5)**_: 4 `float32` (rgba)
* _**`BLEND_STATE_SRC_FACTOR` (80)**_: `uint8`: see below
* _**`BLEND_STATE_DST_FACTOR` (81)**_: `uint8`: see below
* _**`BLEND_STATE_OPERATOR` (82)**_: `uint8`: see below
* _**`BLEND_STATE_SRC_FACTOR_ALPHA` (83)**_: `uint8`: see below
* _**`BLEND_STATE_DST_FACTOR_ALPHA` (84)**_: `uint8`: see below
* _**`BLEND_STATE_OPERATOR_ALPHA` (85)**_: `uint8`: see below

The various factors are:
* 0: ZERO
* 1: ONE
* 2: SOURCE_COLOR
* 3: ONE_MINUS_SOURCE_COLOR
* 4: SOURCE_ALPHA
* 5: ONE_MINUS_SOURCE_ALPHA
* 6: DESTINATION_COLOR
* 7: ONE_MINUS_DESTINATION_COLOR
* 8: DESTINATION_ALPHA
* 9: ONE_MINUS_DESTINATION_ALPHA
* 10: SOURCE_ALPHA_SATURATE
* 11: CONSTANT_ALPHA
* 12: ONE_MINUS_CONSTANT_ALPHA

The operator values:
* 0: ADD
* 1: SUBTRACT
* 2: REVERSE_SUBTRACT

### Possible child objects:
_None_

## DIR_LIGHT

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* _**`CAST_SHADOWS` (2)**_: `bool`
* _**`COLOR` (4)**_: 3 `float32` (rgb)
* _**`INTENSITY` (40)**_: `float32`

### Possible child objects:
_None_

## ENTITY

### Property types:
* _**`NAME` (1)**_: 0-ended string
* _**`POSITION` (30)**_: 3 `float32` (xyz)
* _**`ROTATION` (31)**_: 4 `float32` (xyzw quaternion)
* _**`SCALE` (32)**_: 3 `float32` (xyz)
* _**`VISIBLE` (33)**_: `uint8`: 1 or 0

### Possible child objects:

Any object that is an instance of a subclass of `SceneNode` or `Component`, or a `Skeleton`.

* **`SCENE_NODE`**
* **`ENTITY`**
* **`ENTITY_PROXY`**
* **`SKELETON`**
* **`MESH_INSTANCE`**
* **`DIR_LIGHT`**
* **`SPOT_LIGHT`**
* **`POINT_LIGHT`**
* **`AMBIENT_LIGHT`**
* **`LIGHT_PROBE`**
* **`PERSPECTIVE_CAMERA`**
* **`ORTHOGRAPHIC_CAMERA`**
* **`SKELETON_ANIMATION`**
* **`MORPH_ANIMATION`**

## ENTITY

### Property types:
* _**`NAME` (1)**_: 0-ended string
* _**`POSITION` (30)**_: 3 `float32` (xyz)
* _**`ROTATION` (31)**_: 4 `float32` (xyzw quaternion)
* _**`SCALE` (32)**_: 3 `float32` (xyz)
* _**`VISIBLE` (33)**_: `uint8`: 1 or 0

### Possible child objects:

Any object that is an instance of a subclass of `SceneNode` or `Component`, or a `Skeleton`.

* **`SCENE_NODE`**, meta tags:
    * 0: child is attached as a regular scene node
    * 1: child is wrapped as the proxy
* **`ENTITY`**
    * 0: child is attached as a regular scene node
    * 1: child is wrapped as the proxy
* **`ENTITY_PROXY`**
    * 0: child is attached as a regular scene node
    * 1: child is wrapped as the proxy
* **`SKELETON`**
* **`MESH_INSTANCE`**
* **`DIR_LIGHT`**
* **`SPOT_LIGHT`**
* **`POINT_LIGHT`**
* **`AMBIENT_LIGHT`**
* **`LIGHT_PROBE`**
* **`PERSPECTIVE_CAMERA`**
* **`ORTHOGRAPHIC_CAMERA`**
* **`SKELETON_ANIMATION`**

## KEY_FRAME

### Property types:
* **`TIME` (110)**: `float32` (milliseconds)
* _**`DATA_TYPE` (6)**_: `uint8`: one of the data types. Must precede `VALUE`. Defaults to `float32` (30)
* _**`VALUE_TYPE` (7)**_: `uint8`: 0: scalar, 1: 3D Vector, 2: 4D Vector, 3: Quaternion. Must precede `VALUE`. Defaults to 0.
* _**`VALUE` (8)**_: A list of values of length and type defined by `VALUE_TYPE` and `DATA_TYPE`. May be omitted if an object is _linked_ to the value.

### Possible child objects:
* **`SKELETON_POSE`**

## LIGHT_PROBE

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* _**`INTENSITY` (40)**_: `float32`

### Possible child objects:
* **`TEXTURE_2D`**: An equirectangular 360 reflection texture.
* **`TEXTURE_CUBE`**: An cube reflection texture. 
* **`SPHERICAL_HARMONICS`**: An L2 Spherical Harmonics object containing approximated irradiance data.


## MESH

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* **`NUM_VERTICES` (20)**: 1 `uint32`
* **`NUM_INDICES` (21)**: 1 `uint32`
* _**`ELEMENT_TYPE` (22)**_: 1 `uint8`: 0 = points, 1 lines, 2 = line_strip, 3 = line_loop, 4 = triangles (default), 5 = triangle_strip, 6 = triangle_fan
* _**`INDEX_TYPE` (23)**_: 1 `uint8`: Value is a data type of `uint16` (21) or `uint32` (22). Use `uint32` only if the vertex count is too high for `uint16`. Must precede `INDEX_DATA`. Defaults to `uint16`.
* **`INDEX_DATA` (24)**: A list of elements of type `INDEX_TYPE` and length `NUM_INDICES`. If the header defines `PAD_ARRAYS` as `1`, this list will start at the nearest offset that's a multiple of 2 (`uint16`) or 4 (`uint32`)
* **`VERTEX_ATTRIBUTE` (25)**: a 0-ended `string` (`name`), followed by 3 `uint8`s: `numComponents`, `dataType`, `streamIndex`. `dataType` must currently be `float32` (30). Must precede `VERTEX_STREAM_DATA`. 
* **`VERTEX_STREAM_DATA` (26)**: A list of `float32`s: vertex-data for a single vertex stream as layed out in the several `VERTEX_ATTRIBUTE` properties. This is the same as you would pass the vertex data to a `Mesh` manually.

`VERTEX_ATTRIBUTE` usually appears multiple times. Names for the default attributes are: `hx_position` (`numComponents`: 3), `hx_texcoord` (`numComponents`: 2), `hx_normal` (`numComponents`: 3), `hx_tangent` (`numComponents`: 4), `hx_jointIndices` (`numComponents`: 4), `hx_jointWeights` (`numComponents`: 4).
Note that `hx_tangent` requires 4 components. The 4th component contains either 1 or -1 and defines the orientation of the bitangent, which is calculated dynamically:
```
bitangent = cross(tangent, normal) * tangent.w;
```

`VERTEX_STREAM_DATA` must appear for every stream index defined in the `VERTEX_ATTRIBUTE` property. The data is interleaved per vertex, in the same order as the `VERTEX_ATTRIBUTE` fields were defined.

### Possible child objects:
* _**`MORPH_TARGET`**_

## MESH_INSTANCE

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* _**`CAST_SHADOWS` (2)**_: `bool`

### Possible child objects:
* **`MESH`**
* **`MATERIAL`**
* **`SKELETON`**

## ORTHOGRAPHIC_CAMERA
### Property types:
* _**`NAME` (1)**_: 0-ended string
* _**`POSITION` (30)**_: 3 `float32` (xyz)
* _**`ROTATION` (31)**_: 4 `float32` (xyzw quaternion)
* _**`SCALE` (32)**_: 3 `float32`(xyz)
* _**`CLIP_DISTANCES` (90)**_: 2 `float32`: near and far distances
* _**`HEIGHT (92)`**_: `float32`: vertical projection height

### Possible child objects
Any object that is an instance of a subclass of `SceneNode` or `Component`, or a `Skeleton`.

* **`SCENE_NODE`**
* **`ENTITY`**
* **`ENTITY_PROXY`**
* **`MESH_INSTANCE`**
* **`DIR_LIGHT`**
* **`SPOT_LIGHT`**
* **`POINT_LIGHT`**
* **`AMBIENT_LIGHT`**
* **`LIGHT_PROBE`**
* **`PERSPECTIVE_CAMERA`**
* **`ORTHOGRAPHIC_CAMERA`**

## MORPH_ANIMATION
### Property types:
* _**`NAME` (1)**_: 0-ended string
* _**`MORPH_WEIGHT`**_: 0-ended string (morph target name) followed by a `float32` (weight value)

## MORPH_TARGET
### Property types:
* **`NAME` (1)**: 0-ended string
* **`NUM_ELEMENTS` (9)**: `uint32`, indicated the number of elements in the position and normal data arrays. Must come before `POSITION_DATA` and `NORMAL_DATA`
* **`POSITION_DATA` (140)**: list of 3 `float32` (xyz), number must match number of vertices of parent Mesh
* _**`NORMAL_DATA` (141)**_: list of 3 `float32` (xyz), number must match number of vertices of parent Mesh

### Possible child objects
_None_

## PERSPECTIVE_CAMERA
### Property types:
* _**`NAME` (1)**_: 0-ended string
* _**`POSITION` (30)**_: 3 `float32` (xyz)
* _**`ROTATION` (31)**_: 4 `float32` (xyzw quaternion)
* _**`SCALE` (32)**_: 3 `float32`(xyz)
* _**`CLIP_DISTANCES` (90)**_: 2 `float32`: near and far distances
* _**`FOV (91)`**_: `float32`: vertical field of view (radians)

### Possible child objects
Any object that is an instance of a subclass of `SceneNode` or `Component`, or a `Skeleton`.

* **`SCENE_NODE`**, meta values:
* **`ENTITY`**
* **`ENTITY_PROXY`**
* **`DIR_LIGHT`**
* **`SPOT_LIGHT`**
* **`POINT_LIGHT`**
* **`AMBIENT_LIGHT`**
* **`LIGHT_PROBE`**
* **`PERSPECTIVE_CAMERA`**, meta values:
    * 1: camera is default camera
* **`ORTHOGRAPHIC_CAMERA`**
    * 1: camera is default camera

## POINT_LIGHT

### Property types:
* _**`NAME` (1)**_: 0-ended string
* _**`CAST_SHADOWS` (2)**_: `bool`
* _**`COLOR` (4)**_: 3 `float32` (rgb)
* _**`INTENSITY` (40)**_: `float32`
* _**`RADIUS` (41)**_: `float32`

### Possible child objects:
_None_

## SCENE

### Property types:
* _**`NAME` (1)**_: 0-ended `string`

### Possible child objects:

Any subclass of `SceneNode`.

* **`SCENE_NODE`**
* **`ENTITY`**
* **`ENTITY_PROXY`**
* **`PERSPECTIVE_CAMERA`**
* **`ORTHOGRAPHIC_CAMERA`**
* **`SKYBOX`**

## SCENE_NODE

Usually not written in favor of ENTITY.

### Property types:
* _**`NAME` (1)**_: 0-ended string
* _**`POSITION` (30)**_: 3 `float32` (xyz)
* _**`ROTATION` (31)**_: 4 `float32` (xyzw quaternion)
* _**`SCALE` (32)**_: 3 `float32` (xyz)
* _**`VISIBLE` (33)**_: `bool`

### Possible child objects:

Any object that is an instance of a subclass of `SceneNode`, or a `Skeleton`.

* **`SCENE_NODE`**
* **`ENTITY`**
* **`ENTITY_PROXY`**
* **`SKELETON`**
* **`PERSPECTIVE_CAMERA`**
* **`ORTHOGRAPHIC_CAMERA`**

## SKELETON

### Property types:
* _**`NAME` (1)**_: 0-ended string

### Possible child objects:
* **`SKELETON_JOINT`**: Only the root joints


## SKELETON_ANIMATION

### Property types:
_None_

### Possible child objects:
* **`ANIMATION_CLIP`**: Multiple can be added to create a clip library for crossfading.

## SKELETON_JOINT

### Property types:
* _**`NAME` (1)**_: 0-ended string
* **`INVERSE_BIND_POSE` (100)**: 12 `float32`: a matrix in column-major order ignoring the last row (always is 0, 0, 0, 1)

### Possible child objects:
* **`SKELETON_JOINT`**

## SKELETON_POSE

### Property types:
* _**`POSITION` (30)**_: 3 `float32` (xyz)
* _**`ROTATION` (31)**_: 4 `float32` (xyzw quaternion)
* _**`SCALE` (32)**_: 3 `float32` (xyz)

Properties may be omitted but if present, every property needs to appear once for every joint in the same order as the joints were linked to the skeleton.

## SKYBOX

### Property types:
* _**`NAME` (1)**_: 0-ended `string`

### Possible child object:
* _**`TEXTURE_2D`**_ Equirectangular 360 texture
* _**`TEXTURE_CUBE`**_

### SPHERICAL_HARMONICS
### Property types:
* **`SH_WEIGHTS` (1)**: a uint8 indicating the level of the band (0 to 2), followed by (2*level + 1) float32 triplets, containing the rgb weights for each band member.


## SPOT_LIGHT

### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* _**`CAST_SHADOWS` (2)**_: `bool`
* _**`COLOR` (4)**_: 3 `float32` (rgb)
* _**`INTENSITY` (40)**_: `float32`
* _**`RADIUS` (41)**_: `float32`
* _**`SPOT_ANGLES` (42)**_: 2 `float32`: inner and outer cone angles (radians)

### Possible child objects:
_None_

## TEXTURE_2D
### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* **`URL` (2)**: 0-ended `string` pointing to the texture file
* _**`WRAP_MODE` (50)**_: `uint8`: 0 = clamp, 1 = wrap
* _**`FILTER` (50)**_: `uint8`: 0 = nearest, 2 = bilinear, 3 = trilinear, 4, anisotropic, 5 = nearest no mip, 6 = bilinear no mip

### Possible child objects:
_None_

## TEXTURE_CUBE
### Property types:
* _**`NAME` (1)**_: 0-ended `string`
* **`URL` (2)**: 0-ended `string` pointing to the texture file
* _**`FILTER` (50)**_: `uint8`: 0 = nearest, 2 = bilinear, 3 = trilinear, 4, anisotropic, 5 = nearest no mip, 6 = bilinear no mip

### Possible child objects:
_None_