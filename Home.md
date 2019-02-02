Reference: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04#step-7-%E2%80%94-committing-changes-in-a-container-to-a-docker-image
# Installing Docker  
- First, in order to ensure the downloads are valid, add the GPG key for the official Docker repository to your system:
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
- Add the Docker repository to APT sources:  
```
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"  
```  
- Next, update the package database with the Docker packages from the newly added repo:
```
$ sudo apt-get update
```
- Make sure you are about to install from the Docker repo instead of the default Ubuntu 16.04 repo:
```
$ apt-cache policy docker-ce
```
- Install Docker:
```
$ sudo apt-get install -y docker-ce
```   
- Check the status:
```
sudo systemctl status docker
```
# Using Docker Command
- To view all available subcommands, type:
```
$ docker
```
- To view the switches available to a specific command, type:
```
docker docker-subcommand (like images or others) --help
```
- To view system-wide information about Docker, use:
```
$ docker info
```
Docker containers are run from Docker images, By default, it pulls these images from Docker Hub, Anybody can build and host their Docker images on Docker Hub, so most applications and Linux distributions you'll need to run Docker containers have images that are hosted on Docker Hub.  
- To check whether you can access and download images from Docker Hub, type:
```
$ docker run hello-world
```  
- You can search for images available on Docker Hub by using the docker command with the search subcommand. For example, to search for the Ubuntu image, type:
```
$ docker search ubuntu
```
- Download the image from Docker hub.
```
$ docker pull ubuntu
```   
- After an image has been downloaded, you may then run a container using the downloaded image.
```
$ docker run ubuntu
```
- To see the images that have been downloaded on your computer:
```
$ docker images
```   
# Run the Docker Container
- Run the container
```
$ docker run -it ubuntu
```
- Exit
```
Ctrl+ D or exit
```
# Managing Docker Containers  
- After using Docker for a while, you'll have many active (running) and inactive containers on your computer. To view the active ones, use:
```
$ docker ps
```
- To view all containers — active and inactive — run docker ps with the -a switch:
```
$ docker ps -a
```
- To view the latest container you created, pass it the -l switch:
```
$ docker ps -l
```
- To start a stopped container  
```
$ docker start container_id or name   docker start -i 77deb27bee06
```
- To stop a container
```
$ docker stop container_id or name
```
- To remove a container
```
$ docker rm container_id or name
```
# Committing Changes in a Container to a Docker Image
-  commit the changes to a new Docker image
```
$ docker commit -m "What did you do to the image" -a "Author Name" container-id repository/new_image_name
```
For example:
```
$ docker commit -m "added node.js" -a "sammy" d9b100f2f636 sammy/ubuntu-nodejs
```
# Pushing Docker Images to a Docker Repository
Refer to the URL

# Installing Harbor
Reference: https://github.com/goharbor/harbor/blob/master/docs/installation_guide.md
- Download the installer 
 
Online Installer:
```
 $ tar xvf harbor-online-installer-<version>.tgz
```
Offline Installer:
```
$ tar xvf harbor-offline-installer-<version>.tgz
```
- Install docker-compose
```
sudo apt install docker-compose
```
- Configure harbor.cfg;
Please refer to the URL
