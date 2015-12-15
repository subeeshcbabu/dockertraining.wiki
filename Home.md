# Dockerize node.js applications

## Docker basics
[Docker Home](https://www.docker.com/)

**Container based virtualization technology** - Isolated application platform that interacts with the Host OS and OS kernel features.

### Containers Vs VMs
- Containers are lightweight
- Containers don't need guest OS 
- Less CPU, RAM and Memory footprint
- More containers per machine than VMs
- Portable and fast

**Lifecycle of containers** -  build, ship and run

**`Docker Engine`** (or Docker daemon) - or sometimes simply Docker - uses Linux kernel features like Namespace and Control groups to create the isolated environment, that we refer as containers. Basically docker engine is the program that controls the life cycle (build, ship and run) of containers.

## Docker setup

https://docs.docker.com/mac/step_one/

More Details : https://docs.docker.com/engine/installation/mac/

Because the `Docker daemon` uses Linux-specific kernel features, you can’t run Docker natively in OS X. Instead, you must use `docker-machine` to create and attach to a Docker VM on your machine. This VM hosts Docker for you on your Mac.

### Docker Toolbox
- docker machine
- docker engine
- docker compose
- docker CLI
- Kitematic
- Virtual box

### Linux Vs Mac OS X

![Linux ](https://docs.docker.com/engine/installation/images/linux_docker_host.svg)

![Mac OS X](https://docs.docker.com/engine/installation/images/mac_docker_host.svg)


## Say hello to basic commands

### Docker machine

```sh
$ docker-machine version

$ docker-machine ls

$ docker-machine env default

$ docker-machine ip default
# To create a new Docker host VM using machine, other than the default one
$ docker-machine create <name>
# To remove a docker host vm
$ docker-machine rm <name>
```

### Docker config and versions

```sh
$ docker info

$ docker version

$ docker run hello-world
```

