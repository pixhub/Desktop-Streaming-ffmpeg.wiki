#Get started with Docker

Docker is a Virtualisation Tool which interact directly with your Host's Kernel. With a usual Hypervisor like `VMware` or `Oracle VirtualBox` You must install an Operating System for each services you want. For example, I want to make a Web server and a stream server both using Nginx (or Apache2 and Nginx, as you want) and both separated. Usually you must install a Debian Server for your Web service, and another Debian Server for you Stream service. So if you cumulate operating system, your RAM is widely amputated, for each OS you need to Install.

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
In this case, each POS eats a lot of Random Acces Memory.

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