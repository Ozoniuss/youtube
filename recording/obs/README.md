# OBS

## System

| | |
|---|---|
| OBS | 33.1.0 (Flatpak, Flathub stable) |
| OBS plugins | Vertical Canvas 1.6.9 |
| Laptop | Lenovo Legion 5 Pro 16ACH6H |
| CPU | AMD Ryzen 7 5800H |
| GPU | NVIDIA GeForce RTX 3060 Laptop, driver 620.85.02 |
| RAM | 32 GB |
| OS | Fedora Linux 45 (Workstation Edition), kernel 7.3.11 |
| Desktop | GNOME 51.2, Wayland |

## Recording setups

All profiles: 30 fps, NV12, Rec. 709, partial range. Audio is the mic only (MOTU M2), mono, 48 kHz, track 1. Files are named `YYYY-MM-DD hh-mm-ss`.

| | Screen + camera | Screen only | Voice only |
|---|---|---|---|
| Profile | `recording and streaming` | `screen only` | `voice only` |
| Scene | `Coding` | `coding (screen only)` | `voice only` |
| Canvas and output | 2560x2520 | 2560x1440 | no video |
| Layout | screen 2560x1440 at 0,0; camera 1920x1080 at 0,1440 | screen 2560x1440 at 0,0 | none |
| Output mode | Simple | Simple | Advanced, Custom Output (FFmpeg) |
| Format | Hybrid MP4 (`.mp4`) | Hybrid MP4 (`.mp4`) | WAV (`.wav`) |
| Video encoder | NVENC H.264, preset P5 | NVENC H.264, preset P5 | none |
| Quality | Indistinguishable Quality, Large File Size | Indistinguishable Quality, Large File Size | uncompressed |
| Audio encoder | AAC, 160 kbps | AAC, 160 kbps | PCM 16-bit (`pcm_s16le`) |
| Folder | `~/youtube/advent-of-code` | `~/youtube/newpc` | `~/youtube/advent-of-code` |

Streaming (Vertical Canvas plugin):

- Scene: `Coding stream`
- Canvas: 1920x1080
- Layout: screen 1920x1080 at 0,0; camera 480x270 at 1416,24
- Output: YouTube RTMP, NVENC H.264, CBR 7000 kbps, preset P5

## Camera source

Point OBS's camera source at the C920 by its stable path (run with OBS closed):

```bash
obs_cfg=~/.var/app/com.obsproject.Studio/config/obs-studio
scene_file="$obs_cfg/basic/scenes/$(sed -n 's/^SceneCollectionFile=//p' "$obs_cfg/user.ini")"
sed -i 's#"device_id": *"/dev/video[0-9]*"#"device_id": "/dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920-video-index0"#' "$scene_file"
grep -o '"device_id": *"/dev/[^"]*"' "$scene_file"
```

## Recordings

### Split a stacked recording

Split a stacked OBS recording (2560x2520) into screen, camera and audio files next to the original:

```bash
in="$HOME/recording.mp4"
base="${in%.*}"
ffmpeg -i "$in" \
  -filter_complex "[0:v]split=2[a][b];[a]crop=2560:1440:0:0[screen];[b]crop=1920:1080:0:1440[cam]" \
  -map "[screen]" -c:v h264_nvenc -preset p7 -tune hq -rc vbr -cq 16 -b:v 0 "${base}_screen.mp4" \
  -map "[cam]"    -c:v h264_nvenc -preset p7 -tune hq -rc vbr -cq 16 -b:v 0 "${base}_cam.mp4" \
  -map 0:a -c:a copy "${base}_audio.m4a"
```

### Protect against crashes

Flush recordings to disk every 5s while recording, so a crash loses at most ~5s:

```bash
while sleep 5; do sync -f ~; done
```

Simulate a power loss: immediate reboot without syncing or unmounting (**save other work first**):

```bash
echo b | sudo tee /proc/sysrq-trigger
```

Fix a recording cut off by a crash: rebuild the index and drop the broken tail, no re-encoding:

```bash
in="$HOME/recording.mp4"
ffmpeg -i "$in" -c copy "${in%.*}_fixed.mp4"
```

## Camera stutter

Unresolved: every 3rd camera frame is a duplicate. It first showed up with the C920 and the MOTU M2 on the same USB 2.0 hub, but still happens with the C920 on a separate bus.

Find duplicated camera frames in a stacked recording, here 4:15 to 4:30 (values near 0 are repeats):

```bash
in="$HOME/recording.mp4"
ffmpeg -v error -ss 255 -i "$in" -t 15 -an \
  -vf "crop=1920:1080:0:1440,scale=480:-1,format=gray,tblend=all_mode=difference,signalstats,metadata=print:key=lavfi.signalstats.YAVG:file=cam.txt" \
  -f null -
paste -d' ' <(grep -o 'pts_time:[0-9.]*' cam.txt | cut -d: -f2) <(grep -o 'YAVG=[0-9.]*' cam.txt | cut -d= -f2) | awk '$2 < 0.05'
```
