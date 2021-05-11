This application applies **changes in the saturation** of an image. The value of the new saturation can be selected by the user through a slider.  

The first thing that must be done to change the saturation of an image, is to transform it from rgb to hsv (rgb2hsv). Once this is done, the saturation can be modified in its corresponding channel, number 2 (hsv(:,:,2)). Finally, we will transform it back from hsv to rgb (hsv2rgb).

In order to do this, the components needed are:
* Slider: to choose the new value of the saturation
* Axes: every time the slider moves, the new image will be updated on this axes with the new saturation value.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/saturationChangeGift.gif?raw=true)
