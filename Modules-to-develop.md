
# Data processing modules

### Argo

Kubernetes containers workflows orchestrator

https://github.com/argoproj/argo/

* Install Kubernetes: https://kubernetes.io/docs/tasks/tools/install-kubectl/

* Setup local Kubernetes
  * https://kubernetes.io/docs/tasks/tools/install-minikube/
  * https://kubernetes.io/docs/setup/minikube/

---

# Services modules

## Triplestores

### Halyard

Distributed triplestore.

https://github.com/Merck/Halyard

---

### eBay Beam

Distributed triplestore.

https://github.com/eBay/beam 

### SANSA-Stack

http://sansa-stack.net/

https://github.com/SANSA-Stack/SANSA-DataLake


---

### Ostrich

Temporal querying, using HDT and supporting SPARQL.

https://github.com/rdfostrich/ostrich/

---

### Trifid

```shell
docker pull zazuko/trifid
docker run -ti -p 8080:8080 zazuko/trifid --sparql-endpoint-url http://dbpedia.org/sparql
```

---

## [Whyis](https://github.com/tetherless-world/whyis)

[Whyis](http://tetherless-world.github.io/whyis/) is a knowledge graph for [nanopublications](http://nanopub.org/guidelines/working_draft/) publishing, management, and analysis framework.

```shell
docker pull tetherlessworld/whyis:release
docker run --publish 5000:5000 -it tetherlessworld/whyis:release
```

---

## Property graphs

### rdf2neo

Tools to convert/load RDF into Neo4j.

https://github.com/Rothamsted/rdf2neo

```shell
rdf2neo
```

---

### GraphQL

Numerous implementations mentioned at W3C Graph Workshop