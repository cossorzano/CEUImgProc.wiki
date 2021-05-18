
This app applies for morphology operations to Grayscale and Colour Images: Dilation, Erosion, Opening and Closing.

In order to perform these operations, a Structuring Element must be employed. It is a shape, used to probe or interact with a given image, with the purpose of drawing conclusions on how this shape fits or misses the shapes in the image. It is represented as a matrix with logical values (1 o 0) that identifies the pixel of the image that is being processed and defines the neighborhood used in the processing of each pixel. To performed these morphology operations,  the Structuring Element is used as a moving window throw all the pixels of the image (in colour image, for all the 3 bands). 

The shape of this Structuring Element is introduced by the user as well as the size of it, where the possible shapes are:

    Disk: the number introduced represents the radius of a disk-shaped Structuring Element. For a radius=4

       0   0   1   1   1   0   0
       0   1   1   1   1   1   0
       1   1   1   1   1   1   1
       1   1   1   1   1   1   1
       1   1   1   1   1   1   1
       0   1   1   1   1   1   0
       0   0   1   1   1   0   0

    Diamond: It represents the distance from the origin of the Structuring Element up to the points of the diamond. For a distance=4

       0   0   0   0   1   0   0   0   0
       0   0   0   1   1   1   0   0   0
       0   0   1   1   1   1   1   0   0
       0   1   1   1   1   1   1   1   0
       1   1   1   1   1   1   1   1   1
       0   1   1   1   1   1   1   1   0
       0   0   1   1   1   1   1   0   0
       0   0   0   1   1   1   0   0   0
       0   0   0   0   1   0   0   0   0

    Octagon: It represents the distance from the origin of the Structuring Element up to the points of the sides of the octagon, measured along horizontal and vertical axes. It must be a non-negative multiple of 3. For a distance=3

       0   0   1   1   1   0   0
       0   1   1   1   1   1   0
       1   1   1   1   1   1   1
       1   1   1   1   1   1   1
       1   1   1   1   1   1   1
       0   1   1   1   1   1   0
       0   0   1   1   1   0   0

    Square: The number introduced represent the width of a square-shaped Structuring Element.

       1   1   1   1
       1   1   1   1
       1   1   1   1
       1   1   1   1

### Dilation

The dilation of an image involves assigning to each pixel, the maximum value found over the neighbourhood of the structuring element. The dilated value of a pixel x is the maximum value of the image in the neighbourhood defined by the SE when its origin is at x:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/dilation.png)

The MATLAB code that performs dilation, being “shape” the argument that define the shape of the Structuring Element, and “s” its size, for an Image of r rows an c columns (for a colour image, same procees for the 3 bands):

    se=strel(shape,s); %creates the Structuring Element
    nh=se.Neighborhood;
    size_nh=size(nh);
    r_nh=size_nh(1);
    c_nh=size_nh(2);
    cpad=floor(c_nh/2);
    rpad=floor(r_nh/2);
    hcorig=cpad+1;
    hrorig=rpad+1;
    padded_I= zeros(r+2*rpad,c+2*cpad);
    padded_I(hrorig:hrorig+r-1,hcorig:hcorig+c-1)= I;
    output_I=zeros(r,c);
   
    for i=rpad+1:rpad+r-1
		    for j=cpad+1:cpad+c-1
                            maximum_value=0;
			        neighbourhood=padded_I(i-rpad:i+rpad,j-cpad:j+rpad);	
                            for v=1:value
	                             for w=1:value
		                         maximum_value=max(maximum_value,(neighbourhood(v,w)*nh(v,w)));
	                             end
                            end
                            output_I(i-rpad,j-cpad)=maximum_value;
                end
    end

An example of Dilation for a 10 radius disk-shaped Structuring Element:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/dilation_v.gif)

### EROSION
The erosion of an image involves assigning to each pixel, the minimum value found over the neighbourhood of the structuring element. The eroded value of a pixel x is the minimum value of the image in the neighbourhood defined by the SE when its origin is at x:


![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/erosion.png)

The MATLAB code that performs erosion, being “shape” the argument that define the shape of the Structuring Element, and “s” its size, for an Image of r rows an c columns (for a colour image, same procees for the 3 bands):

    se=strel(shape,s); %creates the Structuring Element
    nh=se.Neighborhood;
    size_nh=size(nh);
    r_nh=size_nh(1);
    c_nh=size_nh(2);
    cpad=floor(c_nh/2);
    rpad=floor(r_nh/2);
    hcorig=cpad+1;
    hrorig=rpad+1;
    padded_I= zeros(r+2*rpad,c+2*cpad);
    padded_I(hrorig:hrorig+r-1,hcorig:hcorig+c-1)= I;
    output_I=zeros(r,c);
   
    for i=rpad+1:rpad+r-1
		    for j=cpad+1:cpad+c-1
                            minimum_value=inf;
			        neighbourhood=padded_I(i-rpad:i+rpad,j-cpad:j+rpad);	
                            for v=1:value
	                             for w=1:value
                                         value=neighbourhood(v,w)*nh(v,w);
                                         if value val~= 0
		                                 minimum_value=min(minimum_value,value));
                                         end
	                             end
                            end
                            output_I(i-rpad,j-cpad)=minimumm_value;
                end
    end

An example of Erosion for distance=10 of a diamond-shaped Structuring Element:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/erosion_v.gif)

### Opening

The opening of an image involves performing a grayscale erosion, followed by grayscale dilation. The opened value of a pixel is the maximum of the minimum value of the image in the neighborhood defined by the SE

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/opening.png)

An example of Opening for distance=9 of a octagon-shaped structuring element:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/opening_v.gif)

### Closing

The closing of an image involves performing a grayscale dilation, followed by grayscale erosion.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/closing.png)

An example of Closing for distance=10 width square-shaped structuring element:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/closing_v.gif)
