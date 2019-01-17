**TOIUTDATED: he scripts for the compensation of the microphones and receivers has been revised. This article still refers to an old version of the code.**

As already mentioned in [Calibration](https://github.com/m-r-s/hearingaid-prototype/wiki/Calibration#input-level-calibration-with-a-level-metermeasurement-microphone) we are using inversion filters for calibration purposes. In this chapter, we want to show how we calculate them and why we choose a specific length and delay of the filters. After calibration is done these filters enable us to determine the sound pressure level (SPL) of the sound field. Furthermore, as the output inversion filter leads to an acoustic transparent device, we know the SPL at the eardrum, as there would not be a device in the ear canal. With this knowledge we can then measure the hearing threshold level and then all together calculate how much gain is needed making a certain sound audible.

In the _Papertheory_ we summarize how the inversion filters are calculated. In the following we introduce the _Implementation_ of the theory along our uploaded skripts. We demonstrate how we choose length and delay of the filters for best performance. _Results_ are illustrated and the final filters of choice presented in the _Conclusion_. 

The inversion filters are the earliest used in Version 0.3 and since then integrated in the updated SD-card images. All skripts can be found in the repository.


Corresponding author: [Max Bodenstein](mailto:max.bodenstein@uni-oldenburg.de)

# Papertheory

The calculation of the filters follows Kirkeby and Nelson's work _Digital filter design for inversion problems in sound reproduction_, where a given impulse response is used to calculate an inversion filter. To determine the inversion filter they minimize a cost function. This cost function is a weighted sum of a performance error, measuring the accuracy of the inversion. The compromising of performance is called regularization. They are using a time-domain filter design method that returns a vector of optimal finite impulse response (FIR) filters calculated using frequendy-dependent regularization. 

In the following we will use the same notation as in the mentioned paper. The desired inversion filter is there called _h(n)_, where _n_ denotes the _n_ th position of the filter coefficients in vector _h_.

In order to design _h_ that it is not depending on a specific input signal _u_, Kirkeby and Nelson solve a deterministic least squares problem. They determine the recorded signal _u_ to be a delta function, so _h_ will give the optimal perfomance for an ensemble of white noise inputs. This is appropriate since audio signals generally contain energy over a wide frequency range.

It can be shown that the cost function minimizes as follows:
 
 _h = [C^T * C + Beta * B^T * B]^-1 * C^T * a_m_

Here _C_ ist the convolution matrix of _c(n)_, which is the Electro-acoustic transfer function (see figure 1 in [1]). _C^T_ is the transpose of _C_. _B_ is similar to _C_ the convolution matrix of _b(n)_, the regularization filter . Together _C^T * C_ and _B^T * B_ are square symmetric _N-by-N_ matrices, where _N_ is the length of _h_. _Beta_ is a positiv real number and works as a regularization parameter, who assigns weight to the effort term of the cost function. The target function _a(n)_ is delayed by _m_ samples and accordingly called _a_m_. [1]

For further information check the corresponding paper.



# Implementation
In the beginning we present the implementation of the calculation of the inversion filter. Afterwords we show how we determine a length and delay for first the microphones and second the receivers using a `max_error_`-calculation for best performance.

You can find the implementation in the repository _tools_. Using GNU/Octave (or Matlab) the function `kn_inversion` is well described and calculates along the given forumal the inversion filter `v_h` and `v_tot`, which is the convolution of `v_h` and `v_c`. In this function `v_c` is the to be inverted impulse response.
 To calculate `v_h` of the headphones we need the impulse responses of their mircophones and receivers. We measured them using an ear simulator and the exponential sweep method. 12 impulse responses of the microphones and 12 measurements of the receivers are uploaded in the repository _inversionfilters_. 

To run the following skripts you will also need `auditory_distance`, `average_imp`, `average_resp`, `fftR` and `ifftR`, which you can find in _tools_. Make sure that you are using them all in the same folder.

## Microphones
To figure the best length and delay of the microphones' inversion filter, we are using skript `Inversion_mic_parameter_plots`. This skript can also be found in _inversionfilters_ . You can chose a number of different filter lengths and delays. Also you can set the sampling rate and a frequency range in between which we try to optimize our filter. We set `f_min` and `f_max` to be from 500 to 4000 Hz as this frequency range is supposed to be most important for speech.

Lets see what the function `Calculation_inversion_mic` in the skript does (see also _inversionfilters_). First of all it loads the measured impulse responses. Here you can add other measured impulse responses i.e. for more individualized calculation. The measured impulse responses are then used to calculate a mean microphone impulse response. This mean impulse response will be set for the calculation of the inversion filter `v_h` in `kn_inversion`, so `v_h` is a mean inversion filter for all measured microphones. In `Calculation_inversion_mic` the calculation of `v_h` will be done for all values of filter's length and delay. 

Beside `v_h`  we are calculating `max_error_mic` as performance indicator. For the microphones we desire a flat frequency response in the mentioned frequency range, so that all frequencies are equally represented. This can be achieved by using the calculated mean inversion filter `v_h`. The effect of `v_h` to every single microphone impulse response is given with `v_tot`. To see if `v_tot` is of flat frequency response we fourier transform `v_tot` and calculate the energy, namely `y_energy`. As `y_energy` is not perfectly flat, we choose the mean value of it to be the flat reference. In the end we define `max_error_mic` to be the maximum of the relation between `y_energy` and the value of its flat reference. So `max_error_mic` is an individual value for each microphone impulse response.

## Receivers

To figure the best length and delay for the receivers' inversion filter, we are using the skript `Inversion_receivers_paramters_plots` (see _inversionfilters_). Basically this skript does the same as `Inversion_mic_parameter_plots` for the microphones does. You can set different filter lengths, delays and frequency range. Also you can set `N_fft` and `mu`, which defines the length of the fast fourier transform and the regularization parameter.

The calculation of the inversion filter is done in `Calculation_inversion_receiver` (see also _inversionfilters_). Here is the major difference to the calculation of the inversion filter of the microphones. For the receiver we do not want to have a flat frequency response at the eardrum. The frequency response of the receiver is to be modified such that the device approaches the transfer characteristics of the open ear. Therefor we measured the Head Related Transfer Function (HRTF) of an open ear at the eardrum and the HRTF at and with the mircrophones of the hearingaid. Both mearsurements can be found in _inversionfilters/impulse_responses/HRIR\__. By deviding those two different transfer functions we get the Target Response Correction Function (TRCF). This is the transfer function we want the receivers to achieve with the inversion filter within the ear canal. [2]

In the beginning of `Calculation_inversion_receiver` we load the impulse responses of the receivers. These impulse responses are again summarized to a mean receiver impulse response `v_HpIR_mean`, which we want to invert in the mentioned manner. Also we summarize all measured TRCFs to `vf_trcf_mean`. By dividing `vf_trcf_mean` by the fourier transform of `v_HpIR` we get `vf_resp_desired`. This is the desired frequency response of the inversion filter. For the  inversion filter calculation `vf_resp_desired` is sufficient, the first argument of `kn_inversion` works with a delta-response. As for the microphones we achieve a mean inversion filter for all measured receivers. In `Calculation_inversion_receiver` we calculate this inversion filter `v_Ht` for all values of filter length, delay and `mu`.

We also want to determine a performance indicatior for the receivers. In this case the aimed reference is the mean value of the TRCFs. We calculate the convolution of `v_Ht` with every receivers' impulse response for every given length, delay and `mu`. In comparison to the microphones' `max_error_mic` we set the convolution in relation to `vf_trcf_mean`. We define `max_error_receiv` in the same way as for microphones as the maximum of the relation of the convolution with the TRCF reference. Beside `max_error_reiceiv` we also define  `mean_error_receiv` as the mean aberration of the convolution with the aimed reference for each receiver impulse response. The calculation therefor is done using `auditory_distance`.
Finally `max_error_receiv` and `mean_error_receiv` are individual values for each receiver impulse response.








# Results and Discussion
At first the measured frequency responses are illustrated. Afterwords plots for choosing filter length and delay are shown. These plots work with colorbars. Our purpose is not quantify the results but to qualify the best results by color.   All results for both microphones and receivers will be discussed. We will not consider results where delay is bigger than length of the filters, as this can cause numerical issues.

## Impulse responses
The following figure shows the frequency responses of 10 different microphones. The amplitudes of the frequency responses are not exactly the same due to the difference of the measured microphones with an offset of +/- 1.5 dB. Between the relevant range from 500 to 4000 Hz the microphones show similar spectral shape of their frequency responses. Because these little differences are small we use the mean of the frequency responses. With the fourier of the mean frequency response `v_irsens_mean` we calculate a inversion filter for every Roland CS-10EM Binaural Microphone.

Increasing accuracy with i.e. microphone individualized inversion filter calculation would make little difference, as the error of the offset is in scale of other fluctions. A barely audible difference in sound pressure level under optimal conditions is 1 dB and the audiogram is given in 5 dB steps.

<img src="https://cloudstorage.elearning.uni-oldenburg.de/s/fqL9wBc8ZHYs6A7/preview" width="600">

Figures from [Florian Denk](mailto:florian.denk@uni-oldenburg.de)


The second figure shows the frequency responses of different receiver measurements. For low frequencies there are big difference between the measurements. They are caused because the headphones were differently good linked into the ear canal. But for the relevant frequency range the different receivers show similar behavior so that we can use the same arguments for the usage of an mean frequency response as for the microphones.





## Microphones
The skript `Inversion_mic_parameter_plots` gives you three plots as shown below.

<img src="https://cloudstorage.elearning.uni-oldenburg.de/s/FJM5z8K9apRtRaG/preview" width="550">

The first figure uses the mean value of all `max_error_mic`. In this figure filter parameters of length `N=8` and Delay `D=3` would be of good choice. Longer filters perform similar.

<img src="https://cloudstorage.elearning.uni-oldenburg.de/s/JicwoqRTfeb69Tc/preview" width="550">

In the second figure we show the maxiumum of all `max_error_mic`. Here the smallest error for the maximum of all impulse responses appears at again `N=8` and `D=3`. 

<img src="https://cloudstorage.elearning.uni-oldenburg.de/s/Tggj3QNGKykqboK/preview" width="550">

We also considered the mean + 2*Std of all `max_error_mic` in the thrid figure, where Std is the standard deviation. Here we get smallest `max_error_mic` for `N=16` and `D=3`. Longer filters also perform good.

The results show us, that there are various parameter combinations that work good. We do not necessarily need long filters for good inversion. This is nice to know, as we want to reduce latency due to calculation time for the hearing aid prototype. Ergo we want to choose `N=8`. We argue `N=8` to be of good choice because of the results in the first and second figure. Even in the thrid figure this length performs good. For this length `D=3` shows the best results in all three figures. On top of that, `N=8` and `D=3` works the best for the worst impulse response according to the second figure. In the end we determine `N=8` and `D=3` to be the best filter parameters for the microphones. The values of `v_h` are presented in the conclusion.




## Receivers
Skript `Inversion_receivers_parameters_plots` gives three figures. Within the figures regularization parameter `mu` is changing. The x-axis are representing the delay `D`. In this section the colorbars of the following figures do change in scale.

<img src="https://cloudstorage.elearning.uni-oldenburg.de/s/mP68pmQ8cQC4RKL/preview">

The first figure shows the mean value of all different `max_error_receiv`. For this examination filter parameters of length `N=16` and `D=8` would be of good choice. Longer filters with more delay perform slightly better.

<img src="https://cloudstorage.elearning.uni-oldenburg.de/s/NSLWd2HPcxr2MYs/preview">

The second figure shows the maximum of all `max_error_receiv`. For this toughest inversion problem, regarding the impulse responses, filter parameters of `N=16` and `D=8`, but also `N=32` with less and more delay work good.

<img src="https://cloudstorage.elearning.uni-oldenburg.de/s/MtAGw6mQEN8XGDz/preview">

The thrid figure shows the mean value of `mean_error_receiv`. To demonstrates the impact of `mu` to the inversion for `N=8` the colorbar is of small scale.

All three different examinations of the inversion filter performance for different parameters show the same trend. Especially the first and the second figure show, that some particular parameter combinations work good and others don't. Again we can see in the first figure, that short filters work comparable good as long filters. Furthermore we still want to reduce calculation time on the prototype. That is why we consider only short filters in our choice. Based on the first figure we then choose `N=16` and `D=8` as filter parameters. The second figure reinforces this decision. Even for the toughest inversion these parameters work the best compared with every other parameter combination!
In the thrid figure we are working on a different colorbar scale, because of the different calculation of `mean_error_receiv`. For `N=16` we get the smallest error for the smallest `mu`. For short filters the inversion is performing better for small values of `mu`. In the end we determine `N=16`, `D=8` and `mu=0.001` to be the best filter parameters for the inversion of the receivers. The values `v_Ht` are presented in the conclusion.






# Conclusion
In this work we determined the best inversion filter parameters lenght, delay and regularization parameter `mu` for both the microphones and the receivers of the hearing aid prototype. Knowing those filter parameters we calculate the inversion filter according to Kirkeby and Nelson's work [1]. For the microphones we recommend the following filter coefficients for v_h: 

`0.38830 -51.63502 -21.61600 2.13690 -5.86821 6.76826 -3.84954 2.51246`
with `N = 8` und `D = 3`

For the receiver we recommend: 

`-0.0051100 0.0058418 -0.0029015 -0.0075854 0.0054159 -0.0065281 -0.0138712 0.0280986 -0.0101577 -0.0018500 -0.0015728 0.0011131 0.0135029 -0.0179051 0.0148077 -0.0026030` with `N = 16` und `D = 8`

You can find these filter coefficients in the _openMHA.cfg_ for the microphones in `mha.transducers.calib_in.fir` and for the receivers in `mha.transducers.calib_out.fir`. If you now want to use your own measurements you can use the presented procedure to determine your inversion filters.





# Acknowledgments
I would like to thank Florian Denk, Marc René Schädler and the Medical Physics group for their support throughout this work.


# References

[1] Kirkeby, O., & Nelson, P. A. (1999). Digital filter design for inversion problems in sound reproduction. Journal of the Audio Engineering Society, 47(7/8), 583-595.

[2] Denk, F., Ernst, S.M.A., Ewert, S.D. Kollmeier, B. (2018) Adapting hearing devices to the individual ear acoustics: Database and target response correction functions for various device styles. Trends in Hearing, vol 22, p. 1-19. DOI:10.1177/2331216518779313



