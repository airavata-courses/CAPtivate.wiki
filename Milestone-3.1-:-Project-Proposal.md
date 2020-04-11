## Problem Statement

The following issues are some of the known issues of our current Project:

1. **Deployment**: In our current deployment process it is impossible to upgrade the version of any micro-service with zero downtime. In addition to that, Upgrading of a service doesn't take into account of the requests that are currently being handled by it. This leads to problems of having some requests in incomplete state forever.

2. **Latency and errors**: The message broker (Kafka) in our application might sometimes take more time to initialize and by the time everything is up and running we might lose the request. These types of issues are difficult to debug since this might also happen due to an invalid query.

## Proposed Solutions

- We plan to solve the deployment issues using different deployment strategies like blue-green deployment, canary deployment using Istio a service mesh platform. Additionally we also plan to explore and implement strategies similar to locks to do safe upgrade of a service.

- To solve the latency issues we have to monitor the performance of the code, analyze errors, and trace each service request in our application. Service mesh frameworks such as Istio provide built-in distributed tracing features and eliminate the need to change our code.

## Implementation plan

For the initial phase, we plan to deploy proxies (Sidecar-Envoy implementation) with our application and test the communication between the services.

We then plan to extend this proxy implementation and implement blue-green deployment and canary deployment using Istio.

Finally, we plan to test the implementations by creating user traffic to our application.


## Communication links

[Discussion link](https://airavata.slack.com/archives/G011J4WRPFU)