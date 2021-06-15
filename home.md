# Home

Welcome to the Bioformats Image Toolbox wiki! 

The Bioformats Image Toolbox provides a way to read microscope files (such as
Nikon's ND2 format) into MATLAB. The toolbox  implements a MATLAB class around the Open Microscopy Environment group's [Bio-Formats Image
Package](https://www.openmicroscopy.org/bio-formats/downloads/) Java library.

## Example usage

```matlab
%Create a new BioformatsImage object
bfr = BioformatsImage('path/to/file.nd2');

%Get and display the image at (Z = 1, C = 'Cy5'1, T = 5)
I = getPlane(bfr, 1, 'Cy5', 5);
imshow(I, [])
```

## Downloads and installation

Please visit the [Releases page](https://github.com/Biofrontiers-ALMC/bioformats-matlab/releases) to download the latest version. You only need the MATLAB toolbox (``.mltbx``) file, not the source code.

## Documentation

* [Getting started](/user-guide/getting-started) - *Download, installation,
  and basic tasks*
* [Contents](/user-guide/contents) - *List of all user documentation*
* [Index](/user-guide/index) - *List of all functions, classes, and terminology*

## Bug report and Feature Requests

Please submit bug reports or ideas for new features on the [Issues
Board](https://biof-git.colorado.edu/biofrontiers-dev/leinwand-actin-migration/issues).

For bug reports, please provide enough details to reproduce the error, including
details of external files used. If possible, please include a minimal example
that produces the error and post that. Please also include the full error message at
the end of the report.

**Known issues:**

* 2020/04/13 - Working with ND2 files that have been cropped in Nikon Elements
               can result in odd problems such as images appearing out of order
               or timestamps being nonsensical.

  Workaround: If you are using Windows or Linux, you can try using an
              [alternative ND2 reader](https://gitlab.com/jwtay/nd2reader-matlab/-/wikis/user-guide)
              that uses the official SDKs
  

## Contributer Guide

* [Developer's Guide](dev-guide)

## License and acknowledging the project

We would appreciate an acknowledgement in your publications or presentations. An
example acknowledgement statement is:

> This project uses the MATLAB Bioformats Image Toolbox developed by Dr. Jian
> Wei Tay of the BioFrontiers Advanced Light Microscopy Core at the University
> of Colorado Boulder.

We also ask that you send us an email at biof-imaging@colorado.edu so we can
keep track of usage stats. This helps us in reporting and securing funding for
the facility.

This project is provided under the MIT License.