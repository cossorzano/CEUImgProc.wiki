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