# **Quantization of an image**

This tool allows to quantize an image in _n_ bits. Quantization is based on the discretization of the intensity values of an image. 

For the proper use of this application the user must specify the number of bits in which the image must be quantized. Given _k_ bits, the number of levels the digitized image holds is:

![](https://www.tutorialspoint.com/dip/images/bpp.jpg)

The lower the number of bits specified, the less the amount of intensity levels, hence the fewer colors the image will have.


![Captura de pantalla 2021-05-04 a las 11 03 32](https://user-images.githubusercontent.com/47367832/117025063-db8a2f80-acfa-11eb-9c85-0b1a3decb300.png)

The example demonstrates that from a certain level forward, the resultant image is the same as the original one, meaning that the 256 levels for each channel are not necessarily employed.  

![Captura de pantalla 2021-05-04 a las 17 47 40](https://user-images.githubusercontent.com/47367832/117031505-ef389480-ad00-11eb-8447-f84361b6bb2b.png)