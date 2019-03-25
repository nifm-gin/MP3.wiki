# Quickstart Guide

Here is a short page aimed to present the main functionalities of MP³.

After have added the MP³ folder and its subfolders to your Matlab path, you can launch the software by typing `MP3` in the Matlab Command Window. A graphical interface like the one above appears on your screen.

![Launching_MP3](uploads/15e9bb8caa906349ee62bf6834049043/Launching_MP3.png)


This window is the Viewer. It's the main window of MP3. There, you will be able to visualize all of your data, to draw Regions Of Interest (ROIs), to manage your database or to display statistics. But first, let's import you data in order to create your database.

In the `File` menu, select `Load Data`. You have to select a folder to store your data. It is recommended to create a new folder with the name of your project and to select it. This will launch the Converter window:

![Launching_MRIManager](uploads/6907eb25b7ed35a6e701685f1641b755/Launching_MRIManager.png)

The converter's function is to convert your data in Nifti + Json. The Nifti file contains the images and the Json file stores the metadata related to the images. Click on the format of your data (Brucker, DICOM, Philips or Nifti) and select the folder where your data is currently stored.
Each of your studys stored in this folder are now listed. You can explore them, and briefly visualize each sequence and the metadata related.

![Explore_MRIManager](uploads/961881a520d70747c167378d28fa4129/Explore_MRIManager.png)

Select one or several studies, or sequences, then right click on them and select `Add to basket`.
When all the data you want to import is added to the basket, click on the `Basket` tab and click on the button `Export in MIA` (PAS COOL).