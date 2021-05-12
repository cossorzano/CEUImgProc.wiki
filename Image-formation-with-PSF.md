The aim of this graphical interface application is to show the effect of PSF as a factor in an image degradation model. This distortion operator, called point spread function (PSF), in the spatial domain, describes the degree to which an optical system blurs (spreads) a point of light. The PSF is the inverse Fourier transform of the optical transfer function (OTF). In the frequency domain, the OTF is the Fourier transform of the point spread function (PSF). The distortion operator, when convolved with the image, creates the distortion. Typically the effect of having PSF results in a blurry image. No sense is perfect, in fact the lens itself adds its own distortion which results in an optical transfer function H (r,c), that when convolved with the original image it produces a distorted image. The complete image degradation model can be expressed with the following equation: 

![](https://github.com/cossorzano/CEUImgProc/blob/MaCeleste/wikiImages/degradation_model.png)

In order to demonstrate de effect of image degradation due to PSF and added noise the following application was designed: 

