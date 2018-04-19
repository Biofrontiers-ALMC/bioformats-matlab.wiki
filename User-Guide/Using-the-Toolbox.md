# Using the Toolbox

[[_TOC_]]

The Bioformats Image Toolbox is implemented using MATLAB's [object-oriented programming (OOP) framework](https://www.mathworks.com/help/matlab/object-oriented-programming.html). This framework makes it easier to implement functionality, but requires a slightly different syntax when using the code.

The following definitions could be useful:
* 'class' refers to the actual toolbox code or m-file. Serves as the template for an object.
* 'object' refers to an instance (or a specific realization) of a class. Think of this as a "thing" that you interact with.

## Initializing a BioformatsImage object

To create a new BioformatsImage object, assign it to a variable:

```matlab

imgObj = BioformatsImage;

```

To actually read a file, you have to specify the filename. You can do this by either setting the filename property (will be shown below), or by initializing the object with the filename as an argument:

```matlab

imgObj = BioformatsImage('example.nd2');

```

<<<<<<< HEAD
Note: `example.nd2` is a file that is included in the Bioformats Image Toolbox.

## Object properties
=======
## Image information (height, width, number of planes etc)
>>>>>>> 7ead626... WIP: Updating using the toolbox

To get the object properties, you can display the variable by calling it in the Command Window:

```matlab

>> imgObj

imgObj =

  BioformatsImage with properties:

        filename: 'C:\Users\Jian Tay\Documents\MATLAB\Add-Ons…'
           width: 200
          height: 250
          series: 1
     seriesCount: 1
           sizeZ: 1
           sizeC: 1
           sizeT: 1
    channelNames: {'GFP'}
          pxSize: [1.8405 1.8405]
         pxUnits: 'µm'

```

Notes:

* `sizeZ` refers to the number of z-planes in the image
* `sizeC` refers to the number of channels
* `sizeT` refers to the number of timepoints or frames
* `seriesCount` refers to the number of series present in the image. The number of series will depend on how you set up the Nikon Jobs while recording the image
* `pxSize` is the size of the pixels (specified in the units shown by `pxUnits`) for the [x, y] dimensions

When [getting an image plane](User Guide/Getting images), you can specify the channel using either its name or its index. The order of the chnanels in the `channelNames` property is its index. For example, if `channelNames = {'GFP','YFP','CFP'}`, then the index of `CFP` would be 3.

## Getting images

### Image dimensions

<img src="img/ND2Structure.png" width="70%" alt="Structure of an ND2 file")

In microscope images, the images are saved as "planes". Each plane is specified by the following properties:

  * Z-plane (along the focal axis)
  * Channels
  * Timepoints
  * Series (mostly for multi-point images)

These are also known as ZCT or ZCTS coordinates.

### Getting an image plane

To get an image plane, use the function `getPlane` on the BioformatsImage object:

``` matlab

%Initialize a BioformatsImage object
bfObj = BioformatsImage('example.nd2');

%Get the image plane Z=1, C=1, T=1
imgData = bfObj.getPlane(1, 1, 1);

%Get the image plane Z=9, C=1, T=1
imgData = bfObj.getPlane(9, 1, 1);

```

### Getting the timestamp

To get the timestamp of the current plane, provide additional output arguments:

```matlab

%Get the image data, the timestamp, and the time units of the plane Z=9, C=1, T=1
[imgData, timestamp, tsUnits] = bfObj.getPlane(9, 1, 1);

>> timestamp

timestamp =

  822.9243

>> tsUnits

tsUnits =

s

```

### Getting an ROI

You can specify an image region to get by specifying an 'ROI' parameter. The argument for this parameter should be a 1x4 vector specifying the [top left width height] of the sub-image.

Example:

```matlab

%Get an ROI starting from the top left of the image, with a width and height of 100
imgData = bfObj.getPlane(9, 1, 1, 'ROI',[1, 1, 100, 100]);

%Get an ROI starting from the coordinate x = 10, y = 20, with a width of 100 and a height of 200
imgData = bfObj.getPlane(9, 1, 1, 'ROI',[20, 10, 100, 200]);

``
