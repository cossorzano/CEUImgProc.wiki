**Color matrix corrections with color pairs**

This tool calculates the color matrix correction given certain pairs of vectors (of 2 images). 

In the code, the matrix of color correction is called A, and the ones of the images are called I and J.

The user has the possibility to introduce 3 or more than 3 vectors pair. This is because 3 is the minimum needed to calculate the matrix. The options are given using a dropdown.

When choosing 3, some labels and Edit fields will be displayed as shown in the image (before this they are not visible -> this is done  setting the visibility off )

[[https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/interface.jpg]]

When the vectors are introduced they are taken to form the matrixes (I and J) A is calculated applying the following equation:

[[https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Equation_3x3.jpg]]

And then an image with those changes is displayed


If the user selects in the Dropdown the option "more than 3", appears an editable text field to introduce the number of vectors that are going to be introduced and then editable text fields will be created for the user to introduce the coordinates. All these vectors will be introduced to form a matrix (I or J)

[[https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/create_edits.jpg]]

To calculate A is applied the following equation: (as I is not a square matrix for this case it is not possible to apply the same equation mentioned before)

[[https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Equation_N.jpg]]

Finally, an image with those changes will be displayed.


