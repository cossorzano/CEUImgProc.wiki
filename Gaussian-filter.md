## CeuL9_GaussianFilterApp
This practice consists in the creation of Gaussian Filter for image processing purposes following its mathematical expression in 2D space, where the output image is represented as follows:
  
<img src="https://patentimages.storage.googleapis.com/WO2010053874A1/imgf000014_0001.png" width="400" height="80">

The low-pass, high-pass and band-pass gaussian filters are implemented in this application in order to filter a given image with the three different filter types, plus, the module and the phase of the impulse response of the filter are plotted according to its Power spectrum regarding a selected sigma value and the channel of the 2D space. For this purpose, the application will filter for each gaussian filter type the RGB channels of a color image and return the resulting image. 

The following formulas are the ones used for the code implementation in this practice:

![](https://github.com/cossorzano/CEUImgProc/blob/00b52ef90a511bbbd301cbd727b315e2bcdb87d8/wikiImages/gaussian_formula.jpg)


Key points:
* The original image selected is shown next to the field for the filtered image for comparison purposes.
* The original image (may be RGB) is converted to the Fourier domain, needed for the filtration process.
* With a Tab group, all the characteristics of the filter can be specified by the user.

![](https://github.com/cossorzano/CEUImgProc/blob/85c308e68acd691df4d2ff6a57958c3637e3778b/wikiImages/GaussFilterMenu.jpg)

* In _Filter type_, the user choses if a low/high/band-pass filter is going to be used.
* In _Parameters_, the parameters of the filter are selected as Sigma and the cut-off sigmas for the band-pass filter exclusively.
* In _PSD_, the user can select what representation of the filter power spectrum he wants: absolute or logarithmic.
* In _Module type_ the user can scale the Y axis of the module plot from linear to logarithmic, and viceversa. As default, it will be scaled to logarithmic.
* The Filtered image is restored for every parameter change while changing the Tab choice, as does the plots.
* The application has the feature to export the obtained image to another window.


### LOW-PASS FILTER
When the low-pass filter is selected, the filtration is done following the general method of MATLAB `imgaussfilt(color_channel, sigma)` for every color channel of the original image previously isolated. After combinning the filtered color channels back onto a filtered image, it results in a blurred image. Note that when the sigma value increases, the filtered image is more blurred. 

> IMAGE COMPARISON

<img src="https://github.com/cossorzano/CEUImgProc/blob/17934e68a680c63c3f943d93af21dbca14714839/wikiImages/LPcomparison.jpg">

> IMPULSE RESPONSE FEATURES

* Module in Log Scale
<img src="https://github.com/cossorzano/CEUImgProc/blob/7a9c0d7b4c567b6eaa5abd94b9c8b2e9ddb354bf/wikiImages/LPimpulse_LOG.jpg" width="900" height="300">


* Module in Linear Scale
<img src="https://github.com/cossorzano/CEUImgProc/blob/7a9c0d7b4c567b6eaa5abd94b9c8b2e9ddb354bf/wikiImages/LPimpulse_linear.jpg" width="900" height="300">




### HIGH-PASS FILTER
In another hand, when the high-pass filter is selected, it is computing the inverse of the low-pass filter `High = 1 – Low`. With this in mind it is clear that the image must show the corresponding high frequency values for every color channel (Red, Green and Blue). The filtration process is the same as for Low-pass filter, but this time the filtration is done following the general 2D Gaussian filter formula for every color channel and combined back into a resulting high-pass filtered image.


> IMAGE COMPARISON

![](https://github.com/cossorzano/CEUImgProc/blob/17934e68a680c63c3f943d93af21dbca14714839/wikiImages/HPcomparison.jpg)

> IMPULSE RESPONSE FEATURES

<img src="https://github.com/cossorzano/CEUImgProc/blob/7a9c0d7b4c567b6eaa5abd94b9c8b2e9ddb354bf/wikiImages/HPimpulse.jpg" width="900" height="300">


### BAND-PASS FILTER
Finally, for computing the band-pass filter image zero-padding has been applied to the 2D Fourier Transform of the color image. Then the formula of the filter in real time is obtained from creating two low-pass filters with the cutting frequencies specified on parameters (wlow and whigh) and creating a high-pass filter `h3` with one of the filters. At last step the convolution of the other low-pass filter and the high-pass filter is done. In order to obtain the filtered image, the band-pass filter needs to be convolved with the centered zero-padded Fourier transform of the image and invert the processes until the real filtrated image is obtained for every color channel. The impulse response will show in white the desired frequency interval and in black the excluded ones.


> IMAGE COMPARISON

<img src="https://github.com/cossorzano/CEUImgProc/blob/17934e68a680c63c3f943d93af21dbca14714839/wikiImages/BPcomparison.jpg">

> IMPULSE RESPONSE FEATURES

<img src="https://github.com/cossorzano/CEUImgProc/blob/7a9c0d7b4c567b6eaa5abd94b9c8b2e9ddb354bf/wikiImages/BPimpulse.jpg" width="900" height="300">



***

> SHORT APPLICATION DEMO

![](https://github.com/cossorzano/CEUImgProc/blob/7a9c0d7b4c567b6eaa5abd94b9c8b2e9ddb354bf/wikiImages/GaussianFilterDemo.gif)