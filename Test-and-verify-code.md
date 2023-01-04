jetson_stats have a script to run all test like a GitHub action on your desktop without installing anything.

This script work with docker and you can quickly run

```console
bash tests/local_test.sh
```

There are different options:

```console
> bash tests/local_test.sh --help
Jetson_stats tox local test. USE ONLY IN A TEST DESKTOP MACHINE!
Usage:
tests/local_test.sh [options]
options,
   -h|--help             | This help
   --debug [PYHTON]      | Debug a specific python version, example PYTHON=3.9
  -py|--python [PYHTON]  | Set a specific python version, example PYTHON=3.9
  --only-run             | Run tox without build the docker image
```

## Live docker with tox

```
bash tests/local_test.sh --debug 3.9 
```

Run tox or work live from the terminal
```
sudo tox
```