# Lecture 18

The following practise performs several operations (dilatation, closing, erosion and opening) over a binary image. A binary image is one that consists of pixels that can have one of two colour, generally black and white.

First an image has to be loaded by using the image processing app provided by the teacher (make sure to load a binary image). Next, still in the teacher´s app, the Lecture 18 option has to be selected, from there the choose binary_images_operations.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Load.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Bfoto2.png)

Once the application is opened the user will find two drop down choice boxes and two slide bars. The first choice box determines the specific function the user wants to apply to the image (Dilatation, Erosion, Closing or Opening). The second choice box contains the type of structure of the transformation (Line, Cube, Square and Disk). The slide bars are used to set the parameters of the operations, with them the user is capable of altering more or less the image.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Default.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/operations.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/structures.png)

**Operations**
* Dilatation: The operation is done by an implemented matlab function. The effect of the function is to gradually enlarge the boundaries of regions of foreground pixels while the holes within those regions become smaller.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Dilatation.png)

* Erosion: The effect of the function is to erode away the boundaries of regions of foreground pixels, this is that the areas of foreground pixels shrink in size while the  holes within those areas become larger. The operation is done by an implemented matlab function.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Erosion.png)

* Opening: The function preserves the foreground regions that have a similar shape to the structuring element (line, cube, square or disk) while it eliminates all the other regions of foreground pixels. It is very similar to erosion but less destructive. It was done by an implemented matlab function.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Opening.png)

* Closing: The operation is done by an implemented matlab function. Closing has a similar effect to dilatation but less destructive. The function preserves the background regions that have a similar shape to the structuring element (line, cube, square or disk), while it eliminates all the other regions of background pixels.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Closing.png)

The user will have to choose the type of binary operation, structure and dimensions. After setting those parameters, to execute the program, press the execute button. Finally the altered image will appear in the right window.

Video: https://www.youtube.com/watch?v=gKZlmhDdhX8