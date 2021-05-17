This Tool for the Image Processing Application allows the user to compute de difference between 2 images, in 4 different ways. It also allows to change the parent image I and the second image J to compute the differences.

**IMAGE DIFFERENCE**

Computing the difference between images is a simple to understand operation: Pixel by pixel, we substract each value of the image to make the difference to the value of the original image to be differenciated. But calculating linear scaling may not be optimal, specially if the image has very low and very large intensity features, as the darker ones will not be very visible. For this, we use non-linear scaling, so not only we substract the values of each pixel, but we also do other operations on it. In order to properly get the intensity scaling we should use an image and the same image with a very low quality. Of course, we can compute the difference between any image, but the result won´t be used for scaling.

The result of the operation will have the dynamic range of its predecessors, but we may force the maximum dynamic range (0-255) to the image. This is done in the tool with a simple checkbox, wich determines if the image should have increased dynamic range or not.

We also have to take into consideration that both images should have the exact same size, as we are taking into consideration every pixel on the image array. Therefore, if the images are not equal we should modify the image so that both are equal. This can be done by croping the images:

```
             %I is the parent image and J the loaded image to do the differences
             [r1, c1, d1]=size(I);
             [r2, c2, d2]=size(J);
             minrow=min([r1,r2]);
             mincol=min([c1,c2]);
             I=imcrop(I,[0 0 mincol minrow]);
             J=imcrop(J,[0 0 mincol minrow]);
```
We first get the rows, columns and depth of both images, and then we choose the minimum number of rows and columns. With those we can create the crop rectangle, with those rows and columns. For the sake of simplicity the croping rectangle starts at the position (0,0).
If both images are the same size, the croping rectangle won´t remove any row nor column.

Now that we have same size images we can mak the calculations

**DIRECT METHOD**

The first method is very forward, we just simply substrate J (the loaded image) to I (the parent image) That gives us an image with the difference D. We then show that image in the tool menu:

```
             D = (I-J);
             if app.CheckBox.Value == 1
                 D = D*255;
             end
             app.PictureImage.ImageSource = D;
             app.PictureLabel.Text='DIRECT DIFFERENCE';
```

**ABSOLUTE METHOD**

The second method calculates the absolute difference, calculating first the maximum and minimum value of the parent image I, and then using them for the formula of the difference wich is: (D-m)/(M-m) where D = (I-J). We can also use a Matlab function to do so, which is imabsdiff(I,J):

```
             D = (I-J); 
             m= min(I(:));
             M = max(I(:));
             Ab=uint8(255*(D-m)/(M-m));
             Ab2 = imabsdiff(I,J) %las operaciones de arriba muestran la imagen en negro...
             if app.CheckBox.Value == 1
                 Ab2 = Ab2*255;
             end
             app.PictureImage.ImageSource = Ab2;
             app.PictureLabel.Text='ABSOLUTE DIFFERENCE';
```
**LOGARITHMIC METHOD**

The third method computes the logarithmic difference, so we need to calculate the logarithmic version of D, called L. We then use it on the following formula to get the final image: Lg = 255*L/max(L(:)) We need to store D as a double in order to get the logarithm.

```
             D = double(abs(I-J));
             L=log(D+1);
             Lg = uint8(255*L/max(L(:)));
             app.PictureImage.ImageSource = Lg;
             app.PictureLabel.Text='LOGARITHMIC DIFFERENCE';
```
**QUADRATIC METHOD**

The final method computes the quadratic difference, in which we simply square the image D: Cr = uint8(D.^2):

```
             D = abs(I-J);
             Cr = uint8(D.^2);
             if app.CheckBox.Value == 1
                 Cr = Cr*255;
             end
             app.PictureImage.ImageSource = Cr;
             app.PictureLabel.Text='QUADRATIC DIFFERENCE';
```

**DEMO**

The tool shows the image result of pressing one of the four buttons that have each of the methods. The user may load as many images as needed, and inside the tool, you can choose which images are going to be used in the differentiation.

Once the second image has been selected, simply push any button to get the desired image. You may check the dynamic range checkbox if you wish to have the maximum dynamic range

![DifferentiationDemo](https://github.com/cossorzano/CEUImgProc/blob/master/DIfferentiationDemo.gif)