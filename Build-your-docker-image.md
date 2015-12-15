# Build images

## Image Layers

Docker uses copy on write file system; Files from the Read only layer (Part of the image) gets copied over to the Read/Write layer.

### Committing the changes on a Container

You can update a container created from an image and commit the results to an image.

```sh
$ docker commit [options] [id] [respository:tag]
``` 

### `Dockerfile` 
 
configuration file to specify instructions to create an image

https://docs.docker.com/engine/reference/builder/

Sample : https://github.com/subeeshcbabu/nodebuild

```sh
FROM node:0.10.40
ENV WORKSPACE src
ENV PATH "/bin/:$PATH"
WORKDIR $WORKSPACE
ADD nodebuild.sh "/bin/"
CMD [ "nodebuild.sh" ]
```

#### Docker `build`

```sh
$ docker build [options] [path]

$ docker build -t subeeshcbabu/nodebuild:latest .
```

#### Tag the local image

```sh
$ docker tag <id> <tag>
$ docker tag <old tag> <new tag>
```

#### Push the local image to Docker hub

```sh
# To login
$ docker login

# To push
$ docker push <tag>
```