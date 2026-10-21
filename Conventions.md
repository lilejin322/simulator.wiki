## Table of Contents

-   [SVL Simulator Coordinate Systems](#svl-simulator-coordinate-systems)
    -   [Converting Between Coordinate Systems](#converting-between-coordinate-systems)
    -   [Map-Origin](#map-origin)
        -   [Aligning Map Origin to real world coordinates](#aligning-map-origin-to-real-world-coordinates)
    -   [Map-Orientation-in-Unity](#map-orientation-in-unity)
    -   [Vehicle-Root-Position](#vehicle-root-position)
        -   [Setting up BaseLink](#setting-up-baselink)
    -   [Transform-Sensor](#transform-sensor)
    -   [Customizing-Sensor-Configurations](#customizing-sensor-configurations)

## <a id="svl-simulator-coordinate-systems"></a>SVL Simulator Coordinate Systems [top](#top)

Inside the simulator positions and rotations are represented by [Transforms](https://docs.unity3d.com/560/Documentation/Manual/Transforms.html) in Unity. Unity uses a left-handed ZXY coordinate system for transforms with the Y-axis being the vertical axis. Each simulation object such as vehicles, sensors, maps, traffic lights, etc. will have a transform associated with it. Understanding the transforms is especially important for defining custom sensor configurations for ego vehicles.

### <a id="converting-between-coordinate-systems"></a>Converting between coordinate systems [top](#top)

The right-handed XYZ coordinate system is more commonly used in Robotics and Autonomous Vehicle applications and users may require to convert coordinate systems for some use-cases when using the SVL Simulator.

The tables below summarize conversions for 3D position vectors:

| ZXY (Unity) | XYZ (RH) |
|-------------|----------|
| Z           | X        |
| X           | -Y       |
| Y           | Z        |

| XYZ (RH) | ZXY (Unity) |
|----------|-------------|
| X        | Z           |
| Y        | -X          |
| Z        | Y           |

The tables below summarize conversions for 3D rotation vectors:

| ZXY (Unity) | XYZ (RH) |
|-------------|----------|
| Z           | -X       |
| X           | Y        |
| Y           | -Z       |

| XYZ (RH) | ZXY (Unity) |
|----------|-------------|
| X        | -Z          |
| Y        | X           |
| Z        | -Y          |

The tables below summarize conversions for quaternions:

| ZXY (Unity) | XYZ (RH) |
|-------------|----------|
| Z           | -X       |
| X           | Y        |
| Y           | -Z       |
| W           | W        |

| XYZ (RH) | ZXY (Unity) |
|----------|-------------|
| X        | Y           |
| Y        | -Z          |
| Z        | -X          |
| W        | W           |

### <a id="map-origin"></a>Map Origin [top](#top)

Each simulator map includes a game object called **MapOrigin**. The **MapOrigin** is the reference point of the map within Unity and has position coordinate values of (0, 0, 0) and rotation coordinate values of (0, **-90**, 0). Position values can be changed to match Origin Easting and Origin Northing in the Scene but rotation values **MUST** stay at (0, -90, 0). The real-world position of the Map Origin is needed to output world coordinates using GNSS sensors. These values are stored within the gameObject as Easting and Northing values expressed in the [UTM coordinate system](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system) as expressed below:

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/mapOrigin.png)

#### Aligning Map Origin to real world coordinates

The position, rotation, and scale of the **MapOrigin** object are also involved in the transform between the virtual environment and real world map coordinates. Therefore, if the map is not perfect, instead of rotating and scaling the map, you can appropriately set values of the Transform component.

In order make this process easier and achieve a good mapping of the virtual world to the real world, you can use Reference Points. Just add a Reference Point by clicking on the button in **MapOrigin**, then move the Point to a characteristic place and enter the coordinates of this point in the real world. Add at least 2 such points, then click `Update Map Origin using Reference Points` in **MapOrigin**.

The values will be set to minimize mean squared error. You can see the error by selecting Reference Points. The green sphere shows GPS coordinates of the selected point (Latitude,Longitude).

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/referencePoint.png)

### <a id="map-orientation-in-unity"></a>Map Orientation in Unity [top](#top)

To ensure proper heading values in GNSS related topics, the map must be oriented in such a way the the Z-axis of the unity world coordinate is pointing East. Otherwise all orientation values will have an offset. This can be a bit unintuitive, since by default Unity will have the Z-axis pointing upward on the screen which can lead to users assuming that it aligns to the geographic North.

The images below illustrate the map of GoMentum Station with the correct orientation in Unity compared to a satellie image of the area from Google Maps: ![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/gomentum_unity.png) ![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/gomentum_gmaps.png)

As evident above, upon the first glance it appears that the GoMentum Station map in Unity is oriented incorrectly; however, if the user were to rotate the view-point so that the Z-axis would be pointing to the right-side of the screen (where the geographic East normally points), the two maps would align as seen in the image below:

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/gomentum_unity_rotated.png)

To switch Unity Editor scene view to this orientation, select the **MapOrigin** and click the top left button, `Orient Scene`. This will orient the scene view to the correct orientation and change the camera type to **Isometric** for easier alignment. The **MapOrigin** transform must stay at rotation (0,-90,0).

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/gomentum_unity_rotated_editor_tool.png)

### <a id="vehicle-root-position"></a>Vehicle Root Position (BaseLink) [top](#top)

The vehicle root is the reference point of the ego vehicle model defined in a game object called **BaseLink** under the ego vehicle. **BaseLink** is intended to be placed at the center of the rear axle, however, if the game object does not exist it will be created when the simulation starts and will be placed at the pivot of the ego vehicle model. All sensor positions entered into the sensor configuration in the web UI are defined in the coordinate frame attached to **BaseLink**.

#### <a id="setting-up-baselink"></a>Setting up BaseLink [top](#top)

1.  Create a new GameObject named **BaseLink** and click 'Add Component' to add a script called **BaseLink**. ![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/BaseLink1.png)
2.  Move position to the center of the rear axle. ![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/BaseLink2.png)
3.  Add BaseLink.cs and link it to public variable in VehicleSMI.cs ![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/BaseLink3.png)

### <a id="transform-sensor"></a>Transform Sensor [top](#top)

Sometimes it can be useful to create a coordinate frame at some point on the ego vehicle to use as a reference for sensor positions. The [Transform Sensor](Sensors-List#transform-sensor) provides this functionality. The Transform Sensor is an "empty" sensor, meaning that it has no sensor functionality and only has a coordinate frame and can be used as a parent for other sensors in the Simulator sensor configuration.

### <a id="customizing-sensor-configurations"></a>Customizing sensor configurations [top](#top)

Customized sensor configurations are created in the SVL Simulator Web UI by providing JSON formatted descriptions (covered [here](Sensors-List)).
