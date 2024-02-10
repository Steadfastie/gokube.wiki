The motivation behind this project was to get acquinted with Go development and gain experience with Kubernetes. The idea was to create a few service which would communicate in different manner and deploy them to local development environment. All that done with production grade approach in mind.

Two things influenced choice of the dependencies:
1. Things should be as simple as possible
2. They should be relatively quick to mount

Of course it is not the best of all approach, but as a .NET developer myself I was lenient to use things like 🔗[MediatR](https://github.com/mehdihadeli/Go-MediatR) which are not very popular in Golang. Yet the decision was made to avoid using common for another platform tools in order to better understand a world of Go

## Business idea
The gokube project turned out to be a really complicated counter. That's it. Users create a counter, can look it up by id and update it. As trick was to implement it in a very special manner, the business part of it all ought to stay simplistic

## Services
- [API](#api) would recieve requests from outside
- [Outbox](#outbox) would send messages via message broker such as Kafka
- [Consumer](#consumer) saves those messages a logs in a separate mongo collection

### API
 API project uses 🔗[Gin Web Framework](https://gin-gonic.com/) at its core. As a swagger package 🔗[swaggo/swag](https://github.com/swaggo/swag) was used for its simplicity. 
As such choices allowed for quick bootstrap and OAuth authenticatio, anote here should be made of limitations. First of all, gin by itself poorly supports api versioning. Path api versioning is described 🔗[here](https://github.com/swaggo/gin-swagger/tree/master/example/multiple). The better in my opinion headers approach is sampled [here](https://github.com/xfstart07/gin-api-example). However it solved only the code part and swaggo/swag still can't produce api client from swagger.doc. If that was the gole, a project like [go-swagger](https://github.com/go-swagger/go-swagger) would be the choice.

### Outbox
It's hard to find a place which explains the pattern better than 🔗[here](https://microservices.io/patterns/data/transactional-outbox.html). The inticacy is that there are actaully 2 designs by which such a pattern could be implememnted.
1. Run outbox worker side by side with API
2. Run outbox worker separately

It makes not difference for a few containers deployed via docker-compose, for example. It's hard to illustrate on a counter, but a load for a typical API most probably will differ with outbox process as not all the calls usually end up creating events. So the choice was made for the second approach to have an ability to scale such things separately. The thing that was tried to approach is better seen in kubernetes manifests. API job has 3 replicas for availability but outbox does not matter that much so it has only 1
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gokube-api
spec:
  replicas: 3
```
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gokube-outbox
spec:
  replicas: 1
```

### Consumer
It is truely a regrettful thing that 🔗[Confluent Inc.](https://github.com/confluentinc) still does not have an official package for Kafka Streams for Golang. .NET has like 4 repos with all needed when golang has 58 without even a usable client. Shame. Anyway, gokube did not need Streams per se, rather a simple working client. segmentio/kafka-go is the best of them all, believe me, I've tried. 

## Deployment
docker-compose is commonly used and frankly the best tring for local development. However the commitment was made to run everything locally in Kubernetes. The cconsequences of that are:
1. project should be maintanable on all operation systems
2. project should have relatively low system requerements

KinD was chosen in light of the first, and the second influences such choises as pucking [MongoDB Community Kubernetes Operator](https://github.com/mongodb/mongodb-kubernetes-operator) over [MongoDB Enterprise Kubernetes Operator](https://github.com/mongodb/mongodb-enterprise-kubernetes), ephemeral storage in Kafka cluster and hard resouces limits for gokube containers

### CI
KinD can actually work with [private registries](https://kind.sigs.k8s.io/docs/user/private-registries/), but in order to facilitate the initial bootstrap and make use of github actions a release strategy was developed. When a new `release.X.X.X` branch is created, release action publishes a release with a mentioned tag. Then version is picked up by another action which published versioned and latest images for each service in corresponding container repositories on Docker Hub. Those images are used in Kubernetes manifests

### Infrastructure
KinD is also great as it allows for multi-node setups unlike minikube. It allowed for node selection to actually make sence
```
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
          - key: tier
            operator: In
            values:
            - application
```