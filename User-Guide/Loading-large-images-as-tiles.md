# Loading the image in tiles

If the image is too large to load into memory, you might have to consider breaking the image down into tiles. To do so, you will need to load in part of the image at a time.

To help with this, the ``BioformatsImage`` class has a function called ``getTile``. The syntax is:

```matlab
I = getTile(bfObj, [Z, C, T], [numRows, numColumns], tileIndex)
```

The `tileIndex` is the index of the tile to read. The index increases first along the rows, then along the columns. For example, for a 3x3 matrix, tile index = 2 would be row = 2, column = 1.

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

Note: This method is functionally similar to [reading a partial image](user-guide/Using-the-toolbox#getting-a-partial-image), but with the convenience that the tile coordinates are calculated automatically.
