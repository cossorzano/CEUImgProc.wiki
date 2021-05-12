# Notch Filter
The Notch filter is characterized by rejecting a given frequency, between the upper and lower cutting frequencies. When we talk about the filtration of periodic noise by a Notch filter in image processing, we mean that is necessary to apply the following steps:
1.	Take the FFT of the input image. F = fft2(I). 
2.	Display the log power spectrum of the fftshift-ed F. 
3.	Find the locations, xi, of the spikes that correspond to the periodic distortion. 
4.	Create a 1-band image, M, of class double the same size as I. 
5.	Set all M’s pixels to 1.0. 
6.	Let N(xi) be a neighborhood of xi with area sufficient to cover the spike at xi. 
7.	For each xi do: for each yj ϵ N(xi), set M(yj) = 0. 
8.	Take the ifftshift of M. 
9.	For each band, k, of the image let Gk = Fk .*M. 
10.	Then the noise-reduced image is: J = real(ifft2(G)).
This app is going to do all those things and manages to filter out the noise. The Notch filter will then be applied to these two images. These images are noisy, and the goal is to remove it using that filter.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Image%20with%20noise.jpeg) 
