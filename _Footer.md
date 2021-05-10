
***

## CeuL3_2ValuesMappingApp
This practice consists in selecting an interval of values from 0 to 255 corresponding to grayscale pixel values to then show on a new image the pixels of the gray image corresponding to the wanted values.  For this, two different transformations of the image into binary images using a threshold (minimum or maximum value respectively) are done to finally fuse both images with difference mode and obtain the resulting image matching the interval desired by the user. The values matching the interval will appear in white while the excluded ones will appear in black. 
Key points:
* A RGB image is converted to a gray image.
* A gray pixel histogram distribution is given to facilitate the interval choices.
* Two sliders help to select the interval limits, where:
           1. Slider for the minimum value must be restored if the minimum > maximum.
           2. Slider for the maximum value is unable while the minimum value is not specified.
           3. If minimum > maximum, a message is shown, and the sliders are restored to default values.
* The image is restored with every interval change.
* The application has the feature to export the obtained image to another window.

## CeuL9_GaussianFilterApp
This practice consists in the creation of Gaussian Filter for image processing purposes following its mathematical expression in 2D space:  
![2D Gaussian filter formula](https://www.google.com/url?sa=i&url=https%3A%2F%2Fimgsimon.blogspot.com%2Fp%2Fo-mnie.html%3Fview%3Dsnapshot&psig=AOvVaw3_VPuew3Pxh4V1ro5Rv2ZZ&ust=1620761008797000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCOjhvr7rv_ACFQAAAAAdAAAAABAJ)
The low-pass, high-pass and band-pass gaussian filters are implemented in this application in order to filter a given image with the three different filter types, plus, the module and the phase of the impulse response of the filter are plotted with also its Power spectrum corresponding to a selected sigma value.
Key points:
* The original image selected is shown next to the field for the filtered image for comparison purposes.
* The original image (may be RGB) is converted to a gray image for computing its 2D Fourier Transform, needed for the filtration process.
* With a Tab group, all the characteristics of the filter can be specified by the user.
* In Filter type, the user choses if a low/high/band-pass filter is going to be used.
* In Parameters, the parameters of the filter are selected as Sigma and the cut-off frequencies for the band-pass filter only.
* In PSD, the user can select what representation of the filter power spectrum he wants: absolute or logarithmic.
* The Filtered image is restored for every parameter change while changing the Tab choice, as does the plots.
* The application has the feature to export the obtained image to another window.
* However, the plots only show the impulse response in function of the number of samples. Frequencies can also be represented in a future. 
When the low-pass filter is selected, the original image is blurred and when the sigma value increases, the filtered image is more blurred. 
 
In another hand, when the high-pass filter is selected, it is computing the inverse of the low-pass filter (High = 1 – Low). With this in mind it is clear that the image must show a black and white image corresponding to the high frequency values in the image.
Finally, for computing the band-pass filter image zero-padding has been applied to the 2D Fourier Transform of the gray image. Then the formula of the filter in real time is obtained from creating two low-pass filters with the cutting frequencies specified on parameters (wlow and whigh) and creating a high-pass filter (h3) with one of the filters. At last step the convolution of the other low-pass filter and the high-pass filter is done. In order to obtain the filtered image, the band-pass filter needs to be convolved with the centered zero-padded Fourier transform of the image and invert the processes until the real filtrated image is obtained. It will show a black and white image corresponding to the desired frequencies.

## CeuL15_NoiseMaskingApp

> > (in process)

***
