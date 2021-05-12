An affine transformation consists of the combination of a translation and a rotation.

In the following image we can see how are the matrices that allow to carry out the translation and rotation individually.
![](https://github.com/cossorzano/CEUImgProc/blob/AnaDelgado/wikiImages/rotacion_traslacion.jpg )

Therefore, when combining both, we can obtain the transformation matrix used to apply a 2D affine transformation. the parameters used in the matrix have been designed to be specified by the user. However, there are certain default values that show possible output.

![](https://github.com/cossorzano/CEUImgProc/blob/AnaDelgado/wikiImages/DesignView_Affine2D.png )

After applying this matrix to the original image (with the default values), the result is:

![](https://github.com/cossorzano/CEUImgProc/blob/AnaDelgado/wikiImages/AffineTransformation.png )

When comparing the two images, you can see the interesting property that these types of transformations have, which is that parallel lines are transformed into parallel lines.