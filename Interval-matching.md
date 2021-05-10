## CeuL3_2ValuesMappingApp
This practice consists in selecting an interval of values from 0 to 255 corresponding to grayscale pixel values to then show on a new image the pixels of the gray image corresponding to the wanted values.  For this, two different transformations of the image into binary images using a threshold (minimum or maximum value respectively) are done to finally fuse both images with difference mode and obtain the resulting image matching the interval desired by the user. The values matching the interval will appear in white while the excluded ones will appear in black. 
Key points:
* A RGB image is converted to a gray image.
* A gray pixel histogram distribution is given to facilitate the interval choices.
* Two sliders help to select the interval limits, where:
           1. Slider for the minimum value must be restored if the minimum > maximum.
           2. Slider for the maximum value is unable while the minimum value is not specified.
           3. If minimum > maximum, a message is shown, and the sliders are restored to default values.
* The image is restored with every interval change.
* The application has the feature to export the obtained image to another window.
