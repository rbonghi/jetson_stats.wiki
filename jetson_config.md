Check _jetson-stats_ **health**, enable/disable **desktop**, enable/disable **jetson_clocks**, improve the performance of your **wifi** are available only in one click using **jetson_config**

![jtop](images/jetson_config/0-main.png)

jetson_config have different pages
* **health** - Check the status of jetson-stats
* **desktop** - Enable/Disable boot from desktop
* **jetson_clocks** - Enable/Disable jetson_clocks service
* **wifi** - Improve wireless throughput
* **update** - Update this tool to the latest version
* **about** - Information about this configuration tool

# Health

This page help to self check this package and automatically fix broken parts, there are these submenus:
* **commands** - Check all commands if are installed
* **folders** - Check folders
* **variables** - Check variables status
* **jetson_performance** - Status jetson clock service
* **jetson_stats_up** - Jetson-stats startup service

![jtop](images/jetson_config/1-health.png)

# Desktop

This menu enable and disable the Desktop on your jetson.
**Remember ssh require a login to work**

![jtop](images/jetson_config/2-desktop.png)

# jetson_clocks

Same feature in jtop!

![jtop](images/jetson_config/3-jetson_clocks.png)

# Wi-Fi

If suddenly the wifi is extremely slow a solution to fix the Mbs rate.
A option is enable on your wifi configuration adding:
`"options iwlwifi 11n_disable=8"` in **/etc/modprobe.d/iwlwifi.conf**

![jtop](images/jetson_config/4-wifi.png)

Reference:
* https://github.com/rbonghi/jetson_stats/issues/1#issuecomment-437585912
* https://askubuntu.com/questions/497395/14-04-wireless-throughput-issues
* https://unix.stackexchange.com/questions/404287/wifi-suddenly-extremely-slow