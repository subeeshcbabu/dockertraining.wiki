# Images and Containers

## Images

Read only templates/blue prints for creating containers. Images could be `local` or `remote` (Stored in docker hub).

Docker Hub - https://hub.docker.com/explore/

```sh
$ docker images

$ docker pull <imagename>:<tag>

$ docker pull ubuntu:latest
```
### Node build image

https://hub.docker.com/r/subeeshcbabu/nodebuild/

```sh
$ docker pull subeeshcbabu/nodebuild:0.10.40-0.0.1

```
### N|Solid runtime image

[What is N|Solid?](https://nodesource.com/products/nsolid)

```sh
$ docker pull justinbeckwith/nsolid-runtime

```

## Containers

To create and run container - Use `docker run`

```
$ docker run [options] [image] [command] [args]

$ docker run ubuntu echo "Docker is awesome"

```

### Run the `nodebuild` container

```sh
# Clone the training app
$ git clone https://github.com/subeeshcbabu/dockertraining.git
$ cd dockertraining/app

$ docker run -v "$PWD:/src" subeeshcbabu/nodebuild:0.10.40-0.0.1

```