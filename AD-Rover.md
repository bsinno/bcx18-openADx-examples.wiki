## Install ros-kinetic
https://www.ros.org

## Navio2
https://docs.emlid.com/navio2/common/dev/navio-repository-cloning/

Use pwm for driving ~/Navio/../Servo.py or .cpp

Signal for
	steering servo: 0 (RC Output 1)
	motor controller: 1 (RC Output 2)
	(White cable is always on top)

Servo Signals
1000 ms Neg
1500 ms Neutral
2000 ms Pos


## 3D Camera: Orbbec Astra
http://wiki.ros.org/astra_camera

roslaunch astra_launch astrapro.launch

http://wiki.ros.org/usb_cam
rosrun usb_cam (?)

## Boards
### NAVIO BOARD

pi@navio (Debian RT Kernel)
pw:
bcx2018

LAN
10.0.126.16
WLAN
10.0.126.17

### ORBBEC BOARD

bcx@ad-rover (Ubuntu) (ros astra node only works with ubuntu) 
pw:
bcx2018

LAN
10.0.126.18
WLAN
10.0.126.19

- Power supply via power banks
- Rover has own akku for steering and driving

-> Try to load if not in use