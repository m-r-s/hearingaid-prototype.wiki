 Chapter currently under construction 

***

As mentioned in [Calibration](https://github.com/m-r-s/hearingaid-prototype/wiki/Calibration#input-level-calibration-with-a-level-metermeasurement-microphone) we are using equalization filters for calibration purposes. In this chapter we refer how they are working. 
Also we want to point up how we figured a certain length and the delay of the filters for best performance. The filters are the earliest used in Version 0.3 and since then integrated in the updated SD-card images.

# Papertheory

The calculation of the filters follows Kirkeby and Nelson's work, where a given impulse response is used to calculate an inversion filter [1]. To determine the inversion filter they minimize a cost function. This cost function is a weighted sum of a performance error, measuring the accuracy of the inversion. The compromising of performance is called regularization. They are using a time-domain filter design method that returns a vector of optimal finite impulse response (FIR) filters calculated using frequendy-dependent regularization.
Theorie



Dann kurzer Hinweis wie implementiert (vl. schon in Ergebnisskapitel)

Implementierung auf Englisch übersetzen






You can also check the paper for further infomation then here given.




******










[1] Kirkeby, O., Nelson, P.A.. 1999. Digital Filter Design for Incersion Problems in Sound Reproduction.