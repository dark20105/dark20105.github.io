---
title: "使用mpv播放外挂音轨"
description: 
date: 2026-06-18T06:11:38+08:00
image: 
categories:
    - server
tags:
    - linux

math: false
draft: false

build:
    list: always    # Change to "never" to hide the page from the list
---

今天找到了K-ON的英配，但是使用VLC播放时，切换音轨一直不行，所以看上了mpv。

mpv播放外部音轨的方案参考来自[github discussions/14336](https://github.com/mpv-player/mpv/discussions/14336)

我的 shell cmd 如下：
```sh
 mpv K-ON\!\ 2009\ -\ EP01\ \[BD\ 1920x1080\ 23.976fps\ AVC-yuv420p10\ FLACx3\ Chap\]\ -\ mawen1250.mkv \
 --audio-file=K-ON\!\ 2009\ -\ EP01\ \[BD\ 1920x1080\ 23.976fps\ AVC-yuv420p10\ FLACx3\ Chap\]\ -\ mawen1250.mka
```
参数说明：
1. mpv 后接视频名称
2. `--audio-file=<audio file>` 指定外挂音频文件

直接按上述代码即可播放，打开后可以选择原有音轨和外部音轨：
![8f1d0ecc5cfedae6b8e0f757d9e278df.png](choose-audio-file.png)

打开后的命令行如下：
```sh
▶ mpv K-ON\!\ 2009\ -\ EP01\ \[BD\ 1920x1080\ 23.976fps\ AVC-yuv420p10\ FLACx3\ Chap\]\ -\ mawen1250.mkv --audio-file=K-ON\!\ 2009\ -\ EP01\ \[BD\ 1920x1080\ 23.976fps\ AVC-yuv420p10\ FLACx3\ Chap\]\ -\ mawen1250.mka
client removed during hook handling
● Video  --vid=1  --vlang=jpn  (h264 1920x1080 23.976 fps) [default]
○ Audio  --aid=1  --alang=jpn  'オリジナル音声' (flac 2ch 48000 Hz) [default]
○ Audio  --aid=2  --alang=jpn  'キャストコメンタリー' (flac 2ch 48000 Hz)
○ Audio  --aid=3  --alang=jpn  'スタッフコメンタリー' (flac 2ch 48000 Hz)
● Audio  --aid=4  --alang=eng  'mka' (ac3 2ch 48000 Hz) [default external]
○ Audio  --aid=5  --alang=chi  'Cantonese TVB' (flac 2ch 48000 Hz) [external]
○ Audio  --aid=6  --alang=chi  'Cantonese Animax' (aac 2ch 48000 Hz) [external]
○ Audio  --aid=7  --alang=chi  'Mandarin' (aac 2ch 44100 Hz) [external]
○ Subs   --sid=1  --slang=eng  'mka' (hdmv_pgs_subtitle) [default external]
○ Subs   --sid=2  --slang=jpn  'mka' (hdmv_pgs_subtitle) [external]
○ Subs   --sid=3  --slang=chi  'mka' (hdmv_pgs_subtitle) [external]
○ Subs   --sid=4  --slang=chi  'mka' (hdmv_pgs_subtitle) [external]
AO: [pipewire] 48000Hz stereo 2ch floatp
VO: [gpu] 1920x1080 yuv420p10
Track switched:
 ● Video  --vid=1  --vlang=jpn  (h264 [High 10] 1920x1080 23.976 fps) [default]
 ○ Audio  --aid=1  --alang=jpn  'オリジナル音声' (flac 2ch 48000 Hz) [default]
 ○ Audio  --aid=2  --alang=jpn  'キャストコメンタリー' (flac 2ch 48000 Hz)
 ○ Audio  --aid=3  --alang=jpn  'スタッフコメンタリー' (flac 2ch 48000 Hz)
 ○ Audio  --aid=4  --alang=eng  'mka' (ac3 2ch 48000 Hz) [default external]
 ○ Audio  --aid=5  --alang=chi  'Cantonese TVB' (flac 2ch 48000 Hz) [external]
 ○ Audio  --aid=6  --alang=chi  'Cantonese Animax' (aac 2ch 48000 Hz) [external]
 ○ Audio  --aid=7  --alang=chi  'Mandarin' (aac 2ch 44100 Hz) [external]
 ○ Subs   --sid=1  --slang=eng  'mka' (hdmv_pgs_subtitle) [default external]
 ○ Subs   --sid=2  --slang=jpn  'mka' (hdmv_pgs_subtitle) [external]
 ○ Subs   --sid=3  --slang=chi  'mka' (hdmv_pgs_subtitle) [external]
 ○ Subs   --sid=4  --slang=chi  'mka' (hdmv_pgs_subtitle) [external]
(Paused) V: 00:00:00 / 00:24:11 (0%) Cache: 232s/116MB
Exiting... (Quit)
```
打开后已经默认切换到外部音轨`● Audio  --aid=4  --alang=eng  'mka' (ac3 2ch 48000 Hz) [default external]`。
