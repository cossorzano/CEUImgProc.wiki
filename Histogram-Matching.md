**THEORY**

Histogram Matching is a method used to restore degraded images using other images taken in the same scene but with the original or better colors. 
It remap the degraded image I, so that it has, as closely as possible, the same histogram as the target image J. 
This is done by matching percentiles. For this, we need the Cumulative Density Function of both images (CDF). We have to replace all occurrences for each value Gi, in image I, with the value Gj, from image J, whose percentile in J is bigger or equal to the percentiles of Gi in I. With this we construct a look up table(LUT). In summary: 

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Captura%20de%20pantalla%202021-05-11%20a%20las%2018.08.26.png)



**CODE**

