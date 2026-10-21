You can use the SVL Simulator to view, publish, and compare ground truth obstacle information. The simulator allows visualization of 2D or 3D bounding boxes of vehicles and pedestrians, and publishes detailed information about the ground truth obstacles.

## <a id="sensor-configuration-for-ground-truth-sensors"></a>Sensor Configuration for Ground Truth Sensors [top](#top)

```json
[
    {
        "type": "PerceptionSensor3D",
        "name": "3D Ground Truth Sensor",
        "params": {
            "Topic": "/simulator/ground_truth/3d_detections"
        },
        "transform": {
            "x": 0,
            "y": 1.96,
            "z": 1.0510799,
            "pitch": 0,
            "roll": 0,
            "yaw": 0
        }
    },
    {
        "type": "PerceptionSensor2D",
        "name": "2D Ground Truth Sensor",
        "params": {
            "Topic": "/simulator/ground_truth/2d_detections"
        },
        "transform": {
            "x": 0,
            "y": 1.348,
            "z": 1.219,
            "pitch": 0,
            "roll": 0,
            "yaw": 0
        }
    },
    {
        "type": "KeyboardControlSensor",
        "name": "Keyboard Control Sensor"
    }
]
```

## <a id="view-ground-truth-obstacles-in-simulator"></a>View Ground Truth Obstacles in Simulator [top](#top)

Ground truth obstacles for vehicles and pedestrians can be visualized in the simulator with both 3D bounding boxes and 2D bounding boxes.

To view 3D Bounding boxes in the simulator:

-   Launch SVL simulator and click the `Open Browser` button
-   Create a sensor configuration with `ROS` bridge and the sensors listed above on your desired vehicle
-   Create a simulation:
    -   Set `Random Traffic` mode
    -   Set your desired map (e.g., `BorregasAve`)
    -   Set your desried vehicle (e.g., `Lincoln2017MKZ`) with the sensor configuration created above
    -   Enable `Random Traffic` and `Random Pedestrians`
-   Run simulation
-   Enable visualization for `3D Ground Truth Sensor` inside the simulator

You should see 3D bounding boxes highlighting NPC vehicles and pedestrians in the simulator main view.

![Ground Truth 3D Visualization](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/ground-truth-obstacles/ground-truth-3d.png)

To view 2D bounding boxes:

-   Follow the steps listed above
-   Enable visualization for `2D Ground Truth Sensor` inside the simulator

You should see 2D bounding boxes highlighting NPC vehicles and pedestrians in the camera view.

![Ground Truth 2D Visualization](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/ground-truth-obstacles/ground-truth-2d.png)

### <a id="bounding-box-colors"></a>Bounding Box Colors [top](#top)

-   Green: Vehicles
-   Yellow: Pedestrians

## <a id="subscribe-to-ground-truth-ros-messages"></a>Subscribe to Ground Truth ROS Messages [top](#top)

SVL Simulator also publishes custom ROS messages describing the ground truth data of non-ego vehicles.

In order to subscribe to the ground truth messages, you will need the ROS package [lgsvl\_msgs](https://github.com/lgsvl/lgsvl_msgs). It contains custom ROS message types for 2D and 3D bounding boxes. You will also need to be running rosbridge.

### Install the `lgsvl_msgs` ROS Package

1.  Clone `lgsvl_msgs` to your ROS workspace or `msgs` directory:

`$ git clone https://github.com/lgsvl/lgsvl_msgs {MY_ROS_WS}`

1.  Build the ROS workspace:

`$ catkin_make`

### <a id="ros-topics-and-message-types-for-ground-truth-messages"></a>ROS Topics and Message Types for Ground Truth Messages [top](#top)

-   Ground Truth 2D messages
    -   Topic: /simulator/ground\_truth/2d\_detections
    -   Message type: lgsvl\_msgs/Detection2DArray: [Link](https://github.com/lgsvl/lgsvl_msgs/blob/master/msg/Detection2DArray.msg)
-   Ground Truth 3D messages
    -   Topic: /simulator/ground\_truth/3d\_detections
    -   Message type: lgsvl\_msgs/Detection3DArray: [Link](https://github.com/lgsvl/lgsvl_msgs/blob/master/msg/Detection3DArray.msg)

## <a id="view-object-detections-from-apollo-in-svl-simulator"></a>View Object Detections from Apollo in SVL Simulator [top](#top)

If you are running Apollo with SVL Simulator, you can also visualize object detection outputs from Apollo in the simulator using the [Apollo Perception Visualizer 3D Sensor](Sensors-List#apollo-perception-visualizer-3d). Make sure that the Apollo perception module is running and detecting obstacles in Dreamview as below:

![Apollo Dreamview](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/ground-truth-obstacles/dreamview.png)

To view object detections from Apollo:

-   Launch SVL simulator and click the `Open Browser` button
-   Add the `Apollo Perception Visualizer 3D Sensor` into your Apollo sensor configuration with the `CyberRT` bridge
    -   Set sensor topic as `/apollo/perception/obstacles`
-   Create a simulation:
    -   Set `Random Traffic` mode
    -   Set your desired map (e.g., `BorregasAve`)
    -   Set your desried vehicle (e.g., `Lincoln2017MKZ`) with the sensor configuration created above
    -   Enable `Random Traffic` and `Random Pedestrians`
-   Run simulation
-   Enable visualization for the `Apollo Perception Visualizer 3D Sensor` inside the simulator

You should see 3D bounding boxes highlighting Apollo LiDAR detections in the simulator main view.

![Apollo Perception Visualization](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/ground-truth-obstacles/apollo-perception-visualizer.png)
