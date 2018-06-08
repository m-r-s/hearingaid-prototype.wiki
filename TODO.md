# Ideas for improvements of the setup

## Calibration
* (Average) compensation of microphone transfer function: mha.calib_in.fir **DONE**
* (Average) compensation of receiver (i.e., loudspeaker) transfer function: mha.calib_out.fir **DONE**
* Average calibration levels: mha.calib_in.peaklevel and mha.calib_out.peaklevel
* Scripts and tools for an individual calibration

## Feedback cancellation
* Adaptive
* Static (measured once when booting the device) **DONE**

## Remote control
* Test and document the link to a USB remote control
* Add basic functionality like
** Change overall gain
** Save settings
** Reset settings

## Helpful measurement scripts
* Evaluation scripts to derive feedback path **DONE**
