# **USING THE LOS-GUI INTERFACE** 
 
## Introduction
This document describes how to USE the LOS-GUI app once it has been successfully installed and configured. For information on obtaining, installing, and configuring the LOS-GUI app, see 
## Opening a board archive file in LOS-GUI
The LOS-GUI app is used to add or update LOS information stored in a VASL board archive file. These files are created outside of LOS-GUI and have the standard naming structure of bdXX where “XX” represents either numbers or text, such as bd26 or bdRO. To open a board archive file (hereafter described as a “bdXX” file): 
1.	Click on File -> Open from the menu bar or the open file folder icon on the toolbar. 
2.	This will open a file selection dialog box. The dialog box will display a list of bdXX files found in the BoardDirectory, which is set during the configuration of LOS-GUI. While it is possible to navigate to another folder at this point, LOS-GUI will ALWAYS use the BoardDirectory value when trying to open or save bdXX files. 
3.	Click on the bdXX file you wish to work with then click Open (double-clicking the file name in the dialog box should work as well). This will open the bdXX file in LOS-GUI.  
## Automatic Functions in LOS-GUI 
When you open a bdXX file in LOS-GUI, the app automatically checks that the file is a valid bdXX file. If not, a message will display in the bottom left corner of the app window. Information about LOS is stored in a bdXX file as a separate file named LOSData. LOS-GUI will now check to see if such a file already exists in the bdXX file and if so, it will use the information in that file to display an image of the LOSData. If no LOSData file is found, LOS-GUI will create such a file and populate it with los information that LOS-GUI generates automatically and will display an image of that los data. 
Here is an image of how los information is displayed in the LOS-GUI app, using bd03: 


Explanations of this display will be provided later in the document: see section **Map images versus LOSData images**.
The automatic generation of LOSData is at a guess, 80-90% accurate. There are generally four problem areas that need user interaction with the LOS-GUI app to correct:
1.	Building types and levels
2.	Missing terrain (especially when new terrain types are added (Rail cars from TotR, rubble and debris)
3.	Incomplete terrain (Orchards, Crags and other inherent terrain)
4.	Depressions
## Map images versus LOSData images 
The map images contained in bdXX files use color (as expressed in RGB values) to represent different terrain types and elevation levels. Very minute differences in color (invisible to the eye) are used to distinguish between the same terrain on different levels (for example, Grain at Level 0 is RGB(255, 240, 111) and Grain at Level 1 is RGB(255, 240, 112)). Multiple colors can be used for the same terrain (for example, buildings, woods, and brush). These color values are stored in the file SharedBoardMetaData.xml which is added to the LOS-GUI app when it is configured. 

The LOS-GUI app automated process takes the value of a selected pixel from the map image and identifies it as a certain terrain type and as having a certain elevation. The terrainType and elevation values for each pixel are stored in the LOSData file in two arrays sized to match the map size in pixels. It then displays that terrain type in the LOS-GUI window by using the RGB value of the terrain type. This terrain type RGB value is different from the RGB value associated with colors found on board maps. Both are stored in the SharedBoardMetaData.xml file. The terrain type elements also contain additional information. 

All LOS Checking actions within VASL rely solely on the LOSData terrain type and elevation information and do not use color information. The color types are used only to create maps and by LOS-GUI to generate LOSData information.

Once the LOS-GUI app creates the LOSData image it is possible to toggle between the LOSData image and the map image. 
Clicking on the LOS button on the toolbar will toggle from the LOSData view to the map view. 






Clicking on the VASL button will toggle from the map view to the LOSData view. 







Scrolling over the LOS-GUI window with the mouse, in either LOSData or map view, will display terrain and elevation information on a pixel-by-pixel basis in the bottom left corner of the LOS-GUI app window. 
 
## User-driven changes to LOSData  
Once the LOSData image displays in the LOS-GUI app window, the users is able to use the interface to manipulate LOSData and save changes to the bdXX file. 

All such changes are made using the LOS-GUI toolbar. At this point in time, the Menu bar items (File, Edit, Help) do not provide any known means of correcting or updating the LOSData. 
 
The starting point for making changes is the Functions dropdown:
1.	LOS

This option allows the user to draw a LOS string on either the LOSData view or the map view. The LOS string will use different colors for clear, hindered and blocked. Information will display in the bottom left corner of the LOS-GUI app window. 

2.	Set ground level 

This option will change the elevation of the selected portion of view. Use the two Terrain dropdowns to select a “from” level and a “to” level. Then use the Selection tool on the toolbar to select the portion(s) of the image to be affected by the change (see Using the Selection Tool below). Once all selections are made, clicking on the To-> button on the toolbar will change all pixels of “from” elevation to “to” elevation. The LOSData view will be updated and all the red selections will be cleared. 

3.	Add terrain

This option will change the terrain of the selected portion of view. Use the two Terrain dropdowns to select a “from” terrain type and a “to” terrain type. Then use the Selection tool on the toolbar to select the portion(s) of the image to be affected by the change (see Using the Selection Tool below). Once all selections are made, clicking on the To-> button on the toolbar will change all pixels of “from” terrain to “to” terrain. The LOSData view will be updated and all the red selections will be cleared. 

This is the most frequently used option; use it to transform single level buildings to multilevel buildings and to “fill in” inherent terrain hexes such as Orchards where only the Orchard symbols themselves are recognized as Orchards by LOS-GUI’s automated process.

4.	Add hexside terrain

This option will change the terrain of selected hexsides. Use the two Terrain dropdowns to select a “from” hexside terrain type level and a “to” hexside terrain type. Then click on hexsides to be affected by the change, which will be highlighted in red.  Once all selections are made, clicking on the To-> button on the toolbar will change all pixels of “from” terrain to “to” terrain. The LOSData view will be updated and all the red selections will be cleared. 
This option is rarely, if ever, required. It is necessary to click on both sides of hexside to in order to fully change the terrain. 

5.	Add Bridge

This option is no longer required and should not be used.

6.	Add Road

This option will change all road pixels on the entire board to the selected type. Use the two dropdowns to select a “from” road type level and a “to” road type. Then, clicking on the To-> button on the toolbar will change all pixels on the board of “from” terrain to “to” terrain. The LOSData view will be updated. 

This option is rarely, if ever, required. 

7.	Add objects

Use this option to add stairways to building hexes as required. Few if any of the other options from the Terrain dropdown will work correctly. (Note: while the stairway option has worked in the past it does not seem to be working currently). 

## Using the Selection Tool
    
Using the Hex option will select all pixels in a hex clicked on by the user. Multiple hexes can be selected and do not have to be connected to each other (but can be). Using any of other dropdown options will select a rectangle or circle of the size chosen. Again, multiple selections can be made. All selections will show up in red. Clicking on the red square will toggle the selection tool between a square shape and a circle. 

## Other Toolbar Options

The Save button does what one would expect. Note that the LOSData must be saved manually even if the automated process is carried out 100% correctly. 
The Update LOSData button does not appear to work at present.

The clear selection button will remove all red selection highlights. Useful when users incorrectly select the hex(es) or portions thereof to be transformed.

The Run LOS tests button does not appear to work at present. 

