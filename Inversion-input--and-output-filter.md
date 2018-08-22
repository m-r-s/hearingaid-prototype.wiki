 Site currently under construction 

***

As mentioned in [Calibration](https://github.com/m-r-s/hearingaid-prototype/wiki/Calibration#input-level-calibration-with-a-level-metermeasurement-microphone) we are using inversion filters for calibration purposes. In _Papertheory_ we refer how they work and we give an idea of _Implementation_ of the calculation using GNU/Octave or Matlab. Also we demonstrate a possibility how to figure a certain length and delay of the filters for best performance. _Results_ are illustrated. 

The inversion filters are the earliest used in Version 0.3 and since then integrated in the updated SD-card images. All skripts can be found in the repository.

# Papertheory

The calculation of the filters follows Kirkeby and Nelson's work, where a given impulse response is used to calculate an inversion filter. To determine the inversion filter they minimize a cost function. This cost function is a weighted sum of a performance error, measuring the accuracy of the inversion. The compromising of performance is called regularization. They are using a time-domain filter design method that returns a vector of optimal finite impulse response (FIR) filters calculated using frequendy-dependent regularization. [1]

You can also check the paper for further infomation then here given.


# Implementation

* gemessene Impulsantworten finden sich im repository
* Impelentierung (with translation in repository and Octave suit)

# Results














******










[1] Kirkeby, O., Nelson, P.A.. 1999. Digital Filter Design for Incersion Problems in Sound Reproduction.