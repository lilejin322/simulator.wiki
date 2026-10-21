Control Calibration Sensor is for collecting control data to generate control calibration table which can be referred by control module to decide throttle, brake and steering command.

## <a id="setup"></a>Setup [top](#top)

1.  Check if there is Wide Flat Map

```
ls /apollo/modules/map/data/wide_flat_map
```

## <a id="instructions"></a>Instructions [top](#top)

1.  Add `WideFlatMap` into WebUI. The assetbundle is available on the [content store](https://svlsim.com/maps/profile/e6dc21da-0105-4534-a30d-c1939a8a4ff6)

2.  Create a vehicle with a `CyberRT` bridge type and add [total control calibration criteria](Total-Control-Calibration-Criteria) into ego vehicle's [sensor parameters](Sensors-List#control-calibration).

3.  Start Apollo docker container

    `/apollo/docker/scripts/dev_start.sh`

4.  Go into Apollo docker container with

    `/apollo/docker/scripts/dev_into.sh`

5.  Run Cyber bridge

    `/apollo/scripts/bridge.sh`

6.  Run localization module

    `mainboard -d /apollo/modules/localization/dag/dag_streaming_rtk_localization.dag`

7.  Run dreamview

    `bootstrap.sh`

8.  In a browser, navigate to Dreamview at

    `http://localhost:8888/`

9.  Choose vehicle model.

10. Choose Map as Wide Flat Map.

11. Choose setup mode to Vehicle Calibration.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/control-calibration-dreamview.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/control-calibration-dreamview.png)

12. In Others tab, choose Data Collection Monitor

13. In Modules tab, turn Recorder on.

14. In the Simulator's WebUI, create a simulation with `WideFlatMap` and the vehicle created in Step 2 (with the bridge connection string to the computer running Apollo).

15. In Simulator's WebUI, start simulation.

16. You can see progress bar filled as Apollo collects data. Once all progress bars are filled, vehicle control calibration is done. [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/control-calibration-dreamview-progress-bar.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/control-calibration-dreamview-progress-bar.png)
