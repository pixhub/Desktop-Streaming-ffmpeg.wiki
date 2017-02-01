#Get started with Docker

Docker is a Virtualisation Tool which interact directly with your Host's Kernel. With a usual Hypervisor like `VMware` or `Oracle VirtualBox` You must install an Operating System for each services you want. For example, I want to make a Web server and a stream server both using Nginx (or Apache2 and Nginx, as you want) and both separated. Usually you must install a Debian Server for your Web service, and another Debian Server for your Stream service. So if you cumulate operating system, your RAM is widely amputated, for each OS you need to Install.

Docker works differently, it makes `Containers` to contain each services you need, which interact with your actual operating system, already installed in your computer.

###Take a look to that usual hyperviser schema : 
```
---------------HARDWARE---------------
----------------KERNEL----------------
--------------HYPERVISER--------------
|----OS-----||----OS-----||----OS----|
|           ||           ||          |
|   NGINX   ||  APACHE   ||  OTHER   |
|           ||           ||          |
|-----------||-----------||----------|
```
In this case, each OS eats a lot of Random Acces Memory.

###Now take a look to Docker : 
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

#1rst Step

Make sure your repositories are updated : 
```
sudo apt-get update
sudo apt-get upgrade
```
Also your distribution : 
```
sudo apt-get dist-upgrade
```
#Let install Docker

There are some maners to install Docker in your computer. By `apt-get` or other depending your Linux distribution. In my case I prefered to follow official Docker's install guide from their official Website to install it. There are a lot of tutorials for a lot of differents distribution.

Take a look here : https://docs.docker.com/engine/installation/linux/ubuntu/

In my case, I work on Ubuntu:16.04 Desktop

You can see all installation guide on the left corner of their web site : 
```
Get Docker --> Docker fo Linux -->
```
##Pre-requisite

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
##Install Docker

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

##Post-instalation Steps

###Running Docker on boot

For olders Ubuntu versions like 14.04, use `systemd` and `upstart` : 
```
sudo systemctl enable docker
```
To disable running Docker on boot : 
```
sudo systemctl disable docker
```
###Manage Docker as non-root user

If you want to manage Docker without typing `sudo` each time, just add a Docker group and add it to your user : 
```
sudo groupadd docker
sudo usermod -aG docker $USER
```
#Let make a Nginx container

As we saw previously, Docker runs containers based on your host's Kernel. But to run, a Container needs a base image of your distribution. In my case, i'm working on Ubuntu:16.04. Let check some Docker commands and watch what i'm talking about.

##Download a base image

1rst, we will check all ubuntu images available on official DockerHub : 
```
docker search ubuntu
```
We are intersted by official ubuntu images : 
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
###Check other distribution

You can check all available images distribution, for example : 
```
docker search debian
docker search fedora
```
And so much more...

##Run our first container

Now, we pulled an ubuntu image base, let watch it : 
```
docker images
```
You must have something like : 
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu              16.04               f49eec89601e        11 days ago         129 MB
```
Ok, well. But where are stored our images : 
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
Plugins: 
 Volume: local
 Network: bridge host macvlan null overlay
Swarm: inactive
Runtimes: runc
Default Runtime: runc
Init Binary: docker-init
containerd version: 03e5862ec0d8d3b3f750e19fca3ee367e13c090e
runc version: 2f7393a47307a16f8cee44a37b262e8b81021e3e
init version: 949e6fa
Security Options:
 apparmor
 seccomp
  Profile: default
Kernel Version: 4.4.0-53-generic
Operating System: Ubuntu 16.04.1 LTS
OSType: linux
Architecture: x86_64
CPUs: 8
Total Memory: 15.62 GiB
Name: MSI-Linux
ID: GCE7:HKXG:SZ7I:RTLT:MVBR:DWSN:SFUK:BKAK:QL35:PI2Y:NAU3:63OQ
Docker Root Dir: /var/lib/docker
Debug Mode (client): false
Debug Mode (server): false
Registry: https://index.docker.io/v1/
WARNING: No swap limit support
Experimental: false
Insecure Registries:
 127.0.0.0/8
Live Restore Enabled: false 
```


-----TO BE CONTINUED-----