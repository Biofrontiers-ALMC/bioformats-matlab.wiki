Methods list for class BioformatsImage
=====

BioformatsImage
-----

  Create a new class object
 
  R = BIOFORMATSIMAGE(filename) returns the object in R.

delete
-----

 DELETE  Close the Bioformats Reader

getFalseColor
-----

 GETFALSECOLOR  Get a false (pseudo) color image
 
   I = GETFALSECOLOR(OBJ, ZPLANE, CHANNEL, TIME) will return a
   3D matrix representing the color image. The color of the
   image is determined by the lookup table (LUT) values written
   into the file metadata and might not be present in every
   file.
 
   Example:
     bfr = BioformatsImage('m83.tif');
   
     %Using getPlane will return a grayscale image
     grayI = getPlane(bfr, 1, 1, 1);
     imshow(grayI);
 
     %Using getFalseColor, we can get the psuedo-colored image
     fcImg = GETFALSECOLOR(bfr, 1, 1, 1);
     imshow(fcImg)

getPlane
-----

 GETPLANE  Get image at specified plane
 
   I = GETPLANE(OBJ, ZPLANE, CHANNEL, TIME) returns a grayscale
   image at the z-plane, channel, and time coordinates
   specified. Note that these coordinates start at 1 for the
   first plane. CHANNEL can either be a number or a string
   specifying the channel name (see the 'channelNames'
   property).
 
   I = GETPLANE(OBJ, ..., 'ROI', RECT) will return only the
   subimage specified by the rectangle RECT = [XMIN, YMIN,
   WIDTH, HEIGHT]. ROI stands for 'region of interest'.
 
   I = GETPLANE(OBJ, ZPLANE, CHANNEL, TIME, SERIES) will grab
   an image from a different series. Note that this will change
   the current series number.
 
   [I, TS, TSUNITS] = GETPLANE(...) will also return the
   timestamp TS and its units TSUNITS of the specified image
   plane. Note that not all image files will have this
   information - if it does not exist, a Java exception (error)
   will occur.
 
   Examples:
     bfr = BioformatsImage('coloredChips.png');
   
     %Get the red channel (CHANNEL = 1)
     R = getPlane(bfr, 1, 1, 1);
     figure;
     imshow(R);
   
     %Get the blue channel (CHANNEL = 3)
     B = getPlane(bfr, 1, 3, 1);
     figure;
     imshow(B)
 
     %Get a subimage showing the top left corner of the image
     I = getPlane(bfr, 1, 1, 1, 'ROI', [1, 1, 100, 100]);
     figure;
     imshow(I)

getTile
-----

 GETTILE  Split the image and return a single tile
 
   I = GETTILE(OBJ, ZPLANE, CHANNEL, TIME, NUMTILES, TILEINDEX)
   will split the image into the number of tiles specified,
   returning the tile at the index specified. This function
   could be useful for reading in large image files as the
   whole image does not need to be loaded into memory.
 
   NUMTILES should be a 1x2 vector specifying the [NUMROWS,
   NUMCOLS] the image should be split into. TILEINDEX should be
   a single number indicating the index of the tile to
   retrieve. The index follows typical MATLAB convention (i.e.
   down rows then columns).
 
   [I, RECT] = GETTILE(...) also returns the rectangle
   specifying the subimage returned. RECT = [MINX, MINY, WIDTH,
   HEIGHT].
 
   Example:
     bfr = BioformatsImage('coloredChips.png');
 
     %Divide the image into 2x2 tiles, displaying each in turn
     numTiles = [2, 2];
     for tileInd = 1:prod(numTiles)
        I = getTile(bfr, 1, 1, 1, numTiles, tileInd);
        imshow(I)
        title('Press any key to continue.')
        pause;
     end

getTimestamps
-----

 GETTIMESTAMPS  Get timestamps from the specified channel
 
   [TS, TSUNITS] = GETTIMESTAMPS(OBj, ZPLANE, CHANNEL) returns
   the timestamp information of all frames in the image plane
   specified. TS will be a vector with the timestamp of each
   frame and TSUNITS will be a string containing the units of
   the timestamp.
 
   Note that not all images will contain this data. If the
   image does not have timestamp information, a Java exception
   (error) will occur.