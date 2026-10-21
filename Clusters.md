The Clusters page allows you to add a new cluster to your account and make it available for creating simulations and executing them. If you do not have at least one valid cluster created and linked to your account, you will not be able to create or run any simulations.

A cluster is the physical computing setup used to run a single simulation. Clusters can either be "local", where they consist of one or more machines connected to the same LAN, or "cloud", where they are one or more machines in the cloud controlled by the "SVL Web User Interface". A simulation that you create must designate the specific cluster on which the SVL Simulator binary executable will run.

For more details about the cluster and simulations refer to the [Cluster Simulation Introduction](Introduction-to-Distributed-Simulation). A tutorial video on local cluster creation can be found [here](https://youtu.be/RDLU1V5R3Kk).

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-empty.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-empty.png)

## <a id="local-cluster"></a>Adding a Local Cluster [top](#top)

[![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-link-to-cloud.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-link-to-cloud.png)

1.  Open the SVL Simulator executable and click "Link to Cloud". If this button is not available, look in the top right to make sure the simulator is Online. If Offline, click the button to toggle. You may need to toggle off and on if a connection is not working.

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-offline.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-offline.png)

2.  When the browser opens and you are taken to the SVL Simulator online interface, log in then navigate to "Clusters".

    [![](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-new.png)](https://raw.githubusercontent.com/lilejin322/simulator/main/Docs/images/clusters/clusters-new.png)

3.  Enter a name for your local cluster and click "Create cluster".

## <a id="editing-a-local-cluster"></a>Editing a Local Cluster [top](#top)

To edit a local cluster, click the three-dotted menu at the top right corner of a cluster card, and then click "Edit". You can then rename your cluster, or if there are multiple instances attached to the cluster, delete an instance. Be sure to click "Save" after making any changes.

## <a id="deleting-a-local-cluster"></a>Deleting a Local Cluster [top](#top)

To delete a local cluster, click the three-dotted menu at the top right corner of a cluster card, and then click "Delete".
