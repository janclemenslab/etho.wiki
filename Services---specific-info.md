# `SPN` and `PTG`
## Installation

- install spinnaker or flycapture sdk (both are in the `#Common/software`) 
- install the respective python bindings 
- for saving videos:
  - Install x264vfw x64, open the configuration program and set debug log level to `None`, set COMPRESSION OPTIONS HERE. Can do a single 900x900 stream at 100fps.
  - For GPU accelerated encoding use VideoProcessingFramework (compiled binaries are in `#Common/software/vpf`). This can encode two 600x300 streams at 500 fps.

# `DAQ`
## Installation
- install DAQmx from NI, make sure you install C support
- install the python bindings: `pip install pydaqmx`