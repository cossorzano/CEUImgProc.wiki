This tool provides two different functionalities to apply to an image: 

	Blurring the image
	Detect all the edges of an image
### Blur

If a blurred image is observed carefully then a common thing to notice is that image is smooth meaning edges are not observed. It can be said that the filter used for blurring is a low pass filter, because it allows low frequency to enter and stop high frequency. Here frequency means the change of pixel value. Around edge pixel value changes rapidly as blur image is smooth so high frequency should be filtered out.

For performing blur over the image, the app uses a moving window convolution. Convolution in 2D operates on two images, with one functioning as the input image and the other, called the kernel (window), serving as a filter.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/conv_formula.png)
 
where J(r,c) is the output image of convolving the window H(r,c) over the input image I(r,c).  
The moving average filter replaces each pixel with the average pixel value of it and a neighbourhood window of adjacent pixels. For this purpose, the moving average is defined as a matrix of n x n (specified by the user), where all values are 1/(n x n). The larger this value is, the blurrier effect is obtained. An example of a moving window for n=3:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/matrix_MW.png)
 
The steps that the algorithm follows are:

	1)Take the image (I) from the parent app and determine if it is a colour image or a grayscale image. Store the number of rows (r) and columns (c) in both variables. Also create another image (output_I) with the same number of rows and columns that I.

	2)Create the window filter as a squared matrix where all values are “1”, with a number of rows and columns of a value specified by the user.
	3)Apply zero-padding to the image (or to each channel of the image if it is a colour image), where for n rows and m columns of the window, the row padding (rpad) and the column padding (cpad) are:
                             cpad=floor(n/2)
                             rpad=floor(n/2)
	4)Convolve the image and the window, moving the window for centring the central pixel of the window at each pixel. As zero-padding has been performed at the image, the for loop that point each pixel of I starts at pixel (rpad+1,cpad+1) up to (rpad+r-1,cpad+c-1).
	5)At each pixel (i,j), the output image value at (i,j) will be the average of that pixels and the neighbours’ pixels taken with the window. (for a colour image, perform this step for the 3 channels). 

So the resulting code for MATLAB for a grayscale image (I) of "r" rows and "c" columns, and "value" the number specified by the user,  will be (for a colour image, same code for each band):

    window=ones(value,value);
    l=value*value;
    cpad=floor(value/2);
    rpad=floor(value/2);
    hcorig=cpad+1;
    hrorig=rpad+1;
    padded_I= zeros(r+2*rpad,c+2*cpad);
    padded_I(hrorig:hrorig+r-1,hcorig:hcorig+c-1)= I
    output_I=zeros(r,c);
    summatory=0;
    for i=rpad+1:rpad+r-1
		    for j=cpad+1:cpad+c-1
			        neighbourhood=padded_I(i-rpad:i+rpad,j-cpad:j+rpad);	
                            for v=1:value
	                             for w=1:value
		                         summatory=summatory+ neighbourhood(v,w);
	                             end
                            end
                            output_I(i-rpad,j-cpad)=round(summatory/l);
                            summatory=0;
                end
    end
		
This will be an example of the usability of the blur functionality of a colour image for a 17x17 blur:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/gif_BlurEdge.gif)

### Edge Dector

The aim of this functionality is to identify points in a digital image at which the image brightness changes sharply or, more formally, has discontinuities. Those points are typically organized into a set of curved line segments , termed  as edges.

For performing the edge detection functionality, the app also applies a moving window convolution, where the matrix that represents the window varies according to the desired edges that want to be detected. The user can specify which kind of edges want to be detected, between a list of options of: Vertical Difference, Horizontal Difference, Right Diagonal Difference and Left Diagonal Difference (or the combination of them). Each of these options compute the difference in the indicated direction, so Vertical difference will not include vertical edges, and so on. The combination of the 4 differences includes edges in all directions. So the matrixes for each differences, are defined as:

	Vertical Difference:

             0     0     0
            -1     2    -1
             0     0     0

	Horizontal Difference:

             0    -1     0
             0     2     0
             0    -1     0

	Right Diagonal Difference:

            -1     0     0
             0     2     0
             0     0    -1

	Left Diagonal Difference:

             0     0    -1
             0     2     0
            -1     0     0


        And the combination of them is the sum of their matrixes. 

The steps that the algorithm follows are:

        1-4) Same steps that Blur
	    5) At each pixel (i,j), the output image value at (i,j) will be the multiplication of each pixel (I_padded(v,w)) of the neighbourhood (taken with the window) with the corresponding matrix weight (H(v,w)).
        For a colour image, perform this step for the 3 channels. The output image should be converted to grayscale and adjust the intensity values of the pixels in order to observe better the edges.

So the resulting code for MATLAB for a grayscale image (I) of "r" rows and "c" columns, and for all directions detector,  will be (for a colour image, same code for each band):

    window=[-1,-1,-1;-1,8,-1;-1,-1,-1];
    cpad=floor(3/2);
    rpad=floor(3/2);
    hcorig=cpad+1;
    hrorig=rpad+1;
    padded_I= zeros(r+2*rpad,c+2*cpad);
    padded_I(hrorig:hrorig+r-1,hcorig:hcorig+c-1)= I
    output_I=zeros(r,c);
    summatory=0;
    for i=rpad+1:rpad+r-1
		    for j=cpad+1:cpad+c-1
			        neighbourhood=padded_I(i-rpad:i+rpad,j-cpad:j+rpad);	
                            for v=1:3
	                             for w=1:3
		                         summatory=summatory+(neighbourhood(v,w)*window(v,w));
	                             end
                            end
                            output_I(i-rpad,j-cpad)=summatory;
                            summatory=0;
                end
    end

This will be an example of the usability of the edge detector functionality of a colour image in all directions:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/edgedet.gif)
