### A few common commands with suggested aliases

***

**--** _In the following examples the container name is_ ```pubg_pusher_app``` **--**

***

With ```alias dc='docker-compose'``` the docker-compose file (in the current directory) can be run with: ```dc up```

```dc stop``` will stop services/networks named in current directory's docker-compose file

```dc down``` will stop and remove all services/networks named in current directory's docker-compose file

With ```
dexec1() {
  docker exec -it $1 /bin/bash
}
alias dexec=dexec1
``` commands can be run in a container of choice (with bash installed) using ```dexec pubg_pusher_app```. The behavior is very similar to ssh'ing into a remote machine.  

With ```alias dattach='docker attach --sig-proxy=false'``` a container's stdout can be streamed by using ```dattach pubg_pusher_app```. Connecting/disconnecting has no impact on the running container.

***

```docker ps -a``` will list all existing containers (running or not)

```docker ps``` will list all running containers

```docker rm pubg_pusher_app``` will remove the pubg_pusher_app container. 

Alternatively, if the ```CONTAINER ID``` is ```66d61af5be91```, ```docker rm 66d``` will remove that container (note that the entire ID does not need to be input) 

***

```docker images``` will list Docker images on local machine

```docker rmi pubgpusher_pubg-pusher``` will remove the image named as an argument. 

Alternatively, ```docker rmi ca2``` will remove the image with the ```IMAGE ID``` of ```ca2cea6d3888```