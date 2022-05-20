To develop with jetson-stats:

```
sudo apt install python3-pip
```

Install in developer mode
```
sudo -H pip3 install -v -e .
```
# Manually control jtop server

```
sudo systemctl stop jetson_stats.service
sudo systemctl disable jetson_stats.service
```

Manually start the server

```
sudo jtop service --force
```

# Enable default capabilities

```
sudo systemctl enable jetson_stats.service
sudo systemctl start jetson_stats.service
```