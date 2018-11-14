## Configuration
`config.ini` read by `read_config.py` on head using python's [config parser](https://docs.python.org/3/library/configparser.html).

Example content:

```python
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

## Logging

Information is logged using python's [logging module](https://docs.python.org/3/library/logging.html#logging-levels). Each services logs via to the head and (optionally) to a local file.

__logging broadcast to head:__ _Messages of level WARNING and above_ are broadcast to the head IP (129.168.1.2) on the `LOGGIN_PORT` as specified for each service and can be intercepted for display in console and logging to file via `headlogger.py`.

__logging to local file on node:__ _Messages of level INFO and above_ are logged to a local file on the node, if logger has been initialized via `self.init_local_logger(logfilename)`.