# Configuration
Global, device-specific configuration and experiment specific configuration called "protocols".

# Global configuration
Global config via import `from ethomaster import config` using python's [config parser](https://docs.python.org/3/library/configparser.html). This expects a `ethoconfig.ini` file in the home directory.

Files are in `ini` format - sections via `[...]`, entries as `key: value` pairs. All values are strings except `[...]` (and `(...)`) - list (and tuples) of strings (CHECK) (TODO: Switch these over to yaml). After parsing, content can be accessed as in a dictionary: `value = config[SECTION][KEY]`.

```ini
[GENERAL]
hosts: rpi3, rpi4, rpi5, rpi6, rpi7, rpi8, rpi9  # list all hosts
services: CAM, SND, SLE, SLP, SCM # list all services
services_working_port: 4242, 4243, 4245, 4244, 4247  # ports over which each service is advertised
services_logging_port: 1442, 1443, 1445, 1444, 1447 # ports over which each service is logs
user:ncb  # default user
folder:~/  # default working directory

[HEAD]
privatekey: C:/Users/ncb/Documents/raspberry.ppk  # location of private key for passwordless ssh
name: 192.169.1.2  # IP of head

[LOGGER]

[CAMERA]
fps: 30
size: (1000, 1000)
```

# Protocols
ini (maximum compatibility) or yaml (preserves types, pyyaml) format. parse via:
```python
from ethomaster.utils.config import readconfig
prot = readconfig(protocolfile)
```

Example:
```yaml
NODE:
   maxduration: 41 # parsed as integer
   value: 4.1  # parsed as float
   mirrorsounds: True  # parsed as bool (as is on/off, true/false)
   species: ['mel', 'sim', 'mau']  # parsed as list of strings
   rrr: {'key': 'value'}  # parsed as dict
```

