For experiment-specific settings.

ini (maximum compatibility, see [Global configuration]) or yaml (preserves types, pyyaml) format. parse via:
```python
from ethomaster.utils.config import readconfig
prot = readconfig(protocolfile)
```

Example:
```yaml
HEAD:
  python_exe: str
NODE:
  maxduration: 41 # parsed as integer
  value: 4.1  # parsed as float
  mirrorsounds: True  # parsed as bool (as is on/off, true/false)
  species: ['mel', 'sim', 'mau']  # parsed as list of strings
  rrr: {'key': 'value'}  # parsed as dict

CGM:  # generic camera driver for point grey and ximea cameras
  param1: value  # units, description
  callbacks:
    callback1:
       param1: value  # ...
DAQ:

CAM:

SND:

THU:

THUA:


```