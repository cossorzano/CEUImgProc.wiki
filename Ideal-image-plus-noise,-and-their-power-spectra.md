This tool consists mainly in the addition of noise to an original image and getting both powers spectra for a better understanding of the operation.

As it can be seen in the video, there is a drop down that allows the user to choose the noise they want to add to the image (Gaussian, Poisson, Salt & Pepper or Speckle). Every noise is added the same way, by using the MatLab function J = imnoise(I,'gaussian', 0, var_gauss); (in this example, using the Gaussian one, where it can be seen the last parameter, its variance, which has to be defined), where J is the new image and I the original one.

Once this decision is taken, if there is any variable to be determined, a slider will appear, allowing the user to modify the variance or density of the noise.

Finally, the power spectrum of both images can be obtained by using the MatLab function imagesc( log10(abs(fftshift(fft2(I2))).^2 )); after turning the truecolor RGB image into a grayscale one by doing I2 = rgb2gray(I);

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/ImageAndNoise3.mp4)

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/ImageAndNoiseGIF4-1.mp4)