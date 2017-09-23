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
  -p 3002:3002 \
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
  -p 3002:3002 \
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
  -p 3002:3002 \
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
  -p 3002:3002 \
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
  -p 3002:3002 \
  cos301-brute-force/platypus-api:dev-latest npm test
```