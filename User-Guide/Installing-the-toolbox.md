# Installing the Bioformats Image Toolbox

[[_TOC_]]

## Downloading the toolbox

All versions of the toolbox can be downloaded via Google Drive [here](https://drive.google.com/drive/u/0/folders/1UBVHdI_D0a51usAEsIbnlYCVCV7KimTX). Using the latest version is recommended.

## Installing the toolbox

  1. Copy the downloaded MATLAB Toolbox file (``.mltbx``) to a folder of your choice.
  2. Navigate to the folder in MATLAB
  3. Double-click the ``.mltbx`` file. Click the install button in the pop-up window.
  4. A pop-up will appear under the **Add-Ons** button showing that the toolbox was installed.

![Installing the toolbox](img/InstallingToolbox.gif)

## Verifying the installation

  + Click on **Add-Ons** > **Add-On Manager**
  + Make sure that the "Bioformats Image Toolbox" appears on the list

![Checking that the toolbox is installed](img/CheckInstallation.gif)

## Load the example image

  + In the Command Window, enter:

```matlab
  >> testObj = BioformatsImage('example.nd2');
```

  + If this is your first time using the toolbox, a message should pop up informing you that the code is downloading the required Java files from the Open Microscopy group.
  + Once the download is copmleted, you may see several error-style messages appearing, warning you about a ``log4j error``. These are normal and can be ignored.
  + Once the command promp returns, type in:

```matlab
   >> testImg = getPlane(testObj, 1, 1, 1);
```

  + Display the image using ``imshow``:

```matlab
    >> imshow(testImg,[])
```
![Loading the example image](img/LoadExample.gif)

For more information on using the toolbox, see [Getting Images](user-guide/Using-the-toolbox#getting-images).

## Uninstalling the toolbox

To properly uninstall the toolbox, you will need to close MATLAB and manually delete the folder to remove existing dependencies.

1. In the **Environment** panel in the **Home** tab of MATLAB, click on **Add-Ons** > **Add-On Manager**

2. Locate the Bioformats Image Toolbox, right-click and select **Open Folder**. This will navigate your current folder to the MATLAB toolbox location.

3. In Windows Explorer/Mac/Linux equivalent, navigate to the folder above. _Keep this open while you do the other steps_.

4. Back in the MATLAB **Add-On Manager**, right-click on the Bioformats Image Toolbox and select **Uninstall...**.

5. Once uninstallation is complete, close MATLAB.

6. Go to the Explorer window you opened in Step 3. Delete the ``Bioformats Image Toolbox`` folder.

[Back to User Guide contents](/user-guide/contents)

