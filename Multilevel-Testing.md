## Unit Test
All the microservices include unit tests and is deployed in the test instance of EC2. The code can be found under branch milestone-2-test for each service. 

## Capacity Test Result
We used Apache JMeter to run the capacity Tests. We tried to overwhelm the system by running multiple threads in burst mode. We tweaked the test environment and added delay/computation as the number of instructions was low in our microservice code. The test results with thread count, error percentage and throughput can be found under Github Issue section- Milestone2: Capacity Testing Results. 



