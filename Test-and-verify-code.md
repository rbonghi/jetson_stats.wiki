In jetson_stats, you can test the code with all python releases and the documentation like a GitHub action without installing anything.

This script works with docker, and you can quickly run it.

```console
bash tests/local_test.sh
```

When you run this script will do:
* Build all python images (2.7,3.6,3.7,3.8,3.9.3.10,3.11)
* Run the image (run tox)
* Build documentation image (Sphinx)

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
  --doc-only             | Run and build ONLY the documentation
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

## Test documentation

If you want to run **only** the documentation:

```
bash tests/local_test.sh --doc-only 
```

## Test GUI

If you want to test or develop the GUI library

You can run this command from your terminal `python3 -m jtop.tests_gui.x` where **x** is the name of the file, example
```
python3 -m jtop.tests_gui.gui_page 
```
**REMIND:** You need to install jetson_stats in developer mode