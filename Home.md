# Network Flight's Docker Training

**Note:** While the name Moloch has changed to Arkime, it does not affect the intent of this material. However, in the docker-compose and dockerfile sections, it is updated to Arkime.

# Docker

Docker provides the ability to package and run an application in a loosely isolated environment called a container. The isolation and security allow you to run many containers simultaneously on a given host. Containers are lightweight because they don’t need the extra load of a hypervisor, but run directly within the host machine’s kernel. This means you can run more containers on a given hardware combination than if you were using virtual machines. You can even run Docker containers within host machines that are actually virtual machines!

### What is a container?

A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. A Docker container image is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings.

Container images become containers at runtime and in the case of Docker containers - images become containers when they run.

### Volumes

Containers do not retain changes as they are made, which extremely useful as you can guarantee your image doesn't get corrupted by something you do.

In order to make data persistent you have to specify volumes, which are like shares, to store items on the host. This will be covered in the docker-compose section. Seeing how it is used makes a lot more sense than trying to explain what is happening.

---

## **Common Docker commands**
1. **docker pull** - Pull an image or a repository from a registry \
https://docs.docker.com/engine/reference/commandline/pull/ \
\
Common switches with **docker pull**: \
`--quiet, -q - Suppress verbose output` \
\
Examples:
\
`docker pull IMAGE[:tag]` \
`docker pull docker.elastic.co/kibana/kibana:7.10.0` \
`docker pull -q docker.elastic.co/kibana/kibana:7.10.0` \
\
![docker_pull](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_pull.png)
![docker_pull_-q](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_pull_-q.png)


2. **docker images** - List images \
https://docs.docker.com/engine/reference/commandline/images/ \
\
The default **docker images** will show all top level images, their repository and tags, and their size that reside on the host. \
\
Common switches with **docker images**: \
`--all, -a - Show all images (default hides intermediate images)` \
\
Examples: \
`docker images` \
`docker images -a - This will list all docker images on the system.` \
\
![docker_images](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_images.png)
![docker_images_-a](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_images_-a.png)

3. **docker run** - Run a command in a new container \
https://docs.docker.com/engine/reference/commandline/run/ \
\
The **docker run** command first creates a writeable container layer over the specified image, and then starts it using the specified command. \
\
Common switches with **docker run**: \
`--cap-add - Add Linux capabilities` \
`--detatch, -d - Run container in background and print container ID` \
`--env, -e - Set environment variables` \
`--expose - Expose a port or a range of ports` \
`--interactive, -i - Keep STDIN open even if not attached` \
`--name - Assign a name to the container` \
`--net - Connect a container to a network` \
`--restart - Restart policy to apply when a container exits` \
`--rm - Automatically remove the container when it exits` \
`--tty, -t - Allocate a pseudo-TTY` \
`--volume, -v - Bind mount a volume` \
**Note:** there are a lot of switches for docker run as it is what is actually being used to specify how to run the container. The docker documentation covers this and we don't here as we only want operators to be familiar with them as we use docker-compose to fully run containers and this will be covered later. \
\
Examples: \
`docker run IMAGE [COMMAND]` \
`docker run [OPTIONS] moloch:latest    –  didn't include the options here as it is long. Shown in example below.` \
\
![docker_run](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_run.png)
\
Wow, that **docker run** command looks long and I would not want to type all that every time I use it or have to save it and hope to remember where I saved this command. Don't fret, there is an easy way to start and stop docker containers with all these options without having to remember what options you want. This will be covered later with docker-compose.

4. **docker ps** - List containers \
https://docs.docker.com/engine/reference/commandline/ps/ \
\
The **docker ps** command is used to view the running status of containers just like you would see the status of a running process in linux using ps.\
\
Common switches with **docker ps**: \
`--all, -a - will list all containers regardless of status` \
\
Examples: \
`docker ps` \
`docker ps -a` \
The first command will list all containers with the running status. The second command will list all containers regardless of status. \
\
![docker_ps](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_ps.jpg)

5. **docker exec** - Run a command in a running container \
https://docs.docker.com/engine/reference/commandline/exec/ \
\
The **docker exec** command runs a new command in a running container. \
\
Common switches with **docker exec**: \
`--interactive, -i - Keep STDIN open even if not attached` \
`--tty, -t - Allocate a pseudo-TTY` \
Typically, these two are used together to accomplish an interactive terminal session within the container. \
\
Examples: \
`docker exec [OPTIONS] CONTAINER COMMAND [ARG...]` \
`docker exec moloch ls /data    - This command will list the contents of the /data directory of moloch:2.7.0.` \
`docker exec -it moloch /bin/bash     - This command will give an interactive terminal inside the running container.` \
\
**Note:** You can use either the Container ID or Container Name in the CONTAINER part of this command. If using the container ID, it only needs to be significant enough to delineate it from the other images - example in red.\
\
![docker_exec](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_exec.png)

6. **docker cp** - Copy files/folders between a container and the local filesystem \
https://docs.docker.com/engine/reference/commandline/cp/ \
\
The **docker cp** utility copies the contents of SRC_PATH to the DEST_PATH. You can copy from the container’s file system to the local machine or the reverse. \
\
Examples: \
`docker cp CONTAINER:SRC_PATH DEST_PATH` \
`docker cp SRC_PATH CONTAINER:DEST_PATH` \
\
Note: You can use either the Container ID or Container Name in the CONTAINER part of this command.\
\
![docker_cp](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_cp.png)

7. **docker kill** - Kill one or more running containers \
https://docs.docker.com/engine/reference/commandline/kill/ \
\
The **docker kill** subcommand kills one or more containers. The main process inside the container is sent SIGKILL signal (default). \
\
Examples: \
`docker kill CONTAINER [CONTAINER...]` \
`docker kill moloch` \
\
![docker_kill](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_kill.png)

8. **docker rm** - Remove one or more containers \
https://docs.docker.com/engine/reference/commandline/rm/ \
\
Examples: \
`docker rm CONTAINER [CONTAINER...]` \
`docker rm moloch` \
\
![docker_rm](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_rm.png)

9. **docker rmi** - Remove one or more images \
https://docs.docker.com/engine/reference/commandline/rmi/ \
\
Removes (and un-tags) one or more images from the host node. If an image has multiple tags, using this command with the tag as a parameter only removes the tag. If the tag is the only one for the image, both the image and the tag are removed. \
\
Examples: \
`docker rmi docker.elastic.co/kibana/kibana:7.10.0` \
This will remove the container image docker.elastic.co/kibana/kibana with tag 7.10.0. if no tag is specified, it assumes the tag latest. \
\
![docker_rmi](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_rmi.png)

10. **docker save** - Save one or more images to a tar archive (streamed to STDOUT by default). \
https://docs.docker.com/engine/reference/commandline/save/ \
\
Produces a tarred repository to the standard output stream. Contains all parent layers, and all tags + versions, or specified repo:tag, for each argument provided. \
\
Common switches with **docker save**: \
`--ouput, -o - Write to a file, instead of STDOUT` \
\
Examples: \
`docker save [OPTIONS] IMAGE [IMAGE...]` \
`docker save moloch:latest > ./moloch.tar` \
`docker save -o moloch.tar moloch:latest` \
**Note:** As docker save will output to STDOUT you can use either -o or > to specify where to write to. The two examples above perform the same task.\
\
![docker_save](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_save.png)

11. **docker load** - Load an image from a tar archive or STDIN \
https://docs.docker.com/engine/reference/commandline/load/ \
\
Load an image or repository from a tar archive (even if compressed with gzip, bzip2, or xz) from a file or STDIN. It restores both images and tags.\
\
Common switches with **docker save**: \
`--input, -i - Read from tar archive file, instead of STDIN` \
`--quiet, -q - Suppress the load output` \
\
Examples: \
`docker load [OPTIONS]` \
`docker load < ./moloch.tar` \
`docker load -i moloch.tar` \
**Note:** As docker load reads from STDIN, you can use either -i or < to specify what image to load. The two examples above perform the same task.\
\
![docker_load](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_load.png)

12. **docker restart** - Restart one or more containers \
https://docs.docker.com/engine/reference/commandline/restart/ \
\
Examples: \
`docker restart CONTAINER [CONTAINER...]` \
`docker restart moloch` \
\
![docker_restart](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_restart.png)

13. **docker network** - Manage networks \
https://docs.docker.com/engine/reference/commandline/network/ \
\
Manage networks. You can use subcommands to create, inspect, list, remove, prune, connect, and disconnect networks. \
\
Examples: \
`docker network [COMMAND]` \
`docker network list - Lists all networks of docker.` \
`docker network inspect host - Inspects the "host" network in docker.` \
\
![docker_network](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_network.png) \
**Note:** as this is a host network, it is using the host ip. If this were another type it would show an ip in the IPv4Address section. \
\
Docker’s networking subsystem is pluggable, using drivers. Several drivers exist by default, and provide core networking functionality:
    * **bridge**: The default network driver. If you don’t specify a driver, this is the type of network you are creating. Bridge networks are usually used when your applications run in standalone containers that need to communicate. See bridge networks.\
    * **host**: For standalone containers, remove network isolation between the container and the Docker host, and use the host’s networking directly. See use the host network. \
    * **overlay**: Overlay networks connect multiple Docker daemons together and enable swarm services to communicate with each other. You can also use overlay networks to facilitate communication between a swarm service and a standalone container, or between two standalone containers on different Docker daemons. This strategy removes the need to do OS-level routing between these containers. See overlay networks. \
    * **macvlan**: Macvlan networks allow you to assign a MAC address to a container, making it appear as a physical device on your network. The Docker daemon routes traffic to containers by their MAC addresses. Using the macvlan driver is sometimes the best choice when dealing with legacy applications that expect to be directly connected to the physical network, rather than routed through the Docker host’s network stack. See Macvlan networks. \
    * **none**: For this container, disable all networking. Usually used in conjunction with a custom network driver. none is not available for swarm services. See disable container networking. \
    * **Network plugins**: You can install and use third-party network plugins with Docker. These plugins are available from Docker Hub or from third-party vendors. See the vendor’s documentation for installing and using a given network plugin.\

14. **docker build** - Build an image from a Dockerfile. \
https://docs.docker.com/engine/reference/commandline/build/ \
\
The **docker build** command builds Docker images from a Dockerfile and a “context”. A build’s context is the set of files located in the specified PATH. \
\
Essentially, you are taking an existing docker image, running it, running the contents of your Dockerfile in it and saving it as a new docker image. Lets say you have an existing image, but you wanted to edit files in it, but there are no editors available like nano, vi, vim or you just want to use a different one. You could create your own image with it included and use that instead. Dockerfile example and walkthorugh is included further down. \
\
Common switches used with **docker build**: \
`--tag, -t - Name and optionally a tag in the 'name:tag' format` \
`--file, -f - Name of the Dockerfile (Default is ‘PATH/Dockerfile’)` \
`--quiet, -q - Suppress the build output and print image ID on success` \
\
Examples: \
`docker build [OPTIONS] PATH` \
`docker build -qt moloch:latest ./moloch` \
\
![docker_build](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_build.png) \
Notice how there are two additional images instead of just one? This is because the image we built uses the centOS 7 image as its base to build off of. Therefore, it pulled the centos:7 image, built our image into it and saved it as moloch:latest. \
\
15. **docker logs** - Fetch the logs of a container \
https://docs.docker.com/engine/reference/commandline/logs/ \
\
This is mostly used for troubleshooting and is included for those interested in understanding more about the containers they run. \
\
Common switches used with **docker logs**: \
`--details - Will add on extra attributes, such as environment variables and labels' \
`--follow, -f - Follow log output` \
`--tail, -t - Number of lines to show from the end of the logs` \
`--timestamps, -t - Show timestamps` \
\
Examples: \
`docker logs [OPTIONS] CONTAINER` \
`docker logs -f moloch` \
\
**Note**: You can use either the Container ID or Container Name in the CONTAINER part of this command. If using the container ID, it only needs to be significant enough to delineate it from the other images as shown in docker exec image.\
\
![docker_logs](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker_logs.png)