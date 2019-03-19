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

