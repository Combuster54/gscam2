sudo apt install -y gstreamer1.0-tools \
    gstreamer1.0-plugins-base \
    gstreamer1.0-plugins-good \
    gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly \
    gstreamer1.0-libav

export GST_PLUGIN_PATH="/usr/lib/aarch64-linux-gnu/gstreamer-1.0:/usr/lib/aarch64-linux-gnu/tegra:${GST_PLUGIN_PATH:-}"

export LD_LIBRARY_PATH="/usr/lib/aarch64-linux-gnu/tegra:/usr/lib/aarch64-linux-gnu:${LD_LIBRARY_PATH:-}"

# 1st Pipeline
## Server 

gst-launch-1.0 -v \
  udpsrc address=230.1.1.1 port=1720 auto-multicast=true multicast-iface=wlan0 \
    caps="application/x-rtp, media=video, encoding-name=H264, clock-rate=90000, payload=96" ! \
  queue ! \
  udpsink host=192.168.1.100 port=5600 sync=false async=false

# host cable LAN -> 192.168.123.222
# host wifi      -> 192.168.1.100

gst-launch-1.0 -v \
  udpsrc address=230.1.1.1 port=1720 auto-multicast=true multicast-iface=wlan0 \
    caps="application/x-rtp, media=video, encoding-name=H264, clock-rate=90000, payload=96" ! \
  queue ! \
  udpsink host=192.168.123.222 port=5600 sync=false async=false

## Receptor

gst-launch-1.0 -v \
  udpsrc port=5600 \
    caps="application/x-rtp, media=video, encoding-name=H264, clock-rate=90000, payload=96" ! \
  rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! autovideosink sync=false

### Visualiza only hexa has a client 

gst-launch-1.0 -v   udpsrc port=5600   caps="application/x-rtp, media=video, encoding-name=H264, clock-rate=90000, payload=96" !   queue ! identity silent=false dump=true ! fakesink sync=false


###############################
# nuevo

gst-launch-1.0 -v   udpsrc port=5600     caps="application/x-rtp,media=video,encoding-name=H264,clock-rate=90000,payload=96" !  rtph264depay ! h264parse config-interval=-1 ! avdec_h264 ! videoconvert !   video/x-raw,format=RGB,width=1280,height=720,framerate=30/1 !   rtpvrawpay mtu=1200 pt=96 !   udpsink host=127.0.0.1 port=7000 sync=false async=false


gst-launch-1.0 -v   udpsrc port=7000     caps="application/x-rtp,media=video,encoding-name=RAW,clock-rate=90000,payload=96,sampling=RGB,depth=8,width=1280,height=720"!   rtpvrawdepay ! videoconvert ! autovideosink sync=false