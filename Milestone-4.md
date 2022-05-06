## Disclaimer
We were initially deploying custos on jetsreatm 2 but faced many issues. As mentioned by isuru, custos is having some known issues with js2 and hence we shifted to js1 for deployment. We were able to deploy keycloak on js2 after a lot of attempts but we scapped those instances when isuru suggested so and shifted to js1. On js1 also we had faced many issues and had to start from scratch multiple times but with the help of all other groups we were able to fix them.
Below are our detailed custos deployment steps.

We have deployed custos successfully at ```js-170-1.jetstream-cloud.org ```.

Please note we have done all the performance testing on custos development server as our deployment was not working at that point in time.

Here is the [Postman documentation](https://documenter.getpostman.com/view/18046937/UyrHeYXh#14f230fb-c1c5-4407-9dbd-ae14fbeaebbf) for all the endpoints that we tested.

## Deployment Steps

## Step 1: Installing Rancher
To complete step 1 please follow step's given by team terra: [Install Rancher](https://github.com/airavata-courses/terra/wiki/Installing-Rancher---Step--1).
Only information that is missing from their wiki is how to get the domain name of your server.
You can run below command to get domain name of your server.

```
nslookup <ip_of_server>
```

   If your server doesn't have any domain name associated with it you can add it using any free service provides like https://www.duckdns.org/ 


## Step 2: Setting-up-Kubernetes-cluster
Please refer our [Setting up Kubernetes on Master Node](https://github.com/airavata-courses/Zilean/wiki/Step-2:-Setting-up-Kubernetes-cluster) wiki for detailed description.




## Step 3: Deploy cert-manager

Before starting with this step please create the below directories on all the nodes (one master, 2 workers) and give chmod 777 permission to hashicorp folder

```
sudo mkdir /bitnami
sudo mkdir /bitnami/mysql
sudo mkdir /bitnami/postgresql
sudo mkdir /hashicorp
sudo mkdir /hashicorp/consul
sudo mkdir /hashicorp/consul/data

sudo chmod 777 -R /hashicorp
```
Now, create 4 namespaces required for next steps using below commands

```
kubectl create namespace cert-manager
kubectl create namespace keycloak
kubectl create namespace vault
kubectl create namespace custos 
```
Please refer our [Deploy-cert-manager](https://github.com/airavata-courses/Zilean/wiki/Step-3:-Deploy-cert-manager) wiki for detailed steps


## Step 4: Deploy keycloak

Please refer our [Deploy keycloak](https://github.com/airavata-courses/Zilean/wiki/Step-4:-Deploy-keycloak) wiki for detailed description.


## Step 5: Deploy Consul

Make sure you are in consul foder and reun below commands

```
helm repo add hashicorp https://helm.releases.hashicorp.com
kubectl apply -f pv.yaml,pv1.yaml
kubectl apply -f storage.yaml
helm install consul hashicorp/consul --version 0.31.1 -n vault --values config.yaml
```

## Step 6: Deploy Vault

Please refer our [Deploy valut](https://github.com/airavata-courses/Zilean/wiki/Step-6:-Deploy-Vault) wiki for detailed description.


## Step 7: Deploy MySQL

Make sure you are in mysql folder and run below command

```
kubectl apply -f pv.yaml
kubectl apply -f pv1.yaml
helm install mysql bitnami/mysql -f values.yaml -n custos --version 8.8.8
```

run below command and the output should be similar to this

```
kubectl get pv
```
![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/mysql-success.png)



## Step 8: Deploy Custos

This is the final step of the deployment and it took a significant amount of time. We tried this step 3-4 times. 2 times we had to start from creating cluster to fix some issues.

We referred both team [DSDummies](https://github.com/airavata-courses/DSDummies/wiki/Project-4) and team [CloudElves](https://github.com/airavata-courses/CloudElves/tree/custos-deployment) wiki for deploying this final step. Also, Gowtham helped a lot.
We have deployed custos successfully at ```js-170-1.jetstream-cloud.org ```.
PFB all custos pods running on master node.

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/custos/custos-success.png)



## Testing deployment

1) Create tenant

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/custos/request-tenant.png)

2) Activate tenant

![](https://github.com/airavata-courses/Zilean/blob/main/images/custos/custos/activate-tenant.png)



## Areas to improve

### 1. Pagination API

#### Current Scenario

Paginated API used in most of the services like tenant services etc use offset-based pagination.
Queries have offset and limit which take 0(N) to do the pagination
	

#### Solution Scenario

Use value-based or cursor-based pagination which takes O(logN)
https://api.slack.com/docs/pagination


### 2. Delete API

#### Current Scenario 
Hard deletes are used instead of soft deletes 




#### Solution Scenario
Database tables should have an isDeleted field which can be set as true if it should be deleted and later a CRON should be set which takes the job of hard deleting at a later point in time. 

### 3. Arrange Act Assert Pattern
	
#### Current Scenario 
Currently, all the tests are not written in a standard arranged act assert pattern. 
All assets must be at the last, arrange phase has all data collection, act phase is for storing expected values 


		

 

		
#### Solution Scenario
https://automationpanda.com/2020/07/07/arrange-act-assert-a-pattern-for-writing-good-tests/


### 4. Documentation

#### Current Scenario
Kafka topics and its event message samples are not provided hence it's difficult to know how the logic works.



#### Solution Scenario
Proper documentation for Kafka topics and their sample event messages should be provided.


### 5. Contract Driven Testing

#### Current Scenario:
I am not able to find any contract-driven tests that validate response attributes between two microservices

#### Solution Scenario
Enforcing contract-driven tests in microservices build pipelines will help developers to push changes that have dependencies with downstream or upstream microservices.
https://www.ibm.com/garage/method/practices/code/contract-driven-testing/

### 6. Performance Tests 
#### Current Scenario
By running the performance tests on Jmeter we found out that most of the APIs are taking a lot of time to process some of the requests.  
#### Solution
Optimize most of the API response time.


### 7. Distributed Tracing 
#### Current Scenario
No log tracing was found between microservices which can help to trace the request end to end.
#### Solution 
Distributed log tracing like Zipkin, jaeger 
