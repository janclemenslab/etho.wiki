For experiment-specific settings.

# Make
[yaml](pyyaml.org) format. The following fields are supported: 
```yaml
# define defaults - can be overriden in protocols/headers
NODE: # node-specific parameters and parameters that apply to all service (e.g. maxduration)
  user: ncb # default user
  folder: C:/Users/ncb/ # default working directory
  savefolder: C:/Users/ncb/data # this is where the recordings will be saved
  maxduration: 90 # seconds
  use_services: [GCM, DAQ]  # list services by their 3-letter abbreviations. only these will be run! See service-specific parameters below for valid names
  serializer: pickle  # save default

# SERVICE specific parameters
GCM:
  cam_type: Ximea  # or Spinnaker (FlyCapture is not implemented yet - use PTG service)
  frame_rate: 1000.0 # frames per second
  frame_width: 640 # pixels
  frame_height: 200 ##440 # pixels
  shutter_speed: 50 # ns=1.5ms??
  frame_offx: 78
  frame_offy: 10
  brightness: 0.0
  exposure: 0.0
  gamma: 1.0
  gain: 0.0
  cam_serialnumber: 30959651  # MQ013CG-ON
  callbacks:
    save_avi:  # save frames as avi using opencv VideoWriter (has no params)
    save_avi_fast:  # save frames as avi using GPU-based VideoProcessingFramework (use either `save_avi_fast`, or `save_avi`, NEVER BOTH!!)
       VPF_bin_path: C:/Users/ncb/vpf/bin3.7  # path to the directory containing the binaries for VPF
    save_timestamps:
    disp:  # plot frames using opencv
    disp_fast:  # plot frames using pyqtgraph (faster?)



DAQ:
  clock_source: OnboardClock
  samplingrate: 5000 # Hz
  shuffle: True # block-randomize order of stimuli for playback
  ledamp: 1.0
  analog_chans_in: [ai0]
  analog_chans_out: [ao0, ao1]
  limits: 10.0
  callbacks:
    save_h5:   # save data as hdfs (has no params)
    plot:  # plot traces using matplotlib OR
    plot_fast:  # plot traces using pyqtgraph (much faster!) (use either `plot` or plot_fast`, never both)

OPT2:  # OPT is obsolete - delete OPT and rename OPT2 to OPT?
  pin:

THU:
  pin:

THUA:


SND:


CAM:


REL:
```

# Parse
```python
from ethomaster.utils.config import readconfig
prot = readconfig(protocolfile)
```