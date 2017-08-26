# Memory limits

The absolute largest image that you can load depends on the amount of RAM on your computer. For example, if your computer has 32GB of RAM, it could *theoretically* load a 32GB image plane (typically the images are not stored as a single large image, but are split depending on the z-plane, channel, and timepoints). In reality though, the operating system and MATLAB will require a certain amount of RAM, so the actual file size you can load is going to be much smaller.

There are several strategies that you should consider when working with large files (typically, any image plane > 1GB):

## Increasing the Java Heap Memory

If you are getting a message saying `java.lang.OutOfMemoryError: Java heap space`, you can try increasing the MATLAB's Java Heap memory.

To do this, click on Preferences on the Home tab. Under MATLAB --> General --> Java Heap Memory, increase the Java Heap Size to a larger value.

![Increasing the Java Heap Space](img/javaheapspace.png)

## Loading the image in tiles

If the image is still too large, you might have to consider breaking the image down into tiles. To do so, you will need to load in part of the image at a time.

To help with this, the class has a function called `getTile`. The syntax is `getTile(planeCoords, numTiles, tileIndex)`, where `planeCoords` is a 1x3 vector specifying the plane's [Z,C,T] coordinates, `numTiles` is a 1x2 vector specifying the number of tiles to break the image into [rows, columns], and `tileIndex` is the index of the tile to read. `tileIndex` operates like [matrix indexing in MATLAB](https://www.mathworks.com/company/newsletters/articles/matrix-indexing-in-matlab.html), in that the index increases first along the rows, then along the columns.

Example:

```matlab

bfObj = BioformatsImage('example.nd2');

%Break the image into 3 rows and 2 columns, and read in the 5th tile
imgData = bfObj.getTile([1,1,1], [3, 2], 5);

```

You can incorporate this into your processing code using a `for` loop:

```matlab

bfObj = BioformatsImage('example.nd2');

for ii = 1:6

	imgData = bfObj.getTile([1,1,1], [3, 2], ii)
	
	%Do something with the image
	
end

```

Note: This is similar to [getting an ROI](User-Guide/Using-the-Toolbox#getting-an-roi), but is packaged with a function that calculates the tile coordinates automatically.