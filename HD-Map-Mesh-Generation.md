## <a id="video"></a>Video [top](#top)

[▶ Watch video on YouTube](https://www.youtube.com/watch?v=9qgMkQkLqic)

  

## <a id="introduction"></a>Introduction [top](#top)

SVL Simulator provides an option to automatically generate meshes for imported HD map data, allowing you to build and upload custom environments for your simulations. Depending on your needs this tool can prepare textured road meshes for rendering, mesh colliders, or both.

The mesh builder does not use HD map files directly, but instead operates on Simulator's unified internal data structure for map annotations. Some of the most popular file formats can be imported through [HD Map Importer](Map-Annotation#import-map-annotations) tool. After import is finished, you can use that data to generate meshes.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mesh-gen-preview.png)

## <a id="accessing-the-mesh-builder"></a>Accessing the mesh builder [top](#top)

To access the mesh builder window, open Simulator project in Unity editor, then navigate into `Simulator/Build HD Map Mesh` on the menu bar. Mesh builder window will be opened.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mesh-gen-window.png)

## <a id="builder-settings"></a>Builder settings [top](#top)

Mesh builder window offers two non-exclusive options for mesh generation: colliders and renderers.

Selecting colliders will create `MeshCollider` component for each of the roads. These colliders will be used by all entities in simulation, including agents and NPCs.

Selecting renderers will create `MeshRenderer` component (along with `MeshFilter`) for each of the roads. Meshes created this way will be visible in simulation, textured, and will include lane-lines.

### <a id="mesh-settings"></a>Mesh Settings [top](#top)

Settings in this tab will affect general shape of the mesh, both for colliders and for rendering.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mesh-gen-meshsettings.png)

|   Parameter Name    |                                                             Description                                                             |
|:-------------------:|:-----------------------------------------------------------------------------------------------------------------------------------:|
|   Snap Lane Ends    |  If this option is enabled, end vertices from subsequent lanes will be snapped together within distance threshold to remove holes.  |
|   Snap Threshold    |     Maximum distance (in meters) within which lane ends can be snapped together. Only available if `Snap Lane Ends` is enabled.     |
|  Push Outer Verts   |                     If this option is enabled, external lane boundaries will be pushed out to create roadside.                      |
| Separate Outer Mesh | If this option is enabled, pushed out boundaries will be split into separate mesh. Only available if `Push Outer Verts` is enabled. |
|    Push Distance    |             Distance (in meters) to push external lane boundaries out. Only available if `Push Outer Verts` is enabled.             |

#### <a id="snap-lane-ends"></a>Snap Lane Ends [top](#top)

Option for snapping lane ends can improve overall mesh quality if lanes in the original HD map file are not perfectly aligned. If you notice any holes like the one shown below, try enabling this option. If gaps are larger, you can try increasing snap threshold.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mesh-gen-snapping.png)

#### <a id="push-outer-verts"></a>Push Outer Verts [top](#top)

This option is useful if you want to create additional roadside that was not defined in original HD map file. Lane-lines are not affected by this, and only outer lane boundaries are expanded. This can help prevent vehicles from falling off the road when even slightly crossing the side line.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mesh-gen-push.png)

#### <a id="separate-outer-mesh"></a>Separate Outer Mesh [top](#top)

When this option is enabled, all roadsides created by using [Push Outer Verts](#push-outer-verts) option will be split into separate meshes, instead of being an extension of the road. This will result in more complex geometry, but can be useful if you want to use different materials for roads and roadsides. Using separate meshes can also fix artifacts that rarely occur when tight corners are pushed out by a significant amount.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mesh-gen-separate.png)

### <a id="rendering-settings"></a>Rendering Settings [top](#top)

Settings in this tab will affect visuals of generated meshes. If `Create Renderers` option is disabled, this tab will not be available.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mesh-gen-rendersettings.png)

| Parameter Name |                                                                       Description                                                                        |
|:--------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------:|
|  Road UV Unit  |     Distance (in meters) defining size of a single UV coordinates tile for roads. Increasing this value will stretch road texture over larger area.      |
|  Line UV Unit  | Distance (in meters) defining size of a single UV coordinates tile for lane-lines. Increasing this value will stretch line texture over longer distance. |
|   Line Width   |                                   Width (in meters) of a single lane-line. Double lines will be scaled proportionally.                                   |
|   Line Bump    |                        Vertical distance (in meters) between road and lane-lines. This elevates lines slightly to avoid clipping.                        |

### <a id="material-settings"></a>Material Settings [top](#top)

Materials used on generated meshes are not exposed in mesh builder window. Instead, they are defined in an asset that can be found under `Assets/Resources/Editor/HDMapMaterials.asset`.

Please note that even though it's possible to replace default materials with your own, it's generally not advised to use different shaders. Custom materials and shaders will render properly, but some additional features, like weather effects, might not be compatible and will not show.

## <a id="building-hd-map-environment"></a>Building HD map environment [top](#top)

It's possible to prepare a simple, usable environment for simulation from HD map data only. To create environment bundle from HD map data, follow the steps below.

1.  Launch SVL Simulator from the Unity Editor (as described [here](Developer-Mode)).
2.  Create new scene through `File/New Scene` menu item (note: avoid creating scene through context menu - it will lack required components).
3.  Access [HD Map Importer](Map-Annotation#import-map-annotations) tool and import your HD map data.
4.  Access [HD Map Mesh Builder](#accessing-the-mesh-builder) tool and generate both colliders and renderers.
5.  Locate `SpawnInfo` object in scene hierarchy and move it to the desired EGO vehicle spawn point.
6.  Create new directory with your desired environment name under `Assets/External/Environments/`.
7.  Save the scene under new directory. Final path of the newly created scene should be `Assets/External/Environments/SceneName/SceneName.unity`.
8.  (optional) Create NavMesh to enable pedestrians. See [NavMesh](#creating-navmesh-for-pedestrians) section for details.
9.  Your environment is now ready to be built. Follow the [build instructions for assets](Adding-Assets#building-an-asset).

### <a id="creating-navmesh-for-pedestrians"></a>Creating NavMesh for pedestrians [top](#top)

If you plan to use pedestrians on generated environment, you'll have to bake navigation meshes for pathfinding. After road meshes are created and the scene have been saved, follow the steps below to prepare NavMesh.

**NOTE:** Pedestrian annotations must be created for pedestrians to navigate the NavMesh. See [Map Annotation](Map-Annotation#create-pedestrian-navmesh).

1.  Access Navigation window through `Window/AI/Navigation` menu item.
2.  In the `Object` tab, select `Mesh Renderers` filtering option.
3.  Select all generated mesh renderers in scene hierarchy.
4.  Enable `Navigation Static` option for all selected mesh renderers and change their layer to `Road`.
    -   Note: If you [separate outer meshes](#separate-outer-mesh), you can assign different layer to them, e.g. `Sidewalk`. All of these objects have `_roadside` postfix.
5.  In the `Bake` tab, click `Bake` button to generate the NavMesh.
6.  Save the scene.
