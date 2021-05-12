In this practice, the designed tool takes as an input a sample image, and then outputs a new version of the input image with its channels partially or totally decomposed, in order to show how the RGB display is computed.

After selecting an image and navigating from the menu in the teacher's app, we select the lesson 4, and click on the label of the RGB Display Patterns.
After that, a small window will appear, with the four different options available for us to alter:

Option 1 allows us to fill with zeroes the diagonals of the red channel of our image, resulting in small holes appearing on the red sides of the image. The borders of the cells are a good example of it.

![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/MATLAB-App-2021-05-12-20-25-43.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/r_ch_TIBP1.jpg)

Option 2 allows us to fill with zeroes the diagonals of the green channel of our image, resulting in small holes appearing on the green sides of the image. In this case, this is the most visible in our sample image, since there are a lot of green elements on it.

![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/MATLAB-App-2021-05-12-20-26-14.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/g_ch_TIBP1.jpg)

Option 3 allows us to fill with zeroes the diagonals of the blue channel of our image, resulting in small holes appearing on the blue sides of the image. In this case, it's best seen in the center of the cell's body.

![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/MATLAB-App-2021-05-12-20-26-27.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/b_ch_TIBP1.jpg)

Option 4 allows us to fill with zeroes the diagonals of all the RGB channelS of our image, resulting in small holes appearing all over the image, like small squares, representing the missing values in the matrix of channels of our image.

![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/MATLAB-App-2021-05-12-20-26-39.gif)
![](https://github.com/cossorzano/CEUImgProc/blob/04740005b8db2a27ee2836ef8f9d982338daf44b/wikiImages/all_ch_TIBP1.jpg)