**THEORY**

Histogram Matching is a method used to restore degraded images using other images taken in the same scene but with the original or better colors. 
It remap the degraded image I, so that it has, as closely as possible, the same histogram as the target image J. 
This is done by matching percentiles. For this, we need the Cumulative Density Function of both images (CDF). We have to replace all occurrences for each value Gi, in image I, with the value Gj, from image J, whose percentile in J is bigger or equal to the percentiles of Gi in I. With this we construct a look up table(LUT). In summary: 

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Captura%20de%20pantalla%202021-05-11%20a%20las%2018.08.26.png)



The histogram matching can be done in 3 different ways:

* Luminance to Luminance ---> Histogram matching between the luminance of both images
* Band to Band ---> Each band of the RGB of the image I makes the histogram matching with the RGB of J.
* Luminance to Band ---> The luminance of the input image make the histogram matching with red, green and blue channels of J.



**THE PROGRAM**

When you access to L4. HistogramMatching, you have to chose your target image that has been loaded before. Then pick one of the three possible ways of computing the histogram matching, and pulse the Execute button.


**Video**

https://www.youtube.com/watch?v=xmhYNL103NY

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/4v.gif)




**THE CODE**

Fist we have to create the variables for the images.

**Function to compute the luminance** 

_Inputs_

- Image

_Outputs_

- The luminance of the image

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/1f.png)


**Function to compute the CDF of an image** 

_Inputs_

- Image

_Outputs_

- The CDF of the image

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/1CDF.png)


**Function to compute a Look Up Table from CDF** 

_Inputs_

- CDF of the degraded image
- CDF of the target image

_Output_

- The LUT for changing the values of I to have similar histogram to J's.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/1LUT.png)

**Option 1: Luminance to Luminance**

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/1LL.png) 

**Option 2: Band to Band**


**Option 3: Luminance to Band**

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/1W.png)


**EXAMPLE**

We have this degraded image:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Degraded.png)

We have this target image:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Target.png)

Luminance to Luminance:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/LULU.jpg)

Band to Band:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/BABA.jpg)

Luminance to Band:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/LUBA.jpg)