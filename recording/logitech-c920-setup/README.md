# Logitech C920 PRO HD Webcam

## Install tools

```bash
sudo dnf install v4l-utils guvcview
sudo dnf install qv4l2
```

## Image settings

### Settings script

```bash
#!/usr/bin/env bash
set -e

DEVICE=/dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920-video-index0

v4l2-ctl -d "$DEVICE" \
    -c auto_exposure=1 \
    -c exposure_dynamic_framerate=0 \
    -c white_balance_automatic=0 \
    -c focus_automatic_continuous=0

v4l2-ctl -d "$DEVICE" \
    -c brightness=128 \
    -c contrast=128 \
    -c saturation=128 \
    -c gain=25 \
    -c power_line_frequency=1 \
    -c white_balance_temperature=3900 \
    -c sharpness=100 \
    -c backlight_compensation=0 \
    -c exposure_time_absolute=156 \
    -c focus_absolute=30 \
    -c zoom_absolute=100
```

### Test

```bash
qv4l2 -d /dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920-video-index0
v4l2-ctl -d /dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920-video-index0 --list-ctrls-menus
```
