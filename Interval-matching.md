## CeuL3_2ValuesMappingApp

![](https://github.com/cossorzano/CEUImgProc/blob/7250fd209fa31869ebce437e33cbe8eb3a9c7bb6/wikiImages/initialIntervalMatch.jpg)

This practice consists in selecting an interval of values from 0 to 255 corresponding to grayscale pixel values to then show on a new image the pixels of the gray image corresponding to the wanted values.  For this, two different transformations of the image into binary images using a threshold (minimum or maximum value respectively) are done to finally fuse both images with _difference _ mode and obtain the resulting image matching the interval desired by the user. The values matching the interval will appear in white while the excluded ones will appear in black. 

Key points:
* A RGB image is converted to a gray image.
* A gray pixel histogram distribution is given to facilitate the interval choices.
* Two sliders help to select the interval limits, where:
1. Slider for the minimum value must be restored if the minimum > maximum.
2. Slider for the maximum value is unable while the minimum value is not specified.
3. If _minimum > maximum_, a message is shown, and the sliders are restored to default values.

![](https://github.com/cossorzano/CEUImgProc/blob/7250fd209fa31869ebce437e33cbe8eb3a9c7bb6/wikiImages/intervalValues.jpg)

* The image is restored with every interval change.
* The application has the feature to export the obtained image to another window.

![](https://github.com/cossorzano/CEUImgProc/blob/7250fd209fa31869ebce437e33cbe8eb3a9c7bb6/wikiImages/intervalMatch.jpg)



***
> SHORT APPLICATION DEMO

![](https://github.com/cossorzano/CEUImgProc/blob/9c305bd84bc0ce4c0ec8d489197d3717d888a7bf/wikiImages/IntervalMatchingDemo.gif)