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

> ![\Large PDF_I=\sum{h_I_k(g)}](https://latex.codecogs.com/svg.image?PDF(g)=\frac{H_I(g)}{R*C}&space;" title="PDF(g)=\frac{H_I(g)}{R*C} )
