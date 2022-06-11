# Use Docker

Docker test with python 3.8

## Build docker

```
docker build -t rbonghi/jetson-stats:test -f Dockerfile.tox .
```

## Run docker with tox

```
docker run -v $HOME/jetson_stats:/jetson_stats -it --rm rbonghi/jetson-stats:test bash
```

Run tox
```
sudo tox
```