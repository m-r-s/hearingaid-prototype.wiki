# Ideas for improvements of the setup

## Calibration
* (Average) compensation of microphone transfer function: mha.calib_in.fir
* (Average) compensation of receiver (i.e., loudspeaker) transfer function: mha.calib_out.fir
* Average calibration levels: mha.calib_in.peaklevel and mha.calib_out.peaklevel
* Scripts and tools for an individual calibration

## Feedback cancellation
* Adaptive
* Static (measured once when booting the device)

## Remote control
* Test and document the link to a USB remote control
* Add basic functionality like
** Change overall gain
** Save settings
** Reset settings

## Helpful measurement scripts
* (Dokument) Playback of signals
* (Dokument) Recording of signals
* Simultaneous playback and recording
* Evaluation scripts to derive feedback path
