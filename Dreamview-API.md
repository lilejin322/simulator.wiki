<a id="top"></a>
## <a id="overview"></a>Overview [top](#top)

The Dreamview API is a subpackage of the the SVL Simulator [Python API](Python-API-Guide) which communicates with Apollo's Dreamview module. Apollo's Dreamview provides a web ui that allows users to enable/disable different modules within Apollo and to set destinations to navigate to. The Dreamview API enables users to automate this procedure with Python scripts. This document provides an overview of the API.

## Table of Contents

-   [Overview](#overview)
-   [Requirements](#requirements)
-   [Usage Guide](#usage-guide)
    -   [Connection](#connection)
    -   [Methods](#methods)
        -   [check\_module\_status](#check_module_status)
        -   [disable\_apollo](#disable_apollo)
        -   [disable\_module](#disable_module)
        -   [enable\_apollo](#enable_apollo)
        -   [enable\_module](#enable_module)
        -   [get\_current\_map](#get_current_map)
        -   [get\_current\_vehicle](#get_current_vehicle)
        -   [get\_module\_status](#get_module_status)
        -   [reconnect](#reconnect)
        -   [set\_destination](#set_destination)
        -   [set\_hd\_map](#set_hd_map)
        -   [set\_setup\_mode](#set_setup_mode)
        -   [set\_vehicle](#set_vehicle)
        -   [setup\_apollo](#setup_apollo)
-   [Example](#example)

## <a id="requirements"></a>Requirements [top](#top)

-   Installation of the [Python API](Python-API-Guide) - requires Python 3.5 or later.
-   Apollo 5.0 or later - instructions [here](http://127.0.0.1:8000/apollo5-0-instructions/).
-   `ApolloControl` sensor plugin (optional) - This plugin is already included inside the SVL Simulator release build available on GitHub. For custom builds, the sensor plugin should be placed inside the `AssetBundles/Sensors` folder of the simulator. The sensor checks to see if Apollo is ready (sending control commands) before starting the simulation.
-   `CheckControl` sensor plugin (optional) - This plugin is already included inside the SVL Simulator release build available on GitHub. For custom builds, the sensor plugin should be placed inside the `AssetBundles/Sensors` folder of the simulator. The sensor checks to see if Apollo is ready (sending control commands) before starting the simulation.

## <a id="usage-guide"></a>Usage Guide [top](#top)

### <a id="connection"></a>Connection [top](#top)

The main class in the Dreamview API is the `Connection` class that allows establishing a connection with Dreamview. To instantiate, the constructor may be called as follows:

```python
dreamview.Connection(simulator, ego_agent, ip='localhost', port='8888')
```

where:

-   `simulator` is an [`lgsvl.Simulator`](https://github.com/lilejin322/simulator) object

-   `ego_agent`is an [`lgsvl.EgoVehicle`](https://github.com/lilejin322/simulator) object - this is intended to be used with a vehicle equipped with Apollo 5.0

-   `ip`: address of the machine where the Apollo stack is running (defaults to 'localhost')

-   `port`: the port number for Dreamview (defaults to '8888')

### <a id="methods"></a>Methods [top](#top)

#### <a id="check_module_status"></a>check\_module\_status [top](#top)

```python
check_module_status(self, modules)
```

Checks if all modules in a provided list are enabled.

#### <a id="disable_apollo"></a>disable\_apollo [top](#top)

```python
disable_apollo(self)
```

Disables all Apollo modules.

#### <a id="disable_module"></a>disable\_module [top](#top)

```python
disable_module(self, module)
```

Disables a specific Apollo module. `module` is the name of the Apollo 5.0 module as seen in the "Module Controller" tab of Dreamview.

#### <a id="enable_apollo"></a>enable\_apollo [top](#top)

```python
enable_apollo(self, dest_x, dest_z, modules)
```

Enables a list of modules and then sets the destination.

#### <a id="enable_module"></a>enable\_module [top](#top)

```python
enable_module(self, module)
```

Enables a specific Apollo module. `module` is the name of the Apollo 5.0 module as seen in the "Module Controller" tab of Dreamview.

#### <a id="get_current_map"></a>get\_current\_map [top](#top)

```python
get_current_map(self)
```

Returns the current HD map loaded in Dreamview.

#### <a id="get_current_vehicle"></a>get\_current\_vehicle [top](#top)

```python
get_current_vehicle(self)
```

Returns the current Vehicle configuration loaded in Dreamview.

#### <a id="get_module_status"></a>get\_module\_status [top](#top)

```python
get_module_status(self)
```

Returns a dict where the key is the name of the module and value is a bool based on the module's current status.

#### <a id="reconnect"></a>reconnect [top](#top)

```python
reconnect(self)
```

Closes the websocket connection and re-creates it so that data can be received again.

#### <a id="set_destination"></a>set\_destination [top](#top)

```python
set_destination(self, x_long_east, z_lat_north, y=0, coord_type=CoordType.Unity)
```

Sends a RoutingRequest to Apollo for the provided coordinates. This function can accept a variety of Coordinate systems.

If using Unity World Coordinate System:

```

x_long_east = x
z_lat_north = z
y = y
```

If using Latitude/Longitude:

```

x_long_east = Longitude
z_lat_north = Latitude
```

If using Easting/Northing:

```

x_long_east = Easting
z_lat_north = Northing
```

#### <a id="set_hd_map"></a>set\_hd\_map [top](#top)

```python
set_hd_map(self, map)
```

Selects the provided HD map. Folders in /apollo/modules/map/data/ are the available HD maps. Map options in Dreamview are the folder names with the following changes:

-   underscores (\_) are replaced with spaces
-   the first letter of each word is capitalized

`map` parameter is the modified folder name. `map` should match one of the options in the right-most drop down in the top-right corner of Dreamview.

#### <a id="set_setup_mode"></a>set\_setup\_mode [top](#top)

```python
set_setup_mode(self, mode)
```

`mode` is the name of the Apollo 5.0 mode as seen in the left-most drop down in the top-right corner of Dreamview.

#### <a id="set_vehicle"></a>set\_vehicle [top](#top)

```python
set_vehicle(self, vehicle, gps_offset_x=0.0, gps_offset_y=0.0, gps_offset_z=-1.348)
```

Selects the provided vehicle configuration. Folders in /apollo/modules/calibration/data/ are the available vehicle calibrations. Vehicle options in Dreamview are the folder names with the following changes:

-   underscores (\_) are replaced with spaces
-   the first letter of each word is capitalized

`vehicle` parameter is the modified folder name. `vehicle` should match one of the options in the middle drop down in the top-right corner of Dreamview.

#### <a id="setup_apollo"></a>setup\_apollo [top](#top)

```python
setup_apollo(self, dest_x, dest_z, modules, default_timeout=60.0)
```

Starts a list of Apollo modules and sets the destination. Will wait for Control module to send a message before returning. Control sending a message indicates that all modules are working and Apollo is ready to continue.

## <a id="example"></a>Example [top](#top)

This example will start a simulation that will drive an ego vehicle to a destination using Apollo. The simulation will start once Apollo is ready.

To run this example you will need to have an Apollo vehicle with the ApolloControl sensor added. To add the sensor to the vehicle, add the following to the vehicle configuration JSON file:

```json
{
  "type" : "ApolloControlSensor",
  "name" : "Apollo Control Sensor",
    "params": {
      "Topic": "/apollo/control"
    }
}
```

Before running the Python script, start the Apollo docker container (see [instructions](https://github.com/lilejin322/simulator)) and start dreamview and the cyber bridge using the following commands:

```bash
bootstrap.sh
bridge.sh
```

You should not start any modules or interact with dreamview manually. You can view dreamview by navigating to [localhost:8888](http://localhost:8888) in a web browser.

Now you can start an API only simulation and run the Python script below:

```python
import os
import lgsvl
from environs import env

env = Env()

sim = lgsvl.Simulator(
    env.str("LGSVL__SIMULATOR_HOST", lgsvl.wise.SimulatorSettings.simulator_host),
    env.int("LGSVL__SIMULATOR_PORT", lgsvl.wise.SimulatorSettings.simulator_port)
)

if sim.current_scene == lgsvl.wise.DefaultAssets.map_borregasave:
    sim.reset()
else:
    sim.load(lgsvl.wise.DefaultAssets.map_borregasave)

spawns = sim.get_spawn()

state = lgsvl.AgentState()
state.transform = spawns[0]

ego = sim.add_agent(lgsvl.wise.DefaultAssets.ego_lincoln2017mkz_apollo5, lgsvl.AgentType.EGO, state)
ego.connect_bridge(
    env.str("LGSVL__AUTOPILOT_0_HOST", lgsvl.wise.SimulatorSettings.bridge_host),
    env.int("LGSVL__AUTOPILOT_0_PORT", lgsvl.wise.SimulatorSettings.bridge_port)
)

# Dreamview setup
dv = lgsvl.dreamview.Connection(sim, ego, env.str("LGSVL__AUTOPILOT_0_HOST", "127.0.0.1"))
dv.set_hd_map('Borregas Ave')
dv.set_vehicle('Lincoln2017MKZ')
modules = [
    'Localization',
    'Perception',
    'Transform',
    'Routing',
    'Prediction',
    'Planning',
    'Camera',
    'Traffic Light',
    'Control'
]
destination = spawns[0].destinations[0]
dv.setup_apollo(destination.position.x, destination.position.z, modules)

sim.run()
```

Upon successful execution, the Ego vehicle should navigate to a destination on the far side of the map. Note that Apollo setup can take quite a while (often up to 30 seconds) before it is ready for the simulation to be run.
