Zilean WeatherApp is hosted at http://149.165.153.6:30000/

## Deliverables

- [x] Incorporate plotting the MERRA-2 dataset
- [x] Build CI-CD Pipelines for all the microservices.
- [x] Incorporate message queue based communication between the services
- [x] Solving Thundering herd problem

## Updated Architecture

![Architecture for Merra Data](https://github.com/airavata-courses/Zilean/blob/main/images/architecture/MerraArchitechture.jpeg)


New endpoints for plotting MERRA data can be found here [here](https://github.com/airavata-courses/Zilean/wiki/API-References-for-Merra-Data)



## Jetstream Deployment

We have configured one jetstream instance as a Master node for deploying our Kubernetes cluster. 

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/node.png)

After creating a master, we followed the below steps to deploy our Kubernetes cluster

1. Install Kubernetes on the machine - We followed [this](https://docs.jetstream-cloud.org/general/k8scluster/) article to install Kubernetes on the machine. 

2. Get our YAML file onto the machine

```
git clone https://github.com/airavata-courses/Zilean.git
```
3. Deploy cluster

```
cd Zilean && kubectl apply -f dp
```

After these steps, our Kubernetes cluster was deployed successfully. PFB screenshots for reference.

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/services.png)

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/pods.png)

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/deployments.png)



