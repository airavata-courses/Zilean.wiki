
You should have 3 VM's [medium size(CPU: 6, Mem: 16 GB, Disk: 60 GB)] ready from this step part from the one which is running Rancher.

## Setting up master node

1) Login to your Rancher dashboard. Click on Add Cluster at the top of the page.

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/kubernetes-cluster/add-cluster.png)

2) Select existing nodes.
3) Give any Cluster Name of your choice and use Networking as Calico. Rest keep everything as default.

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/kubernetes-cluster/calico.png)

4) Click Next.
5) For the Node Role, select etcd, control plane and worker and click on advanced options. (Very Important)

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/kubernetes-cluster/master-ip.png)

6) Enter the public IP address on any one VM and give a node name. You can ignore the field Node Internal address.
