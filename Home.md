The main objective of this project was to become acquainted with Go development and Kubernetes. The idea was to build several services that communicate asynchronously and deploy them to a local development environment. Throughout the project, the emphasis was on following best practices for production-grade applications

The choice of dependencies was influenced by two factors:
1. It was preferred that things be as straightforward as possible
2. Dependencies should be relatively quick to set up

Despite being a .NET developer, I opted to avoid using tools common to another platform, such as 🔗[MediatR](https://github.com/mehdihadeli/Go-MediatR), in order to gain a deeper understanding of the Go ecosystem

## Business idea
The gokube project ended up being a rather intricate counter application. Essentially, users are able to create a counter, retrieve it by its ID, and update it. The challenge lay in implementing it in a unique manner, while keeping the business logic straightforward and simplistic

## Services

:anchor: [API](#api) would recieve requests from outside

:anchor: [Outbox](#outbox) would send messages via message broker such as Kafka

:anchor: [Consumer](#consumer) saves those messages as logs in a separate mongo collection

### API
The API project relies on the 🔗[Gin Web Framework](https://gin-gonic.com/), coupled with the 🔗[swaggo/swag](https://github.com/swaggo/swag) package for its simplicity, enabling swift bootstrap and OAuth authentication. However, it's important to acknowledge their limitations.

Gin has limited support for API versioning. While path-based API versioning is detailed 🔗[here](https://github.com/swaggo/gin-swagger/tree/master/example/multiple), a header-based approach, typically preferred, is better demonstrated 🔗[here](https://github.com/xfstart07/gin-api-example). Regretfully the latter solution focuses solely on code. For generating an API client from swagger.doc, a tool like 🔗[go-swagger](https://github.com/go-swagger/go-swagger) would be the more suitable option

### Outbox
One of the best resources for understanding the pattern is available 🔗[here](https://microservices.io/patterns/data/transactional-outbox.html). The intricacy lies in the fact that there are two possible designs for implementing such a pattern:
1. Running the outbox worker alongside the API
2. Running the outbox worker separately

For a small setup like a few containers deployed via docker-compose, the choice between these two designs may not make much of a difference. Considering the load on a typical API, where not every call results in creating events, the decision was made to adopt the second approach. This allows to scale the processes separately. It is also why the API job is configured with three replicas for availability, while the outbox, considered less critical, is set with only one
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
It's truly regrettable that 🔗[Confluent Inc.](https://github.com/confluentinc) still lacks an official package for Kafka Streams in Golang. While 4 repositories are offered for .NET providing all the necessary tools, Golang has 58, yet lacks even a usable client. Nonetheless, gokube didn't necessarily require Kafka Streams, rather, it needed a simple, functional client. Among the options available, 🔗[segmentio/kafka-go](https://github.com/segmentio/kafka-go) stood out as the best choice to make

## Deployment
`docker-compose` is commonly used for local development. As the decision was made to run everything locally in Kubernetes, project needed to be:
1. Maintainable on all operating systems
2. Demanding on system requirements

KinD was chosen in light of the first, and the second influences such choices as selecting the 🔗[MongoDB Community Kubernetes Operator](https://github.com/mongodb/mongodb-kubernetes-operator) over 🔗[MongoDB Enterprise Kubernetes Operator](https://github.com/mongodb/mongodb-enterprise-kubernetes), ephemeral storage in Kafka cluster and setting hard resource limits for gokube containers

### CI
While KinD supports 🔗[private registries](https://kind.sigs.k8s.io/docs/user/private-registries/), a release strategy was developed using GitHub Actions.  When a new `release.X.Y.Z` branch is created, it triggers a release pipeline that ends up publishing versioned images for each service on Docker Hub. These images are then used in Kubernetes manifests

### Infrastructure
KinD stands out for its support of multi-node setups, a feature absent in minikube. This capability allows for experimentation with node selection in the local environment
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