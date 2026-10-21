Inspector allows selecting different panels for editing the Scenario. Inspector can be hidden and shown using the button attached to the inspector from the left side. Currently, there are the following panels available to select:

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-inspector-menu.png)

-   `File` contains basic controls for the VSE like saving, loading, resetting scenario, exiting VSE, and changing the VSE options.
-   `Add` allows adding new elements to the map.
-   `Edit` allows editing selected map elements, for example selecting variant of an agent or editing waypoint parameters.
-   `Map` views available maps in the library and allows changing map in VSE, changing map resets the scenario.
-   `Playback` imitates the scenario simulation, for example, the agents' movement along with the set waypoints.

Future updates will include a plugins system for adding custom inspector panels.

## <a id="file-panel"></a>File Panel [top](#top)

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-file-panel.png)

The file panel in the VSE inspector allows:

-   `Load` a scenario from a previously saved JSON file; loading a scenario will first clear (reset) the current scenario and can load a different map
-   `Save` the current scenario to a JSON file
-   `Reset Scenario` clears every added element
-   `Exit Editor` closes the VSE and returns to the main Simulator window

The options section in the file panel allows to adjust VSE usage:

-   `Camera Mode` - toggles current camera mode, switches between `Top-down camera`, `Leaned 45° camera`, and `Free camera`. Only `Free camera` allows rotating the camera with the mouse.
-   `Snap` - toggling this option enables or disables snapping agents to the map lanes.
-   `Invert X` - toggling this option inverts the rotation direction while rotating the camera with a horizontal mouse movement in the `Free camera` mode.
-   `Invert Y` - toggling this option inverts the rotation direction while rotating the camera with a vertical mouse movement in the `Free camera` mode.
-   `Height occluder scrollbar` - toggles the scrollbar that controls the height occluder, which disables visibility of game objects above the set level. This scrollbar is available on the left side of the screen if it is enabled.

## <a id="add-panel"></a>Add Panel [top](#top)

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-add-elements.gif)

Placing a new agent into the scenario requires dragging it from the agents' panel. Press the left mouse button on the agent type you want to add and drag it on the map; release the button to place the agent on the map. Different agent types can be added in the same way. If you want to cancel adding an agent, press the right mouse button while dragging an agent. If dragging finishes over the UI, it will cancel drag as well. By default, agents will be snapped to the map lanes; this option can be toggled in the `File` panel.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-ego-download.png)

VSE lists all the ego vehicles added to the cloud library that are available for used Simulator version. Ego vehicles' names that require downloading contain two cloud icons, pressing their button for the first time invokes the downloading process. The start and stop of the download process are confirmed in the log panel.

VSE loads all the NPCs, pedestrians, and controllables that are configured for the Simulator.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-npc-pagination.png)

Each scenario element source (Ego vehicles, NPCs, pedestrians, controllables) are available in the separate panels with all available variants. If there are many variants, the list is divided into multiple pages.

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-agent-description.png)

The description panel can be viewed for each scenario element when the pointer hovers over the button for a short time. Each element type displays different pieces of information.

## <a id="edit-panel"></a>Edit Panel [top](#top)

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-npc-edit-panel.png)

Parameters edit panel allows changing more data of the selected map element. After selecting an element, the parameters edit panel will fill with components possible to edit. For example, after selecting an NPC agent it is possible to select its variant, behaviour, color, and add waypoints for this agent. Selecting a waypoint allows you to set the speed and wait time for this waypoint.

Note that only downloaded variants from your SVL Simulator account's "My Library" are available in the dropdown. Refer to the [Vehicles section of My Library](Library#vehicles) for more information on how to add vehicles to your library in the Web UI.

## <a id="map-panel"></a>Map Panel [top](#top)

Map panel views every map available in your SVL Simulator account's "My Library" and allows switching the current map in the VSE. Changing the map always resets the scenario.

Refer to the [Maps section of My Library](Library#maps) for more information on how to add maps to your library in the Web UI.

## <a id="playback-panel"></a>Playback Panel [top](#top)

![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/vse/vse-playback-panel.png)

The playback panel imitates some of the simulation behaviors to visualize the final scenario effect. Currently, only agents with waypoints path imitate their movement. Playback mode supports the trigger effectors. Extending the `TriggerEffectorPlayback` class allows overriding trigger effect implementation that will be called only in the VSE playback mode. Some triggers like `TimeToCollision` require a real-time simulation. To imitate the triggers correctly, VSE records the scenario in real-time when VSE enters the playback mode.

The simulator requires an AD stack to control an ego vehicle. VSE does not support it, but it provides a simple waypoints' following system for Ego vehicles playback. Refer to the [Editing Destination Point](VSE-Editors#editing-destination-point) to read more about setting a playback path for ego vehicles.

Following controls can affect the playback mode after recording a scenario:

-   `Play` starts the playback.
-   `Pause` freezes the playback at the current time.
-   `Stop` stops the playback and resets time to the beginning.
-   `Timeline` allows flexible time adjustment of the playback.
-   `Playback speed` changes the time scale of the playback (available playback speeds: 1/4x, 1/2x, 1x, 2x, 4x).

## <a id="editing-scenario-elements"></a>Editing Scenario Elements [top](#top)

Users can parametrize placed scenario elements in the `Edit Panel`. After selecting a scenario element, different editors will be available. Refer to the [VSE Editors](VSE-Editors) page to learn more about scenario element editors.
