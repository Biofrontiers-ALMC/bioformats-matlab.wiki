This document lists some common commands for using the toolbox.

##### Table of Contents

- [Initializing a BioformatsImage object](#initializing-a-bioformatsimage-object)
- [Retrieving image information](#image-information)
- [Reading images](#reading-images)
- [Retrieving image metadata](#image-metadata)
  - [Timestamp of image](#getting-the-timestamp-for-a-single-plane)
  - [Get all timestamps](#getting-the-timestamps-for-all-images)


## Initializing a BioformatsImage object

To read an image, create a new BioformatsImage object with the filename as an argument:

```matlab
imgObj = BioformatsImage(filename);
```

**Example:**
```matlab
>> imgObj = BioformatsImage('example.nd2');
log4j:WARN No appenders could be found for logger (loci.formats.ClassList).
log4j:WARN Please initialize the log4j system properly.
```
**Note:** The ``log4j`` warning is displayed the first time the toolbox is used in the session. You can ignore these warnings.

If the file is not on the MATLAB path or in the current directory, specify the full filename.

**Example:**

```matlab
>> imgObj = BioformatsImage('C:\Users\Documents\example.nd2');
```

## Image information

Information about the image is available in the object properties:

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

**Image properties**

  + `sizeZ` refers to the number of z-planes in the image
  + `sizeC` refers to the number of channels
  + `sizeT` refers to the number of timepoints or frames
  + `seriesCount` refers to the number of series present in the image. The number of series will depend on how you set up the Nikon Jobs while recording the image
  + `pxSize` is the size of the pixels (specified in the units shown by `pxUnits`) for the [x, y] dimensions

## Reading images

### Ordering of the Image Planes

Microscope files typically consist of multiple images, which are called "planes". Each image plane is specified by the following properties:

  + Z-distance (along the focal axis)
  + Channel
  + Timepoint
  + Series (mostly for multi-point images)

This toolbox follows the **ZCTS** ordering convention.

### Getting an image plane

To get an image plane, use the `getPlane` method:

```matlab
I = getPlane(bfObj, Z, C, T);
```

where `I` is the output image, `bfObj` is the BioformatsImage object, and `Z`, `C`, and `T` are the Z-distance, channel and timepoint of the image plane you want.

**Examples:**

```matlab
>> %Get the image plane Z=1, C=1, T=1
>> I = getPlane(bfObj, 1, 1, 1);
>>
>> %Get the image plane Z=9, C=1, T=1
>> I = getPlane(bfObj, 9, 1, 1);
```

When specifying the channel, you can use either its name or its index. The order of the chnanels in the `channelNames` property is its index. For example, if `channelNames = {'GFP','YFP','CFP'}`, then the index of `CFP` would be 3.

**Example:**
```matlab
>> imgObj.channelNames

ans =

    {'GFP'}

>> %Get the image plane Z=1, C=GFP, T=1
>> I = getPlane(bfObj, 1, 'GFP', 1);
```

### Getting a partial image

If the image is large, it may be necessary (or faster) to read in a portion of the image at a time. You can specify an image region to get by specifying an 'ROI' parameter:

```matlab
I = getPlane(bfObj, Z, C, T, 'ROI', [top left width height]);
```

where ``[top left width height]`` is a 1x4 vector specifying the region-of-interest.

Example:

```matlab
%Get an ROI starting from the top left of the image, with a width and height of 100
imgData = getPlane(bfObj, 1, 1, 1, 'ROI',[1, 1, 100, 100]);

%Get an ROI starting from the coordinate x = 10, y = 20, with a width of 100 and a height of 200
imgData = getPlane(bfObj, 1, 1, 1, 'ROI',[20, 10, 100, 200]);
```

## Image metadata

### Getting the timestamp for a single plane

To get the timestamp of the current plane, simply provide additional arguments when using ``getPlane``:

```matlab
[I, ts, tsUnits] = getPlane(bfObj, Z, C, T);
```

**Example:**
```matlab
>> %Get the image data, the timestamp, and the time units of the plane Z=9, C=1, T=1
>> [imgData, timestamp, tsUnits] = bfObj.getPlane(9, 1, 1);
>> timestamp

timestamp =

  822.9243

>> tsUnits

tsUnits =

  's'

```

### Getting the timestamps for all images

To get the timestamp of the whole image at once, use the ``getTimestamps`` method:

```matlab
[ts, tsUnits] = getTimestamps(bfObj, Z, C);
```

**Note:** The algorithm allows you to get the timestamps for all images taken at a given Z-distance and channel.

**Example:**

```matlab
>> %Get timestamps for images at z = 1 and channel = 1
>> [ts, tsUnits] = getTimestamps(bfObj, 1, 1)
```

[Back to User Guide](/contents)
