# Dockerizing a Node.js web app

Clone the docker tutorial project to create the sample app

```sh
$ git clone https://github.com/subeeshcbabu/dockertraining.git
$ cd dockertraining/app
```
## Use existing images

Use existing images to run the app inside a container

```sh
# Only Build
$ docker run -v "$PWD:/src" subeeshcbabu/nodebuild:latest

# To run node 
$ docker run -d -p 15000:8000 -v "$PWD:/src" subeeshcbabu/nodebuild:latest node server.js

# Get the IP of the Docker Host
$ docker-machine ip <vm name>
$ docker-machine ip default

#If you use Docker Machine on OS X, the port is actually mapped to the Docker host VM, and you should use the following command:

$ curl $(docker-machine ip default):15000
```

## Build your own Docker images

Add `Dockerfile` to the root of the project.

### Simple nodebuild based Dockerfile

```sh
 # Rename the `Dockerfile.nodebuild` to `Dockerfile`
 $ mv Dockerfile.nodebuild Dockerfile
 # Build the local image
 $ docker build -t trainingapp:0.0.1 .
 # Run the app using the local image
 $ docker run -d -p 15000:8000 -v "$PWD:/src" trainingapp:0.0.1
 
```

### Customized app specific dockerfile

Application can choose the base image including the OS and other libraries. This example installs Node and NPM versions based on application's decisions.

```sh

# Rename the `Dockerfile.appspecific` to `Dockerfile`
 $ mv Dockerfile.appspecific Dockerfile
 # Build the local image
 $ docker build -t trainingapp:0.0.2 .
 # Run the app using the local image
 $ docker run -d -p 15000:8000 -v "$PWD:/src" trainingapp:0.0.2
```