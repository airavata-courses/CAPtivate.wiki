#### Milestone 2 - Project Setup Instructions

  Download or pull the repository in to your local machine. 

  ```sh
 git clone https://github.com/airavata-courses/CAPtivate.git
 ```

  ### Run the application with Docker locally

  #### Software Requirements

  - [Docker/Docker Desktop](https://docs.docker.com/docker-for-windows/install/)

  #### Steps
 1. Go to the folder containing the code in the command prompt.
 2. Run the application using the following command.
   ```sh
   docker-compose up
   ```

  To check if images are built in your local machine in Docker using the following command.
   ```
   docker image ls
   ```

  You can check the service running at using browser of your choice
  ```
  http://localhost:3000
  ```

  ### Run the application with Docker + Kubernetes on local machine

  #### Software Requirements

  - Docker/Docker Desktop(https://docs.docker.com/docker-for-windows/install/)
 - [Kubernetes](https://kubernetes.io/docs/tasks/tools/install-kubectl/)

  #### Steps
 1. Go to the ```deployments``` folder in your directory containing the code.
 2. Run the following commands in a command prompt.
   ```sh
   kubectl apply -f zookeeper.yaml
   kubectl apply -f kafka.yaml
   kubectl apply -f db.yaml
   kubectl apply -f services.yaml
   kubectl apply -f api-gateway.yaml
   kubectl apply -f user-management.yaml
   kubectl apply -f session-management.yaml
   kubectl apply -f data-retrieval.yaml
   kubectl apply -f model-execution.yaml
   kubectl apply -f post-process.yaml
   kubectl apply -f ui.yaml
   ```
   You will be able to check the deployed application by using the url from ui deployment of
   `kubectl get services`


  ### Run the application on VM Kubernetes cluster

  #### Requirements

  - Kubernetes cluster set up on the VMs in jetstream

 
  #### Steps to set up VM Cluster
  
  We have setup one master node and 2 worker nodes of kubernetes in three VMs . We followed this 
  [https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-18-04) guide to setup the cluster and the files related to the setup using ansible can be found [here](https://github.com/airavata-courses/CAPtivate/tree/master/docs/kube-cluster)

  #### Steps to run the application
 1. Run the following commands in the kubectl prompt, in the given order.

```sh

   kubectl apply -f zookeeper.yaml
   kubectl apply -f kafka.yaml
   kubectl apply -f db.yaml
   kubectl apply -f services.yaml
   kubectl apply -f api-gateway.yaml
   kubectl apply -f user-management.yaml
   kubectl apply -f session-management.yaml
   kubectl apply -f data-retrieval.yaml
   kubectl apply -f model-execution.yaml
   kubectl apply -f post-process.yaml
   kubectl apply -f ui.yaml

```

### Current Deployed application 

You can find the current deployment here  - [http://149.165.168.90:31703](http://149.165.168.90:31703)

### Continuous Integration and Continuous deployment

CI/CD is implemented through travis and a remote jenkins server. Each service have their own deployment branch as follows and the respective travis scripts can be found in `.travis.yml` in root of respective branches.

##### Deployment branches
 - `deploy/api-gateway`
 - `deploy/user-management`
 - `deploy/session-management`
 - `deploy/post-process`
 - `deploy/user-interface`
 - `deploy/model-execution`
 - `deploy/data-retrieval`

