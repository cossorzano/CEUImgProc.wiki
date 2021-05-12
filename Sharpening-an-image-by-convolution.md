This tool performs the convolution of an image with an edge detector matrix called Kernel.

As it can be seen in the video attached, this tool has various elements. Among those, the first one that can be found is an Alpha slider, being Alpha the level of intensity of the sharpening effect over the image, that can be changed between one execution and another. 

Then, a Drop Down called Kernel offers the user different different edge detectors. The first one is just a Default in case the user does not know what they prefer. The others are for vertical edges, another for horizontal ones, and a fourth one, a horizontal **and** vertical edge detector.

In the video, some of these options are tried out in order to illustrate the difference between them. However, maybe the user desires to try their own Kernel and how it works. For that reason, this tool also offers the possibility to modify the values of the matrix by hand, as it is also shown at the end of the video.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/SharpeningGIF5.gif)

Once the kernel is chosen, the convolution between this matrix and the original image is computed in order to get an enhanced image that shows all the edges of the original one. The result of this convolution is shown in the windows with the title 'Enhanced'.

Once this is done, this enhanced image is added to the original one, resulting in a sharpened image, which is are the ones located on the right and under the original image for easier comparison.



