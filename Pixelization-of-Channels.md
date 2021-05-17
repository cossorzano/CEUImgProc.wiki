This tool computes the **pixelization of an image.** To achieve this, the user must indicate the factor of pixelization. This tool will make a 2x2, 4x4, 8x8 or 16x16 block average depending on the factor chosen and replace all those pixels by that average. The larger the factor of pixelization, the lower the resolution.
In other words, the pixels of the resultant image are the average of the N x N blocks in the original image.<br/><br/>
The user must select if the desired pixelated image has all bands equal or R, G and B pixelated by different factors.
* If the **All bands equal** option from the drop-down menu is selected, the then the factor by which the image must be pixelated is chosen from the radio button options: 2x, 4x, 8x, 16x. After clicking execute, a new window will appear with the resultant image, which is the original image pixelated by that factor.
<br/><br/>
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Pixelization.gif" alt=" " width= 700"/></div>
<br/><br/>
<div align="center">Original image fluorescence cells<br/><br/></div>
<div align="center">
<img src="https://github.com/cossorzano/CEUImgProc/blob/master/fluorescenceCells.jpg" width= 250" title="Original image"/><br/><br/></div>
<br/><br/>
<div align="center">These are the 2x, 4x, 8x and 16x resultant images taking  “fluorescenceCells.jpg” as the original image.</div>
<div align="center">
<img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/All_bands_equal_2x.jpg" width= 200 title="2x"/>
<img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/All_bands_equal_4x.jpg" width= 200 title="4x"/>
<img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/All_bands_equal_8x.jpg" width= 200 title="8x" />
<img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/All_bands_equal_16x.jpg" width= 200 title="16x"/>
</div>

* If the **R,G,B Bands** option from the drop-down menu is selected, then a factor for each color channel must be selected. In this ption, there is also a button of 1x, with the possibility of leaving that color channel as the original. (As it does the 1x1 pixel average, it remains the same). After clicking execute, two new windows will appear: one of them shows  the image of each color channel pixelated by the factor indicated and the second one shows the image resultant from the merging of those three channels
> * It must be taken into consideration that this option can only be used with an image with 3 channels. If the image has another number of channels, a message appears on screen warning the user.

<div align="center"> Here is an example taking 8x as the factor for the red channel, 4x factor for the green channel and 2x for the blue channel.<br/><br/></div>
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Pixelization2.gif" width= 700"/>
<br/><br/>
<div align="center"> <img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/RGBbands1.jpg" title="Pixelization by color" width= 800/></div>
<div align="center">Image with merged color channels (each channel different pixelization factor) </div>
<div align="center"> <img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/RGBbands2.jpg" width= 400 title="Pixelization with color channnels merged"/></div>

***

<div align="center"> Here is another example taking 4x as the factor for the red channel, 1x factor for the green channel (leaving that channel the same as the original “fluorescenceCells.jpg” image) and 8x for the blue channel.<br/><br/></div>
<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Pixelization3.gif" width= 700"/>
<br/><br/>
<div align="center"> <img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/RGBbands3.jpg" title="Pixelization by color" width= 800/></div>
<div align="center">Image with merged color channels (each channel different pixelization factor) </div>
<div align="center"> <img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/RGBbands4.jpg" width= 400 title="Pixelization with color channnels merged"/></div>

***

