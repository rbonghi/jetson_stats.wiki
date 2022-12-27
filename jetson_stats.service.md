This is the main service for jtop.

When the jtop client monitor your board, share messages with the _jtop_stats.service_.

jetson_stats.service execute **jtop service --force** if your jtop doesn't work, you can control this service with:

```console
sudo systemctl stop jetson_stats.service
```
or to restart
```console
sudo systemctl restart jetson_stats.service
```

When any jtop client is running, the jetson_stats.service will be silent and will **NOT** consume memory or CPU

## Communication

The jetson_stats.service use a socket file to communicate to all jtop clients. You will find this socket in:

```console
/run/jtop.sock
```

This socket is protected by access mode: **660** equivalent to `srw-rw----` and by the group. Only other users in `jetson_stats` have access to this socket

## Enable

If you want manually enable/disable at startup, the service write

```console
sudo systemctl disable jetson_stats.service
```
or to enable
```console
sudo systemctl enable jetson_stats.service
```