
# Data processing modules

### [Argo](https://github.com/argoproj/argo/)

Kubernetes containers workflows orchestrator.

See [data2services-transform-biolink](https://github.com/MaastrichtU-IDS/data2services-transform-biolink/tree/master/support/argo) for Argo workflow examples to transform structured data to the BioLink RDF model.

* Install Kubernetes: https://kubernetes.io/docs/tasks/tools/install-kubectl/

* Setup local Kubernetes
  * https://kubernetes.io/docs/tasks/tools/install-minikube/
  * https://kubernetes.io/docs/setup/minikube/

---

# Services modules

## Triplestores

### [Halyard](https://github.com/Merck/Halyard)

Distributed triplestore from Merck.

---

### [SANSA-Stack](https://github.com/SANSA-Stack/SANSA-DataLake)

A semantic Data Lake. http://sansa-stack.net/

---

### [Ostrich](https://github.com/rdfostrich/ostrich/)

Temporal querying, using HDT and supporting SPARQL from Ghent University.

---

### [eBay Beam](https://github.com/eBay/beam)

Distributed triplestore from eBay.

---

### [Trifid](https://github.com/zazuko/trifid)

Linked Data Server: YASGUI editor, URI dereferencing, custom HTML render. Available on [DockerHub](https://hub.docker.com/r/zazuko/trifid/)

```shell
docker pull zazuko/trifid
docker run -ti -p 8080:8080 zazuko/trifid --sparql-endpoint-url http://dbpedia.org/sparql
```

---

### [Whyis](https://github.com/tetherless-world/whyis)

[Whyis](http://tetherless-world.github.io/whyis/) is a knowledge graph for [nanopublications](http://nanopub.org/guidelines/working_draft/) publishing, management, and analysis framework.

```shell
docker pull tetherlessworld/whyis:release
docker run --publish 5000:5000 -it tetherlessworld/whyis:release
```

---

## Property graphs

### [rdf2neo](https://github.com/Rothamsted/rdf2neo)

Tools to convert/load RDF into Neo4j.

```shell
rdf2neo
```

---

### [GraphQL](https://graphql.org/)

Numerous implementations in development.
* [GraphQL-LD](https://gist.github.com/rubensworks/9d6eccce996317677d71944ed1087ea6) by Ghent University
* [Querying RDF Graphs with GraphQL](https://www.topquadrant.com/graphql/graphql-queries.html) by TopQuadrant