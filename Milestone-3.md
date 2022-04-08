## Deliverables

1. Incorporate plotting the MERRA-2 dataset
2. Build CI-CD Pipelines for all the microservices.
3. Incorporate message queue based communication between the services

## Updated Architecture

![Architecture for Merra Data](https://github.com/airavata-courses/Zilean/blob/main/images/architecture/MerraArchitechture.jpeg)

1. [Readme](https://github.com/airavata-courses/Zilean/blob/main/README.md): In this milestone we have added plotting of merra data. 
2. [Architecture for Merra Data](https://github.com/airavata-courses/Zilean/blob/main/images/architecture/MerraArchitechture.jpeg): This is updated architecture that includes merra data plotting. 
3. [API Reference for Merra Data](https://github.com/airavata-courses/Zilean/wiki/API-References-for-Merra-Data): This page will details on the requests made for plotting merra data through direct API call and Gateway.

We have used existing data-retrieval and plotting services for plotting merra data. 

* Results of the plot are given for below request

{
   "user_id":"fb01bd6e-634a-4fec-975e-14e9a9472732",
   "request_id":"gahsj",
   "url":"https://goldsmr4.gesdisc.eosdis.nasa.gov/data/MERRA2/M2I1NXLFO.5.12.4/2022/01/MERRA2_400.inst1_2d_lfo_Nx.20220123.nc4",
   "type":"merra",
   "original_request":{"date":"2022-01-23","hour":"10","type":"merra"}
}

![Plot](https://github.com/airavata-courses/Zilean/blob/main/images/results.png)

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/node.png)

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/services.png)

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/pods.png)

![jetstream](https://github.com/airavata-courses/Zilean/blob/main/images/deployments.png)


4. API Rate limiting for avoiding cascading failures. 
