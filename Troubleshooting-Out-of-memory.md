# Out of Memory Error (Troubleshooting)

## Increasing the Java Heap Memory

If you are getting a message saying `java.lang.OutOfMemoryError: Java heap space`, you can try increasing the MATLAB's Java Heap memory.

To do this, click on Preferences on the Home tab. Under MATLAB --> General --> Java Heap Memory, increase the Java Heap Size to a larger value.

![Increasing the Java Heap Space](img/javaheapspace.png)

## Understanding the limits of computer memory

The absolute largest image that you can load depends on the amount of RAM on your computer. For example, if your computer has 32GB of RAM, it could *theoretically* load a 32GB image plane (typically the images are not stored as a single large image, but are split depending on the z-plane, channel, and timepoints). In reality though, the operating system and MATLAB will require a certain amount of RAM, so the actual file size you can load is going to be much smaller.

There are several strategies that you should consider when working with large files (typically, any image plane > 1GB):
  
  + Load the image in partially [[Instructions]](user-guide/Using-the-toolbox#getting-a-partial-image)
  + Use the ``getTile`` method 