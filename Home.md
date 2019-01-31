Reference: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04#step-7-%E2%80%94-committing-changes-in-a-container-to-a-docker-image
# Installing Docker  
First, in order to ensure the downloads are valid, add the GPG key for the official Docker repository to your system:
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Add the Docker repository to APT sources:  
```
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"  
```  
Next, update the package database with the Docker packages from the newly added repo:
```
$ sudo apt-get update
```
Make sure you are about to install from the Docker repo instead of the default Ubuntu 16.04 repo:
```
$ apt-cache policy docker-ce
```
Install Docker:
```
$ sudo apt-get install -y docker-ce
```   
Check the status:
```
sudo systemctl status docker
```

