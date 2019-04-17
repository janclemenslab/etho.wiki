# Sound intensity calibration
Goal is to set the attenuation data in `ethoconfig.yml` such that a value of 1 corresponds to the correct unit.

## Calibrate the microphone
...

## Setup the hardware
Place mic roughly were the fly would be in the rig using the micromanipulator.
Connect the mic to the amp box (channel A).
Connect the amp's BNC out with an analog input on the National Instruments break out box.
Power the amp with the lab power supply.

## Set up and run the software
Start DAQexpress, open new "Analog Input" type project, select the analog input the amp's output is connected to.
Set type to differential, sampling rate to 10kHz.
Start the playback software, select the rpi, select playlist `calibration.txt` and protocol `playback_calibration`.
Start playback, start recording on DAQexpress.
When the playlist is finished, stop the recording in DAQexpress and export the data as a csv file.

## Analyze the results
Fire up the notebooks and follow instructions there.
For updating the attenuation data, edit `ethoconfig.yml` on the head.
It is good practice to re-run the calibration for testing that everything is correctly calibrated.
