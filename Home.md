This repository contain scripts to know the status of your NVIDIA Jetson without find the informations in your board.

![jtop](images/jtop.gif)

This package install different scripts, services, and environment variables.

scripts:
* [**jtop**][jtop] - It is a system monitoring utility that runs on the terminal and see and control realtime the status of your  [NVIDIA Jetson][NVIDIA Jetson]. CPU, RAM, GPU status and frequency and other...
* [**jetson_config**][jetson_config] - the docker bridge for nvidia jetson board
* [**jetson_release**][jetson_release] - Show NVIDIA Jetpack, board details and information about your [NVIDIA Jetson][NVIDIA Jetson]
* [**jetson_swap**][jetson_swap] - Enable/Disble and show the swap status on your board
* **DEPRECATED** [**jetson_docker**][jetson_docker] - Wrapper to run a docker container on your board

Services:
* [**jetson_stats_up**][jetson_stats_up] - Fan manually control (if enabled)
* [**jetson_performance**][jetson_performance] - This service control `jetson_clocks` like a service

ENVs:
* [**jetson_variables**][jetson_variables] - This script generate the easy environment variables to know which is your Hardware version of the Jetson and which Jetpack you have already installed

# Install/Update
The installation is easy and don't require more commands (Require **SUDO**)
```elm
sudo -H pip install -U jetson-stats
```
If notice your package does not works well use [**jetson_config**][jetson_config]

# Uninstaller
To uninstall the `jetson_stats` run. (Require **SUDO**)
```elm
jetson_config --uninstall
sudo -H pip uninstall -y jetson-stats
```

[jtop]: https://github.com/rbonghi/jetson_stats/wiki/jtop
[jetson_config]: https://github.com/rbonghi/jetson_stats/wiki/jetson_config
[jetson_swap]: https://github.com/rbonghi/jetson_stats/wiki/jetson_swap
[jetson_variables]: https://github.com/rbonghi/jetson_stats/wiki/jetson_variables
[jetson_release]: https://github.com/rbonghi/jetson_stats/wiki/jetson_release
[jetson_docker]: https://github.com/rbonghi/jetson_stats/wiki/jetson_docker
[jetson_stats_up]: https://github.com/rbonghi/jetson_stats/wiki/jetson_stats_up
[jetson_performance]: https://github.com/rbonghi/jetson_stats/wiki/jetson_performance
[NVIDIA]: https://www.nvidia.com/
[NVIDIA Jetson]: http://www.nvidia.com/object/embedded-systems-dev-kits-modules.html
