In this practice, the designed tool takes as an input a sample image, and then outputs a new version of the input image with its channles partially or totally decomposed, in order to show how the RGB display is computed
After opening the teacher's app menu, and selecting an image, we navigate throught the menu until we arrive at lesson 4. There, a small window will pop out to show us the tool's options

The first option allows us to add gaussian noise to an image multiple times, and the computes the histogram, the autocorrelation and the PDS of the output image

![](https://github.com/cossorzano/CEUImgProc/blob/d2c77cf7ab047e232574ed67eec59a7ede5ae190/wikiImages/MATLAB-App-2021-05-12-14-02-19.gif)

![](https://github.com/cossorzano/CEUImgProc/blob/d2c77cf7ab047e232574ed67eec59a7ede5ae190/wikiImages/gaussian_TIBp2.jpg)

The second option allows for the same options, but adds salt and pepper noise to the image instead of Gaussian

![](https://github.com/cossorzano/CEUImgProc/blob/0dd49549030b1482956e4fb03dde7fc6d7c1698e/wikiImages/MATLAB-App-2021-05-12-20-18-46.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/0dd49549030b1482956e4fb03dde7fc6d7c1698e/wikiImages/saltpepper_TIBP2.jpg)

Finally, the third and last option adds speckle noise to the image, and computes the same operations as the other two, showing the image, the histogram, the autocorrelation and the PDS

![](https://github.com/cossorzano/CEUImgProc/blob/0dd49549030b1482956e4fb03dde7fc6d7c1698e/wikiImages/MATLAB-App-2021-05-12-20-19-08.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/0dd49549030b1482956e4fb03dde7fc6d7c1698e/wikiImages/speckle_TIBP2.jpg)
Thanks to that, we can see the images with different kinds of nise added to them, as well as useful information such as the histograms, autocorrelation and PDS of any image we want