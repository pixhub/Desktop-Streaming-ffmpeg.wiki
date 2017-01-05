# How to make a Stream of your Desktop on `Twitch.com`

##1rst Step

To understand this part, make sure you read the previous tutorial about how to make videos of your desktop with `ffmpeg`. If you don't, just take a moment to understand the input options of `fmmpeg` before continuing this tutorial.

###Here we go

Previously, i shown you how to make a desktop video, and all the input options I used to make it. Now, we need to put output options to adapt our desktop video into a supported format by `RTMP` (Real Time Media Protocol) to Stream on `Twitch.com`.

`RTMP` uses `flv` (Flash Video) video format, and `mp3` audio format. Actually the configuration we need to make is something like : 
```
DESKTOP----INPUT---->PULSE>----OUTPUT---->TWITCH
