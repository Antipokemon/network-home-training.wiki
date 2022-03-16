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
---
# Docker-Compose
https://docs.docker.com/compose/

Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application’s services. Then, with a single command, you create and start all the services from your configuration.

Even though it's meant for running multiple containers, it can still be used to run individual containers. This is a handy way of saving your docker-run commands in a configuration style file.

## .env file

https://docs.docker.com/compose/environment-variables/

This file allows the use of variables within a docker-compose.yml file. The default format is VARIABLE=VALUE. This makes it easier to change values across a docker-compose file all in one location. For instance, elastic requires its products to run the same versions. (ie. elasticsearch, kibana, filebeat) By making a variable in the image name you can speicify the version of each from the .env file to prevent forgetting or mistyping one.

Variables in the docker-compose.yml can be called in this format: ${VARIABLE}. Examples can be seen in the docker-compose.yml example below.

## docker-compose.yml

https://docs.docker.com/compose/compose-file/

By default this is the name of the file docker-compose will look for. It can be named different from this, but requires an added switch proceeded by the name of the file.

Lets dig in to what a docker-compose file looks like.

---
This is the file being used to start these services on the MIP. Lets go over the contents.
```yaml
version: '3.5'
services:

  # This section is for starting elasticsearch
  elastic:
    # Calls the image:version of elasticsearch to use.
    ## Since no build variable exists, pulls from docker hub if image not present.
    image: docker.elastic.co/elasticsearch/elasticsearch:${ELASTIC_VER}
    # What to name the running container
    container_name: elastic
    # Used to connect container to the host network
    network_mode: host
    # If the container crashes, always restart it
    restart: always
    # ulimit is the number of open file descriptors per process.
    ulimits:
      # memlock option is used to set the maximum amount of locked-in-memory address space as given in kilobytes.
      memlock:
        # Soft limit is the limit enforced by kernel.
        soft: -1
        # Hard limit is the ceiling for the resource value for unprivileged processes
        ## which can raise its soft limit only to this value.
        hard: -1
    environment:
      # Sets elastic to run as only a single node. Only change this if you "think" you know what you are doing.
      # https://www.elastic.co/guide/en/elasticsearch/reference/current/bootstrap-checks.html#single-node-discovery
      - discovery.type=single-node
    # Shares between the host system and the container for "ease of editing"/"persistence of data"
    volumes:
      # Mounts host:container volume to allow access/persistence to files running in the container.
      - ./elastic/moloch-data:/usr/share/elasticsearch/data:Z # Node data for elasticsearch persistence.

  # This section is for starting arkime
  arkime:
    # Arkime image to use.
    image: arkime:latest
    # If the image doesn't exist build from this location. "." is the local directory
    build: ./arkime
    # What to name the running container
    container_name: arkime
    # Used to connect container to the host for collecting off the wire
    network_mode: host
    # ulimit is the number of open file descriptors per process.
    ulimits:
      # memlock option is used to set the maximum amount of locked-in-memory address space as given in kilobytes.
      memlock:
        # Soft limit is the limit enforced by kernel.
        soft: -1
        # Hard limit is the ceiling for the resource value for unprivilged processess
        ## which can raise its soft limit only to this value.
        hard: -1
    # Waits to start arkime until elasticsearch is running
    depends_on:
      - elastic
    # Shares between the host system and the container for "ease of editing"/"persistence of data"
    volumes:
      # Mounts host:container volume to allow access/persistence to files running in the container
      - ./arkime/logs:/data/moloch/logs/:Z # log files related to arkime
      - ./arkime/pcap:/data/pcap/:ro # pcap folder for ingesting new pcap
      - ./arkime/raw:/data/moloch/raw/:rw # pcap folder for processed pcap - stored as sessions2 data
      - ./arkime/config/config.ini:/data/moloch/etc/config.ini:rw # Config used for arkime settings
      - ./suricata/logs:/data/moloch/etc/suricata:z # Used to share alerts from suricata with arkime.
      - ./arkime/tags:/data/moloch/tags:Z # Used to store WISE tag files.
      - ./arkime/wise/wiseService.ini:/data/moloch/etc/wiseService.ini # Used to change the wise config file.
      - ./arkime/entrypoint/startarkime.sh:/data/startarkime.sh
      ## 1 = leave alone, init if anything else.
    # Add container capabilities - These may not be needed, but if use cases expand they may be.
    ## They are used on our kit's config and have been carried over.
    cap_add:
      - IPC_LOCK # Allows to lock shared memory segments and mlock/mlockall calls.
      - NET_RAW # Allow use of RAW and PACKET sockets.
      - NET_ADMIN # Allows interacting with network interface. ie - promiscuous mode.
      - SYS_NICE # Allows the container to raise process nice values, set real-time scheduling policies, set CPU affinity, and other operations.
    environment:
      - INIT=${INIT} # Initialize Arkime db as start? Needs to be done on first startup regardless.
      - CAPTURE=${CAPTURE} # Start Arkime-capture to pull off the wire and store as pcap.
      - INTERFACE=${INTERFACE}


  # This section is for starting kibana
  kibana:
    # Calls the image:version of kibana to use. Make sure the version matches elasticsearch.
    ## Since no build variable exists, pulls from docker hub if image not present.
    image: docker.elastic.co/kibana/kibana:${ELASTIC_VER}
    # What to name the running container
    container_name: kibana
    # Used to connect container to the host network
    network_mode: host
    # Shares between the host system and the container for "ease of editing"/"persistence of data"
    volumes:
      # Mounts host:container volume to allow access/persistence to files running in the container
      - ./kibana/kibana.yml:/usr/share/kibana/config/kibana.yml:Z # Kibana config file. Mostly for adv users

  # This section is for starting suricata
  suricata:
    # Calls the image:version of suricata to use.
    image: suricata:${SURICATA_VERSION}
    # If the image doesn't exist build from this location. "." is the local directory
    build: ./suricata
    # What to name the running container
    container_name: suricata
    # Used to connect container to the host for collecting off the wire
    network_mode: host
    # Add container capabilities - These may not be needed, but if use cases expand they may be.
    cap_add:
      - NET_ADMIN # Allows interacting with network interface. ie - promiscuous mode.
      - SYS_NICE # Allows the container to raise process nice values, set real-time scheduling policies, set CPU affinity, and other operations.
      # Shares between the host system and the container for "ease of editing"/"persistence of data"
    volumes:
      - ./suricata/rules:/etc/suricata/rules:z # Rules files.
      - ./suricata/etc/suricata.yaml/suricata.yaml:/etc/suricata/suricata.yaml:Z # Suricata.yaml to edit config
      - ./suricata/logs:/var/log/suricata:z # suricata logs for alerts and debug
    environment:
      - VERSION=${SURICATA_VERSION}
    command: suricata --af-packet=${INTERFACE}

  zeek:
    # Calls the image:version of zeek to use.
    image: zeek:latest
    # If the image doesn't exist build from this location. "." is the local directory
    build: ./zeek
    # What to name the running container
    container_name: zeek
    # Used to connect container to the host for collecting off the wire
    network_mode: host
    # ulimit is the number of open file descriptors per process.
    ulimits:
      # memlock option is used to set the maximum amount of locked-in-memory address space as given in kilobytes.
      memlock:
        # Soft limit is the limit enforced by kernel.
        soft: -1
        # Hard limit is the ceiling for the resource value for unprivileged processes
        ## which can raise its soft limit only to this value.
        hard: -1
      # Add container capabilities - These may not be needed, but if use cases expand they may be.
    cap_add:
      - NET_RAW # Allow use of RAW and PACKET sockets.
      # Shares between the host system and the container for "ease of editing"/"persistence of data"
    volumes:
      - ./zeek/logs:/zeek # zeek logs
      - ./zeek/pcap:/pcap # pcap location for zeek access
      - ./zeek/config:/opt/zeek/etc/ # zeek config file locations. Likely not needed.
    command: /opt/zeek/bin/zeek -i ${INTERFACE} LogAscii::use_json=T
  
  # This section is for starting zeek
  filebeat:
    # Calls the image:version of zeek to use.
    image: docker.elastic.co/beats/filebeat:${ELASTIC_VER}
    # What to name the running container
    container_name: filebeat
    # Waits to start arkime until elasticsearch is running
    depends_on:
      - elastic
      - zeek
    # Used to connect container to the host network
    network_mode: host
    # Shares between the host system and the container for "ease of editing"/"persistence of data"
    volumes:
      # Mounts host:container volume to allow access/persistence to files running in the container
      - ./zeek/logs:/data/zeek # zeek log output directory for parsing by filebeat.
      - ./filebeat/config/zeek.yml:/usr/share/filebeat/modules.d/zeek.yml:ro # config file setting zeek log location.
      - ./filebeat/config/filebeat.docker.yml:/usr/share/filebeat/filebeat.yml:ro # filebeat config file. Mostly for adv users.
    command: filebeat -e -strict.perms=false
```

### Elasticsearch

Line 1. - version: '3.5'

This is the version of docker-compose to use, in this case it's version 3.5. Typically it's better to use a more current version, but if you require an older version for compatibility you can specify that here. Rule of thumb: if it works, don't change it.
Every compose file starts with this and it must be as a string. Therefore, enclose the number in single or double quotes.

Line 2. - services:

This is where you start listing the "services" you will run. Arkime, Kibana, Elasticsearch, etc.

Line 5. - elastic:

This doesn't explicitly have to be elastic. This is more or less a key to reference as in python dictionaries or json files.

Line 8. - `image: docker.elastic.co/elasticsearch/elasticsearch:7.10.0`

This specifies which image:tag to use. This should be exactly as it appears in the list of a docker images command. The :7.10.0 is the tag for the image. The great thing about docker is the ability to have multiple versions of a product running concurrently if some service is incompatible with other versions. If no tag is given, latest is the tag assumed.

Line 10. - container_name: elastic

This gives a name to the running container. By giving it a name you can reference it by elastic instead of the container ID or name randomly given by docker. Providing this allows quicker management of your service by allowing you to control what the names are.

Line 12. - network_mode: host

This tells the container to be part of the docker host network. This specific network shares the hosts network. The default networks are bridge, host, and none. You can define your own network giving container their own static ips, but this is beyond the scope of this training.

Line 14. - restart: always

'no' is the default restart policy, and it does not restart a container under any circumstance. When always is specified, the container always restarts. The on-failure policy restarts a container if the exit code indicates an on-failure error. unless-stopped always restarts a container, except when the container is stopped (manually or otherwise).
This allows a crashed service to attempt to restart on its own allowing services to auto attempt recovery if a failure happens.

Line 16. - ulimits:

Override the default ulimits for a container. You can either specify a single limit as an integer or soft/hard limits as a mapping. ulimit is the number of open file descriptors per process. This one is a little advanced and is used to handle allocation of memory.

Line 18. - memlock:

This is the type of ulimit being set. memlock is changing how the memory is allocated. There is a default setting held by the system to control how much system resources can be acquired by a user process. This allows overriding of the default system setting.

Line 20. - soft: -1

Soft limit is the limit enforced by the kernel. -1 is for unlimited. If you are running something really intensive, I would recommend changing this from unlimited.

Line 23. - hard: -1

Hard limit is the ceiling for the resource value for unprivileged processes which can raise its soft limit only to this value. Again, this is set to unlimited.

Line 24. - environment:

This allows you to specify environment variables you want initialized within the container. if you run env within the container, you will see the values you are setting here.

Line 27. - discovery.type=single-node

This is a specific setting related to elastic. In our setup we are only using one node, as we aren't an enterprise network, and setting elastic up this way.
https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-settings.html

Line 29. - volumes:

This is where you define setting up shared space between your host and containers for persistence or sharing of files easily. These are set as host-directory:container-directory

Line 31. - ./elastic/moloch-data:/usr/share/elasticsearch/data:Z

This sets the directory relative to the docker-compose.yml file. You can define the full or relative path. The directory /usr/share/elasticsearch/data is defined by elastic as the directory for storage of elasticsearch data. In order to make elasticsearch data persist between shutdowns, you must share this folder to your host. In this case we are shareing ./elastic/moloch-data. Whenever the container is not running you can find the elastic data in this directory on the host.

Depending on the OS being used, you may run into issues with SELinux as it attempts to secure directories from other users/services creeping into them. You can tell SELinux this is ok by using either the :z or :Z option.

The `z`, little z, option indicates that the bind mount content is shared among multiple containers.
The `Z`, big Z, option indicates that the bind mount content is private and unshared.

This covers all the elastic settings. The equivalent docker run command would be:

```bash
docker run --name elastic --network host --restart always --ulimit memlock=-1:-1 -e discovery.type=single-node -v ./elastic/moloch-data:/usr/share/elasticsearch/data:Z docker.elastic.co/elasticsearch/elasticsearch:7.10.0
```

While this may not look awful, having the ability to add comments, a clean looking configuration file and an easy to use startup makes this a valuable way to start services.

### Arkime

In this section we will only go over the additional items not used previously.

Line 38. build: ./arkime

This tells docker to build the image if the image specified in image: \<image:tag\> does not exist. This is similar to running the docker build command, but you don't have to specify it if it doesn't already exist.
This will look in the directory specified for a file named 'Dockerfile'.

Line 53. - depends_on:

This tells this service attempting to start that it has a dependent service, 'elastic', in order to run. The 'elastic' in this is referencing the service key and not the container_name. If you get confused by this, feel free to change the values as you see fit.

Example:
```yaml
version: '3.5'
services:
  elastic:
    ...
    additional fields
    ...
  arkime:
    ...
    additional fields
    ...
```

The 'service keys' are elastic and arkime in this example.

Line 58-65. - volumes:

As volumes were covered previously, only the difference needing highlighting will be covered.
`./arkime/pcap:/data/pcap/:ro`
The `:ro` on this ensure that the container can only read items in this directory and not write to it.
`./arkime/raw:/data/moloch/raw/:rw`
The `:rw` on this allows the container full read/write permissions to the directory. This specific directory is where arkime writes its processed pcap.
`./arkime/config/config.ini:/data/moloch/etc/config.ini:Z`
The `:Z` ensure only this container uses the config being stored on the host. This directory stores the arkime configuration file so that it may be edited and saved for future use.

Line 69. - cap_add:

Add container capabilities. These are beyond the scope/intent for this lesson, but is included for those interested to look into it further and that the user is aware they have a purpose and a means to add additional capabilities to a container that would otherwise not be included.

Line 70. - IPC_LOCK

Allows to lock shared memory segments and mlock/mlockall calls.

Line 71. - NET_RAW

Allow use of RAW and PACKET sockets.

Line 72. - NET_ADMIN

Allows interacting with network interface. ie - promiscuous mode.

Line 73. - SYS_NICE

Allows the container to raise process nice values, set real-time scheduling policies, set CPU affinity, and other operations.

Line 75. - INIT=${INIT}

Sets the environment variable INIT to the value set in the .env file that is in the same directory. You can view it on bitbucket. This variable sets whether to initialize the database or not.

Line 76. - CAPTURE=${CAPTURE}

Sets the environment variable CAPTURE to the value set in the .env file that is in the same directory. You can view it on bitbucket. This variable sets whether to have capture on or off.

Line 77. - INTERFACE=${INTERFACE}

Sets the environment variable INTERFACE to the value set in the .env file that is in the same directory. This value is used to configure the named interface being used across the configuration files used by this container.

This covers the new things added under the Arkime section. The equivalent docker run command would be:

```bash
docker run --name arkime --network host --ulimit memlock=-1:-1 -v arkime/logs:/data/moloch/logs/ -v arkime/pcap:/data/pcap/ -v arkime/raw:/data/moloch/raw/ -v arkime/config/config.ini:/data/moloch/etc/config.ini -v init.txt:/init.txt --cap-add=IPC_LOCK --cap-add=NET_RAW --cap-add=NET_ADMIN --cap-add=SYS_NICE arkime:latest
```

This command is a bit longer than the one we did for elastic. There are a few things we couldn't include. Notice how the depends_on and build items are not part of this command? That's because as a docker run command you are focusing on only this container. This would still attempt to start arkime even if elasticsearch had crashed, thus causing arkime to crash. Also, if it needed to be built, you would just get an error stating the image does not exist.

### Kibana

This section doesn't have any new topics to cover. Just be aware that the volume specified is where Kibana stores it's configuration file.

This container has the easiest docker run command:

```bash
docker run --name kibana --network host -v kibana/kibana.yml:/usr/share/kibana/config/kibana.yml docker.elastic.co/kibana/kibana:7.10.0
```

### Suricata

This section doesn't have any new topics to cover. Just be aware of the volumes specified if you want to add rules, review logs, or change the configuration.

### Zeek

Line 142. - `command: /opt/zeek/bin/zeek -i ${INTERFACE} LogAscii::use_json=T`

This will overide the default CMD set in a Dockerfile for an image, if set. This tells the image what to do when run. The actual command being run is a basic zeek command and not really relevant to docker itself.

### Filebeat

This section doesn't have any new topics to cover.

## docker-compose - Commands

While there are many docker-compose commands, only the items listed below will be covered. These are the ones you will most likely encounter and use. Any beyond this will likely only be of interest to very few operators and can be looked at with docker-compose --help.

1. **docker-compose pull** - Pulls an image associated with a service defined in a docker-compose.yml file, but does not start containers based on those images. \
https://docs.docker.com/compose/reference/pull/ \
\
Common switches used with **docker-compose pull**: \
`--ignore-pull-failure - Pulls what it can and ignores images with pull failures.` \
`--quiet, -q - Pull  without  printing  progress  information.` \
\
Examples: \
`docker-compose pull [OPTIONS] SERVICE` \
`docker-compose pull -q - pulls all images in the docker-compose.yml simultaneously` \
`docker-compose pull elastic - pulls only the image associated to the elastic "service key"` \
**Note:** It references the service key associated to the service you are running. The actual image pulled is listed in the `image: <image>` field under the "service key". \
\
![docker-compose_pull.png](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker-compose_pull.png)

2. **docker-compose build** - Services are built once and then tagged. If the Compose file specifies an image name, the image is tagged with that name, substituting any variables beforehand. \
https://docs.docker.com/compose/reference/build/ \
\
If the docker-compose.yml does not contain a build: <filepath> context, it will not build and will try to pull from dockerhub instead. \
\
Common switches with **docker-compose build**: \
`--quiet, -q - Don't print anything to 'STDOUT'.` \
\
Examples: \
`docker-compose build [options] [SERVICE...]` \
`docker-compose build - builds all images with the build context in the docker-compose` \
`docker-compose build -q arkime - quietly builds the arkime image as long as it has build context` \
\
![docker-compose_build.png](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker-compose_build.png)

3. **docker-compose up** - Builds, (re)creates, starts, and attaches to containers for a service. This command will do a docker-compose pull, docker-compose build and start the container. \
https://docs.docker.com/compose/reference/up/ \
\
Common switches with **docker-compose up**: \
`--detach, -d - Detached mode: Run containers in the background, print new container names.` \
`--quiet-pull - Pulls without printing progress information.` \
`--force-recreate - recreate containers even if their configuration and images haven't changed.` \
\
Examples: \
`docker-compose up [OPTIONS] [SERVICE...]` \
`docker-compose up` \
`docker-compose up -d` \
Note: If --detach, -d is not used, it will occupy the terminal and stop if closed or ctrl+c is hit. \
\
![docker-compose_up.png](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker-compose_up.png)

4. **docker-compose restart** - Restarts all stopped and running services. \
https://docs.docker.com/compose/reference/restart/ \
\
Examples: \
`docker-compose restart [SERVICE...]` \
`docker-compose restart` \
`docker-compose restart kibana` \
**Note:** This is useful if you made a change to a config file for a service and NOT the docker-compose.yml. Can restart one, multiple, all services.\
\
![docker-compose_restart.png](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker-compose_restart.png)

5. **docker-compose logs** - Displays log output from services. \
https://docs.docker.com/compose/reference/logs/ \
\
Common switches with **docker-compose logs**: \
`--follow, -f - Follow log output.` \
`--timestamps, -t - Show timestamps.` \
`--tail="all" - Number of lines to show from the end of the logs for each container.` \
\
Examples: \
`docker-compose logs [OPTIONS] [SERVICE...]` \
`docker-compose logs -f - shows all containers started by the docker-compose.yml` \
`docker-compose logs -f arkime - shows all logs from the image started under the arkime "service key"` \
\
This is output from docker-compose logs -f \
![docker-compose_logs_-f.png](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker-compose_logs_-f.png)

6. **docker-compose down** - Stops containers and removes containers, networks, volumes, and images created by up. \
https://docs.docker.com/compose/reference/down/ \
\
By default, the only things removed are:
 * Containers for services defined in the Compose file
 * Networks defined in the networks section of the Compose file
 * The default network, if one is used
\
**Note:** Networks and volumes defined as external are never removed. \
\
Common switches with **docker-compose down**: \
`--remove-orphans - Remove containers for services not defines in the Compose file.` \
`--timeout, -t - Specify a shutdown timeout in seconds. (default: 10)` \
\
Example: \
`docker-compose down [OPTIONS]` \
![docker-compose_down.png](https://github.com/Antipokemon/network-home-training/blob/main/.assets/docker-compose_down.png) \
This is similar to doing a docker kill and docker rm command. This will also handle the containers that have stopped or exited as well.


**Final Thoughts**

Docker-compose gives you a way to cleanly start multiple containers in a way that you may need. Even if there were only one container being started, it still has merit to being used over docker run. One issue not previously mentioned is with volumes. In a docker run command you can't dictate each individual volumes container access. That is, you can't say one volume has read/write access and another has read-only access. This would have to be done outside of the docker run command and attached to the running docker container. This example is not included as it is tedious and docker-compose covers how to do it.