# Downsampling with and without anti-aliasing filter

This tool allows to downsample an image within different options. The alternatives to modify the image are by the absence or presence of an anti-aliasing filter. 

When downsampling a signal, or in this case an image, to prevent the creation of images at undesirable frequencies an anti-aliasing channel should be applied before the transformation. Such filter will prevent the copies of the signal's spectrum from being added together, hence the distortion that is characteristic of this type of procedure. 
 
Among the settings for the design of the filter, the one implemented has been Gaussian filtering. This procedure could be compared as low-pass filtering. In general, when downsampling an image with high-frequency contents, and with the purpose of avoiding aliasing artifacts, this filter will produce some kind of "blurring". 

