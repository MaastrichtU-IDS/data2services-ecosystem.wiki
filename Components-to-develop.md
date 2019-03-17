
# Data processing components

### Argo

Kubernetes containers workflows orchestrator

https://github.com/argoproj/argo/

* Install Kubernetes: https://kubernetes.io/docs/tasks/tools/install-kubectl/

* Setup local Kubernetes
  * https://kubernetes.io/docs/tasks/tools/install-minikube/
  * https://kubernetes.io/docs/setup/minikube/

---

# Services components

## Triplestores

### Halyard

Distributed triplestore.

https://github.com/Merck/Halyard

---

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