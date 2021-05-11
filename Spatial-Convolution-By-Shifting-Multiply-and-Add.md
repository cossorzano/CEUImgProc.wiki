**THEORY**


For this convolution, we need to follow 4 different steps.

1. Make a copy of the image for each element in the kernel

2. Each copy is shifted relative to the original by the displacement of it's associated kernel element

3. Multiply each copy by the value of it's associated kernel element

4. Sum all the copies shifted and multiplied. 


**THE POGRAM**


When you access to L8. Spatial Convolution by Shifting Multiply and add, you can visualice two images. The one that is on the left is the original and the right one the output of the convolution. Moreover there is a drop down where you can choose one kernel, you have predefined 16 different kernels, but you could also chose to have a random one of either size 3x3, 5x5 or 7x7. This size can be chosen in the slider that appears with this option. 
This slider will appear as well in the first option, NxN blur. This slider is able to adapt to the nearest value when you click between two limits.
Finally, if you want to export the final image, you can push the button "Export".

**Video of the app**

https://www.youtube.com/watch?v=8NsXRGXPm9I

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/3o.gif)

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/4o.gif)


**THE CODE**

**Function operat(kernel)**

_Inputs_

--> The kernel.
 
_Explanation_

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/1.png)

**Function copyImage(I,deltax,deltay)**

_Inputs_

--> I- Input image

--> deltax- this is given by the for loop in the function operat, is the movement of the image in the x axis

--> delta- this is given by the for loop in the function operat, is the movement of the image in the y axis

_Outputs_

--> Copied image- the original image shifted by delta x and delta y. 

_Explanation_

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/2.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/3.png)


**The function MultiplyAdd(I,value)**

_Inputs_

--> I- is the copied image

--> value- The associated kernel element for this copied image define in the operat()

_Explanation_

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/4.png)

**Cases**

For each option in the dropdown we have a different kernel. All of them are defined in the same way, so here is an example. 

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/6.png)

But there are two exceptions:

--> The negative kernels

--> The NxN kernels, where you have to chose the size in the slider

The first one is here explained:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/7.png)

The second exception is solved by conditions with the slider value. If the value is between two we approximate it to the nearest one.