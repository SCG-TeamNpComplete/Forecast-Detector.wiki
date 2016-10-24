
#Forecast Detector Milestone 2

Forecast Detector based on the KML received as input decides whether the forecast needs to run. If Forecast Detector detects need to run forecast, then it invokes the Forecast Microservice's API(https://github.com/SCG-TeamNpComplete/Forecast) else forecast will not be run.

**Forecast Detector API:** 

Production Server URL : http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:65000/forecast_decision/json

Test Server URL : http://ec2-35-160-137-157.us-west-2.compute.amazonaws.com:65000/forecast_decision/json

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

# Multilevel Testing
## Unit Test
All the microservices include unit tests and is deployed in the test instance of EC2. The code can be found under branch milestone-2-test for each service. 

## Capacity Test Result
We used Apache JMeter to run the capacity Tests. We tried to overwhelm the system by running multiple threads in burst mode. We tweaked the test environment and added delay/computation as the number of instructions was low in our microservice code. The test results with thread count, error percentage and throughput can be found under Github Issue section- Milestone2: Capacity Testing Results. 


