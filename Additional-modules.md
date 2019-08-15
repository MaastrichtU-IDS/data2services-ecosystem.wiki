# Additional modules

That are not directly used by data2services, but still can be interesting.

## [node-solid-server](https://github.com/solid/node-solid-server)

[Solid](https://solid.mit.edu/) server on top of the file-system in [NodeJS](https://nodejs.org/).

```shell
docker-compose up node-solid-server
docker build -t node-solid-server ./submodules/node-solid-server
docker run -p 8443:8443 --name solid node-solid-server
```

* Access on [http://localhost:8443](http://localhost:8443)
* Edit config: `docker cp solid:/usr/src/app/config.json .`

---

## [Apache Fuseki TDB](https://github.com/stain/jena-docker/tree/master/jena-fuseki)

Persistent [Fuseki](https://jena.apache.org/documentation/fuseki2/) SPARQL server for [Apache Jena](https://jena.apache.org/).

```shell
docker-compose up  jena-fuseki
docker pull stain/jena-fuseki
docker run -p 3030:3030 \
	-e ADMIN_PASSWORD=password \
	-e JVM_ARGS=-Xmx2g \
	stain/jena-fuseki
```

* Access on [http://localhost:3030/](http://localhost:3030/) using login `admin`

---

## [LODEstar](https://github.com/EBISPOT/lodestar)

[SPARQL](https://www.w3.org/TR/sparql11-query/) query and URI resolution. Directly from the official GitHub repository (not DockerHub as in the README). 

```shell
docker build -t lodestar ./submodules/lodestar
docker run -d --rm --name lodestar -p 8080:8080 lodestar
```

* Change SPARQL endpoint before *docker build* in `config-docker/lode.properties`
* Access at [http://localhost:8080/lodestar](http://localhost:8080/lodestar)
* See [README](https://github.com/MaastrichtU-IDS/data2services-ecosystem#lodestar) to run using [DockerHub](https://hub.docker.com/r/netresearch/lodestar)

---

## [GraphDB](http://graphdb.ontotext.com/)

Run Ontotext GraphDB using official [DockerHub image](https://hub.docker.com/r/ontotext/graphdb/) (require Standard or Enterprise edition license).

```shell
docker run -p 7200:7200 --name graphdb-ontotext -t ontotext/graphdb:8.11.0-se -Dorg.xml.sax.driver=com.sun.org.apache.xerces.internal.parsers.SAXParser -Djdk.xml.entityExpansionLimit=1000000
```

* See [README](https://github.com/MaastrichtU-IDS/data2services-ecosystem#graphdb) to build GraphDB Free edition.