This tool sharpens the image linearly and quadratically.
In order to do this, the high frequencies are extracted via a high pass filter and summed to the original image. These high frequencies are multiplied by alpha, which is a constant between 0 and 1 before being summed to the original image. This way, the user has control over how much sharpened the image gets (higher alpha will yield a stronger sharpening).
Alpha can be controlled via a slider:
(video)

The linear and quadratically sharpened images will be outputted in a figure, next to the original image. 

The equation for the direct linear and quadratic enhancements is: 

Linear:   ![](https://i.gyazo.com/4f7b780059fe1bc774e900cc111e1423.png)

Quadratic: ![](https://i.gyazo.com/1025e5eb5fbf3b6a3ad4b26564200e93.png)

A demo of its use is shown below: 
https://i.gyazo.com/aa00a50a01d203e8f70332ed024baec9.mp4



