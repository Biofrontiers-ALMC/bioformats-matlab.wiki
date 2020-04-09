# Bioformats Image MATLAB Toolbox

This projects re-implements the [Bio-Formats Image Package](https://www.openmicroscopy.org/bio-formats/downloads/) as a MATLAB Toolbox. Use this Toolbox to read microscope files (such as Nikon .ND2) into MATLAB.

## Documentation

  + [List of methods](methods)

## Downloads and installation

Please visit the [Releases page](https://biof-git.colorado.edu/biofrontiers-imaging/bioformats-image-toolbox/-/releases) to download the latest version.

### Installation

**If you have an existing version of the toolbox, you will need to do a complete uninstallataion before updating. Please see [this page](user-guide/installing-the-toolbox#uninstalling-the-toolbox) for details**

1. Download the toolbox from the link listed above.
2. Open the downloaded .mltbx file in MATLAB.
3. Click **Install**. 

For more details, including how to verify your installation, please see the [User Guide](user-guide/Installing-the-toolbox)

## Recent Changes

Note: Older versions of the toolbox can be downloaded via Google Drive [here](https://drive.google.com/drive/u/0/folders/1UBVHdI_D0a51usAEsIbnlYCVCV7KimTX).

Version 1.1.0 [[Download](https://biof-git.colorado.edu/biofrontiers-imaging/bioformats-image-toolbox/uploads/15264a4131b576267eed7831f1b12590/Bioformats_Image_Toolbox__v1.1.0_.mltbx]
* Added function to get false color images
* Updated the arguments of getTile to match the new plane specification
* Updated help and examples

Version 1.0.3 [[Download](https://drive.google.com/file/d/1r0ERp-w1JiUPXXaFxPjhcY3Af9JIPndU)]
* Fixed issue where timestamp units were not assigned when getting timestamps from a file with missing time information. Now the timestamp units will return an empty string. This should help code compatibility.

Version 1.0.2 [[Download](https://drive.google.com/open?id=1HBp_tgKkaeQL6zWeyErjUMSHjsSMP5Xf)]
* Added handling when timestamp information is not present in ND2 metadata

Version 1.0.1 [[Download](https://drive.google.com/open?id=1qvetyGTGfWKVqsPVt7pz5D6X7pS2DtSs)]
* Fixed issue with getting timestamps (was returning incorrect index)
* Updated version of Bioformats library to 5.7.1 (fixes issue 328)

Version 1.0.0 [[Download](https://drive.google.com/open?id=0B4Zpfm0CPFgWNlZ3ajlYVm1YMW8)]
* Changed plane coordinate syntax (e.g. for `getPlane`) to (iZ, iC, iT).

Version 0.9.2 [Download](https://drive.google.com/uc?id=0B4Zpfm0CPFgWYkhRMTktZmFjUjg&export=download)
* Fixed an issue where the image file is not unlocked after deleting the BioformatsImage object.

Version 0.9.1
* Finalized the interface: getPlane syntax now requires (Z,C,T coordinates)
* Removed the image stack commands (unnecessary because users can write a quick for loop to get the stack they need)
