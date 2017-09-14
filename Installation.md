## Initial Software Requirements
1. Ensure Docker is installed on the computer that will run the server. Get Docker [here](https://docs.docker.com/engine/installation/).
1. Note the IP address of this computer on the network so that Platypus-Mobile can be set to connect to it.
1. Follow the instructions for [Platypus-OCR](https://github.com/COS301-brute-force/Platypus-OCR/wiki/Installation-Details) to set up the OCR component for this API to connect to.

## Docker
The following commands must be run in order to get the API up and running on the server. Due to the nature of Docker, it will download all dependencies and run them. Please be patient.

**Environment: `source/default`**

Build Docker

```shell
docker build -t cos301-brute-force/platypus-api:source-latest .
```

Run database

```shell
docker run \
  -itd \
  --rm \
  --name platypus-db-source \
  -p 27017 \
  library/mongo:3.0.14
```

Run API

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=source" \
  -e "DEBUG=platypus-api*" \
  --name platypus-api-source \
  --link platypus-db-source \
  -v /home/node/platypus-api/node_modules \
  -v $(pwd):/home/node/platypus-api \
  -p 3000:3000 \
  cos301-brute-force/platypus-api:source-latest
```

Run tests
```shell
docker run \
  -itd \
  --rm \
  -e "NODE_ENV=source" \
  -e "DEBUG=platypus-api*" \
  --name platypus-api-source \
  --link platypus-db-source \
  -v /home/node/platypus-api/node_modules \
  -v $(pwd):/home/node/platypus-api \
  -p 3000:3000 \
  cos301-brute-force/platypus-api:source-latest
```

```shell
docker exec -it platypus-api-source /bin/bash
```


```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=source" \
  -e "DEBUG=platypus-api*" \
  --name platypus-api-source \
  --link platypus-db-source \
  -v /home/node/platypus-api/node_modules \
  -v $(pwd):/home/node/platypus-api \
  -p 3000:3000 \
  cos301-brute-force/platypus-api:source-latest npm test
```

**Environment: `dev`**

Build

```shell
docker build -t cos301-brute-force/platypus-api:dev-latest .
```

Run database

```shell
docker run \
  -itd \
  --name platypus-db-dev \
  -p 27017 \
  library/mongo:3.0.14
```

Run API

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=development" \
  -e "DEBUG=platypus-api*" \
  --name platypus-api-dev \
  --link platypus-db-dev \
  -v /home/node/platypus-api/node_modules \
  -v $(pwd):/home/node/platypus-api \
  -p 3000:3000 \
  cos301-brute-force/platypus-api:dev-latest
```

Run tests

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=development" \
  -e "DEBUG=platypus-api*" \
  --name platypus-api-dev \
  --link platypus-db-dev \
  -v /home/node/platypus-api/node_modules \
  -v $(pwd):/home/node/platypus-api \
  -p 3000:3000 \
  cos301-brute-force/platypus-api:dev-latest npm test
```

## Docker Swarm

Platypus Docker Swarm:
==================

This document gives step-wise instructions for building the docker swarm for the Platypus project as a whole.

Requirements
----------

We are going to need multiple VMs to join together in a docker swarm. These
could be docker machines, KVM instances or physical nodes. For this
example, we will assume the following nodes:

* docker-swarm-manager-01 (192.168.3.30)
* docker-swarm-manager-02 (192.168.3.31)
* docker-swarm-manager-03 (192.168.3.32)
* docker-swarm-worker-01 (192.168.3.33)
* docker-swarm-worker-02 (192.168.3.34)
* docker-swarm-worker-03 (192.168.3.35)
* docker-swarm-worker-04 (192.168.3.36)

We need 3 managers, for redundancy and for consensus.

Initialise
----------

On the first docker-swarm-manager:


```
docker swarm init
```

You need to join nodes to the docker swarm, see https://docs.docker.com/engine/reference/commandline/swarm_join/

```
docker service create \
  --name=swarm-visualizer-02 \
  -p 8080 \
  --constraint="node.role==manager" \
  --network platypus-private \
  --mount="src=/var/run/docker.sock,dst=/var/run/docker.sock,type=bind" \
  dockersamples/visualizer
```


```
docker volume create platypus-db
docker volume create platypus-db-dev
```

```
docker network create --driver=overlay platypus-private
docker network create --driver=overlay platypus-public
```

```
docker service create \
  --name platypus-db-dev \
  --network platypus-private \
  --with-registry-auth \
  -p 27017 \
  --constraint 'node.hostname == docker-swarm-worker-04' \
  --mount "source=platypus-db-dev,target=/data/db,type=volume" \
  library/mongo:3.0.14
```

```
docker service create \
  --name platypus-api-dev \
  -p 3000 \
  -e "NODE_ENV=development" \
  --network platypus-private \
  --with-registry-auth \
  compiax/platypus-api:dev-latest
```

```
docker service create \
  --name platypus-ocr-dev \
  -p 5000:5000 \
  -e "FLASK_APP=server.py" \
  --network platypus-private \
  --with-registry-auth \
  compiax/platypus-ocr:dev-latest
```

```
docker run \
  -it \
  --rm \
  -e "FLASK_APP=server.py" \
  --name platypus-ocr-source \
  -p 3001:5000 \
  cos301-brute-force/platypus-ocr:source-latest
```

```
docker service create \
  --name students-proxy \
  -p 80:80 \
  -p 443:443 \
  --network odin-private \
  --network odin-public \
  --network platypus-private \
  --network platypus-public \
  --with-registry-auth \
  --replicas 2 \
  compiax/students-proxy
```

Updating
--------

```
docker service update \
  --image compiax/platypus-api:dev-latest \
  --with-registry-auth \
  platypus-api-dev
```

```
docker service update \
  --image compiax/students-proxy:latest \
  --with-registry-auth \
  students-proxy
```


Useful Docker Service Commands
------------------------------

```
docker service update \
  --publish-rm 8080 \
  --with-registry-auth \
  swarm-visualizer-01
```

```
docker service update \
  --publish-rm 8080 \
  --with-registry-auth \
  swarm-visualizer-02
```

```
docker service update \
  --publish-add 8080 \
  --with-registry-auth \
  swarm-visualizer-01
```

```
docker service update \
  --publish-add 8080 \
  --with-registry-auth \
  swarm-visualizer-02
```

```
docker service update \
  --publish-rm 3000 \
  --with-registry-auth \
  platypus-api-dev
```

```
docker service update \
  --publish-add 3000 \
  --with-registry-auth \
  platypus-api-dev
```

```
docker service update \
  --publish-rm 8000 \
  --with-registry-auth \
  platypus-daemon-dev
```

```
docker service update \
  --publish-add 8000 \
  --with-registry-auth \
  platypus-daemon-dev
```

SSL
---

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ss.wildcard.split-bill.co.za.key -out ss.wildcard.split-bill.co.za.crt
```

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ss.wildcard.wildcard.split-bill.co.za.key -out ss.wildcard.wildcard.split-bill.co.za.crt
```