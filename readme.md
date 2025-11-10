# Correr Gscam ROS2 Humble


## buildea docker 

docker build --pull --no-cache --build-arg TARGET_ROS_DISTRO=humble --tag gscam2:humble 

### Correr docker 

docker run --rm -it --name gscam2   --network host   -e ROS_DOMAIN_ID=1  -v /root/gscam_ws/:/ws   gscam2:humble /bin/bash

## Definir la canaleta para gscam2
export GSCAM_CONFIG='udpsrc port=5600 \
  caps="application/x-rtp, media=video, encoding-name=H264, clock-rate=90000, payload=96" ! \
  rtpjitterbuffer latency=120 drop-on-late=true ! \
  rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! \
  video/x-raw,format=BGR ! appsink name=appsink'

# 3.2 Correr gscam2
ros2 run gscam2 gscam_main 

### First bash

 docker run --rm -it --name gscam2 --network host -e ROS_DOMAIN_ID=1  -v /root/gscam_ws/:/ws   gscam2:humble /bin/bash

## Second bash

docker exec -it gscam2 /bin/bash