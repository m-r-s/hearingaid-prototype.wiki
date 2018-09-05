 Site currently under construction 

***

As already mentioned in [Calibration](https://github.com/m-r-s/hearingaid-prototype/wiki/Calibration#input-level-calibration-with-a-level-metermeasurement-microphone) we are using inversion filters for calibration purposes. In this chapter, we want to show how we choose the inversion filters. After calibration is done these filters enable us to determine the sound pressure level (SPL) of the sound field. Furthermore, as the output inversion filter leads to an acoustic transparent device, we know the SPL at the eardrum, as there would not be a device in the ear canal. With this knowledge we can then measure the hearing threshold level and then all together calculate how much gain is needed making a certain sound audible.

Here in the _Papertheory_ we summarize how the inversion filters are calculated. In the following we introduce the _Implementation_ of the theory along our uploaded skripts. In an example it will be shown how to work with different impulse responses to the ones we measured. Finally we demonstrate a possibility to figure length and delay of the filters for best performance. _Results_ are illustrated. 

The inversion filters are the earliest used in Version 0.3 and since then integrated in the updated SD-card images. All skripts can be found in the repository.

# Papertheory

The calculation of the filters follows Kirkeby and Nelson's work _Digital filter design for inversion problems in sound reproduction_, where a given impulse response is used to calculate an inversion filter. To determine the inversion filter they minimize a cost function. This cost function is a weighted sum of a performance error, measuring the accuracy of the inversion. The compromising of performance is called regularization. They are using a time-domain filter design method that returns a vector of optimal finite impulse response (FIR) filters calculated using frequendy-dependent regularization. 

In the following we will use the same notation as in the mentioned paper. The desired inversion filter is there called _h(n)_, where _n_ denotes the _n_ th position of the filter coefficients in vector _h_.

In order to design _h_ that it is not depending on a specific input signal _u_, Kirkeby and Nelson solve a deterministic least squares problem. They determine the recorded signal _u_ to be a delta function, so _h_ will give the optimal perfomance for an ensemble of white noise inputs. This is appropriate since audio signals generally contain energy over a wide frequency range.

It can be shown that the cost function minimizes as follows:
 
 _h = [C^T * C + Beta * B^T * B]^-1 * C^T * a_m_

Here _C_ ist the convolution matrix of _c(n)_, which is the Electro-acoustic transfer function (see figure 1 in [1]). _C^T_ is the transpose of _C_. _B_ is similar to _C_ the convolution matrix of _b(n)_, the regularization filter . Together _C^T * C_ and _B^T * B_ are square symmetric _N-by-N_ matrices, where _N_ is the length of _h_. _Beta_ is a positiv real number and works as a regularization parameter, who assigns weight to the effort term of the cost function. The target function _a(n)_ is delayed by _m_ samples and accordingly called _a_m_. [1]

For further information check the corresponding paper.



# Implementation
At first we present the implementation of the calculation of the inversion filter. Afterwords we show how we chose the filter parameters length and delay for best performance.

You can find the implementation using GNU/Octave (or Matlab) in the repository _tools_. The function `kn_inversion` is well described and calculates along the given forumal the inversion filter `v_h` and `v_tot`, which is the convolution of `v_h` and `v_c`. In this function `v_c` is the to be inverted impuls response.
 To calculate `v_h` for our headphones we need the impulse responses of their mircophones and receivers. We measured them using an ear simulator and the exponential sweep method. 12 impulse responses of the microphones and 12 measurements for the receivers are uploaded in the repository folder _Inversion input and output filter_. 

In the following description of the skripts the inversion filter _h_ will be called `v_h`.

## Microphones













In _...\Microphones_ you can find the GNU/Octave (or Matlab) skript `Inversion_Mic_Parameter`. Here you can choose the filter length, the delay of the the filter and the sampling rate.

This skript's default setting is a calculatioon of various lengths and delays, which gives you the opportunity to figure the best filter parameters. Therefor we are also using `f_min` and `f_max` from 500 to 4000 Hz as a frequency range, which is supposed to be most important for speech.



# Results

* Fehlerdiskussion
* Mit welchen Daten Ergebnissen sind wir zu welcher Entscheidung gekommen












******










[1] Kirkeby, O., & Nelson, P. A. (1999). Digital filter design for inversion problems in sound reproduction. Journal of the Audio Engineering Society, 47(7/8), 583-595.