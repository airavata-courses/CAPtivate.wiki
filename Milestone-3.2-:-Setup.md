### Project Setup

It is assumed that the project is setup in a remote cloud like jet stream as mentioned in milestone 2.

If not please follow the information mentioned [here](https://github.com/airavata-courses/CAPtivate/wiki/Milestone-2--:-Project-Setup-Instructions)

* ssh into your master vm containing kubernetes installed and project deployed

```sh
git clone https://github.com/airavata-courses/CAPtivate.git

git checkout release/project-3.2
``` 

#### Setup Istio

Istio can be installed by doing the following steps as mentioned in this [tutorial](https://istio.io/docs/setup/getting-started/) :

```sh
 curl -L https://istio.io/downloadIstio | sh -
 cd istio-1.5.2
 export PATH=$PWD/bin:$PATH
 istioctl manifest apply --set profile=demo
```

#### Inject side car

We can inject side cars either manually or automatically. For simplicity we shall enable automatic sidecar injection using the command

```sh
kubectl label namespace default istio-injection=enabled
```

Once this is done, assuming that the microservices are up and running, we can inject sidecar proxy by just deleting all the pods 

```sh
kubectl delete pods --all
```

#### Canary deployment

#### Custom Content Delivery

#### Blue Green Deployment

#### Circuit Breaking