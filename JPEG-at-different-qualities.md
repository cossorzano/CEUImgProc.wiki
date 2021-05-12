This tool allows the comparison of JPEG images at different qualities of the compressed JPEG file.
The rate of compression is chosen by the user, with a possible range of [0,100], where 0 is the lowest quality and highest compression and 100 is the highest quality and lowest compression.

This tool consists of two images and a slider. The first image is the original image that the user chose and the second image is the result of the quality chosen by the slider. To simplify its use, there is no execute button; once the value on the slider selected, the modified image it’s updated.

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/JPEGqualities.gif" width= 700"/></div>

***

<div align="center">Close up comparison of the original image to the JPEG image at 10% quality </div>
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/comparison1.PNG" width= 700"/></div>

***

<div align="center">Close up comparison of the original image to the KPEG image at 25% quality</div>
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/comparison2.PNG" width= 700"/></div>

***

- For the utilization of this tool, the method `imwrite()` is applied to the original image, as it has the option to choose the quality compression percentage desired. This method is included in the Image Processing Toolbox. 
