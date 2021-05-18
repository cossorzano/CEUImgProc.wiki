# CeuL9_IdealFilter

This tool consists in the realization of ideal Filters for image processing. The creation of a low pass, high pass and band pass filter will be implemented to filter the given image with each of the three filter types. Furthermore, the modules and phase of the filter's impulse response are plotted according to its power spectrum.


![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_GIF.gif)

## Ideal Lowpass Filter 

The implantation of an Ideal Lowpass Filter (ILPF) diminishes or eliminates the high frequencies. This is represented mathematically as the individual multiplication of the frequency components by a nonincreasing function of ω such as:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_Formula1.png)

If we establish:

> * D(u,v) as the Euclidean Distance from any point  (u, v) to the origin of the frequency plane: 

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_EDistance.png)
> * D0 is the cutoff frequency, a positive constant.

ILPF can be represented as:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_Formula2.png)

In Image Processing, ILPF makes **blurring** results.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_LPF%20(Mask).png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_LPF%20(PSD).png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_LPSB.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_LPS.png)

## Ideal Highpass Filter 

The implantation of an Ideal Highpass Filter (IHPF) enhance or amplify the high frequencies. This is represented mathematically as the individual multiplication of the frequency components by an increasing function of ω such as:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_Formula3.png)

IHPF can be represented as:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_Formula4.png)

In Image Processing, IHPF makes **sharpening** results.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_HPF%20(Mask).png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_HPF%20(PSD).png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_HPFB.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_HPF.png)

## Ideal Bandpass Filter 
The implementation of an IBPF consists of, subtracting a filtered image of low pass of radio D2 from a filtered image of low pass of radio D1, where D2<D1

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_BPF%20(Mask).png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_BPF%20(PSD).png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_BPFB.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_BPF.png)


Ideal Filters do not produce ideal results, a sharp cutoff in the frequency domain causes ringing in the spatial domain. This is due to the uncertainty relation, a small object in space has a large frequency extent and vice-versa.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/L9_IF_UR.png)
