#1rst Step

I'm using a Raspberry Pi 3 as Nginx Server, with a Debian LITE distribution.

NOTE : For this tutorial you'll need a Client and a Server.

Connect your Client to your Server with 'SSH' using the following command : 
```
ssh name@IP_server
```
You can register your server into `/etc/hosts`. In my case I use : 
```
ssh pixhub@raspi
```
You are now connected to your server by SSH. Make sure your repositories are updated, and make upgrade of your packages : 
```
sudo apt-get update
sudo apt-get upgrade
```
You can also upgrade your distribution : 
```
sudo apt-get dist-upgrade
```
###Install Nginx

For this part I totally followed `@arut` instructions to download and compile latest RTMP module from his git.

Connect into your Server with `SSH` : 
```
ssh name@IP_server
```
If you ever registered your Server in `/etc/hosts` like me you can use (in my case) : 
```
ssh pixhub@raspi
```

--- TO BE CONTINUED ---
