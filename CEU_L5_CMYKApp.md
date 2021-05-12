Images are constructed from three overlaid intensity maps:
- Each map represents the intensity of a different primary color. The most common used are the RGB (red, green, blue colors)
- The hues of the primaries do not matter as long as they are distinct. 
- The primaries are 3 vectors (or axes) that form a “basis” of the color space. 


Each color corresponds to a point in a 3D vector space 

LINK



According to the position of the axis, we could have the RGB model or the CMY


LINK



To obtain the values of CMY from the RGB, it can be applied the following formula:


LINK


The application takes an image, reads the RGB values, and transform into the new CMY ones.



LINK


