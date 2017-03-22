# Get started with Desktop2ffmpeg

FFMPEG is a powerfull tool for encoding / decoding videos in a lot of formats, and a large video and audio codec choices.
In this tutorial I'll show you how to make your desktop videos to make video tutorials with sound and microphone for example, or video games videos.

## 1rst Step

Make sure your repositories are updated : 

```
sudo apt-get update
sudo apt-get upgrade
```

You can also update your distribution : 

```sudo apt-get dist-upgrade```

It's time to install ffmpeg to make videos of your desktop : 

```sudo apt-get install ffmpeg```

## 2nd Step

Before using the `desktop2ffmpeg.sh` script, it's important to understand how ffmpeg works.
I invite you to read the ffmpeg manual using : 

```man ffmpeg```

To see all supported formats by ffmpeg : 

```ffmpeg -formats```

To see all supported codecs by ffmpeg : 

```ffmpeg -codecs```

You can also show all filters supported by ffmpeg to modify a flow content like resolution, track's volume and else : 

```ffmpeg -filters```

The official website can get you a lot of precious informations about formats, codecs and filters : 

- https://ffmpeg.org/ffmpeg-formats.html

- https://ffmpeg.org/ffmpeg-codecs.html

- https://ffmpeg.org/ffmpeg-filters.html

Also about devices like `pulse` and his proxy role : 

- https://ffmpeg.org/ffmpeg-devices.html

## Let start with ffmpeg to make a video of your desktop

In my case, I use a 1920x1080 desktop resolution. You must adjust this parameter to your actual configuration. Let make a little video and I'll explain all the options I used to do it : 

```
ffmpeg -f x11grab -s 1920x1080 -r 30 -i :0.0 -f alsa -i pulse -vcodec libx264 /home/pixhub/Videos/myvideo.mpg
```
You must press `Q` to stop the video.

### Explanation

- `-f` option force the input format, and `x11grab` is to capture your desktop for the video.

- `-s` is the size option, in our case, the screen resolution.

- `-r` option is the framerate. I chosen `30` frame per second.

- `-i` is an input option for the `x11grab`. `:0.0` says that i want to capture all my screen, and not only a little part. You can make with `:100.200` or something else to see.

- `-f alsa` is to force the sound format as `alsa`.

- `-i pulse` here is our Proxy.

- `-vcodec` option is the video codec used. `libx264` is a MPEG4 codec supported by RTMP to make Streams on Twitch or a Nginx Stream Server for example.

And finally, the path where I want the video to be saved, the video name, and the file extension.

Let see the content of our video : 
```
ffprobe /home/pixhub/Videos/myvideo.mpg
```
With `ffprobe` you can detail a video content. It shows you the Video and Sound Streams, subtitles and more. 
You can see that the video stream is in `h264` and the audio stream in `mp2`
It's usefull if you want to encode videos. I told you, `ffmpeg` is a powerfull tool.

## Finally

Now you know how to make videos of your Xserver (or Desktop).
In another tutorial I'll show you how to Stream your Desktop on Twitch.

Thank you for attending this tutorial.

Best regards.

pixhub.