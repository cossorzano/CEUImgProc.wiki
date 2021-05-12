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

The application takes an image, reads the RGB values, and transform into the new CMY ones.





![Link5](https://github.com/cossorzano/CEUImgProc/blob/e7de630fd73d3d3e6fe349b0108ce04c7a2dacd3/wikiImages/Hec5.png)


