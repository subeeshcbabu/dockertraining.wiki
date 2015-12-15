# Images and Containers

## Images

Read only templates/blue prints for creating containers. Images could be `local` or `remote` (Stored in docker hub).

Docker Hub - https://hub.docker.com/explore/

```sh
$ docker images

$ docker pull <imagename>:<tag>

$ docker pull node:latest

# To remove a local image
$ docker rmi <imagename>:<tag>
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

$ docker run ubuntu echo "Docker is awesome!!!"
# Faster for the second run
$ docker run ubuntu echo "Node is awesome!!!"

# With options
# with stdin and pseudo terminal
$ docker run -i -t ubuntu /bin/bash

# in the background detached mode
$ docker run -d ubuntu /bin/bash

# Remove container when it stops
$ docker run --rm ubuntu echo "Node is awesome!!!"

```

### Other commands

```sh
$ docker ps # Lists only running containers
$ docker ps -a # Lists all containers
$ docker ps -l # Last container started

$ docker logs <id>
$ docker stop <id>
$ docker start <id>

$ docker rm <id> # Removes a container if its not running

# Get terminal access on an existing container for debugging
$ docker exec -it <id> /bin/bash

```
- The main process/command PID will be always 1 inside the container.
- Ctrl P + Q to exit the container without exiting the main process.

### Run the `nodebuild` container

```sh
# Clone the training app
$ git clone https://github.com/subeeshcbabu/dockertraining.git
$ cd dockertraining/app

$ docker run -v "$PWD:/src" subeeshcbabu/nodebuild:0.10.40-0.0.1

```

https://docs.docker.com/engine/reference/run/