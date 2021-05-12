This tool consists mainly in the addition of noise to an original image and getting both powers spectra for a better understanding of the operation.

As it can be seen in the videos, there is a Drop Down that allows the user to choose the noise they want to add to the image (Gaussian, Poisson, Salt & Pepper or Speckle). Every noise is added the same way, by using the MatLab function **J = imnoise(I,'gaussian', 0, var_gauss);** (in this example line, using the Gaussian one, where it can be seen the last parameter, its variance, which has to be defined), where J is the new image and I the original one.

Gaussian noise example:
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/NoiseGaussianGIF.gif)



Poisson noise example:
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/NoisePoissonGIF.gif)



Salt & Pepper noise example:
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/NoiseSaltPepperGIF.gif)



Speckle noise example:
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/NoiseSpeckleGIF.gif)



Once this decision is taken, if there is any variable to be determined, a slider will appear, allowing the user to modify the variance or density of the noise, as it is done in the examples above.

Finally, the power spectrum of both images can be obtained by using the MatLab function **imagesc( log10(abs(fftshift(fft2(I2))).^2 ));** after turning the truecolor RGB image into a grayscale one by doing I2 = rgb2gray(I); In the example, these windows are located at the right, whereas the modified images is placed under the original one for better comparison.

