This application has been created to compare images with different qualities. After executing it, we will obtain three images. The first will show the image with a % quality (which must be the same as the original). The second will display the image with another % quality. And finally, a comparison will be made between the two and the difference that exists will be shown.

To do the comparison between both images we could do linear scaling, but we should try to avoid it because it is not always appropriate. If the image has some important features with very low intensity values and others that are large, the darker features may not be visible in a linearly scaled result. In such cases nonlinear scaling can perform better. Specifically, in this application it has been chosen a scaled version of D = abs(I-J); where I is the original image and J was the quality-0 jpeg copy. 

The interface of this application offers two options. 
The first one executes by default the comparison between an image with 100% quality vs one with 0% quality. 
![](https://github.com/cossorzano/CEUImgProc/blob/AnaDelgado/wikiImages/FirstOption_Qualities.png )

The second option provides the possibility for the user to select any percentage of quality in a range from 0 to 100.
![](https://github.com/cossorzano/CEUImgProc/blob/AnaDelgado/wikiImages/SecondOption_Qualities.png )

To extend this practice, we could add different versions that compare the image with different qualities, thus obtaining more variety.