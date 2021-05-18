The binary reconstruction is a subtype of mathematical morphology, it has several applications such as image enhancement, image restoration, and noise reduction.
 
The binary reconstruction app follows several steps: First, we transform our uploaded image into a binary one, this is reached by transforming our image into an integer 8-bit type and multiplying by 255 (Casting a logical image). The second step consists of adding noise to our binarized image, the noise added is salt and pepper and it is regulated by creating a slider, in order to generate noise we need a probability, with the slider you will be able to regulate the noise and add as much as wanted. The third step consists of selecting the structural element for the reconstruction algorithm, this structural element (SE) is essential for operations like dilation and erosion, the syntaxis for the SE is the following: strel('disk', r,n); The disk represents the shape and the radius and the number of elements of restructuration. Lastly, the binary reconstruction is going to be performed for each channel of the image (channels as Red, Green and Blue).

The binary reconstruction algorithm is constituted of seven steps, which are crucial for obtaining a noiseless image.

The steps are the following:
1. Generate the structural element using the "valueH" obtained by the slider already mentioned. In this case, the radius and the number of elements of restructuration are going to be the same.
2. Perform the image opening to the noisy image already generated, the function used is known as "imopen" and the arguments for it are an image and the structural element generated in step 1.
3. Create a new variable T, which is going to be the same as J in this step, this will be needed in step 6.
4. Perform the image dilation to the image opened, which was the one generated in step 2. The dilation is obtained by the function "imdilate", the arguments are the image J from step 2 and the Structural Element.
5. Generate a new image J and it is going to be the logical operation "and", of two images, the Noisy one and the J from the previous step.
6. This step is crucial for the reconstruction process, will check if the image J is different from image T generated in step 3, whenever these two images are not the same then go to step 3 and repeat the process until the opposite. This step was implemented with a while(1) until the condition is not fulfilled.
7. The reconstructed image is obtained, here both T and J are the same, so it is needed to upload our image J by doing (J = T) and finally represent the reconstructed image.

The steps of the binary reconstruction algorithm are shown in a mathematical way in the following image:
![binReconAlgorithm](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/binrecalgoritm.PNG)




Binary reconstruction App representation:

-The original image:

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/binReconstruction%20image.jpg" alt="Original image " width= 300"/></div>

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/rgb-pascua-7630479.jpg" alt="Original image " width= 300"/></div>



-The noisy image generation (video):

![NoisyGeneration](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/noisegeneration.gif)


![BunnyNoisy](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/gifParte1.gif)


-The noisy image obtained:

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/noisy%20image.PNG" alt="Noisy image " width= 300"/></div>

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/saltpepper.PNG" alt="Original image " width= 300"/></div>


-The reconstruction image obtention using the algorithm (video):

![reconstruction](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/reconstructionobtention.gif)

![BunnyReconstruction](https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/gifParte2.gif)


-The reconstructed image:


<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/reconstructedimage.PNG" alt="Reconstructed image " width= 300"/></div>

<div align="center"><img src="https://github.com/cossorzano/CEUImgProc/blob/master/wikiImages/reconstructed.PNG" alt="Reconstructed image " width= 300"/></div>


