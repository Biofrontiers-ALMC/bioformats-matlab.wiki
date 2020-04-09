# Getting Started

This document will help you get up to speed on installing and running the
toolbox.

[_TOC_]

## Installation

1. Download the latest version of the toolbox from the [Releases page](https://biof-git.colorado.edu/biofrontiers-imaging/bioformats-image-toolbox/-/releases).
2. Open the toolbox files (*.mltbx). Your system should prompt you to open the
   files with MATLAB. Select **Install**.
   
   Alternatively, if MATLAB did not start automatically:
   1. Launch MATLAB
   2. In MATLAB, navigate to the folder where the downloaded toolbox is saved
   3. Open the toolbox by double-clicking the file in the **Current Folder** panel
    
### Checking if toolbox is installed

You can check that the toolbox was correctly installed by clicking on **Add-Ons** > **Manage Add-Ons** in the Home tab. The toolbox should appear on the list.

### Uninstalling

To uninstall the toolbox:

1. Open the Add-Ons manager by clicking on **Add-Ons** > **Manage Add-Ons** in the Home tab
2. Find the toolbox, then click **Uninstall**

If you encounter a message saying the some files remain after uninstalling, remove the remaining files by:

1. Closing MATLAB
2. Navigate to the Add-Ons directory and delete the folder containing the remaining files. The folder should be named after the toolbox.

The default location of the Add-Ons directory is listed [here](https://www.mathworks.com/help/matlab/matlab_env/get-add-ons.html;jsessionid=ce68012b9fbd9b49614914fc79b2#buy5hl8-1). Alternatively, you can look up the location by clicking on **Preferences**  in the home tab, and then selecting **MATLAB** > **Add-Ons**.

## Basic Usage

This section describes a simple use case of reading in a Nikon ND2 image. If you
don't have a file available, you can download a demo image
[here](/uploads/3640f353ab6471783a1a72156d6f4f3e/fActin_5pc.nd2). Move the
download file to the MATLAB folder, or change the working directory to the
location of the downloaded image.

### Create a new object
In MATLAB, create a new BioformatsImage object:
```matlab
>> bfr = BioformatsImage('fActin_5pc.nd2');
```

**Note:** The ``log4j`` warning is displayed the first time the toolbox is used in the session. You can ignore these warnings.

If this is your first time running this object, the Bioformats toolbox will be
downloaded from the Open Microscopy group. If you do not have internet access, you can download the bfmatlab package
yourself
[here](http://downloads.openmicroscopy.org/bio-formats/5.7.1/artifacts/bfmatlab.zip).
Unzip the files and copy them into a subfolder named `bfmatlab` in the toolbox directory (see above for location
of the Add-On directory). The subfolder should be in the same folder as BioformatsImage.m.


### Inspecting image properties
The object properties list important information about the file, such as the
width and height, as well as the number of Z-planes (`sizeZ`), number of
channels (`sizeC`), and number of timepoints (`sizeT`).
```matlab
>> bfr
bfr = 
  BioformatsImage with properties:

        filename: 'D:\Projects\Bioformats Image Toolbox\code\tests\fActin_5pc.nd2'
           width: 800
          height: 1000
          series: 1
     seriesCount: 1
           sizeZ: 1
           sizeC: 1
           sizeT: 1
    channelNames: {'TRITC'}
          pxSize: [0.4596 0.4596]
         pxUnits: 'µm'
        bitDepth: 16
             lut: [3×65536 uint16]
       swapZandT: 0
```

### Read and display a frame

Image frames (or *planes*) are defined in order of **Z**-plane, **C**hannel,
**T**imepoint or *ZCT-coordinates*. Since the demo image only has a single
frame, we can read this in

```matlab
I = getPlane(bfr, 1, 1, 1);
imshow(I, [])
```

![Demo image](img/demo.png)

## Next steps

* Browse [the documentation](user-guide/contents) to learn more about what the toolbox can do.

## Help

If you need additional help installing or uninstalling the toolbox, please
contact us at biof-imaging@colorado.edu.