# Editing

## System

| | |
|---|---|
| Editor | DaVinci Resolve Studio 21.2.1 |
| CPU | AMD Ryzen 7 7800X3D |
| GPU | NVIDIA GeForce RTX 4080 SUPER, driver 610.88 |
| RAM | 32 GB |
| OS | Windows 11 Pro 26H2 |


## Output (coding)

| | |
|---|---|
| Resolution | 2560x1440 |
| Frame rate | 30 fps |
| Format | QuickTime (`.mov`) |
| Video | H.264 High, NVENC, 8-bit 4:2:0, Rec. 709, ~25-30 Mbps |
| Audio | AAC, 320 kbps, stereo, 48 kHz |


## Layout

Everything is in `C:\Users\Jamal Juan\Desktop\youtube`:

```
youtube\
├── advent-of-code\
│   ├── 2018\07\           raw footage, one folder per day
│   ├── 2026\00, 11, 12\
│   ├── contest-review\    raw footage
│   ├── dryruns\           test recordings
│   └── *.png, *.gif, ...  memes and images
├── davinci\               final renders, thumbnails
│   ├── .gallery\          Resolve stills
│   ├── CacheClip\         Resolve cache
│   └── Resolve Project Backups\
├── models\                speech-to-text model
├── music\
├── scripts\
└── sfx\
```

Resolve projects are in Resolve's own library, not here. `Desktop\youtubeprojects` has one folder per project, nearly all empty.

### Models

| Model | |
|---|---|
| `ggml-large-v3.bin` | Whisper large-v3 |

## Scripts

In `youtube\scripts`. The marker scripts create a script that you then run in Resolve, under Workspace > Scripts.

| Script | |
|---|---|
| `transcribe.ps1` | transcribe a recording with Whisper large-v3 |
| `merge-transcripts.ps1` | merge a day's transcripts into `transcript.txt` |
| `discover chapters prompt.txt` | AI prompt that turns transcripts into `discovered chapters.txt` |
| `add discovered chapters.ps1` | add `discovered chapters.txt` as markers on video clips |
| `update-resolve-markers.ps1` | add transcripts as markers on audio clips, replacing its old ones |
| `update-resolve-markers v2.ps1` | same, but never deletes markers |
| `Generate Only New Transcripts.ps1` | same as v2, but skips clips that already have markers |
| `transcript-to-markers.ps1` | convert a transcript to an EDL of timeline markers |
| `split-video.ps1`, `split-folder.ps1` | split recordings into screen, camera and audio |
