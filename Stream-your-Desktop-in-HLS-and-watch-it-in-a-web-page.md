#How to stream your desktop on Nginx in HLS (HTTP Live Stream) and watch it in a web page

##1st Step

Before continuing this wiki, make sure you followed last instructions about how to stream your desktop on your own Nginx Server. If don't, just take a look <a href=https://github.com/pixhub/Desktop-Streaming-ffmpeg/wiki/Streaming-your-Desktop-on-your-own-Nginx-Server>here</href>.

##2nd Step

How HLS works... in HLS, you make little video fragments, which are listed in a file usually called `index.m3u8`.

In this file are order listed the HLS fragment to make sure your player read them by order. It's totally transparent, you can't imagine that you're reading little video files of 5s placed end to end.

These fragments are stored on your server, in a directory. And when you stop streaming, all these files are removed automatically. Also, HLS don't store all the files since beginning, the 1rst file is removed after a certain time laps, and the 1rst file become the 2nd and so on...

The `index.m3u8` file is like a playlist in definitive.
u can adjust this playlist to store 30 seconds of video, in fragments àf 5 seconds for example. You can adjust these parameters very easylly. I'll show you that in a little moment.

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

If don't : 
```
sudo chmod -R 755 HLS
```
If you want to store your streamings and make a little VOD (Video On Demand) service you must open all rights to that directory : 
```
sudo chmod -R 777 video_recordings
```
##Let start HLS configuration

