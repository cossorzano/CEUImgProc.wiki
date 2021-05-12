# Steganography

This tool its to compute steganography tehnique on an image, that consist on hiding an image inside another.
Steganography is more discreet than cryptography.

To compute it, both images (original,and message) must have the same size, for the application to be of general use, the tool itself will convert the images to be of the same dimensions(256x256). 

To understand this technique, it should be taken  into account that a digital image is a finite set of digital values, called pixels. Each pixel has three values (RGB) and each RGB value is of 8 bits; the main idea of steganography is  to replace the less significant bits from an image with the most significant bits from the other image(message image).

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/steganographyexplanation.PNG)

To run this program you should start from the general app menu, once there, you should  load the image you want to encrypt the message image in. Next, go to Lecture 11->Pixelization and Quantization and click on the Steganography button:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/generalappmenuSteg.gif)

Once you clicked on it a new menu like this will appear, to start using the tool you must decide if you want your message image to be the one stablished by default, or, if on the other hand you want to change it, you should click on the change button to load the new message image.

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/Stegochangemessage.gif)

Once you have both images, to run the tool, you should move the slider to the number of bits you want to compute the steganography with, and wait a little bit to see the result (NOTE that it takes time to compute it, so do not move the slider until the task is completed!).

Small demo:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/StegoHide3bitsDemo.gif)

After the steganography computation is completed, If you want to extract the hidden message image from the Stego image you should click on the Extract button.

Small demo of extracting the message:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/StegoExtractMessage.gif)

If you hide a small amount of bits the change will be practically imperceptible to the naked eye, while if you hide a large amount, you could appreciate the hidden message image.

Observe the diffrence between hidden 3 bits vs 7 bits:

3 bits:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/3bitStegoImage.PNG)

7 bits:

![](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/7bitStegoImage.PNG)

Youtube video tutorial of the practice:
https://youtu.be/AGnX7xV0Hok

