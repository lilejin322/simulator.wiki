-   [What are the recommended system specs? What are the minimum REQUIRED system specs?](#what-are-the-recommended-system-specs-what-are-the-minimum-required-system-specs)
-   [Does the simulator run on Windows/Mac/Linux?](#does-the-simulator-run-on-windows-mac-linux)
-   [Why does the simulator not open on Linux?](#why-does-the-simulator-not-open-on-linux)
-   [Which Unity version is required and how do I get it?](#which-unity-version-is-required-and-how-do-i-get-it)
-   [Why does my Simulator say "Invalid: Out of date Assetbundle"?](#why-does-my-simulator-say-invalid-out-of-date-assetbundle)
-   [How do I setup development environment for Unity on Ubuntu?](#how-do-i-setup-development-environment-for-unity-on-ubuntu)
-   [Where are Unity log files located](#where-are-unity-log-files-located)
-   [Why are assets/scenes missing/empty after cloning from git?](#why-are-assets-scenes-missing-empty-after-cloning-from-git)
-   [Why do I get an error saying some files (e.g. rosbridge\_websocket.launch) are missing in Apollo?](#why-do-i-get-an-error-saying-som-files-e-g-rosbridge-websocket-launch-are-missing-in-apollo)
-   [ROS Bridge won](#ros-bridge-won-t-connect)
-   [How do I control the ego vehicle (my vehicle) spawn position?](#how-do-i-control-the-ego-vehicle-my-vehicle-spawn-position)
-   [How can I add a custom ego vehicle to SVL Simulator?](#how-can-i-add-a-custom-ego-vehicle-to-lgsvl-simulator)
-   [How can I add extra sensors to vehicles in SVL Simulator?](#how-can-i-add-extra-sensors-to-vehicles-in-lgsvl-simulator)
-   [How do I get parameters in camera matrix?](#how-do-i-get-parameters-in-camera-matrix)
-   [How can I add a custom map to SVL Simulator?](#how-can-i-add-a-custom-map-to-lgsvl-simulator)
-   [How can I create or edit map annotations?](#how-can-i-create-or-edit-map-annotations)
-   [Why are pedestrians not spawning when annotated correctly?](#why-are-pedestrians-not-spawning-when-annotated-correctly)
-   [Why can't I find catkin\_make command when building Apollo?](#why-can-t-i-find-catkin-make-command-when-building-apollo)
-   [Why is Apollo perception module turning on and off all the time?](#why-is-apollo-perception-module-turning-on-and-off-all-the-time)
-   [Why does the Apollo vehicle stop at stop line and not cross intersections?](#why-does-the-apollo-vehicle-stop-at-stop-line-and-not-cross-intersections)
-   [Dreamview in Apollo shows "Hardware GPS triggers safety mode. No GNSS status message."](#dreamview-in-apollo-shows-hardware-gps-triggers-safety-mode-no-gnss-status-message)
-   [Why does Rviz not load the Autoware vector map?](#why-does-rviz-not-load-the-autoware-vector-map)
-   [Why are there no maps when I make a local build?](#why-are-there-no-maps-when-i-make-a-local-build)
-   [Why is the TARGET\_WAYPOINT missing when using the Map Annotation Tool](#what-is-the-target-waypoint-missing-when-using-the-map-annotation-tool)
-   [Why does the simulator start and then say the simulation is "Invalid"?](#why-does-the-simulator-start-and-then-say-the-simulation-is-invalid)
-   [Why are there no assets when building the simulator from Unity Editor?](#why-are-there-no-assets-when-building-the-simulator-from-unity-editor)
-   [Why are there libraries missing when running a PythonAPI script?](#why-are-there-libraries-missing-when-running-a-pythonapi-script)
-   [How to fix the "RuntimeError: The current Numpy installation" error?](#how-to-fix-the-runtime-the-current-numpy-installation-error)
-   [Other questions?](#other-questions)

#### <a id="what-are-the-recommended-system-specs-what-are-the-minimum-required-system-specs"></a>What are the recommended system specs? What are the minimum REQUIRED system specs? [top](#top)

For optimal performance, we recommend that you run the simulator on a system with at least a 4 GHz Quad core CPU, NVIDIA GTX 1080 graphics card (8GB memory), and 16GB memory or higher, running on Windows 10. While you can run on a lower-spec system, the performance of the simulator will be impacted and you will probably see much lower frame rates. The minimum specification to run is a 3GHz dual core CPU, NVIDIA graphics card, and 8 GB memory system.

Note that simulator runs better on Windows due to fact that Unity and NVIDIA drivers provide better performance on Windows than on Linux.

If Apollo or Autoware will be running on the same system, upgrading to a GPU with at least 10GB memory is recommended.

#### <a id="does-the-simulator-run-on-windows-mac-linux"></a>Does the simulator run on Windows/Mac/Linux? [top](#top)

Officially, you can run SVL Simulator on Windows 10 and Ubuntu 18.04 (or later). We do not support macOS at this time.

#### <a id="why-does-the-simulator-not-open-on-linux"></a>Why does the simulator not open on Linux? [top](#top)

The Simulator requires the vulkan libraries to be installed on Linux:

```
sudo apt install libvulkan1
```

#### <a id="which-unity-version-is-required-and-how-do-i-get-it"></a>Which Unity version is required and how do I get it? [top](#top)

SVL Simulator is currently on Unity version 2020.3.3f1, and can be downloaded from the Unity Download Archive.

You can download the Windows version here: <https://unity3d.com/get-unity/download/archive>

You can download the Linux version (2020.3.3f1) here: <https://beta.unity3d.com/download/76626098c1c4/UnitySetup-2020.3.3f1>

We are constantly working to ensure that SVL Simulator runs on the latest version of Unity which supports all of our required functionality.

#### <a id="why-does-my-simulator-say-invalid-out-of-date-assetbundle"></a>Why does my Simulator say "Invalid: Out of date Assetbundle"? [top](#top)

Assetbundle versions change as we add new features. To get the latest assetbundles, add assets uploaded by SVL Admin on [content asset store](https://svlsim.com/) to your [Library](Library) and restart your local simulator.

#### <a id="how-do-i-setup-development-environment-for-unity-on-ubuntu"></a>How do I setup development environment for Unity on Ubuntu? [top](#top)

1.  Install Unity Editor dependencies:

```
    sudo apt install \
        gconf-service lib32gcc1 lib32stdc++6 libasound2 libc6 libc6-i386 libcairo2 libcap2 libcups2 \
        libdbus-1-3 libexpat1 libfontconfig1 libfreetype6 libgcc1 libgconf-2-4 libgdk-pixbuf2.0-0 \
        libgl1 libglib2.0-0 libglu1 libgtk2.0-0 libgtk-3-0 libnspr4 libnss3 libpango1.0-0 libstdc++6 \
        libx11-6 libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 \
        libxrender1 libxtst6 zlib1g debconf libgtk2.0-0 libsoup2.4-1 libarchive13 libpng16-16
```

1.  Download and install Unity 2020.3.3f1:

```
    curl -fLo UnitySetup https://beta.unity3d.com/download/76626098c1c4/UnitySetup-2020.3.3f1
    chmod +x UnitySetup
    ./UnitySetup --unattended --install-location=/opt/Unity --components=Unity,Windows-Mono,Mac-Mono
```

1.  Install .NET Core SDK, available from <https://dotnet.microsoft.com/download>

On Ubuntu 18.04 run following commands:

```
    wget -q https://packages.microsoft.com/config/ubuntu/18.04/packages-microsoft-prod.deb
    sudo dpkg -i packages-microsoft-prod.deb
    sudo apt-get install apt-transport-https
    sudo apt-get update
    sudo apt-get install dotnet-sdk-2.2
```

1.  Install Mono, available from <https://www.mono-project.com/download/stable/#download-lin>

On Ubuntu 18.04 run following commands:

```
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
    sudo apt install apt-transport-https ca-certificates
    echo "deb https://download.mono-project.com/repo/ubuntu stable-xenial main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list
    sudo apt update
    sudo apt install mono-devel
```

1.  Install Visual Studio Code, available in Ubuntu Software or from <https://code.visualstudio.com/docs/setup/linux>

2.  Open VS Code and install C\# extension

    1.  Press Ctrl+Shift+X
    2.  Search for C\#
    3.  Install extension `C# for Visual Studio Code (powered by OmniSharp)`

3.  Install Unity Debug Extension, available here: <https://marketplace.visualstudio.com/items?itemName=Unity.unity-debug>

4.  Set Unity preferences to use VS Code. See instructions here: <https://code.visualstudio.com/docs/other/unity#_setup-vs-code-as-unity-script-editor>

    -   To find out where Code is installed use

```
    which code
```

#### <a id="where-are-unity-log-files-located"></a>Where are Unity log files located? [top](#top)

|    Version     |                           Location                            |
|:--------------:|:-------------------------------------------------------------:|
| Windows Binary | `%APPDATA%\..\LocalLow\LGElectronics\SVLSimulator\Player.log` |
| Windows Editor |         `%APPDATA%\..\Local\Unity\Editor\Editor.log`          |
|  Linux Binary  |   `~/.config/unity3d/LGElectronics/SVLSimulator/Player.log`   |
|  Linux Editor  |                `~/.config/unity3d/Editor.log`                 |

#### <a id="why-are-assets-scenes-missing-empty-after-cloning-from-git"></a>Why are assets/scenes missing/empty after cloning from git? [top](#top)

We use Git LFS for large file storage to improve performance of cloning. Before cloning, install and run `git lfs install`. Then repeat the git clone process. You can find the Git LFS installation instructions here: <https://github.com/git-lfs/git-lfs/wiki/Installation>

Typically if you do not have Git LFS installed or configured then you will see the following error when opening Unity project:

```output
error CS026: The type or namespace name "WebSocketSharp" could not be found.
Are you missing a using directive or an assembly reference?
```

#### <a id="why-do-i-get-an-error-saying-som-files-e-g-rosbridge-websocket-launch-are-missing-in-apollo"></a>Why do I get an error saying some files (e.g. rosbridge\_websocket.launch) are missing in Apollo? [top](#top)

If you see that some files are missing from `ros_pkgs` folder in Apollo repository, you need to make sure that you are cloning all submodules:

```
git clone --recurse-submodules https://github.com/lgsvl/apollo.git
```

#### <a id="ros-bridge-won-t-connect"></a>ROS Bridge won't connect? [top](#top)

First make sure you are running rosbridge.

If using our Apollo docker image, run:

```
rosbridge.sh
```

For standalone ROS environments run:

```
roslaunch rosbridge_server rosbridge_websocket.launch
```

If you are running ROS bridge on different machine, verify that simulator can connect to it and you do not have firewall blocking ports.

#### <a id="how-do-i-control-the-ego-vehicle-my-vehicle-spawn-position"></a>How do I control the ego vehicle (my vehicle) spawn position? [top](#top)

Find the "spawn\_transform" game objects in scene and adjust their transform position.

If you are creating new maps make sure you add "SpawnInfo" component to empty game object. The Simulator will use location of first game object that has SpawnInfo component.

#### <a id="how-can-i-add-a-custom-ego-vehicle-to-lgsvl-simulator"></a>How can I add a custom ego vehicle to SVL Simulator? [top](#top)

Please see our tutorial on how to add a new ego vehicle to SVL Simulator [here](How-to-Add-a-New-Ego-Vehicle).

#### <a id="how-can-i-add-extra-sensors-to-vehicles-in-lgsvl-simulator"></a>How can I add extra sensors to vehicles in SVL Simulator? [top](#top)

Adding sensors to a vehicle is done by editing the configuration JSON in the WebUI. See [Sensor JSON Options](Sensors-List) for details on all the available sensors.

#### <a id="how-do-i-get-parameters-in-camera-matrix"></a>How do I get parameters in camera matrix like the following? [top](#top)

```
[fx  0 cx
  0 fy cy
  0  0  1]
```

Our reference camera sensors use the pinhole camera model, where all of these parameters can be calculated from other parameters.

For focal lengths, i.e. `fx` and `fy`, the pinhole camera has same focal lengths in both horizontal and vertical directions as: `fx = fy = Height / 2 / Mathf.Tan(FieldOfView / 2.0f * Mathf.Deg2Rad)`. Note that since `FieldOfView` is the vertical FOV, we use half of `Height` in the calculation.

For optical center, i.e. `cx` and `cy`, since Unity uses symmetric view frustum by default, the optical center is always at the center of the image. So we have `cx = Width / 2.0f` and `cy = Height / 2.0f`

#### <a id="how-can-i-add-a-custom-map-to-lgsvl-simulator"></a>How can I add a custom map to SVL Simulator? [top](#top)

See [Maps](Library#maps) for details.

#### <a id="how-can-i-create-or-edit-map-annotations"></a>How can I create or edit map annotations? [top](#top)

Please see our tutorial on how to add map annotations in SVL Simulator [here](Map-Annotation).

#### <a id="why-are-pedestrians-not-spawning-when-annotated-correctly"></a>Why are pedestrians not spawning when annotated correctly? [top](#top)

SVL Simulator uses Unity's NavMesh API to work correctly. In Unity Editor, select Window -&gt; AI -&gt; Navigation and bake the NavMesh.

#### <a id="why-can-t-i-find-catkin-make-command-when-building-apollo"></a>Why can't I find catkin\_make command when building Apollo? [top](#top)

Make sure you are not running Apollo dev\_start/into.sh scripts as root. The will not work as root. You need to run them as non-root user, without sudo.

#### <a id="why-is-apollo-perception-module-turning-on-and-off-all-the-time"></a>Why is Apollo perception module turning on and off all the time? [top](#top)

This means that Apollo perception process is exiting with error.

Check `apollo/data/log/perception.ERROR` file for error messages.

Typically you will see following error:

```
Check failed: error == cudaSuccess (8 vs. 0) invalid device function
```

This means one of two things:

1\) GPU you are using is not supported by Apollo. Apollo requires CUDA 8 compatible hardware, it won't work if GPU is too old or too new. Apollo officially supports only GTX 1080. RTX 2080 will not work.

2\) Other option is that CUDA driver is broken. To fix this you will need to restart your computer. Check that CUDA works on your host system by running one of CUDA examples before running Apollo

#### <a id="why-does-the-apollo-vehicle-stop-at-stop-line-and-not-cross-intersections"></a>Why does the Apollo vehicle stop at stop line and not cross intersections? [top](#top)

Apollo vehicle continues over intersection only when traffic light is green. If perception module does not see traffic light, the vehicle won't move.

Check previous question to verify that perception module is running and Apollo is seeing traffic light (top left of dreamview should say GREEN or RED).

#### <a id="dreamview-in-apollo-shows-hardware-gps-triggers-safety-mode-no-gnss-status-message"></a>Dreamview in Apollo shows "Hardware GPS triggers safety mode. No GNSS status message." [top](#top)

This is expected behavior. SVL Simulator does simulation on software level. It sends only ROS messages to Apollo. Dreamview in Apollo has extra checks that tries to verify if hardware devices are working correctly and are not disconnected. This error message means that Apollo does not see GPS hardware working (as it is not present).

It it safe to ignore it.

#### <a id="why-does-rviz-not-load-the-autoware-vector-map"></a>Why does Rviz not load the Autoware vector map? [top](#top)

Loading SanFrancisco map in Rviz for Autoware is a very slow process, because SanFrancisco map has many annotations and Rviz cannot handle them efficiently. It will either crash or will take many minutes if not hours.

You can checkout older commit of `autoware-data` repository that has annotations only for smaller part of SanFrancisco.

```bash
git checkout e3cfe709e4af32ad2ea8ea4de85579b9916fe516
```

#### <a id="why-are-there-no-maps-when-i-make-a-local-build"></a>Why are there no maps when I make a local build? [top](#top)

See [Build Instructions](Simulator-Build-Instructions). It is not required to build the whole simulator using this tool.

#### <a id="what-is-the-target-waypoint-missing-when-using-the-map-annotation-tool"></a>Why is the `TARGET_WAYPOINT` missing when using the `Map Annotation Tool`? [top](#top)

Make sure the meshes that make up the road have the `Default` layer assigned to them and they have a `Mesh Collider` added.

#### <a id="why-does-the-simulator-start-and-then-say-the-simulation-is-invalid"></a>Why does the simulator start and then say the simulation is "Invalid"? [top](#top)

If the vehicle(s) selected for the simulation have a bridge, then a `Bridge Connection String` is required. The format of the string is `IP:port` (e.g. `localhost:9090`). The simulator does not assume a port so it must be specified.

#### <a id="why-are-there-no-assets-when-building-the-simulator-from-unity-editor"></a>Why are there no assets when building the simulator from Unity Editor? [top](#top)

Assets (environments and vehicles) are not included in the main simulator repository to reduce it's size. Maps and vehicles can get large because of 3D assets and textures.

See [Adding Assets](Adding-Assets) for instructions on how to add assets to the project.

#### <a id="why-are-there-libraries-missing-when-running-a-pythonapi-script"></a>Why are there libraries missing when running a PythonAPI quickstart script? [top](#top)

PythonAPI quickstart scripts use Python libraries that are available publicly. To install all the required libraries, execute the command below inside the PythonAPI directory.

```
pip3 install --user -e .
```

#### <a id="how-to-fix-the-runtime-the-current-numpy-installation-error"></a>How to fix the "RuntimeError: The current Numpy installation" error? [top](#top)

There is a known issue with Numpy on Windows with the newest updates. See this issue for more information: <https://tinyurl.com/y3dm3h86>. To fix this issue, execute the command below.

```
pip install numpy==1.19.3
```

#### <a id="other-questions"></a>Other questions? [top](#top)

See our [Github issues](https://github.com/lgsvl/simulator/issues) page, or email us at <contact@svlsimulator.com>.
