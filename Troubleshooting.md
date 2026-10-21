Important: if you have run a previous version (2020.06 or older) of SVL Simulator on your machine, then your assets like maps, vehicles, clusters, simulations will not be automatically migrated to the new version 2021.1 or above. To solve this issue, you will have to create a new account on the new [cloud-based web-ui](https://wise.svlsimulator.com), build your assets in editor using SVL Simulator 2021.1 or greater, upload the newly built asset bundles to your [library](Library) and create new [simulations](Simulations).

If you have any other issues with downloaded data, that need all local data to be wiped, you can delete the folder “LGElectronics”, in the location below:

| Platform | Filepath                               |
|----------|----------------------------------------|
| Windows  | %APPDATA%\\..\\LocalLow\\LGElectronics |
| Linux    | \~/.config/unity3d/LGElectronics       |

NOTE: This will delete all existing simulation configurations and log files related to SVL Simulator.

You can then restart the SVL Simulator binary executable, and the folder will be created again and you will have to link to a new [cluster](Clusters).

## <a id="logs"></a>Logs [top](#top)

Logs can be found at the following locations:

| Version        | Location                                                         |
|----------------|------------------------------------------------------------------|
| Windows Binary | %APPDATA%\\..\\LocalLow\\LGElectronics\\SVLSimulator\\Player.log |
| Windows Editor | %APPDATA%\\..\\Local\\Unity\\Editor\\Editor.log                  |
| Linux Binary   | \~/.config/unity3d/LGElectronics/SVLSimulator/Player.log         |
| Linux Editor   | \~/.config/unity3d/Unity/Editor/Editor.log                       |

## <a id="unity-help"></a>Unity Help [top](#top)

Please see our Unity Help [document](Unity-Help) for additional tips and troubleshooting guides when working with Unity Editor in Developer Mode.

## <a id="frequently-asked-questions-(faq)"></a>Frequently Asked Questions (FAQ) [top](#top)

You can find our FAQ [here](SVL-Simulator-FAQ), which may be helpful in answering common questions or issues that may arise.
