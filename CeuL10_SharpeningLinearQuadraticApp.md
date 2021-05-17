This tool sharpens the image linearly and quadratically.
In order to do this, the high frequencies are extracted via a high pass filter and summed to the original image. These high frequencies are multiplied by alpha, which is a constant between 0 and 1 before being summed to the original image. This way, the user has control over how much sharpened the image gets (higher alpha will yield a stronger sharpening).
Alpha can be controlled via a slider:


The linear and quadratically sharpened images will be outputted in two separate figures when the **Export** button is pressed. 
The slider will respond automatically, showing a preview of the results.

The equation for the direct linear and quadratic enhancements is: 

Linear:   ![](https://i.gyazo.com/4f7b780059fe1bc774e900cc111e1423.png)

Quadratic: ![](https://i.gyazo.com/1025e5eb5fbf3b6a3ad4b26564200e93.png)

A demo of its use is shown below: 

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/videoTDI.gif)


