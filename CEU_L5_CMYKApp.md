Images are constructed from three overlaid intensity maps:
- Each map represents the intensity of a different primary color. The most common used are the RGB (red, green, blue colors)
- The hues of the primaries do not matter as long as they are distinct. 
- The primaries are 3 vectors (or axes) that form a “basis” of the color space. 


Each color corresponds to a point in a 3D vector space 

![link1](https://github.com/cossorzano/CEUImgProc/blob/e7de630fd73d3d3e6fe349b0108ce04c7a2dacd3/wikiImages/Hec1.png)



According to the position of the axis, we could have the RGB model or the CMY


![Link2](https://github.com/cossorzano/CEUImgProc/blob/e7de630fd73d3d3e6fe349b0108ce04c7a2dacd3/wikiImages/Hec2.jpg)
![Link3](https://github.com/cossorzano/CEUImgProc/blob/e7de630fd73d3d3e6fe349b0108ce04c7a2dacd3/wikiImages/Hec3.jpg)


To obtain the values of CMY from the RGB, it can be applied the following formula:




![Link4](https://github.com/cossorzano/CEUImgProc/blob/e7de630fd73d3d3e6fe349b0108ce04c7a2dacd3/wikiImages/Hec4.png)


This is the interface of the application:
![Link6](https://github.com/cossorzano/CEUImgProc/blob/03f03b005a2a62f474fd3ab3b157c0a1bd328d4e/wikiImages/Hec6.png)


This is the figure after executing with the CMYK button pressed:



![Link7](https://github.com/cossorzano/CEUImgProc/blob/03f03b005a2a62f474fd3ab3b157c0a1bd328d4e/wikiImages/Hec7.png)

This is the figure after executing with the RGB button pressed:

![Link 8](https://github.com/cossorzano/CEUImgProc/blob/03f03b005a2a62f474fd3ab3b157c0a1bd328d4e/wikiImages/Hec8.png)


The code for computing the CMYK is the following:

![Link5](https://github.com/cossorzano/CEUImgProc/blob/e7de630fd73d3d3e6fe349b0108ce04c7a2dacd3/wikiImages/Hec5.png)

The application reads an image (for example: 'fluorescenceCells.jpg'), takes the values of each channel:
- Red (Layer 1)
- Green (Layer 2)
- Blue (Layer 3)
Then, the CMY colors are calculated following the formula previously commented.
It's important to cast the values to double type, and after that, casting again to uint8 type.
As we are working with integers of 8 bits, each color is multiplied by 255 (maximum value 2^8) on each channel.
Afterwards, each channel and the combination of the three of them are plot


Here is a video showing how the application works:
https://youtu.be/xSS_hf95M1U





            
            