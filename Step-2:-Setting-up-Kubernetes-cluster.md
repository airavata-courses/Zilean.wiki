
You should have 3 VM's [medium size(CPU: 6, Mem: 16 GB, Disk: 60 GB)] ready from this step apart from the one which is running Rancher.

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

7) Now, copy the command and run this command on the VM whose IP address you mentioned.
8) After a minute you should get a message. Node registered.
Wait for 5-10 mins. You should see the cluster to be in Active state.

Now, you master node is setup.


## Setting up worker nodes

1) Now, on the home screen click on three dots of the cluster you setup. Click on Edit.
2) Go to the bottom. And now select worker as Node role and update the IP address of a different VM. This VM will act as a worker node.

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/kubernetes-cluster/worker.png)

3) Copy the command again and run this on the VM (whose IP address we mentioned above).

Repeat the above steps for the third VM. Your final dashboard should look something like this.

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/kubernetes-cluster/final-cluster.png)

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/kubernetes-cluster/kubernetes-cluster.png)

## Configuring Kubernetes on master node

1) Copy the config files content mentioned in the above screenshot from the top right corner
2) Login to master node and follow below steps

```
mkdir ~/.kube
vi ~/.kube/config
```
Paste the content of the Kubeconfig file and save it.
3) Run below commands

```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

4) After this, Kubernetes is set up on the master node and you can verify your cluster using below command

```
kubectl get nodes
```

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/cluster-setup.png)
