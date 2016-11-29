#Forecast Detector Milestone 3

Forecast Detector based on the KML received as input decides whether the forecast needs to run. If Forecast Detector detects need to run forecast, then it invokes the Forecast Microservice's API(https://github.com/SCG-TeamNpComplete/Forecast) else forecast will not be run.

**Forecast Detector API:** 

Production Server URL : http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:11000/SG_MICROSERVICE_SERVICEGATEWAY/gateway/servicegateway/forecastdetector
**HTTP Method:** POST

**Request Parameters**

*userId: ID of the user logged in*

*reqID: request ID*

*text: KML content. Based on the KML content, Forecast Detector decides whether to invoke Forecast service*


**Example Request Body**
````
    {
       "userId":"tajjjjnmay",
       "reqId":200,
       "text":"<?xml version="1.0" encoding="UTF-8"?>",
    }
````

**Response**
1. If Forecast Detector decides to run to Forecast and Forecast microservice returns success message.
````
{
  "result": "forecast_ran"
}
````
2. If Forecast Detector decides not to run forecast.
````
{
  "result": "no"
}
````

##Docker

**Forecast Detector Dockerhub Link:** https://hub.docker.com/r/kedargn/forecastdetector/

For milestone 2, Forecast Detector is running inside Docker container. 
* Dockerfile contains the instructions for docker image.
* Travis CI build the docker image according the Dockerfile and pushes it to Dockerhub.
* Travis CI invokes Amazon Code Deploy. Amazon Code Deploy in turn invokes scripts/install.sh & scripts/before_install.sh script. 
* scripts/before_install.sh kills the removes Forecast Detector's docker image and container, if it exists.
* scripts/install.sh script pulls the docker image from Dockerhub and runs it inside docker container in Amazon EC2 instance.

##Load Balancing
* The distributed zookeeper application helps load balance the microservices. The microservices registers themselves to the Zookeeper Server during startup. For every request to microservices, the Service Gateway then contacts the zookeeper server and fetches all registered instances of the requested microservice. It then picks an available instance in a round robin fashion.

##Fault Tolerance
* Zookeeper facilitates fault tolerance. We have deploy ZooKeeper in a cluster/ensemble of two ec2 instances. So even if one ec2 instance crash, the other will take care of the incoming requests. 

##Capacity Test
* We used Apache JMeter to run the capacity Tests. We tried to overwhelm the system by running multiple threads in burst mode. The test results with thread count, error percentage and throughput can be found below:

![TestResult](https://github.com/SoumyaAchar/Integration/blob/master/SD.png?raw=true)