# Home

Welcome to the Bioformats Image Toolbox wiki! 

The Bioformats Image Toolbox provides a way to read microscope files (such as
Nikon's ND2 format) into MATLAB. The toolbox utilizes the [Bio-Formats Image
Package](https://www.openmicroscopy.org/bio-formats/downloads/) Java library as
a MATLAB class.

```matlab
%Create a new BioformatsImage object
bfr = BioformatsImage('path/to/file.nd2');

%Get and display the image at (Z = 1, C = 'Cy5'1, T = 5)
I = getPlane(bfr, 1, 'Cy5', 5);
imshow(I, [])
```

## Downloads and installation

Please visit the [Releases page](https://biof-git.colorado.edu/biofrontiers-imaging/bioformats-image-toolbox/-/releases) to download the latest version.

## Documentation

* [Getting started](user-guide/getting-started.md) - *Download, installation,
  and basic tasks*
* [Contents](user-guide/contents.md) - *List of all user documentation*
* [Index](user-guide/index.md) - *List of all functions, classes, and terminology*

## Bug report and Feature Requests

Please submit bug report and other issues on the [Issues
Board](https://biof-git.colorado.edu/biofrontiers-dev/leinwand-actin-migration/issues).

For bug reports, please provide enough details to reproduce the error, including
details of external files used. If possible, please include a minimal example
that produces the error and post that. Please also include the full error message at
the end of the report.

## Contributer Guide

* [Developer's Guide](dev-guide.md)

## License and acknowledging the project

We would appreciate an acknowledgement in your publications or presentations. An
example acknowledgement statement is:

> This project is developed by Dr. Jian Wei Tay of the BioFrontiers Advanced Light
> Microscopy Core at the University of Colorado Boulder.

We also ask that you send us an email at biof-imaging@colorado.edu so we can
keep track of usage stats. This helps us in reporting and securing funding for
the facility.

This project is provided under the xxx License. Note: Since this project uses
mainly MATLAB code, be aware that MathWorks requires this.