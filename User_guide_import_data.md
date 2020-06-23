# How to import my data ?

Here is a short page aimed to present the main functionalities of MP³.

After have added the MP³ folder and its subfolders to your Matlab path, you can launch the software by typing `MP3` in the Matlab Command Window. A graphical interface like the one above appears on your screen.

[[https://github.com/nifm-gin/MP3/blob/master/tools/Pictures/Launching_MP3.png]]

This window is the Viewer. It's the main window of MP3. There, you will be able to visualize all of your data, to draw Regions Of Interest (ROIs), to manage your database or to display statistics. But first, let's import you data in order to create your database.

In the `File` menu, select `Load Data`. You have to select a folder to store your data. It is recommended to create a new folder with the name of your project and to select it. This will launch the Converter window:

[[https://github.com/nifm-gin/MP3/blob/master/tools/Pictures/Launching_MRIManager.png]]

The converter's function is to convert your data in Nifti + Json. The Nifti file contains the images and the Json file stores the metadata related to the images. Click on the format of your data (Bruker, DICOM, Philips or Nifti) and select the folder where your data is currently stored.
Each of your studys stored in this folder are now listed. You can explore them, and briefly visualize each sequence and the metadata related.

[[https://github.com/nifm-gin/MP3/blob/master/tools/Pictures/Explore_MRIManager.png]]

Select one or several studies, or sequences, then right click on them and select `Add to basket`.
When all the data you want to import is added to the basket, click on the `Basket` tab and click on the button `Export in MP3`.


The converter used to import data is documented on mri_conv's website here: https://populse.github.io/mri_conv