# Bioformats Image MATLAB Toolbox

This project aims to produce a more user-friendly version of the OME Bio-Formats Toolbox. To achieve this, the Bio-Formats toolbox is implemented as an [object](https://www.mathworks.com/discovery/object-oriented-programming.html) in MATLAB.

## Download the latest version

**Latest version:** [1.0.0](https://drive.google.com/open?id=0B4Zpfm0CPFgWNlZ3ajlYVm1YMW8)

*Older versions:*
[0.9.2](https://drive.google.com/uc?id=0B4Zpfm0CPFgWYkhRMTktZmFjUjg&export=download)

### Installation

Open the downloaded .mltbx file in MATLAB and click Install. For more details, including how to verify your installation, please see the [User Guide](user guide/contents)

## Documentation

  * [User Guide](user guide/contents)
  * [Developers' Guide](developers manual/contents)

## Recent Changes

Version 1.0.0
* Changed plane coordinate syntax (e.g. for `getPlane`) to (iZ, iC, iT).

Version 0.9.2
* Fixed an issue where the image file is not unlocked after deleting the BioformatsImage object.

Version 0.9.1
* Finalized the interface: getPlane syntax now requires (Z,C,T coordinates)
* Removed the image stack commands (unnecessary because users can write a quick for loop to get the stack they need)