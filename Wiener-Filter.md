The objective of this application is to restore an image that has been affected by noise. In the application the user can add a Gaussian white noise to the original image and later recover the image by applying a Wiener Filter.

The most important technique for removal of blur in images due to linear motion or unfocussed optics is the Wiener filter. With this graphical interface, the Gaussian noise level that the user wants to introduce to the image can be regulated by using the “Noise Level” slider. As the slider is being moved, the image also varies by showing an increase or decrease in the amount of noise it presents. By default, the first image that appears has imperceptible noise, but after moving the slider the noise can be easily detected. The following code was used to add the noise:
![](wikiImages/NoiseSliderCode.png)

