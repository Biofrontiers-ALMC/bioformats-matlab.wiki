# Issues with images containing multi XY locations

When using Nikon Jobs to acquire multi-site images, you may find that the image planes are *interlaced*.

![Non-interlaced image order](img/noninterlaced.png)

![Interlaced image order](img/interlaced.png)

When using `getPlane`, this could results in images which are out of order.

To handle this issue, use the function `getXYplane` instead.

## Getting an XY plane

Syntax: `imgObj.getXYplane(C, T, XYloc)` where `C` is the channel name/index, `T` is the timepoint, and `XYloc` is the location of the XY site.

Example:
```matlab

imgObj = BioformatsImage('path/to/amultiXYimage.nd2');

%Get channel 1, timepoint 10 of the XY location at index 2
imgData = imgObj.getXYplane(1, 10, 2);

```

Note that there is currently no way to read what the XY location labels are. However, it is likely that the location corresponds with the order that you set in the Jobs file.

You can also specify an ROI, and get timestamps and timestamp units, similarly to using getPlane (for more information, see [Using the toolbox](User Guide/Using the toolbox).