###  Tool to compute PDF and CDF of an image

This tool takes one image and produces the **Probability Density Function(PDF)** and the **Cumulative Density Function (CDF)** of each channel. 

For the examples we will use the image:

[[https://user-images.githubusercontent.com/30638707/116207309-06dfae00-a740-11eb-9bdb-f67faa227a4c.jpg]]

On top of the graphs there are three check buttons, one for each channel, so you can observe any combination of channels you prefer. Even just one channel if you want it to.

[[https://user-images.githubusercontent.com/30638707/116203375-eb72a400-a73b-11eb-8a56-9f9c3d7aaad4.gif]]

Both axes are linked so if you zoom on one side, you'll zoom in the other graph as well in the same area of the ordinate axes. 

[[https://user-images.githubusercontent.com/30638707/116205474-1a8a1500-a73e-11eb-9a35-5c99c697ec53.gif]]


### Theory behind this application

To compute the Probability Density Function of an image you need to calculate first the histogram of said image and then divide the amount of pixels of each intensity by the total number of pixels of the image. The function to describe this is:

> ![\Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}](https://latex.codecogs.com/svg.latex?x%3D%5Cfrac%7B-b%5Cpm%5Csqrt%7Bb%5E2-4ac%7D%7D%7B2a%7D)
