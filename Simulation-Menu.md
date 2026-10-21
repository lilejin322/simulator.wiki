<a id="top"></a>
When in a non-Headless Simulation, a menu can be accessed by clicking on the "hamburger" menu icon in the bottom left.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-open.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-open.png)

## Simulation Menu Contents

-   [Toggle Menu Bar](#toggle-menu-bar)
-   [Pause/Play Button](#play-pause-button)
-   [Stop Menu](#stop-menu)
-   [Sensor Menu](#sensor-menu)
-   [Interactive Menu](#interactive-menu)
-   [Bridge Menu](#bridge-menu)
-   [Controls Menu](#controls-menu)
-   [Information Menu](#information-menu)
-   [Simulation Time](#simulation-time)
-   [Camera Mode](#camera-mode)
-   [Vehicle Select Menu](#vehicle-select-menu)

## <a id="toggle-menu-bar"></a>1) Toggle Menu Bar [top](#top)

This button opens or closes the simulator menu bar.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen.png)

## <a id="play-pause-button"></a>2) Pause/Play Button [top](#top)

This button pauses or plays the simulation.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-play-pause.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-play-pause.png)

## <a id="stop-menu"></a>3) Stop Menu [top](#top)

This menu is accessed from the Stop button. Confirm or cancel stopping the simulation. Confirmation exits simulator to the main screen.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-stop.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-stop.png)

## <a id="sensor-menu"></a>4) Sensor Menu [top](#top)

This menu is accessed from the "eye" button. It lists all sensors on the selected vehicle and allows for the sensors to be visualized, as well as their coordinate transform relative to the parent [transform sensor](Sensors-List#transform-sensor) or `BaseLink` transform. See [Sensor Visualization](Sensor-Visualizers) for more details.

-   4a. Sensor Name
-   4b. Toggle buttons to visualize sensor transform or sensor data
-   4c. Full screen window or close window buttons
-   4d. Click and drag to manually resize window
-   4e. Example of sensor data visualization with GroundTruth3D sensor
-   4f. Example of sensor transform information

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-sensor-visualize.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-sensor-visualize.png)

## <a id="interactive-menu"></a>5) Interactive Menu [top](#top)

This menu is only available in an Interactive Simulation and is accessed from the "sliders" button. It contains tools to change the environment of the simulation at run-time.

-   5a. Time of day slider with a toggle button for freezing time or incrementing time.
-   5b. Environment effect parameter sliders.
-   5c. Toggles for NPC vehicles or Pedestrians.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-environment.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-environment.png)

## <a id="bridge-menu"></a>6) Bridge Menu [top](#top)

This menu is accessed from the "plug" button. It lists information on the bridge status as well as all published and subscribed topics. See [Bridge Topics](Bridge-Connection-UI) for more details.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-bridge.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-bridge.png)

## <a id="controls-menu"></a>7) Controls Menu [top](#top)

This menu is accessed from the "controller" button. It lists all the keyboard commands in the simulation. Keyboard control for vehicles requires the Keyboard sensor. See [Keyboard Shortcuts](Simulator-Controls) for more details.

[![Follow Camera](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-controls.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-controls.png)

## <a id="information-menu"></a>8) Information Menu [top](#top)

This menu is accessed from the `i` button. It lists the build info as well as any errors, logs, or warnings that are created in the current simulation. To clear all of these messages, click the "Trash can" icon in the bottom right of the menu.

-   8a. Build info and console log data
-   8b. Trash button to delete console log data
-   8c. Frames per second display

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-info.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-info.png)

## <a id="simulation-time"></a>9) Simulation Time [top](#top)

This timer displays simulation time. {hh:mm:ss:ms}

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-time.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-time.png)

## <a id="camera-mode"></a>10) Camera Mode [top](#top)

The camera icon in the bottom right indicates if the camera mode is currently follow, cinematic or free-roam. Clicking the camera button cycles between the three camera modes. When switching back to the follow camera, the camera will automatically be positioned behind the active vehicle.

[![Follow Camera](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-camera.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-camera.png)

-   Follow Mode: Camera remains centered on the selected vehicle. `W` and `S` zoom and `Mouse RightClick` rotates the view around the center of the car. If the view has not been manually rotated, the camera will stay behind the vehicle.
-   Cinematic Mode: Camera rotates between static views and animated camera movement around the selected vehicle.
-   Free-roam Mode: Camera can be moved freely around the map using camera controls.

## <a id="vehicle-select-menu"></a>11) Vehicle Select Menu [top](#top)

The vehicle listed in the bottom right is the current active vehicle. This menu is affected by keyboard input 1-0. Selecting a different vehicle will change the view to the follow camera of the selected vehicle. The number preceding each vehicle corresponds to the number key to select the vehicle.

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/simulation-screen-select.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/simulation-screen-select.png)
