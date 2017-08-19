Welcome to the Platypus-API wiki!


## Docker

**Environment: `source/default`**

Build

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

`@todo`