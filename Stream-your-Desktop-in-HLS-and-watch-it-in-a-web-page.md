#How to stream your desktop on Nginx in HLS (HTTP Live Stream) and watch it in a web page

##1st Step

Before continuing this wiki, make sure you followed previous instructions about how to stream your desktop on your own Nginx Server. If not, just take a look <a href=https://github.com/pixhub/Desktop-Streaming-ffmpeg/wiki/Streaming-your-Desktop-on-your-own-Nginx-Server>here</href>.

##2nd Step

How HLS works... With HLS, you make little video fragments, which are listed in a file usually called `index.m3u8`.

In this file are order listed the HLS fragments to make sure your player read them by order. It's totally transparent, you can't imagine that you're reading little video files of 5 seconds placed one after another.

These fragments are stored on your server, in a directory. And when you stop streaming, all these files are removed automatically. Also, HLS does not store all the files since beginning, the 1rst file is removed after a certain time laps, and the 1rst file becomes the 2nd and so on...

The `index.m3u8` file is like a playlist in definitive.
You can adjust this playlist to store 30 seconds of video, in fragments of 5 seconds for example. You can adjust these parameters very easilly. I'll show you that in a little moment.

###Create HLS directory

We need to create a directory to store these fragments to read them, in `my case, I created a directory in my root : 

```
cd /
sudo mkdir HLS
sudo mkdir HLS/live
sudo mkdir video_recordings
```
Why I created a `live` sub-directory? Because this is the name of my Stream application in `nginx.conf`. Remember, previously we ran our stream in `rtmp://server_IP:1935/live`. You can got a lot of streaming applications to make more than one stream at the same time. You'll understand just after looking at `nginx.conf` file.

Make sure the new directories got 755 rights typing a `ls -l` command.

If not : 
```
sudo chmod -R 755 HLS
```
If you want to store your streamings and make a little VOD (Video On Demand) service you must give all rights to that directory : 
```
sudo chmod -R 777 video_recordings
```
##Let start HLS configuration

Place this configuration in your `nginx.conf` file, and i will explain you some things about what I did. I use `vim` but you can also use `nano` : 
```
cd /usr/local/nginx/conf
sudo vim nginx.conf
```
Replace all with this configuration : 
```
#user  nobody;
worker_processes  1;

error_log  logs/error.log debug;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    server {	
        listen       80;
	server_name localhost;

	location /live {
			types {
				application/vnd.apple.mpegurl m3u8;
			}
			alias /HLS/live;
			add_header Cache-Control no-cache;
		}

	location / {
		root	html;
		index	index1.html;
	}
}
}
   
rtmp {
	server {
		listen 1935;
		allow play all;
		ping 30s;
		notify_method get;
		application live {
			allow play all;
			live on;
			record off;
			#record all;
			#record_path /video_recordings;
			#record_unique on;
			hls on;
			hls_nested on;
			hls_path /HLS/live;
			hls_fragment 5;
			hls_playlist_length 30;
			#deny play all;
		}
		application vod {
			play /video_recordings;
		}
	}
}
```
###HTTP part explanation

For now, we are interested on the HTTP part, and principally on locations : 
```
http {
    include       mime.types;
    default_type  application/octet-stream;

    server {	
        listen       80;
	server_name localhost;

	location /live {
			types {
				application/vnd.apple.mpegurl m3u8;
			}
			alias /HLS/live;
			add_header Cache-Control no-cache;
		}

	location / {
		root	html;
		index	index1.html;
	}
}
}
```
Here, we are talking about the HTTP part, or Web part...

`listen 80` means that your web pages are reachable through the native HTTP port, so 80 (You can modify that port but I advise you not to).

`Location /live` and `alias /HLS/live` means that when you want to reach your `index.m3u8` file to pull the stream into your HTML code typing `http://IP-server/live/index.m3u8`, the alias provides the shortcut to `/HLS/live`.

`Location /` means that when typing `http://IP-server` into your web browser, you reach your index web page (understand your root page...) which is `index1.html` in my case, through `/usr/local/nginx/html/`.

###RTMP part explanation

```
rtmp {
    server {
        listen 1935;
        allow play all;
        ping 30s;
        notify_method get;
        application live {
            allow play all;
            live on;
            record off;
            #record all;
            #record_path /video_recordings;
            #record_unique on;
            hls on;
            hls_nested on;
            hls_path /HLS/live;
            hls_fragment 5;
            hls_playlist_length 30;
            #deny play all;
        }
        application vod {
            play /video_recordings;
        }
    }
}
```
This part talk about the RTMP-module provided by `@arut` (Thank to him)

`listen 1935` means that that the RTMP port to Stream is the native RTMP port (1935 so...). That's the port you'll use to pull your Streams into your server (Just like previous tutorial).

You can check https://github.com/arut/nginx-rtmp-module/wiki/Directives for more information about HLS and all available options. I think it's the best way to understand the rest of `nginx.conf`.





---TO BE CONTINUED---