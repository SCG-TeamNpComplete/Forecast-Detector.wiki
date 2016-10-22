
#Storm Detector Milestone 2

**Storm Detector URL:** http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:9999/SG_MICROSERVICE_STORMDETECTOR/gateway/StormDetection/get

Upon hitting the Storm Detector's end point, XML message will displayed as output. Storm Detector invokes the Storm Cluster.(https://github.com/SCG-TeamNpComplete/Storm-Clustering)

##Docker

**Storm Detector Dockerhub Link:** https://hub.docker.com/r/kedargn/stormdetector/

For milestone 2, Storm Detector is running inside Docker container. 
* Dockerfile contains the instructions for docker image.
* Travis CI build the docker image according the Dockerfile and pushes it to Dockerhub.
* Travis CI invokes Amazon Code Deploy. Amazon Code Deploy in turn invokes scripts/install.sh & scripts/before_install.sh script. 
* scripts/before_install.sh kills the removes Storm Detector's docker image and container, if it exists.
* scripts/install.sh script pulls the docker image from Dockerhub and runs it inside docker container in Amazon EC2 instance.


