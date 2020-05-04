## Final Problem Statement

The following issues are some of the known issues of our Project from Milestone 2 :

1. **Deployment**: In our deployment process it is impossible to upgrade the version of any micro-service with zero downtime. In addition to that, Upgrading of a service doesn't take into account of the requests that are currently being handled by it. This leads to problems of having some requests in incomplete state forever.

2. **Overloading of servers** : There is a limitation in number of requests that our microservices can handle (introduced manually to mimic real systems) and since these systems can't infinitely scale horizontally , there is a issue of overloading of CPU leading to complete failure of the system leading to loss of data.

3. **Customised content delivery** : The content that is delivered through the service is same for all the users and it is inconvenient to give different urls for different target users to deliver different content. We wanted to show some specific screens only for specific kind of users.

4. **Latency and errors**: The message broker (Kafka) in our application might sometimes take more time to initialize and by the time everything is up and running we might lose the request. These types of issues are difficult to debug since this might also happen due to an invalid query.

### Differences from Initial Problem Statement: 

Initially we had goals to tackle only the problems related to Deployment and errors. Since we had additional time to contribute, we have additionally tried to solve some problems related to overloading of servers and also delivering custom content to users.

### Problem Statement Development: 

[Discussion link](https://airavata.slack.com/archives/G011J4WRPFU)

Doubts related to problems that we tried to solve was discussed during the class hours and Professors helped us to get a deeper insight about the problems that we tried to tackle and pointed us to right technologies to explore in order to come up with solutions.

### Methodology:

* We came to understand that many of the problems that we were facing could be solved by using the idea of service meshes from the class lecture - [https://courses.airavata.org/slides/Spring2020-CS649-ServiceMesh.pdf](https://courses.airavata.org/slides/Spring2020-CS649-ServiceMesh.pdf). 
* Since our application has already cloud native, we figured out that many issues can just be solved by using intelligent routing strategies and rollouts.
* So we tried exploring different tools like Istio and LinkerD which can used to create service mesh through sidecar injection. 

### Implementation: 

* Setup Istio and inject sidecar proxies

  *Initial Setup*

     1. Install Istio. Intitially we installed istio using helm but we faced issues in sidecar injection and accessing kiali dashboard. Hence, we uninstalled and used istioctl to install.

  *Service Mesh Integration*

     1. Enable Sidecar injection into our system and inject a sidecar (envoy proxy) into every microservice pod.
Initially we manually injected sidecar to the services and tested it on the VM. Once we ensured that everything is working we enabled automatic injection.

We had issues with automatic sidecar injection due to the problems in istio installation.


Kiali graph visualisation

![kiali-graph](https://github.com/airavata-courses/CAPtivate/blob/release/project-3.2/docs/Istio-Images/kiali_overall.PNG)


  *Canary Deployment*

    1. Create a Gateway for the system using the mesh-gateway.yaml file. We open up the gateway to all hosts. This gateway creates the istio-ingress gateway of our system.  

    2. Create virtual services for microservices and connect virtual services to the gateway.  

    3. Create different version of the service and upload it to the docker hub. We changed the UI service home page welcome message to identify the difference between both the versions.  

    4. Add one more deployment with the new version of ui in the ui.yaml file and attached it to the same UI service.  

    5. Now add the destination rules file (ui-destination-rules.yaml) to route the traffic to different versions of the service.  

    6. Test the new version by passing less traffic and ensure that the new version does not break and gradually increase the traffic. This can be configured in the ui-vs-traffic.yaml  

* **Custom routing based on header information** 

Result from chrome
![chrome](https://user-images.githubusercontent.com/1871941/80937091-af636800-8da1-11ea-82c7-af68d32f85e7.png)

Result from safari
![Safari](https://user-images.githubusercontent.com/1871941/80937104-c30ece80-8da1-11ea-97c8-d28aa2e3e8bb.png)

* **Handling Server Overloads**

Circuit breaker visualisation in kiali

![Circuit-breaking-kiali](https://github.com/airavata-courses/CAPtivate/blob/deploy/user-interface/docs/Istio-Images/circuit-breaking.png)

Results for circuit breaker with Jmeter test for 1000 users per second

![circuit-break-grafana](https://github.com/airavata-courses/CAPtivate/blob/deploy/user-interface/docs/Istio-Images/circuit-breaking-2.png)

Jmeter result

![jmeter](https://github.com/airavata-courses/CAPtivate/blob/deploy/user-interface/docs/Istio-Images/jmeter_table_circuitbr.PNG)

Circuit breaking with 503 response

![503-jmeter](https://github.com/airavata-courses/CAPtivate/blob/deploy/user-interface/docs/Istio-Images/jmeter_circuit_breaking.PNG)

![traces](https://github.com/airavata-courses/CAPtivate/blob/deploy/user-interface/docs/Istio-Images/jaeger_request_tracing.PNG)

### Evaluation:

Steps to reproduce our experiments can be found in [here](https://github.com/airavata-courses/CAPtivate/wiki/Milestone-3.2-:-Setup) 

### Team Member Contributions: 

* **Adithya Selvaprithiviraj**

  * [https://github.com/airavata-courses/CAPtivate/issues/119](https://github.com/airavata-courses/CAPtivate/issues/119)

  * [https://github.com/airavata-courses/CAPtivate/issues/122](https://github.com/airavata-courses/CAPtivate/issues/122)

  * [https://github.com/airavata-courses/CAPtivate/issues/113](https://github.com/airavata-courses/CAPtivate/issues/113)

  * [https://github.com/airavata-courses/CAPtivate/pull/123](https://github.com/airavata-courses/CAPtivate/pull/123)

  * [https://github.com/airavata-courses/CAPtivate/pull/124](https://github.com/airavata-courses/CAPtivate/pull/124)

  * [https://github.com/airavata-courses/CAPtivate/pull/128](https://github.com/airavata-courses/CAPtivate/pull/128)

  * [https://github.com/airavata-courses/CAPtivate/pull/118](https://github.com/airavata-courses/CAPtivate/pull/118)
  
* **Rasmitha Koduru**

  * [https://github.com/airavata-courses/CAPtivate/issues/111](https://github.com/airavata-courses/CAPtivate/issues/111)

  * [https://github.com/airavata-courses/CAPtivate/issues/112](https://github.com/airavata-courses/CAPtivate/issues/112)

  * [https://github.com/airavata-courses/CAPtivate/issues/120](https://github.com/airavata-courses/CAPtivate/issues/120)

  * [https://github.com/airavata-courses/CAPtivate/pull/125](https://github.com/airavata-courses/CAPtivate/pull/125)

  * [https://github.com/airavata-courses/CAPtivate/pull/118](https://github.com/airavata-courses/CAPtivate/pull/118)

* **Shubhangi Shrivastava**  

  * [https://github.com/airavata-courses/CAPtivate/pull/126](https://github.com/airavata-courses/CAPtivate/pull/126)  

  * [https://github.com/airavata-courses/CAPtivate/issues/116](https://github.com/airavata-courses/CAPtivate/issues/116)