Edge detection has many applications as an image processing tool, since the edges are basic features of the images and widely used. The medical filed is one of the most important ones, since we may appreciate more details on the images with the edge detection.


In order to extract the border of an image, the sobel gradient has been used; which is really useful to extract the border of an image. It is calculated as an approximation of the gradient function of an image of a certain intensity, to emphasise regions of high spatial frequency that correspond to edges. It is used to find the approximate absolute gradient magnitude at each point in an input grayscale image.

Since the image uploaded may be in color, the function rg2gray is used to convert a truecolor RGB image into the grayscale, getting rid of the hue and saturation but remaining the luminance. 
For the x direction and the y direction, the sobel mask is computed for each direction; and then the gradient of the image is then computed for the whole image matrix.
Gx is defined as the derivative in the x-direction; obtained by subtracting  the first row from the third row using the mask.
Gy, is defined, as well, as the derivative in the y-direction; obtained by subtracting  the first row from the third row using the mask.

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/formula_sobel.png" alt=" " width= 200"/></div>


***


The edge detected image can be obtained from the sobel gradient by using a threshold value, of 100 in this case. If the sobel gradient values are lesser than the threshold value, then it is replaced with the threshold value. 

- By clicking on the view original image button, the image that was loaded, will show again. This button was added in case the user want to check again the original image or compare it with the new ones. 
- With the sobel gradient button, the grayscale image with the sobel gradient computed, can be visualise and we can already appreciate the borders of the objects on the image.
-  With the edges button, the border of the objects on the image can be really good appreciate since we have computed the gradient and the threshold value; being extremely useful for detection of details.


***


<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/edges.png" alt=" " width= 400"/></div>

***

**EXAMPLE 1:**

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/butterfly.png" alt=" " width= 700"/></div>

***

**EXAMPLE 2:**

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/ct.png" alt=" " width= 700"/></div>