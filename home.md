# Bioformats Image MATLAB Toolbox

This project aims to produce a more user-friendly version of the OME Bio-Formats Toolbox. To achieve this, the Bio-Formats toolbox is implemented as an [object](https://www.mathworks.com/discovery/object-oriented-programming.html) in MATLAB.

## Download the latest version

**Latest version:** [1.0.3](https://drive.google.com/file/d/1r0ERp-w1JiUPXXaFxPjhcY3Af9JIPndU/view?usp=sharing)

### Installation

**If you have an existing version of the toolbox, you will need to do a complete uninstallataion before updating. Please see [this page](user-guide/installing-the-toolbox#uninstalling-the-toolbox) for details**

Open the downloaded .mltbx file in MATLAB and click Install. For more details, including how to verify your installation, please see the [User Guide](user-guide/contents)

## Documentation

  * [User Guide](user-guide/contents)
  * [Developers' Guide](developers manual/contents)

## Recent Changes

Version 1.0.3 [Download](9)https://drive.google.com/file/d/1r0ERp-w1JiUPXXaFxPjhcY3Af9JIPndU)
* Fixed issue where timestamp units were not assigned when getting timestamps from a file with missing time information. Now the timestamp units will return an empty string. This should help code compatibility.

Version 1.0.2 [Download](https://drive.google.com/open?id=1HBp_tgKkaeQL6zWeyErjUMSHjsSMP5Xf)
* Added handling when timestamp information is not present in ND2 metadata

Version 1.0.1 [Download](https://drive.google.com/open?id=1qvetyGTGfWKVqsPVt7pz5D6X7pS2DtSs)
* Fixed issue with getting timestamps (was returning incorrect index)
* Updated version of Bioformats library to 5.7.1 (fixes issue 328)

Version 1.0.0 [Download](https://drive.google.com/open?id=0B4Zpfm0CPFgWNlZ3ajlYVm1YMW8)
* Changed plane coordinate syntax (e.g. for `getPlane`) to (iZ, iC, iT).

Version 0.9.2 [Download](https://drive.google.com/uc?id=0B4Zpfm0CPFgWYkhRMTktZmFjUjg&export=download)
* Fixed an issue where the image file is not unlocked after deleting the BioformatsImage object.

Version 0.9.1
* Finalized the interface: getPlane syntax now requires (Z,C,T coordinates)
* Removed the image stack commands (unnecessary because users can write a quick for loop to get the stack they need)
