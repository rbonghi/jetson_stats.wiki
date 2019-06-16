# Start
The jtop start with this command:
```console
nvidia@tegra-ubuntu:~$ sudo jtop
```
other information are available with after run the help:
```console
nvidia@tegra-ubuntu:~$ sudo jtop --help
usage: jtop.py [-h] [-r REFRESH] [--page PAGE]

jtop is system monitoring utility that runs on the terminal

optional arguments:
  -h, --help   show this help message and exit
  -r REFRESH   refresh interval
  --page PAGE  Open fix page
```

# Controls

To control the your NVIDIA Jetson are available this keyboard commands:
* **a** Start/Stop jetson_clocks service (Note: jetson_clocks start only after 60s from up time)
* **e** Enable/Disable jetson_clocks on board boot
* **+** and **-** Increase and decrease the NVPmodel

# Pages

**jtop** have four different pages to control your NVIDIA Jetson:
1. **ALL** Are collected all information about your board: CPUs status, Memory, *GPU*, disk, fan and all status about jetson_clocks, NVPmodel and other
2. **GPU** A real time GPU history about your NVIDIA Jetson
3. **CTRL** You can control the status of you
4. **INFO**

More details are written below

## **ALL**

![jtop](images/jtop_xavier.png)

Are collected all information about your board:
* CPUs status
* Memory
* *GPU*
* disk
* fan
* jetson_clocks
* NVPmodel (if present in your board)
* Voltages
* Power

![jtop](images/jtop_nano.png)

## **GPU**

A real time GPU history about your NVIDIA Jetson. From this page you can monitor the status of your board in the last 10seconds

![jtop](images/jtop_gpu.png)

## **CTRL**

From this page you can control your board, know and change the status of:
* **jetson_clocks** service
* change the state of your **NVPmodel**
* Read the actual speed the FAN installed in your board

![jtop](images/jtop_ctrl.png)

## **INFO**

From this page are available all informations from your NVIDIA Jetson regardings:
* Jetpack
* Hardware
* Libraries
  * CUDA
  * Visionworks
  * OpenCV
  * cuDNN
* Hostname
* host interfaces

![jtop](images/jtop_info.png)

