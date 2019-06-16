This is a service to control the clock in your NVIDIA Jetson without run the function `~/jetson_clock.sh`. The command to control this service are:
* [Start](#start)
* [Stop](#stop)
* [Enable](#enable-service)
* [Disable](#disable-service)

Same controls are available from [jtop](jtop) in **CTRL** page:

![CTRL](images/jtop_ctrl.png)

# Start
The jetson_performance start with this command:
```bash
nvidia@tegra-ubuntu:~$ sudo service jetson_performance start
```
_For all release before the **L4T 28.1** this script start after 60s from boot_

In according with the reference "[jetson_clock.sh 1 minute delay](https://devtalk.nvidia.com/default/topic/1027388/jetson-tx2/jetson_clock-sh-1-minute-delay/)". This is equivalent 

# Enable service
Turns the service on, on the next reboot or on the next start event. It persists after reboot.
```bash
nvidia@tegra-ubuntu:~$ sudo systemctl enable jetson_performance.service
```
# Disable service
Turns the service off on the next reboot or on the next stop event. It persists after reboot.
```bash
nvidia@tegra-ubuntu:~$ sudo systemctl disable jetson_performance.service
```