Some functionality of SVL Simulator is only available in Developer Mode, by opening the SVL Simulator source code as a project in Unity Editor.

The available functionality includes:

-   HD map annotation tool ([tutorial](Map-Annotation))
-   Import/export of supported HD map formats
-   HD map mesh generation ([tutorial](HD-Map-Mesh-Generation))
-   Developing and building environments ([tutorial](Adding-Assets))
-   Developing and building vehicles ([tutorial](EGO-Vehicle-Dynamics))
-   Developing and building custom plugins ([sensor plugin](Sensor-Plugins), [controllable plugin](Controllable-Plugins))
-   Building custom simulator binary executables ([tutorial](Simulator-Build-Instructions))
-   Ability to customize vehicle dynamics with FMI

All other functionalities of SVL Simulator are available by running the binary executable and do not require Developer Mode.

## <a id="setup"></a>Setup [top](#top)

There are a few steps needed to set up the development environment for Developer Mode, which is officially supported only on Windows. While much of the SVL Simulator Developer Mode functionality may work on Linux, we do not guarantee Developer Mode to be fully supported on Linux.

1.  Download and install Unity Hub (<https://unity3d.com/get-unity/download>)

    -   Ubuntu: You may need to allow the downloaded AppImage to be run as an executable
        -   Right-click the AppImage
        -   Select `Properties`
        -   Go to the `Permissions` tab
        -   Check `Allow executing file as program`
        -   Alternatively, in the terminal run `sudo chmod +x UnityHub.AppImage`

2.  Download and install Unity 2020.3.3f1 with Windows and Linux build support modules (<https://unity3d.com/get-unity/download/archive>)

    -   **IMPORTANT** include support for both Windows and Linux when installing Unity
    -   (Optional) include support for Visual Studio for easier debugging
    -   [Unity Download Archive](https://unity3d.com/get-unity/download/archive)
    -   Click the `Unity Hub` button to have Unity Hub handle the installation process

3.  Make sure you have [git-lfs](https://git-lfs.github.com/) installed **before cloning this repository**.

    -   Instructions for installation are [here](https://help.github.com/en/articles/installing-git-large-file-storage)

    -   Verify installation with:

        `$ git lfs install Git LFS initialized.`

4.  Clone simulator from GitHub: $ git clone --single-branch https://github.com/lgsvl/simulator.git Be sure to clone latest release branch, not master.

5.  Run Unity Hub

6.  In the `Projects` tab, click `Add` and select the folder that the Simulator was cloned to

7.  In the `Installs` tab, click `Locate` and choose the `Unity` launcher in the `Unity2020.3.3f1` folder

8.  In the `Projects` tab, verify that the Simulator is using Unity Version 2020.3.3f1 from the dropdown

9.  Double-click the name of the project to launch Unity Editor

10. If this is an updated Unity version, let Unity recompile shaders and then close Unity and open the project again.
