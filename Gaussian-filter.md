## CeuL9_GaussianFilterApp
This practice consists in the creation of Gaussian Filter for image processing purposes following its mathematical expression in 2D space, where the output image is represented as follows:
  
<img src="https://patentimages.storage.googleapis.com/WO2010053874A1/imgf000014_0001.png" width="400" height="80">

The low-pass, high-pass and band-pass gaussian filters are implemented in this application in order to filter a given image with the three different filter types, plus, the module and the phase of the impulse response of the filter are plotted according to its Power spectrum regarding a selected sigma value and the channel of the 2D space.

The following formulas are the ones used for the code implementation in this practice:

![](https://github.com/cossorzano/CEUImgProc/blob/00b52ef90a511bbbd301cbd727b315e2bcdb87d8/wikiImages/gaussian_formula.jpg)


Key points:
* The original image selected is shown next to the field for the filtered image for comparison purposes.
* The original image (may be RGB) is converted to a gray image for computing its 2D Fourier Transform, needed for the filtration process.
* With a Tab group, all the characteristics of the filter can be specified by the user.

![](https://github.com/cossorzano/CEUImgProc/blob/c0ebde1cbbb6bce4f921b5b9dbed8499b2c8db27/wikiImages/GaussFilterMenu.jpg)

* In _Filter type_, the user choses if a low/high/band-pass filter is going to be used.
* In _Parameters_, the parameters of the filter are selected as Sigma, the channel of the FT and the cut-off frequencies for the band-pass filter only.
* In _PSD_, the user can select what representation of the filter power spectrum he wants: absolute or logarithmic.
* In _Module | Phase_ the user can scale both Y axis of the plots from linear to logarithmic, and viceversa.
* The Filtered image is restored for every parameter change while changing the Tab choice, as does the plots.
* The application has the feature to export the obtained image to another window.

### LOW-PASS FILTER
When the low-pass filter is selected, the original image is blurred and when the sigma value increases, the filtered image is more blurred. 

> PSD FEATURES

* PSD Module in Log Scale
<img src="https://github.com/cossorzano/CEUImgProc/blob/0bc6d6417b588d656163afb898b31f700add2bae/wikiImages/LPpsd.jpg" width="900" height="300">

* PSD Module in Linear Scale
<img src="https://github.com/cossorzano/CEUImgProc/blob/0bc6d6417b588d656163afb898b31f700add2bae/wikiImages/LPpsd_linear.jpg" width="900" height="300">

> IMAGE COMPARISON

<img src="https://github.com/cossorzano/CEUImgProc/blob/a407d4d83a1329a5e9a5a7198ad1d147907c1096/wikiImages/LOWGaussFiltComparison.jpg" width="550" height="300">


### HIGH-PASS FILTER
In another hand, when the high-pass filter is selected, it is computing the inverse of the low-pass filter (High = 1 – Low). With this in mind it is clear that the image must show a black and white image corresponding to the high frequency values in the image.

> PSD FEATURES

<img src="https://github.com/cossorzano/CEUImgProc/blob/43f4f0f9c4f6c35f221f62a66d8251790a2f3b9c/wikiImages/HPpsd_linear.jpg" width="900" height="300">

> IMAGE COMPARISON

![](https://github.com/cossorzano/CEUImgProc/blob/00b52ef90a511bbbd301cbd727b315e2bcdb87d8/wikiImages/HPGaussFilt.jpg)


### BAND-PASS FILTER
Finally, for computing the band-pass filter image zero-padding has been applied to the 2D Fourier Transform of the gray image. Then the formula of the filter in real time is obtained from creating two low-pass filters with the cutting frequencies specified on parameters (wlow and whigh) and creating a high-pass filter (h3) with one of the filters. At last step the convolution of the other low-pass filter and the high-pass filter is done. In order to obtain the filtered image, the band-pass filter needs to be convolved with the centered zero-padded Fourier transform of the image and invert the processes until the real filtrated image is obtained. It will show a black and white image corresponding to the desired frequencies.

> PSD FEATURES

<img src="https://github.com/cossorzano/CEUImgProc/blob/43f4f0f9c4f6c35f221f62a66d8251790a2f3b9c/wikiImages/BPpsd_linear.jpg" width="900" height="300">

> IMAGE COMPARISON

<img src="https://github.com/cossorzano/CEUImgProc/blob/f1f8a32f61db90e46989c54765affc43667198e8/wikiImages/GaussFiltComparison.jpg" width="550" height="300">



***

> SHORT APPLICATION DEMO

![](https://github.com/cossorzano/CEUImgProc/blob/9c305bd84bc0ce4c0ec8d489197d3717d888a7bf/wikiImages/GaussianFilterDemo.gif)