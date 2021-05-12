# Increase decrease brigthness

A digital image is a grid of squares, each of which contains a single color. Each square is called a pixel. 
Color images are formed by three intensity maps. There is an intensity map for each channel (red, green, and blue). Each pixel in a color image is going to be a three-element vector, these images have three values per pixel. The values they can take are in range of [0,255].
This app consists of increase or decrease the brightness of the three channels separately. What is actually does is increase or decrease pixel values depending on the channel we choose. To achieve this, the sliders will be used to modify the brightness shifts. Each slider will alter the pixel values. Depending on which slider is used, some values or others will be changed, and the final image will be one way or another.

Here is how the app works. Specifically, it will be applied on the following original image (fluorescent cell image):

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/fluorescenceCells.jpg)

If you move the slider in the upward direction, it is seen as the brightness values in the red channel increase. Compared to the original image, you can see how the originally red areas shine brighter. However, if you move the slider down it is seen as those brightness levels disappear. The closer the values of pixel of the red channel to 255, the brighter it will be. 

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/RojoAlto2.png) ![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/RojoBajo.png)

The same is true for the other two channels (green and blue).
In the gif attached bellow you can see how the image changes according to the different combinations of brightness in the different channels.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/VideoIDBrigthness2mp4.gif)




