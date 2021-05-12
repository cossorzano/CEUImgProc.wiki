# Lecture 4
This matlab program is able to separate the channels from an image and apply to each of them different functions that can alter all the pixels within it.

First an image has to be loaded by using the image processing app provided by the teacher. Next, still in the teacher´s app, the Lecture 4 option has to be selected, from there the choose Separate channels.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Load.png)
![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/foto2.png)

Once the application is opened there will be 3 different drop down choice boxes that correspond to the channels Red, Green or Blue. All of them will include the same options: Identity, Sigmoidal and Invert.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/foto3.png)

* Identity option: this function generates an image that has the same unaltered channels than the original one.
* Sigmoidal option: this function operates the sigmoidal equation over the channel that has been chosen. The sigmoidal function is defined as: 1/(1+e^-x). In matlab x is the channel that the user has chosen and the one that is going to undergo the change. In order to keep the function within the 255 pixel range, the function is multiplied by 255.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/foto_simoidal.png)

* Invert option: this function reverses the channel chosen, the program inverts the channel by using the following equation: -x. X is the chosen channel and to keep it within the acceptable range we perform: 255-X.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/foto_invert.png)

When an option is selected to execute the program it is necessary to press the Execute button. Right after, the image generated will be displayed in the right window. Several channels can be altered at the same time, for example: The red channel can be left in the identity option while the blue and green can be in the sigmoidal or invert options. Furthermore, every or neither channels can be altered all at once. 

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/foto_serveral.png)

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/todos_cambiados_igual.png)

Video: https://www.youtube.com/watch?v=6wvwaFLCePY