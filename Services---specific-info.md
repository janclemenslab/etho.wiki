# `SPN` and `PTG`
## Installation

- install spinnaker or flycapture sdk (both are in the `#Common/software`) 
- install the respective python bindings 
- for saving videos:
  - install x264vfw x64, open the configuration program and set debug log level to `None`, set COMPRESSION OPTIONS HERE
  - VideoProcessingFramework (compiled binaries are in `#Common/software/vpf`) 

# `DAQ`
## Installation
- install DAQmx from NI, make sure you install C support
- install the python bindings: `pip install pydaqmx`