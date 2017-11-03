# Installing the Bioformats Image Toolbox

[[_TOC_]]

## Downloading the toolbox

**Latest version:** [1.0.1](https://drive.google.com/open?id=1qvetyGTGfWKVqsPVt7pz5D6X7pS2DtSs)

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

## Uninstalling the toolbox

To properly uninstall the toolbox, you will need to close MATLAB and manually delete the folder to remove existing dependencies.

1. In the **Environment** panel in the **Home** tab of MATLAB, click on **Add-Ons** > **Add-On Manager**

2. Locate the Bioformats Image Toolbox, right-click and select **Open Folder**. This will navigate your current folder to the MATLAB toolbox location.

3. In Windows Explorer/Mac/Linux equivalent, navigate to the folder above. Keep this open while you do the other steps.

4. Back in the MATLAB **Add-On Manager**, right-click on the Bioformats Image Toolbox and select **Uninstall...**.

5. Once uninstallation is complete, close MATLAB.

6. Go to the Explorer window you opened in Step 3. Delete the ``Bioformats Image Toolbox`` folder.
