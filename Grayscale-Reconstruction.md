## Tool that performs the Grayscale Reconstruction of an image

Grayscale reconstruction is a type of morphologic reconstruction used for image analysis.
This tool starts from an image selected by the user, which appears in the upper central window area, to have always the possibility of contrasting and analyzing changes.
There are a few steps to get the correct reconstruction:
1. A white box is observed in the lower left area of the window, which is where the original image with added noise will be shown. This noise is chosen by the user by moving the noise slider on the left. 
It is important to note that the image altered with noise will not appear until that slider is moved.
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/GrayRecons_noisy_mmsan.gif" alt="Noisy explanation" width= 600"/></div>

2. In the right box with the title Reconstructed Image will appear the final image after having been grayscale recontructed. Which won't be shown, if the SE slider is not changed, as in the Noisy Image.
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/GrayRecons_reconstruction_mmsan.gif" alt="Noisy explanation" width= 600"/></div>

**Is important to follow this steps or the images will not be shown.**

Moving on to the description and explanation of the elements present in the window:
- _Original Image_: only shows the image selected by the user.
- _Noisy Image_: an image already altered from the original is shown, as noise is added and it is still in color. This amount of noise is decided by the user through the _Noise Slider_. Then the matlab function `imnoise()`, of type salt and pepper, is called to add that value chosen to the original image.
- _Gray Reconstructed Image_: a reconstructed image is shown, starting from the Noisy Image. Using the _Structuring Element Slider_, the user can indicate the SE value. After having all the data to perform the reconstruction, a programmed function that will implement the Grayscale Reconstruction Algorithm is called for each image channel. 
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/GrayscaleReconsALG_mmsan.jpg" alt="Grayscale Reconstruction Algorithm Figure" width= 400"/></div>

*  Two sliders: _Noise Slider_ and _Structuring Element Slider_ whose functionality has already been explained.
* _Independent Figure button_: shows the reconstructed grayscale image in an independent figure allowing the user its exportation.
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/GrayscaleRecons_indep.image_mmsan.jpg" alt="Grayscale Reconstruction Algorithm Figure" width= 400"/></div>

### Important information to have in mind:
It is important to note that there are cases when the noise level is very high, that if a large SE is also selected, the reconstructed image could appear in black, the reason is that when performing the Grayscale Reconstruction Algorithm with that data, there is a point where the J becomes constant. It can also appear in just one color (as in example below which is red), because the grayscale reconstruction in the other channels is constant, so they are black and only the red channel has a value.
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/GrayRecons_fallos_mmsan.gif" alt="Grayscale Reconstruction Algorithm Figure" width= 500"/></div>
 
Lastly there are some important factors to consider that arose during the implementation of the tool:
* SE must be of type flat disk `SE = strel ('disk', valueH, valueH)` (being `valueH`  the value selected with the Structuring Element Slider). This slider can only be 0, 4, 6 or 8, otherwise the `strel()` function could not be used.
* In order to implement the 5th step of the Grayscale Reconstruction Algorithm, it is necessary to program a loop that repeats the steps from the second until J (minimum between the Noisy Image and the dilated T) is equal to T (Noisy Image opened), what wpuld mean that the reconstructed grayscale image (J) has been found.

* The function for grayscale image reconstruction is called for each of the image channels to make a great reconstruction. and then the final image (J) is shown.
* The time it takes for the algorithm to return the reconstructed image is proportional to the size of the image, thats why I have chosen a small one (the rabbit) to explain how it works.
* To implement the Noisy Image I have choosen the salt and pepper, which depends from the probablity selected by the user and the original image. `app.Inoisy = imnoise(app.I,'salt & pepper', prob);`



