In this app, the input image specified by the user undergoes a process where different kinds of noises are added, before obtaining an output consisting on four elements: the image after the effects of the noise, its histogram, its autocorrelation and the PDS of the image.

After opening the teacher's app menu, and selecting an image, we navigate throught the menu until we arrive at lesson 15. There, a small window will pop out to show us the tool's options

The first option allows us to add gaussian noise to an image multiple times, and the computes the histogram, the autocorrelation and the PDS of the output image. We can select the number of realizations, as well as the intensity of the noise, which will determine its quantity.


![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/MATLAB-App-2021-05-18-19-58-37.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/imhist_gaussian.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/2D_autocorr_gaussian.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/3D_autocorr_gaussian.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/2D_PSD_gaussian.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/3D_PSD_gaussian.jpg)

The second option allows for the same options, but adds salt and pepper noise to the image instead of Gaussian


![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/MATLAB-App-2021-05-18-20-01-49.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/imhist_sp.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/2D_autocorr_sp.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/3D_autocorr_sp.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/2D_PDS_sp.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/3D_PSD_sp.jpg)

Finally, the third and last option adds speckle noise to the image, and computes the same operations as the other two, showing the image, the histogram, the autocorrelation and the PDS

![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/MATLAB-App-2021-05-18-20-03-59.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/imhist_speckle.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/2D_autocorr_speckle.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/3D_autocorr_speckle.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/2D_PSD_speckle.jpg)
![](https://github.com/cossorzano/CEUImgProc/blob/dd7ddcdd76bf71cc21449f28be030d945b236868/wikiImages/3D_PSD_speckle.jpg)
Thanks to that, we can see the images with different kinds of nise added to them, as well as useful information such as the histograms, autocorrelation and PDS of any image we want