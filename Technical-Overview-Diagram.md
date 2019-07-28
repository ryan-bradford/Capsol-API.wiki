![Diagram](https://www.lucidchart.com/publicSegments/view/7218886f-e1d7-4e49-a1df-60af1072ac84/image.png)


Our architecture is relatively simple.

We have our frontend as a simple react frontend that's hosted on S3. The frontend communicates to our backend via an application load balancer for each of our services. Each of our services exist within a Kubernetes (K8S) cluster that handles communication between services using Envoy. 

For long term jobs, services in the K8S cluster send messages to lambda functions via SQS. These lambda jobs write their results to a NoSQL dynamoDB, that the K8S cluster can then read from. This allows us to schedule jobs easily that scales with our size. 