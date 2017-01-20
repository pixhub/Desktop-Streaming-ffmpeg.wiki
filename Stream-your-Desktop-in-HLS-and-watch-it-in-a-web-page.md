#How to stream your desktop on Nginx in HLS (HTTP Live Stream) and watch it in a web page

## 1st Step

Before continuing this wiki, make sure you followed last instructions about how to stream your desktop on your own Nginx Server. If don't, just take a look <a href=https://github.com/pixhub/Desktop-Streaming-ffmpeg/wiki/Streaming-your-Desktop-on-your-own-Nginx-Server>here</href>.

## 2nd Step

How HLS works... in HLS, you make little video fragments, which are listed in a file usually called `index.m3u8`.

In this file are order listed the HLS fragment to make sure your player read them by order. It's totally transparent, you can't imagine that you're reading little video files of 5s placed end to end.

These fragments are stored on your server, in a directory. And when you stop streaming, all these files are removed automatically. Also, HLS don't store all the files since beginning, the 1rst file is removed after a certain time laps, and the 1rst file become the 2nd and so on...

The `index.m3u8` file is like a playlist in definitive.