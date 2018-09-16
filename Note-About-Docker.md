## DOCKER HELP

### Make docker to run outside sudo

1. Create the docker group.
```
$ sudo groupadd docker
```

2. Add your user to the docker group.
```
$ sudo usermod -aG docker $USER
```

3. Log out and log back in so that your group membership is re-evaluated.


### Create and run a container from a specified image (ie: nginx in this case)
```
-d = detach 
docker container run --publish 80:80 --name nginx_server nginx
```

### Create a container, and start bash to access it 
```
# -it = open the shell | image = nginx, ubuntu, mysql | bash = application started at run time
docker container run -it --name <name> <image> bash  
```

### log as root at the shell
```
docker container exec -it -u 0 <container_name> bash  
```

### Start an existing container and get the shell
```
docker container start -ai <container_name> bash
```

### Log to a running container
```
docker container exec -it <container_name> bash
```

### Download an image on its own
```
docker pull ubuntu
```

### Copy my config file to nginx running container 
```
sudo docker cp docker-nginx:/etc/nginx/conf.d/default.conf default.conf
```

### Build images
```
docker build -t ngtest:latest .
docker build -t peatio-trading-ui --build-arg RAILS_ENV=development .
docker build -t peatio --build-arg RAILS_ENV=development .
```

### Info about running containers
```
docker ps <-- List the active container w/ exposed port
docker inspect --format='{{.NetworkSettings.IPAddress}}' <containerId> <--- List the IP of the container

```


### Networking
```
docker network create peatio-net

docker run -d --network peatio-net --name peatio-core peatio
docker run -d --network peatio-net --name trading-ui peatio-trading-ui
docker run -d --network peatio-net -p 80:80 --name ngserver ngtest
docker network connect bridge
```
## Docker Custom Command

#### excontainer
```
container=$1

if [ -z "$container" ]; then
   echo "You need to specify a container name from that list :"
   echo ""
   lscontainer

else
   sudo docker exec -it $container bash

fi
```

#### lscontainers
```   
sudo docker container list -a
```

#### lsimages
```
sudo docker images
```

#### rmimages
```
sudo docker rmi $(sudo docker images -a -q) -f
```

#### rmcontainers
```
sudo docker container rm $(sudo docker container list -a -q) -f
```