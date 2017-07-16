Since HTML5 only supports streaming of mp4 and webm files, you may need to convert some of your videos. [ffmpeg](https://ffmpeg.org/) is a great tool for this, and provides a simple way to convert your videos from your terminal.

## mkv to mp4

mkv may not be supported by HTML5, but it is really easy to convert it to mp4. Suppose you download `somevideo.mkv`, you can convert it like this:

```
ffmpeg -i somevideo.mkv -vcodec copy somevideo.mp4
```

What the vcodec flag does is, skip the video encoding and just dump the video as it is into the mp4 container. Encoding is not needed for mkv files, therefore this process is very fast.

## Hardcode subtitles

You can convert a video AND hardcode subs with a single command. if you have a `myvideo.mkv` with a subtitles file `myvideo.srt` you can use:

```
ffmpeg -i myvideo.mkv -vf subtitles=myvideo.srt myvideo.mp4
```
Notice that you can't dump the video as it is anymore. To hardcode the subs encoding is needed. This may take a while. You can also use this command to hardcode subs without converting.

## Scale videos

Scaling videos is similar to hardcoding subs. For example if you wanted to upscale your video to 1280x720 you could do this:

```
ffmpeg -i myvideo.mp4 -vf scale=1280:720 myvideo1280x720.mp4
```

## Video compression

To reduce your video's file size, it is not enough to down scale the video, you need to reduce the bitrate as well. If you wanted to downscale your video to 1280x720 and reduce bitrate to 1024k you could do this:

```
ffmpeg -i myvideo.mp4 -s 1280x720 -b:v 1024k mycompressedvideo.mp4
```

## Converting multiple files

Suppose now that you downloaded a whole folder of mkv videos. Using any of the previous commands for every video is a boring and menial task. In bash, you can use a single for loop to convert every file.

```
for i in *mkv; do ffmpeg -i "$i" -vcodec copy "${i%.mkv}.mp4"; done
```

This loop takes every single mkv file and converts it to mp4 using the same name of the input file and adding the appropriate extension. 