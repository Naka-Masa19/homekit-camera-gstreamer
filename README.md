# HomeKit Camera GStreamer

[日本語](https://github.com/Naka-Masa19/homekit-camera-gstreamer/blob/main/README.ja.md)

[![Tests](https://github.com/Naka-Masa19/homekit-camera-gstreamer/actions/workflows/tests.yml/badge.svg)](https://github.com/Naka-Masa19/homekit-camera-gstreamer/actions/workflows/tests.yml)
[![Lint](https://github.com/Naka-Masa19/homekit-camera-gstreamer/actions/workflows/lint.yml/badge.svg)](https://github.com/Naka-Masa19/homekit-camera-gstreamer/actions/workflows/lint.yml)

This Python library exposes GStreamer video sources as HomeKit cameras in Apple Home.

It can use Raspberry Pi Camera Modules, USB/webcams, PipeWire, and network streams as inputs. It automatically selects a supported encoder and lets multiple Apple devices view the video simultaneously.

---
[Sample programs](https://github.com/Naka-Masa19/homekit-camera-gstreamer/tree/main/examples)\
[Wiki](https://github.com/Naka-Masa19/homekit-camera-gstreamer/wiki)

## Features
- Supports multiple simultaneous streams
  - Streams can be served to multiple devices at the same time.
  - An input source that supports simultaneous use by multiple clients is required, such as PipeWire or a network stream.
- Supports nearly every source supported by GStreamer
  - PipeWire
  - USB/webcams
  - Raspberry Pi Camera Modules
  - Screen capture (macOS / Windows; Wayland not yet supported)
  - Network streams
  - Files
  - etc.
- Automatic H.264 encoder selection (`encodebin`)
  - `openh264enc`
  - `v4l2h264enc`
  - `vtenc_h264`
  - etc.
- Dynamic resolution changes while streaming
  - The resolution can be changed during streaming in response to requests from HomeKit.

## Requirements
### Python
- Version 3.11 or later
### GStreamer
- Version 1.22.0 or later
- Plugins: Good Plugins and Bad Plugins

## Tested Environments
- Raspberry Pi
  - Model: Raspberry Pi 3 Model B Plus
  - OS: Ubuntu Server 26.04 LTS
  - Kernel: 7.0.0-1016-raspi
  - Source: PipeWire
  - Camera: Raspberry Pi Camera Module 2 (IMX219)
  - Python: 3.14.4
  - GStreamer: 1.28.2
  - Encoder: `v4l2h264enc`
- PC
  - OS: Fedora Linux 45 (Workstation Edition)
  - Source: PipeWire
  - Camera: MJPEG camera
  - Python: 3.15.0
  - GStreamer: 1.28.8
  - Encoder: `openh264enc`

## Installation
### Debian / Ubuntu / Raspberry Pi OS
```bash
sudo apt update
sudo apt install python3-pip python3-gst-1.0 gstreamer1.0-plugins-good gstreamer1.0-plugins-bad
pip3 install -U homekit-camera-gstreamer --break-system-packages
```
### Fedora
```bash
sudo dnf install python3-pip python3-gstreamer1 gstreamer1-plugins-good gstreamer1-plugins-bad-free gstreamer1-plugin-openh264
pip3 install -U homekit-camera-gstreamer
```
### macOS / Windows
``` zsh
pip3 install -U homekit-camera-gstreamer
```

> The GStreamer will be downloaded automatically from [PyPI](https://pypi.org/project/gstreamer-meta/). The first startup may take some time.

## Sharing a Camera Source (Optional)
When streaming simultaneously to multiple HomeKit clients from a camera connected directly to the server (such as a USB camera, built-in camera, or Raspberry Pi Camera Module), the camera must support simultaneous access. Use the following method for each operating system:

| Linux | macOS | Windows |
|---|---|---|
| PipeWire | Built-in OS feature | [Windows 11, version 24H2 or later](https://support.microsoft.com/en-us/windows/hardware/camera/manage-cameras-with-camera-settings-in-windows-11#advanced-camera-options) |

## Configuration Example (Camera via PipeWire)

### 1. Install PipeWire
```bash
sudo apt install pipewire wireplumber gstreamer1.0-pipewire
```

> Cameras that use libcamera, such as Raspberry Pi Camera Modules, also require the following packages:
>
> ```bash
> sudo apt install libspa-0.2-libcamera libcamera-ipa
> ```
>
> If `libspa-0.2-libcamera` is not available in your environment, try the following instead:
>
> ```bash
> sudo apt install pipewire-libcamera libcamera-ipa
> ```

### 2. Set the Default Camera
```bash
wpctl status
wpctl set-default [camera ID]
```

> Replace `[camera ID]` with the ID shown under `Sources` in the output of `wpctl status`.

### 3. Run
Choose the sample that matches the aspect ratio of the camera you want to use, and save it as `camera.py`. You can check the available resolutions and aspect ratios of your camera with `python3 -m gst_camera`.

[Sample code for 16:9 cameras](https://github.com/Naka-Masa19/homekit-camera-gstreamer/blob/main/examples/pipewire-16-9.py)

- General-purpose cameras and Raspberry Pi Camera Module 3, among others

[Sample code for 4:3 cameras](https://github.com/Naka-Masa19/homekit-camera-gstreamer/blob/main/examples/pipewire-4-3.py)

- Raspberry Pi Camera Module 1 / 2, among others

Run the saved file:

```bash
python3 camera.py
```

> Depending on the environment, `pipewiresrc` may select a low resolution, a narrow field of view, or an unintended format. Update `source` in the sample code as needed to match your camera. In particular, colors may not display correctly and the field of view may be narrow with Raspberry Pi Camera Modules.

### 4. Register as a Service
Place a file with the following contents at `~/.config/systemd/user/homekit-camera.service`:

```ini
[Unit]
Description=HomeKit camera daemon
Wants=pipewire.service
After=pipewire.service network-online.target

[Service]
ExecStart=/usr/bin/python3 /home/USER/camera.py
Restart=on-failure
#WorkingDirectory=/home/USER/HomeKit

[Install]
WantedBy=default.target
```

> Update the path in `ExecStart` to match where you installed the program.

Test the service:

```bash
systemctl --user start homekit-camera.service
systemctl --user status homekit-camera.service
journalctl --user -f -u homekit-camera.service
```

Enable the service:

```bash
loginctl enable-linger $USER
systemctl --user enable --now homekit-camera.service
```

## License

This project is released under the [Apache License 2.0](LICENSE). For third-party license notices included with the sample code, see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
