This repository contain scripts to know the status of your NVIDIA Jetson without find the informations in your board.

![jtop](images/jtop.gif)

The main features are:
* [**jtop**][jtop] - A Dynamic interface where is showed the status of your [NVIDIA Jetson][NVIDIA Jetson]. CPU, RAM, GPU status and frequency and other...
* [**jetson-docker**][jetson_docker] - the docker bridge for nvidia jetson board 
* [**jetson_variables**][jetson_variables] - This script generate the easy environment variables to know which is your Hardware version of the Jetson and which Jetpack you have already installed
* [**jetson_release**][jetson_release] - The command show the status and all information about your [NVIDIA Jetson][NVIDIA Jetson]
* [**jetson_performance**][jetson_performance] - This service load `jetson_clock.sh` has a linux service

# Install
The installation is easy and don't require more commands (Require **SUDO**)
```elm
sudo -H pip install jetson-stats
```

# Update
To update use
```elm
sudo -H pip install -U jetson-stats
```
If the update doesn't work use
```elm
sudo -H pip install --no-cache-dir jetson-stats
```
# Uninstaller
To uninstall the `jetson_stats` run. (Require **SUDO**)
```elm
sudo -H pip uninstall jetson-stats
```

[jtop]: https://github.com/rbonghi/jetson_stats/wiki/jtop
[jetson_variables]: https://github.com/rbonghi/jetson_stats/wiki/jetson_variables
[jetson_release]: https://github.com/rbonghi/jetson_stats/wiki/jetson_release
[jetson_docker]: https://github.com/rbonghi/jetson_stats/wiki/jetson_docker
[jetson_performance]: https://github.com/rbonghi/jetson_stats/wiki/jetson_performance
[NVIDIA]: https://www.nvidia.com/
[NVIDIA Jetson]: http://www.nvidia.com/object/embedded-systems-dev-kits-modules.html
