# Installing the Bioformats Image Toolbox

## Downloading the toolbox

Visit the [downloads page](downloads) to download the latest version of the toolbox.

## Installing the toolbox

  * Copy the downloaded MATLAB Toolbox file (has extension ``.mltbx``) to a folder of your choice.
  * Navigate to the folder in MATLAB
  * Double-click the ``.mltbx`` file. Click the install button in the pop-up window.
  
![Installing the toolbox](img/InstallingToolbox.gif)

## Verifying the installation

  * Click on Add-Ons --> Add-On Manager
  * Make sure that the "Bioformats Image Toolbox" appears on the list

![Check that the toolbox is installed](img/CheckInstallation.gif)

## Load the example image

  * In the Command Window, enter:
  
    testObj = BioformatsImage('example.nd2');
	
  * If this is your first time using the toolbox, a message should pop up informing you that the code is downloading the required Java files from the Open Microscopy group.
  * You may see several error-style messages appearing, warning you about a log4j error. These are normal and can be ignored.
  * Once the command promp returns, type in:
  
    testImg = testObj.getPlane(1,1,1);

  * Display the image:
  
    inshow(testImg,[])
	
![Loading an example](img/LoadExample.gif)

For more information on using the toolbox, see [Getting Images](user-guide/Using-the-toolbox#getting-images).







