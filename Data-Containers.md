# Volumes

- Directories used within the container, to persist data independent of the container life cycle.

- Volume changes are excluded in image updates and commits.

- Can be mounted to a Host machine directory and this can be shared between containers.

```sh
$ docker run -d -P -v /logs nginx:1.9
# Map the Docker host directory to a directory within the Container.
$ docker run -d -P -v /var/log/nginx:/var/log/nginx nginx:1.8

```

- `VOLUME` in Dockerfile lets you specify the volume directories, however this cannot be mapped to host.

## Named Data Volume Container

https://docs.docker.com/engine/userguide/dockervolumes/#creating-and-mounting-a-data-volume-container

```sh
 $ docker create -v /dbdata --name dbdata training/postgres /bin/true # Data volume container
 $ docker run -d --volumes-from dbdata --name db1 training/postgres
 $ docker run -d --volumes-from dbdata --name db2 training/postgres
```

- Multiple containers can also share one or more data volumes. However, multiple containers writing to a single shared volume can cause data corruption. Make sure you’re applications are designed to write to shared data stores.

- Data volumes are directly accessible from the Docker host. This means you can read and write to them with normal Linux tools. It is always better to allow Read only access for Data volumes mounted on the Docker host.