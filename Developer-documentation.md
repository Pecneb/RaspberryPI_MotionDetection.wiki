
## Raspberry PI

### Raspberry PI 4

- Broadcom BCM2711, quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
- 2GB LPDDR4-3200 SDRAM
- 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE
- 2 USB 3.0 ports; 2 USB 2.0 ports.
- Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)
- 2 × micro-HDMI ports (up to 4kp60 supported)
- 2-lane MIPI DSI display port
- 2-lane MIPI CSI camera port
- 4-pole stereo audio and composite video port
- H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
- OpenGL ES 3.1, Vulkan 1.0

#### Operacios rendszer

> Raspberry PI OS / Raspbian

## Dependencies

- RPi.GPIO
    - `sudo pip install RPi.GPIO`

## Web felulet

**[Django](https://www.djangoproject.com/)**: Python alapu webserver framework

### Setting up the webserver: **[Tutorial](https://docs.djangoproject.com/en/3.2/intro/tutorial01/)**

 ``mkdir [project folder]``

 ``pip3 install django``

 ``django-admin startproject raspberrypi``

 ``cd raspberrypi``

 ``python3 manage.py startapp piSec``

