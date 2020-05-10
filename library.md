JTOP is a complete controller of all systems in your NVIDIA Jetson
* Tegrastats
* NVP Model
* Fan
* Status board (i.g. Model version, Jetpack, … )

```python
from jtop import jtop
```

You can initialize the jtop node like a file i.g.

```python
with jtop() as jetson:
    stat = jetson.stats
```
Or manually start up with the basic function open/close

```python
jetson = jtop()
jetson.open()
stat = jetson.stats
jetson.close()
```