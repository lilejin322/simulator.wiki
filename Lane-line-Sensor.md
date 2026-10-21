## <a id="overview"></a>Overview [top](#top)

The lane-line sensor is used to extract and publish data describing the position and curvature of road lines on the lane which EGO vehicle currently occupies. It uses ground truth data from [map annotations](Map-Annotation), which can be optionally corrected. You can read more about how annotation data is used in the [input data](#input-data) section.

## <a id="data-format"></a>Data format [top](#top)

The lane-line sensor currently only supports the Cyber bridge, and publishes data in a format compatible with Apollo 5.0.

Each message follows the [perception\_lane](https://github.com/ApolloAuto/apollo/blob/r5.0.0/modules/perception/proto/perception_lane.proto) format and, aside from the header, contains data about one or more lines in a format compatible with [CameraLaneLine](https://github.com/ApolloAuto/apollo/blob/r5.0.0/modules/perception/proto/perception_camera.proto#L56). Fields populated and published by the simulator are described in the table below.

|      Parameter       | Description                                                                                             |
|:--------------------:|---------------------------------------------------------------------------------------------------------|
|        `type`        | Describes the color and shape of the line (white/yellow, solid/dotted)                                  |
|      `pos_type`      | Describes the position of the line in relation to the EGO vehicle (right/left, ego/adjacent/third/etc.) |
| `curve_camera_coord` | The line curve in sensor space defined as third-degree polynomial \*                                    |

\* See [Curve definition](#curve-definition) section for details

Please note that even though [lane-line sensor visualization](Sensor-Visualizers#lane-line-sensor) in the simulator shows detected lines as an overlay for a color image, the image itself is not part of published data and is only shown as a visual aid.

## <a id="curve-definition"></a>Curve Definition [top](#top)

Each lane-curve is described as third-degree polynomial, with coordinate space being centered on the sensor, the `x` axis pointing towards its front, and the `y` axis pointing towards its right side. This coordinate space uses only two dimensions, ignoring altitude. Image below shows the described coordinate space.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lane-line-sensor-coords.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lane-line-sensor-coords.png)

Each curve is defined by six values - `a, b, c, d, longitude_min, longitude_max` - as defined in [LaneLineCubicCurve](https://github.com/ApolloAuto/apollo/blob/r5.0.0/modules/perception/proto/perception_camera.proto#L42). On the referenced image, `longitude_min` and `longitude_max` are described as `MinX` and `MaxX`, respectively).

Given these parameters, the curve function `f(x)` can be defined as:

```
f(x) = a + b * x + c * x^2 + d * x^3  for  x ∈ <longitude_min, longitude_max>
```

It's important to note that polynomial coefficients are calculated via polynomial regression, which means the final function is an approximation and might not match the input data (red dots) perfectly. This is mostly noticeable on steep curves.

Input data for the polynomial regression is sampled directly from [map annotations](Map-Annotation) for the given environment, trimmed to the sensor's field of view (`FOV` on the referenced image) and defined visibility range (see [JSON parameters](Sensors-List#lane-line-sensor) for more information). Details about how the points are sampled can be found in the [input data](#input-data) section.

## <a id="input-data"></a>Input Data [top](#top)

By default, the lane-line sensor will use lines defined in the [map's annotation](Map-Annotation) data. All of the spatial data and metadata for published lines will be based on this, which eliminates issues related to image processing, but requires precise annotations. Since annotation data can be relatively scarce, each segment is resampled along its length before the polynomial regression step.

Sampling density depends on `SampleDelta` parameter that can be defined in [JSON parameters](Sensors-List#lane-line-sensor). An example of how the annotation data is resampled before final processing is shown on the image below. Points used for curve approximation (red dots) are based on white and yellow annotation lines.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lane-line-sensor-annotation.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/lane-line-sensor-annotation.png)

In some cases, annotation data imported from external sources might not match the environment perfectly. If you have no option to improve the alignment, you might want to try using the automated correction option. This uses image processing and will attempt to align annotation keypoints with lines detected on road intensity maps. Please note that the results may vary based on the intensity map's quality.

To use automatic line-correction, open the [lane-line detector](Lane-line-Detector) tool and use it with the `Generate Line Sensor Data` option enabled. An example of how offset map annotation data can look before (blue and yellow lines) and after automated correction (green lines) is shown below. Note that this correction will only affect the sensor visibility and will not change the annotation data itself.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lane-line-sensor-correction.png)

## <a id="testing-with-apollo"></a>Testing with Apollo [top](#top)

Lane-line sensor currently only supports CyberRT message types. If you want to verify that lane-line data is properly detected and received by Apollo, follow the steps below.

1.  Follow the instructions for [running Apollo 5.0](Running-Apollo-5.0-with-SVL-Simulator) with SVL Simulator. Don't start any simulation, but make sure that bridge is running.
2.  Using the Web User Interface, [add the map](Library#maps) that you want to use for testing to your library. You can either choose a map from [Store](Store), or [create](How-to-Add-a-New-Map) and upload your own.
    -   Note: your map can use raw or corrected annotation data. See [input data](#input-data) section for more details.
3.  Add `Lane Line Sensor` plugin to your library.
4.  Add any [vehicle](Library#vehicles) to your library.
5.  Create new sensor configuration for your vehicle.
6.  In the configuration options, add lane-line sensor to the list of used sensors. Make sure that `Topic` and `Frame` properties are not empty.
7.  Choose `CyberRT` as the bridge used by this configuration.
8.  [Create new simulation](Running-SVL-Simulator) using the map, vehicle and sensor configuration that you just created. On the `Autopilot` page, select `Apollo 5.0` and provide the bridge IP address.
9.  Start the simulation.
10. In Apollo's Docker environment, run `cyber_monitor` tool.
11. Lane-line sensor topic should be reporting received data. You can inspect the details by selecting the topic name.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/lane-line-sensor-monitor.png)
