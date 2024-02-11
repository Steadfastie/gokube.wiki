The main objective of this project was to become acquainted with Go development and Kubernetes. The idea was to build several services that communicate asynchronously and deploy them to a local development environment. Throughout the project, the emphasis was on following best practices for production-grade applications

The choice of dependencies was influenced by two factors:
1. It was preferred that things be as straightforward as possible
2. Dependencies should be relatively quick to set up

Despite being a .NET developer, I opted to avoid using tools common to another platform, such as 🔗[MediatR](https://github.com/mehdihadeli/Go-MediatR), in order to gain a deeper understanding of the Go ecosystem

## Business idea
The gokube project ended up being a rather intricate counter application. Essentially, users are able to create a counter, retrieve it by its ID, and update it. The challenge lay in implementing it in a unique manner, while keeping the business logic straightforward and simplistic

## Services
- [API](#api) would recieve requests from outside
- [Outbox](#outbox) would send messages via message broker such as Kafka
- [Consumer](#consumer) saves those messages a logs in a separate mongo collection

### API
The API project relies on the 🔗[Gin Web Framework](https://gin-gonic.com/), coupled with the 🔗[swaggo/swag](https://github.com/swaggo/swag) package for its simplicity, enabling swift bootstrap and OAuth authentication. However, it's important to acknowledge their limitations.

Gin has limited support for API versioning. While path-based API versioning is detailed 🔗[here](https://github.com/swaggo/gin-swagger/tree/master/example/multiple), a header-based approach, typically preferred, is better demonstrated 🔗[here](https://github.com/xfstart07/gin-api-example). Regretfully the latter solution focuses solely on code. For generating an API client from swagger.doc, a tool like 🔗[go-swagger](https://github.com/go-swagger/go-swagger) would be the more suitable option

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