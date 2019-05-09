Docker Cheat Sheet

Docker Document: https://docs.docker.com

This is a summary of all my personal commands I find useful with docker
I've categorized and marked the docker commands as the following.

*are commands that are fundamental
**are commands which are useful but requires a bit of understanding of docker

================================

0. Prerequisites

================================

Before digging into docker, the basic requirement is to understand the difference between a docker image and a docker container.
My analogy of a docker image is a stateless linux machine which has been generated with a list of commands (Dockerfile)
While a docker container is a Docker image with state (running, volume mounts, exposed ports etc.)

A new Mac book inside a box would be an docker image
Where it becomes a docker container the moment you open it and turn it on.

================================

1. Docker image commands

================================

All docker images are generated from a Dockerfile.
Open source images can be found at https://hub.docker.com

All docker files starts from a base image, and you can apply layers on top with RUN and ADD commands.
The smaller base image the more instructions you'll need to provide, but the more control you have over the image.

```sh
docker build -t <alias> .
```
This commands builds the Dockerfile with the current directory as context.
The context is sometimes required when you need to ADD or COPY a local file during the build cycle.

-t <alias> is optional, but without the alias the image will be generated with the current directory name

```sh
docker images
```
List all the docker images that are locally available on your machine.
This is related with the `docker run` command, where your docker driver will look for the image locally initially, and if not found try to look for it online.

```sh
* docker run -it <imageName> <bash|sh>
```
The simplest command to start the container in shell.
If the image has bash installed, it would load bash, while sh is the default shell script in most machines.
-it stands for interactive
NB: Once the image has started it is a container!

I usually use this command to inspect the final result of a Docker image.

```sh
docker rmi <<imageName|imageHash>> 
```
This command is used to remove a particular image from your machine.
Docker images are somewhat large (200Mb ~ 500Mb), and piles up pretty quickly.
Additionally as these are on a separate linux VM(windows/Mac), the usage of disk storage is difficult to locate.
When you're using docker and running out of disk space, suspect your docker images.

```sh
** docker rmi $(docker images -q)
```
Assuming you have no docker container running, the above script removes all your docker images.
Although, if there are duplicate images with different alias, the above script will fail, where you'll have run
```sh
docker rmi <ImageName|ImageHash> -f
```

================================

2. docker-compose

================================

Running docker run with arguments is a hassle.
If I wanted to create a docker container from a Dockerfile with state (mirror my local files to the docker image), keep it running, provide environment variables, etc.
Although it is possible to create a long `docker run` command, but creating a docker-compose is easier for local development.

https://docs.docker.com/compose/compose-file/
Describes in how to generate a docker-compose and what it consists.

Additionally, with docker-compose you can combine different containers within the same network.
Unless specified the name of the service is the host name of the network.

Once a docker-compose.yml is created you can run
```sh
docker-compose up
```

For different types of docker-compose files you can also run
```sh
docker-compose -f <docker-compose-file-name> up
```

```sh
docker-compose down
```
Cleans up the docker-compose environment including volumes, and network.
You can also provide a flag to remove the images as well.

================================

3. docker-container

================================

Docker containers are mostly generated in two different methods
```sh
$> docker-compose up
```
or
```sh
$> docker run <options> <ImageName> <cmd>
```

Remember that without the -it or -d flag for docker run the docker container will stop after the cmd is complete.

```sh
$> docker ps 
```
This lists all the `running` docker processes.
Most of the time I use CONTAINER ID after `docker ps`

```sh
* $> docker exec -it <CONTAINER ID> <CMD>
```
Creates a child process(?) for a running container id. This does not work for STOPPED containers.
I mostly use this to inspect, or run a separate command on a running container, with

```sh
docker exec -it <CONTAINER ID> <bash|sh>
```

```sh
$> docker stop <CONTAINER ID>
```
stops the running container

Here is a command to stop all containers
```
$> docker stop $(docker ps -q)
```

```sh
$> docker rm <CONTAINER ID>
```
Same with images containers can consume a lot of space on your machine, so you want to frequently clean up stale containers.

Similar with the bash command above here is a short cut to remove all stopped containers.
```sh
$> docker rm $(docker ps -aq)
```

Here are two aliases I like to have on my .bash_profile to maintain clean up docker rubbish frequently.
```sh
alias docker_stop_all='docker stop $(docker ps -q)'
alias docker_remove_all='docker rm $(docker ps -aq) && docker rmi $(docker images -q)'
```

================================

4. About Volumes

================================
// TODO;