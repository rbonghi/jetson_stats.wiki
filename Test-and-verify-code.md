# Use Docker

Docker test with python 3.8

## Build and docker

```
docker build -t rbonghi/jetson-stats:test -f tests/Dockerfile.tox .
```

```
docker run --rm rbonghi/jetson-stats:test
```

## Live docker with tox

```
docker run -v $HOME/jetson_stats:/jetson_stats -it --rm rbonghi/jetson-stats:test bash
```

Run tox
```
sudo tox
```