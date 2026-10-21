<a id="top"></a>
When in a non-Headless Simulation, sensor visualizers can be toggled from the menu. To visualize a sensor, click the "eye" next to the sensor name.

For each sensor, you can click the "coordinate" icon next to the sensor name to turn on the visualization of the sensor's transform. This includes the sensor and parent name and transform position/rotation. A white line shows the parent/child relationship.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/visualizer-menu.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/visualizer-menu.png)

Sensors are identified by the `name` parameter from the JSON configuration. For full details on the possible JSON parameters see [Sensor Parameters](Sensors-List) Not all sensors have visualizations available, only sensors who have will show their visualizations.

## Table of Contents

-   [Cameras](#cameras)
    -   [Color Camera](#color-camera)
    -   [Depth Camera](#depth-camera)
    -   [Segmentation Camera](#segmentation-camera)
    -   [2D Ground Truth](#2d-ground-truth)
-   [LiDAR](#lidar)
-   [Radar](#radar)
-   [3D Ground Truth](#3d-ground-truth)
-   [Lane-line Sensor](#lane-line-sensor)

  

## <a id="cameras"></a>Cameras [top](#top)

When a camera is visualized, the image the sensor see is visualized in a window. This window can be resized by clicking-and-dragging the icon in the bottom right corner and can be made full-screen with the box icon in the top right corner. The window can be moved by clicking-and-dragging the top bar. To close the window, either click the `X` or click the "eye" button again.

### <a id="color-camera"></a>Color Camera [top](#top)

Visualized Color camera shows the same things that are visible from the normal follow and free cameras, defined in the sensor configuration.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/color-camera-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/color-camera-visualized.png)

### <a id="depth-camera"></a>Depth Camera [top](#top)

Visualized Depth camera shows objects colored on a grayscale based on the distance between the camera and the object.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/depth-camera-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/depth-camera-visualized.png)

### <a id="segmentation-camera"></a>Segmentation Camera [top](#top)

Visualized Segmentation camera shows objects colored according to the object tag.

|     Tag      |    Color    | Hex Value |
|:------------:|:-----------:|:---------:|
|     Car      |    Blue     | \#120E97  |
|     Road     |   Purple    | \#7A3F83  |
|   Sidewalk   |   Orange    | \#BA8350  |
|  Vegetation  |    Green    | \#71C02F  |
|   Obstacle   |    White    | \#FFFFFF  |
| TrafficLight |   Yellow    | \#FFFF00  |
|   Building   |  Turquoise  | \#238688  |
|     Sign     | Dark Yellow | \#C0C000  |
|   Shoulder   |    Pink     | \#FF00FF  |
|  Pedestrian  |     Red     | \#FF0000  |
|     Curb     | Dark Purple | \#4A254F  |

If a tag is included in "InstanceSegmentationTags", each instance of objects with that tag is colored differently, but all will have same hue.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/segmentation-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/segmentation-visualized.png)

### <a id="2d-ground-truth"></a>2D Ground Truth [top](#top)

Visualized 2D Ground Truth shows the same things as a color camera except pedestrians are enclosed in a yellow wire box and NPCs are enclosed in a green wire box.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/2d-ground-truth-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/2d-ground-truth-visualized.png)

## <a id="lidar"></a>LiDAR [top](#top)

Visualized LiDAR shows the point cloud that is detected.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lidar-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lidar-visualized.png)

## <a id="radar"></a>Radar [top](#top)

Visualized Radar shows the radar cones and creates wireframe boxes enclosing NPCs in a green box, bicycles in a cyan box, and other EGOs in a magenta box.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/radar-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/radar-visualized.png)

## <a id="3d-ground-truth"></a>3D Ground Truth [top](#top)

Visualized 3D Ground Truth creates wireframe boxes enclosing pedestrians in a yellow box and NPCs in a green box.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/3d-ground-truth-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/3d-ground-truth-visualized.png)

## <a id="lane-line-sensor"></a>Lane-line Sensor [top](#top)

Visualized Lane-line Sensor shows lines for current lane as an overlay for color image, with a perspective defined in JSON parameters.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lane-line-visualized.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lane-line-visualized.png)
