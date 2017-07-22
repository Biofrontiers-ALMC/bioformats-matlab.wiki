# Getting images

## Image dimensions

In microscope images, the images are saved as "planes". Each plane has the following properties:

  * Z-plane (along the focal axis)
  * Channels
  * Timepoints
  * Series (mostly for multi-point images)
  
![Structure of an ND2 file](img/ND2Structure.png)

## Getting an image plane



Example:

``` matlab

%Initialize a BioformatsImage object
bfObj = BioformatsImage('example.nd2');

%Get the image plane Z=1, C=1, T=1
imgData = bfObj.getPlane(1, 1, 1);

%Get the image plane Z=9, C=1, T=1
imgData = bfObj.getPlane(9, 1, 1);

```