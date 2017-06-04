# Get started with Docker

Docker is a Virtualisation Tool which interacts directly with your Host's Kernel. With a usual Hypervisor like `VMware` or `Oracle VirtualBox` You must install an Operating System for each services you want. For example, I want to make a Web server and a stream server both using Nginx (or Apache2 and Nginx, as you want) and both separated. Usually you must install a Debian Server for your Web service, and another Debian Server for your Stream service. So if you cumulate operating system, your RAM is widely amputated, for each OS you need to Install.

Docker works differently, it makes `Containers` to contain each services you need, which interact with your actual operating system, already installed in your computer.

### Take a look to that usual hyperviser schema : 
```
---------------HARDWARE---------------
----------------KERNEL----------------
--------------HYPERVISOR--------------
|----OS-----||----OS-----||----OS----|
|           ||           ||          |
|   NGINX   ||  APACHE   ||  OTHER   |
|           ||           ||          |
|-----------||-----------||----------|
```
In this case, each OS eats a lot of Random Acces Memory.

### Now take a look to Docker : 
```
---------------HARDWARE---------------
----------------KERNEL----------------
----------------DOCKER----------------
|-----------||-----------||----------|
|           ||           ||          |
|   NGINX   ||  APACHE   ||  OTHER   |      <-- CONTAINERS
|           ||           ||          |
|-----------||-----------||----------|
```
I hope this little schema makes you understanding better what is Docker.

The only negative point with Docker, is that you can't run Windows + Linux for example. If your host machine works with Ubuntu:16.04 (in my case), all your services will run on. But separated by Containers. You can remove it very easily, without charging your computer with web services and make your own tests only in one computer. It's a powerfull tool for DevOps.

You can take a look to the official Docker's Website for more informations about it : https://www.docker.com/what-docker

# 1rst Step

Make sure your repositories are updated : 
```
sudo apt-get update
sudo apt-get upgrade
```
Also your distribution : 
```
sudo apt-get dist-upgrade
```
# Let install Docker

There are different manners to install Docker in your computer. By `apt-get` or other depending your Linux distribution. In my case I preffered following official Docker's install guide from their official Website to install it. There are a lot of tutorials for a lot of differents distribution.

Take a look here : https://docs.docker.com/engine/installation/linux/ubuntu/

In my case, I work on Ubuntu:16.04 Desktop

You can see all installation guide on the left corner of their web site : 
```
Get Docker --> Docker for Linux -->
```
## Pre-requisite

You can follow all these instructions from official website, or just follow mine (they are the same).

Install curl : 
```
sudo apt-get install curl linux-image-extra-$(uname -r) linux-image-extra-virtual
```
This is an extra package which allows Docker using the `aufs` storage drivers

Setup repository allowing `apt` using HTTPS : 
```
sudo apt-get install apt-transport-https ca-certificates
```
Add official Docker's GPG key : 
```
curl -fsSL https://yum.dockerproject.org/gpg | sudo apt-key add -
```
Verify the Key ID (You can check on their Website to make sure it's the good key ID) : 
```
apt-key fingerprint 58118E89F3A912897C070ADBF76221572C52609D
```
Now, add the stable version repository of Docker : 
```
sudo add-apt-repository "deb https://apt.dockerproject.org/repo/ubuntu-$(lsb_release -cs)main"
```
## Install Docker

Actually, you got the offical Docker's repository, make an update : 
```
sudo apt-get update
```
And now, install Docker : 
```
sudo apt-get -y install docker-engine
```
Docker has been installed from official sources, and is ready to use!

To upgrade Docker, just make : 
```
sudo apt-get update
sudo apt-get upgrade
```
Sometimes, and it will be upgraded automatically.

If you want to check your version, just type : 
```
sudo docker version
```
You must have something like : 
```
Client:
 Version:      1.13.0
 API version:  1.25
 Go version:   go1.7.3
 Git commit:   xxxxxxx
 Built:        Tue Jan 17 09:58:26 2017
 OS/Arch:      linux/amd64

Server:
 Version:      1.13.0
 API version:  1.25 (minimum version 1.12)
 Go version:   go1.7.3
 Git commit:   xxxxxxx
 Built:        Tue Jan 17 09:58:26 2017
 OS/Arch:      linux/amd64
 Experimental: false
```

## Post-installation Steps

### Running Docker on boot

For olders Ubuntu versions like 14.04, use `systemd` and `upstart` : 
```
sudo systemctl enable docker
```
To disable running Docker on boot : 
```
sudo systemctl disable docker
```
### Manage Docker as non-root user

If you want to manage Docker without typing `sudo` each time, just add a Docker group and add it to your user : 
```
sudo groupadd docker
sudo usermod -aG docker $USER
```
# Let make a Nginx container

As we saw previously, Docker runs containers based on your host's Kernel. But to run, a Container needs a base image of your distribution. In my case, i'm working on Ubuntu:16.04. Let check some Docker commands and watch what i'm talking about.

## Download a base image

First, we will check all ubuntu images available on official DockerHub : 
```
docker search ubuntu
```
We are interested by official ubuntu images : 
```
NAME                              DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
ubuntu                            Ubuntu is a Debian-based Linux operating s...   5464      [OK]       
```
Now, we will download our Ubuntu base image, which must be the same of our host's distribution : 
```
docker pull ubuntu:16.04
```
If you just type : 
```
docker pull ubuntu
```
You will download all docker ubuntu images version. But here, we don't need.

You can also download latest ubuntu version : 
```
docker pull ubuntu:latest
```
### Check other distribution

You can check all available images distribution, for example : 
```
docker search debian
docker search fedora
```
And so much more...

## Some Docker commands

Previously, we pulled an ubuntu image base, let watch it : 
```
docker images
```
You must have something like : 
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu              16.04               f49eec89601e        11 days ago         129 MB
```
Okay, well. But where are stored our images : 
```
docker info
```
```
Containers: 37
 Running: 0
 Paused: 0
 Stopped: 37
Images: 2
Server Version: 1.13.0
Storage Driver: aufs
 Root Dir: /var/lib/docker/aufs
 Backing Filesystem: extfs
 Dirs: 88
 Dirperm1 Supported: true
Logging Driver: json-file
Cgroup Driver: cgroupfs
```
Here, we can see that our images are stored in `/var/lib/docker/aufs`

If you want to get image details : 
```
docker inspect ubuntu:16.04
```
To remove an image : 
```
docker rmi ubuntu:16.04
```
You can type image ID or image NAME, as you wish.

## Run our 1rst container

Ok, we have a base image, we can now run our first container, with a terminal to interact inside : 
```
docker run -t -i ubuntu:16.04
```
`-t` means that we want a terminal inside our container, and `-i` allows us to connect on it by standard input (STDIN).

Here we are! You are using a terminal inside your container.

Now open a terminal on your host. We will see the docker processes running : 
```
docker ps
```
It shows you which container are running. You can see `NAME` column. This name is generated automatically by Docker, you can rename this process (still on your host terminal) typing : 
```
docker rename determined_bell docker-nginx
```
Here, `determined_bell` is the actual container's name. We renamed it `docker-nginx`.

Docker naturally works on NAT (Netword Address Translation). Your host can interact with the container naturally, without doing something. At the end of the nginx configuration, and after making the image commit, I will show you how to redirect Docker ports to your host ports when running Docker image. This way you will be able to interact with your container from outside.

To got the container IP from container : 
```
hostname -i
```
From your host : 
```
docker inspect --format "{{.NetworkSettings.IPAddress}}" docker-nginx
```
Here, `docker-nginx` is the name of our container we previously renamed.

## Install and Configure Nginx on your Container

You can build your Nginx server like previous tutorial, following all the instructions from : 

- <a href=https://github.com/pixhub/Desktop-Streaming-ffmpeg/wiki/Streaming-your-Desktop-on-your-own-Nginx-Server>Make your own Nginx server to stream on it.</href> 

- <a href=https://github.com/pixhub/Desktop-Streaming-ffmpeg/wiki/Stream-your-Desktop-in-HLS-and-watch-it-in-a-web-page>Configure Nginx with HLS, and watch your stream in a web page.</href>

### Be carefull, if you type `exit` on the container's terminal, nothing will be saved. To save a container, you must commit your container to save all the image changes you made.

Okay, Nginx is installed and configured? Let's make a commit to save your work and use it.

## Commit a Docker image

Why we need to commit. In fact, when you run your ubuntu base image, Docker runs it on read only. Every changes you made, are not really saved on it. But Docker mounts a superior layer on which you can write. That's the reason why we need to commit this layer. The ubuntu base image won't be properly modified, but the image we will create with our modifications is based on another image, the ubuntu base image.

Commit your work : 
```
docker commit nginx-docker nginx-docker
```
Here we commit the image name, with the same name. Now, just type `exit` on the container's terminal. On your host's terminal take a look on all the processes typing : 
```
docker ps -a
```
You can see that the container is down : 
```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                     PORTS               NAMES
5dfd3406f06a        docker-nginx        "/bin/bash"              5 hours ago         Exited (0) 5 hours ago                         determined_brattain
```
Now, let see our images : 
```
docker images
```
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
docker-nginx        latest              c53ca384f59c        9 days ago          531 MB
ubuntu              16.04               f49eec89601e        11 days ago         129 MB
```
What? 129MB + 531MB used? And each time I commit?

Absolutely not! Each time you commit your image, you will see the size, but understand that your last image is based on previous. So here, ubuntu size = 129MB and all your work = 402MB.
If you make another little change and commit it, you will see 129MB + 531MB + 531MB. But in fact, only 531MB are really used on your storage.

## Redirect Docker ports to host ports

To make others interact with your container, for example in local to let them viewing your Desktop Streaming in our case, you need to redirect your docker ports to your host. Like that, everyone could watch your strea by your web page, just typing your IP address and press play.

Nothing difficult in fact. You must add some parameters when running your image. In our case we need the ports : 1935 and 80. 
```
docker run -t -i -p 80:80 -p 1935:1935 docker-nginx
```
Understand : 
```
-p host_port:container_port
```
## Finally

You know how to use the powerfull tool which is Docker. We built our own Nginx server image. Enjoy!

Thank you for attending all these tutorials. It was a great moment and a great job doing this for you. I want to send a very big THANK YOU to `@Amine7536`, my Linux teacher for pushing me to make all this FFmpeg2nginx Project alone. I spent a lot of hours reading and teaching myself for a great result. So THANK YOU.

Best regards.

pixhub.