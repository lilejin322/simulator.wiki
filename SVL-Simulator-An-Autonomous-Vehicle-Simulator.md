<a id="svl-simulator-an-autonomous-vehicle-simulator"></a>
[![Github release](https://img.shields.io/github/release-pre/lgsvl/simulator.svg)](https://github.com/lgsvl/simulator/releases/latest) [![Release downloads](https://img.shields.io/github/downloads/lgsvl/simulator/total.svg)]()

[Website](https://github.com/lilejin322/simulator) \| [Documentation](https://github.com/lilejin322/simulator) \| [Download](https://github.com/lgsvl/simulator/releases/latest)

## Table of Contents

-   [Introduction](#introduction)
-   [Getting Started](#getting-started)
    -   [Downloading and starting simulator](#downloading-and-starting-simulator)
    -   [Running the simulator](#running-the-simulator)
    -   [Guide to simulator functionality](#guide-to-simulator-functionality)
-   [Next Steps](#next-steps)
    -   [Autonomous software tutorials](#autonomous-software-tutorials)
    -   [Python API](#python-api)
    -   [Building and running from source](#building-from-source)
-   [Contact](#contact)
-   [Citation](#citation)

## <a id="introduction"></a>Introduction [top](#top)

LG Electronics America R&D Center has developed a Unity-based multi-robot simulator for autonomous vehicle developers.

We provide an out-of-the-box solution which can meet the needs of developers wishing to focus on testing their autonomous vehicle algorithms.

The SVL Simulator provides integration with the open source AD system platforms [Apollo](https://github.com/ApolloAuto/apollo), developed by Baidu and [Autoware.AI](https://github.com/Autoware-AI/autoware.ai) and [Autoware.Auto](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto) developed by the [Autoware Foundation](https://www.autoware.org/).

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/full_size_images/readme-frontal.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/readme-frontal.png)

## <a id="getting-started"></a>Getting Started [top](#top)

### <a id="downloading-and-starting-simulator"></a>Downloading and starting simulator [top](#top)

To get started with the simulator we suggest using the release binaries, then:

1.  Review the [System Requirements](System-requirements).

2.  Follow our [Installing the SVL Simulator](Installing-the-SVL-Simulator) guide to download, install, and start the simulator.

3.  You should now have registered for an account, received the "Complete registration" email, clicked the "Verify email" link, and entered a name for your local machine (cluster).

### <a id="running-the-simulator"></a>Running the simulator [top](#top)

At this point you're probably eager to see SVL Simulator in action. You can check out the various maps, vehicles, and plugins available in the [Store](Store), and can of course create your own [Simulations,](Simulations) but for now we will get started with a pre-configured simulation:

1.  Click on "Simulations" on the left side, and then click "Available from Others" in the middle of the page. This will display a list of pre-configured simulations that are available.

    [![available-from-others](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/available-from-others.png "View pre-configured simulations")](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/available-from-others.png)

2.  Locate the Simulation titled "Local-Random: CubeTown (Manual Drive)". You can scroll down through the list of available simulations until you find it, or you can type "Manual" into the "Search" field to more quickly find it. Once you locate it, click the red "+" icon to add this simulation to your account and customize the simulation settings.

    [![search-for-manual](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/search-for-manual.png "Locate CubeTown (Manual Drive) simulation")](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/search-for-manual.png)

3.  Most of the settings for this simulation are pre-configured but you will need to specify where to run this simulation. In the General settings, click the "Select Cluster" field to select the local cluster you created earlier when you linked your local simulator to your cloud account. Then click "Next" to review the "Test case" settings.

    [![select-cluster](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/select-cluster.png "Select local cluster for this simulation")](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/select-cluster.png)

4.  In the "Test case" settings, click the "Select Sensor Configuration" field and then select "Keyboard Control" from the list that appears. Then (scroll down if necessary and) click "Next" to review the "Autopilot" settings.

    [![select-sensor-configuration](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/select-sensor-configuration.png "Select sensor configuration for this simulation")](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/select-sensor-configuration.png)

5.  In the "Autopilot" settings, there is nothing to set since we are going to use keyboard control to control the vehicle. Click "Next" to display the "Publish" view.

    ![autopilot-settings](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/autopilot-settings.png "Autopilot settings not required for this simulation")

6.  In the "Publish" view, click "Publish" to publish (save) this simulation to your library. Note that your simulations are private and visible only to you unless you explicitly decide to share it with others.

    [![publish-simulation](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/publish-simulation.png "Publish (save) this simulation")](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/publish-simulation.png)

7.  You can now run your simulation. Make sure the local simulator (cluster) you specified for the simulation is online, then click "Run Simulation" and switch back to the SVL Simulator window.

    [![run-simulation](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/run-simulation.png "Launch (run) this simulation")](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/run-simulation.png)

8.  If this is the first time running a new simulation, the simulator will download all required assets such as the map, the vehicle, and any specified plugins. These downloaded assets will be locally cached for future (or offline) use, after which you should see (in the SVL Simulator window) a red ego vehicle on the CubeTown map. Press the triangular [play/pause button](Simulation-Menu#play-pause-button) button (on the left side of the [simulator menu](Simulation-Menu) which you'll find at the bottom edge of the simulator window) to start (un-pause) the simulation.

    [![started-simulation](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/started-simulation.png "Run (start) this simulation")](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/getting-started/started-simulation.png)

9.  Explore the simulator and then check out the [following section](#guide-to-simulator-functionality) for more helpful information on controlling the simulator:

    -   Drive the ego vehicle by pressing the up-arrow key to accelerate forward, left and right arrows to steer, and down-arrow to brake.
    -   Press "F12" to reset the ego vehicle to the default position.
    -   Press "N" to toggle NPC vehicles off and on, or "P" to toggle pedestrians.
    -   Check out the different [camera modes](Simulation-Menu#camera-mode).
    -   Use the right mouse button (click, hold, and drag) to look and rotate the camera view around the scene.

10. When finished, return to your browser window and click "Stop Simulation" in the online user interface to end the simulation.

### <a id="guide-to-simulator-functionality"></a>Guide to simulator functionality [top](#top)

-   Look through the [simulation menu](Simulation-Menu) to learn about the various on-screen options for controlling the simulator.
-   Discover other [keyboard shortcuts](Simulator-Controls) for manually controlling the ego vehicle and the entire simulation.
-   Change the weather by adding rain or clouds or adjust the time of day using the [interactive menu](Simulation-Menu#interactive-menu).
-   Explore the various [sensor visualizer](Sensor-Visualizers) and [bridge connection](Sensor-Visualizers) options available in the simulator (available when using a vehicle which is configured with sensors and a bridge).
-   Learn about options available on the [simulator main screen](Simulator-Main-Menu) including the [Visual Scenario Editor](Visual-Scenario-Editor) in [online mode](Simulator-Main-Menu#online-mode) and how to run [offline simulations](Offline-Mode) in offline mode.

## <a id="next-steps"></a>Next Steps [top](#top)

### <a id="autonomous-software-tutorials"></a>Autonomous software tutorials [top](#top)

SVL Simulator supports several open source autonomous software platforms (as well as proprietary ones through the use of custom bridge plug-ins). Check out the following tutorials to learn how to use Apollo or Autoware with SVL Simulator:

-   Use [Apollo (Latest)](Running-latest-Apollo-with-SVL-Simulator) with SVL Simulator.
-   Use [Apollo 5.0](Running-Apollo-5.0-with-SVL-Simulator) with SVL Simulator.
-   Use [Autoware.AI](Autoware.AI-1.14.0-with-SVL-Simulator) with SVL Simulator.
-   Use [Autoware.Auto](Autoware.Auto-with-SVL-Simulator) with SVL Simulator.

Note: To run a simulation with Apollo or Autoware you will need to either create a new simulation or add a pre-configured one.

To create and configure a new simulation, check out the detailed walk-through instructions in [Running SVL Simulator](Running-SVL-Simulator).

To customize and add a pre-configured simulation, return to "Simulations: Available from Others" in the online user interface (review [Step 1, above](#running-the-simulator)) and search for "Apollo" or "Autoware" or "Local-Random". To customize one of these pre-configured simulations, refer to the [Simulations](Simulations) documentation.

### <a id="python-api"></a>Python API [top](#top)

Learn how to control and script simulations at runtime using the [Python API](Python-API-Guide).

Note: Check out the pre-configured ["API Only" simulation](https://wise.svlsimulator.com/simulations/profile/106ef441-702d-46b8-b25b-70a7ef892116) for use with Python API mode.

### <a id="building-from-source"></a>Building and running from source [top](#top)

Building the simulator from source is only recommended for developers who wish to customize the simulator, build plugins, or make new assets.

Check out our [build instructions](Simulator-Build-Instructions) to build the simulator from source.

## <a id="contact"></a>Contact [top](#top)

Please feel free to provide feedback or ask questions by creating a [Github issue](https://github.com/lgsvl/simulator/issues). For inquiries about collaboration, get in touch at <contact@svlsimulator.com>.

## <a id="citation"></a>Citation [top](#top)

For citation please use the following:

```
@ARTICLE{2020arXiv200503778R,
    author = {{Rong}, Guodong and {Shin}, Byung Hyun and {Tabatabaee}, Hadi and
     {Lu}, Qiang and {Lemke}, Steve and
     {Mo{\v{z}}eiko}, M{\={a}}rti{\c{n}}{\v{s}} and {Boise}, Eric and
     {Uhm}, Geehoon and {Gerow}, Mark and {Mehta}, Shalin and
     {Agafonov}, Eugene and {Kim}, Tae Hyung and {Sterner}, Eric and
     {Ushiroda}, Keunhae and {Reyes}, Michael and {Zelenkovsky}, Dmitry and
     {Kim}, Seonman},
    title = "{SVL Simulator: A High Fidelity Simulator for Autonomous Driving}",
    journal = {arXiv e-prints},
    keywords = {Computer Science - Robotics, Computer Science - Machine Learning, Electrical Engineering and Systems Science - Systems and Control},
    year = 2020,
    month = may,
    eid = {arXiv:2005.03778},
    pages = {arXiv:2005.03778},
    archivePrefix = {arXiv},
    eprint = {2005.03778},
    primaryClass = {cs.RO}
}
```
