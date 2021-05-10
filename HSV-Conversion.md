## Tool that performs an HSV conversion and represents RGB images
This tool takes an image and allows the user choosing between two options:

The first button: Ables the user performs the HSV Conversion, which implements the matlab function (rgb2hsv).
It returns the images of the Hue, Saturation and Value in the same figure. Additionally filling the fourth position of the figure window is the HSV image (interpreted in RGB).  


<div align="left"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/HSVmenu_mmsan.jpg" alt="HSV Conversion Figure" width= 400"/></div>

<div align="right"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/HSVConversion_mmsan.jpg" alt="HSV Conversion Figure" width= 400"/></div>


Moving on to the second button, it shows also in a fourth division window figure the Red, Blue, Green images as the RGB, which is the same as the original image choosen.

<div align="right"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/RGBrepresentation_mmsan.jpg" alt="HSV Conversion Figure" width= 400"/></div>

Implementing this tool there were some important factors to consider:
- Some already comented as the HSV representation which is RGB interpreted
- When representing the RGB separately there have been problems when applying the matlab (tiledlayout) method, which allows the representation of different images in the same figure, since it was not compatible with the color map function. Therefore, in order to represent the different colors, it was necessary to indicate the zeros and the matrix variable according to the color, in a different way to the one we normally use.