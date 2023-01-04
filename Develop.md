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
sudo jtop JTOP_SERVICE=True service --force
```

# Enable default capabilities

```
sudo systemctl enable jetson_stats.service
sudo systemctl start jetson_stats.service
```

# Testing on x86 machines

**PLEASE REMEMBER TO INSTALL ONLY ON x86 MACHINES TO EMULATE A JETSON**

```
sudo ./tests/develop.sh
```