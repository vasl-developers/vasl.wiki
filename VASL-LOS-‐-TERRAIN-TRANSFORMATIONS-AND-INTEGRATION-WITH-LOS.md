## INTRODUCTION 
This document describes the various ways in which terrain transforms can be applied to a VASL board by users and indicates which parts of the VASL code base are involved in implementing these transforms and, where applicable, adjusting LOS data to reflect these transforms.
 
The purpose of the document is to aid coders and VASL board creators when adding new terrain transforms or trying to debug a transform that is not working properly by speeding the identification of the type of transformation and the source code used to create/apply it. 

## TERRAIN TRANSFORMATIONS 
Terrain transformations in VASL are (1) accomplished explicitly by the user OR (2) triggered by the user but accomplished through the code base.
 
### (1)	User Transforms
There are two ways in which the user can explicitly change the map terrain (and thereby the look of the map). The first is by adding overlays to the map during the setup of a game by using the Overlays button on the Boardpicker dialog to add a specified overlay to specified hexes of the map. The second method is to add overlays to the map once it is displayed in the Main Map Window, by dragging-and-dropping them from the two overlay buttons on the main toolbar or from the Overlays Extension. 

In the case of overlays added via the Boardpicker method and overlays added from the Overlays Extension, the VASL overlays are a match for ASL Overlays _[EXC: there are some custom overlays in each of these methods]_. They use images stored in separate overlay files that must be downloaded and placed in a “boards/overlays” directory.  In the case of overlays added via the two overlay buttons (one for regular maps and one for deluxe maps) on the toolbar, these are generic overlays created for VASL users to visually depict terrain changes. They are somewhat equivalent to ASL counters such as Shellholes and are included within the VASL module. 

### (2)	User Triggered Transforms
There are four ways in which terrain transformations can be triggered by the user and then accomplished through the code base. All require the use of the TerrainSSR Window which is launched from the TerrainSSR button on the Boardpicker dialog. The TerrainSSR Window provides a variety of dropdown lists and checkboxes that enable the user to launch one of the transformation methods. In all four cases, the user chooses which transform they wish to achieve and selects “Apply” from the TerrainSSR window without knowing which of the four code base methods will be used to implement the transform. 

The first code base method is to achieve the terrain transformation through a specific pre-built overlay stored as part of the bdXX file for each board. The second method is to use underlays to achieve the terrain transformation. The third method is to change the map on a pixel-by-pixel basis using colour mapping. Finally, the fourth method changes the value of the terrain associated with a particular colour/image on the map but does not change the visual image which the user sees. For example, multiple wooden building hexes can be transformed into Huts. 

While all six of these mechanisms can, in some cases, trigger updates to the LOSData for the map, not each and every specific terrain transformation will change LOSData for that transformation. 

## TRANSFORMATIONS WORKFLOW

Each of the six means of transforming the terrain will be discussed below, providing a high-level description of how VASL manages the transformation and how the LOSData is altered (if it is) by the particular mechanism.

### (1)	Adding overlays via Boardpicker
Once a board has been selected, users click the Overlays button in the Boardpicker window and add an ASL Overlay name plus hex/coordinate references to position it from the window that appears.

Clicking the Add button triggers an instance of the Overlay.java class in ASLBoardPicker.java. Once selections are made and the Done button is clicked, a call to ASLBoardSlot.addOverlay() is triggered which in turn calls ASLBoard.addOverlay(), which adds the ASL Overlay file to the board file (which will later be added to the map) and then resets the board image file by adding the overlay image to board graphic image. 

If terrain transformations are later applied to the entire board (and exist for the ASL Overlay, the overlay image is first altered and then reapplied to the board image file. 

Almost all of the standard ASL Overlays now work with LOS. There are a few specific exceptions which require further VASL development. Once the user finishes their board selection (including adding overlays, cropping and flipping) and clicks Finish on the Boardpicker window, ASLMap.java calls buildVASLMap(), which carries out a number of specific steps to build the VASL map, including ASLMap.adjustLOStoOverlays(), which makes changes to the LOS data for each board that is added to the map. 

ASLMap.adjustLOStoOverlays(), and the subsequent method calls that it makes, move through the overlay graphic image pixel-by-pixel and where a terrain color is found, determine what terrain it represents and then replaces the terrain value and, if necessary, elevation value in terrainGrid and elevationGrid at the x, y point on the board matching the position of the overlay pixel on the board. A number of special cases are handled within these methods, such as dealing with hex centre dots or inherent terrain types such as Orchards. Additionally, various values in los data objects such as Hexes and Locations are updated to reflect new terrain and elevation values. These changes are made to runtime objects held in the VASL.LOS.Map.Map object created by ASLMap.buildVASLMap(). They are not saved back to the LOSData file in bdXX files. For more information on the data stored in LOSData files, see the LOS DATA section.

_Note: The ASL Overlays used by Boardpicker are stored in zip files which are installed to a ‘boards/overlays’ directory. There is a .zip file for each type of ASL Overlay (Brush, Grain, Woods, etc.) and each zip file contains the various sizes (in hexes) of overlay or different configurations (such as the building overlays) along with copies of each to match the possible 6 orientations of the ASL Overlay (one hex overlays usually have only one version in the zip file). The zip files are named ovrXX (i.e. ovrB, ovrHI). These overlay files are now subject to the same automatic synchronization as used for boards. _

_However, new ASL overlays and overlays produced by TPP are NOT included in auto synchronization and must be downloaded, unzipped and placed in the ‘overlays’ directory by the user. One future development might be to move these overlays to the automatic synchronization model so they would also download automatically when updated or when selected for use and not already present on the user’s device. _

### (2)	Adding overlays via the Draggable Overlays buttons or Overlays Extension
Once a map has been opened in VASL, users can click the Overlays button in the toolbar (which will appear if the extension has been installed and loaded when VASL was started); a window appears allowing users to select an ASL Overlay and drag it on to the map. The ASL Overlay is created on the map as a VASL counter.  It can be selected and, using keystrokes or a right-click pop up menu, rotated and certain terrain transformations applied. 

ASL Overlays added to a map using the Overlays extension do not work with the LOS engine. Drawing a LOS thread over one of these ASL Overlays will display a red rectangle around the overlay and a message indicating that the LOS check is disabled for this specific thread. LOS checks on the map that do not cross an overlay will work normally.

VASL itself contains two buttons for adding general overlays to a map (one for normal sized boards and one for deluxe boards). The overlays available here are not ASL Overlays; they are generic terrain representations. Clicking on the buttons opens windows from which the overlays can be selected, dragged and dropped. These overlays are VASL counters and have a range of options for altering their appearance via keystrokes and menus. While most apply to one hex, a number can be multi-hex. There are also many non-terrain overlays used for marking the maps and other purposes. 

Many, but not all, of the generic terrain-based overlays do work with the LOS engine. Almost all of these represent inherent terrain types (e.g. orchards, crags) and are not used to change the LOS data of the board and eventually map of which they are part. Instead, once the user initiates a LOS check by clicking one of the LOS buttons on the toolbar, VASLThread.initializeMap() creates and instance of VASLGameInterface.java which in turn creates several arrays which hold the hex value of Hexes containing these overlay counters. As the LOS check proceeds, at VASL.LOS.Map.Map.applyLOSRules(), if the hex containing the current point along the LOS thread being checked matches a Hex in those arrays, the terrain value represented by the overlay counter is substituted for the map terrain value at pixel during the rest of the LOS check. The new values are held in memory only for the duration of the individual los check and no changes are written to the board’s LOSData file.  

Although overlays added via the Draggable Overlays buttons or Overlays Extension are counters, they differ in appearance from Unit and Information counters which “sit on the map”. Overlay counters appear to merge into the map just as overlays added by the Boardpicker do. However, these overlay counters can be selected and manipulated during play, while the Boardpicker overlays cannot. 

_Note: The functioning of the Overlays extension does not limit it to only containing ASL Overlays. It could handle more general image transformations. It does in fact contain several Board Specific Overlays (BSO) at present. _

_One future development might be to combine the ‘built-in’ draggable overlays with the Overlays extension in order to reduce the number of possible ways to add overlays which can be confusing to users._ 

### (3)	TerrainSSR transformations added via overlays
This is the first of the four code-based methods used to add a terrain transformation. While it involves overlays similar to the previous two methods, this is invisible to the user who makes a terrain transformation selection without seeing or selecting the specific overlay image.

To make specific terrain transformations, such as Woods to Light Woods for example, the user selects the TerrainSSR button on the Boardpicker window. This opens the Terrain Transformations window from which the user selects one or more specific changes and then clicks on ‘Apply’ to make the change which display on the Board image in the Boardpicker window. 

The Terrain Transformations window is created in code by the ASLBoardPicker.TerrainEditor class. This class reads the specific Transformation options from the dist/boardData/SSRControls text file and adds them as choices to the Terrain Transformations window. To create new choices in the window it is necessary to update the SSRControls file. Entries in SSRControls specify where in the Terrain Transformations window the option will appear, what rule will be used to implement it, and what other choices will also activate it, such as PTO Light Jungle which will change Multiple Wooden Building hexes to Huts, which can also be selected separately from the PTO Options list.  

Clicking ‘Apply’ in the Terrain Transformations window, triggers ASLBoard.setTerrain() for each board involved. It then creates the transformation rule(s) to be applied and, via SSRFilter.java, obtains the list of all possible transformation rules (from ShardBoardMetaData.xml) which have been added to the board files, which are instances of ASLBoard. These include the different types of rules: color mappings, overlays, and underlays. SSRFilter.loadRules() then matches the transformation rule(s) with these rules and creates an ‘overlay’ object for each overlay required. 

_Note: the ASLBoard.setTerrain() and following methods can be used to apply terrain transforms to overlays that have been added to a board file as well as to board itself. _

ASLBoard.setTerrain() then calls ASLBoard.resetImage() to change the appearance of the board or overlay being transformed. The changes are managed by the ASLBoard.BoardOp.eval() method and adds the overlay image to the board image file stored in memory at the required place in the image file by calling Overlay.getImage(). These changes are not saved when the game is saved but are recreated every time a game is opened. 

After the board transformation is completed and the TerrainSSR window is closed, clicking on Finish in the Boardpicker window will trigger ASLMap.buildVASLMap() and in turn VASLBoard.applyColorSSRRulesMap() which will handle the terrain and elevation changes to the LOSData.
 
__Note: It appears that the ASLMap.adjustLOStoOverlays() method as described under method (1) previously, which adjusts the LOS data for most terrain transformation overlays, excepting Board-Specific Overlays, is also being called for many of these transformations. This should be stopped where a LOSSSRule for the transformation exists. __

### (4)	TerrainSSR transformations handled by underlays
The second of the four code-based methods used to add a terrain transformation involves underlays which are a predefined terrain pattern applied as an overlay similar to the previous method. This is invisible to the user who makes a terrain transformation selection without seeing or selecting the specific underlay image.

To make specific terrain transformations, such as Grain to Woods for example, the user selects the TerrainSSR button on the Boardpicker window. This opens the Terrain Transformations window (see method (1) previously for more detail on this window) from which the user selects one or more specific changes and then clicks on ‘Apply’ to make the change which display on the Board image in the Boardpicker window. 

Clicking ‘Apply’ in the Terrain Transformations window, triggers ASLBoard.setTerrain() for each board involved. It then creates the transformation rule(s) to be applied and, via SSRFilter.java, obtains the list of all possible transformation rules (from ShardBoardMetaData.xml) which have been added to the board files, which are instances of ASLBoard. These include the different types of rules: color mappings, overlays, and underlays. SSRFilter.loadRules() then matches the transformation rule(s) with these rules and creates an ‘overlay’ object for each overlay required. 

_Note: the ASLBoard.setTerrain() and following methods can be used to apply terrain transforms to overlays that have been added to a board file as well as to board itself. _

ASLBoard.setTerrain() then calls ASLBoard.resetImage() to change the appearance of the board or overlay being transformed. The changes are managed by the ASLBoard.BoardOp.eval() method which calls Underlay.getImage() to add the board image file stored in memory on top terrain pattern image and turn certain pixels in the board image file transparent at the required places. These changes are not saved when the game is saved but are recreated every time a game is opened. 

After the board transformation is completed and the TerrainSSR window is closed, clicking on Finish in the Boardpicker window will trigger ASLMap.buildVASLMap() and in turn VASLBoard.applyColorSSRRulesMap() which will handle the terrain and elevation changes to the LOSData. 

_Note: It appears that the ASLMap.adjustLOStoOverlays() method as described under method (1) previously, which adjusts the LOS data for most terrain transformation overlays, excepting Board-Specific Overlays, is also being called for many of these transformations. This should be stopped where a LOSSSRule for the transformation exists._
 
_(5)	Terrain transformations handled by ColorSSR_
The third of the four code-based methods used to add a terrain transformation involves colour mapping, in which all pixels of a colour on a board image are changed to another specified colour. This is invisible to the user who makes a terrain transformation selection without seeing or selecting the specific overlay image.

To make specific terrain transformations, such as all buildings are stone for example, the user selects the TerrainSSR button on the Boardpicker window. This opens the Terrain Transformations window (see method (1) previously for more detail on this window) from which the user selects one or more specific changes and then clicks on ‘Apply’ to make the change which display on the Board image in the Boardpicker window.
 
Clicking ‘Apply’ in the Terrain Transformations window, triggers ASLBoard.setTerrain() for each board involved. It then creates the transformation rule(s) to be applied and, via SSRFilter.java, obtains the list of all possible transformation rules (from ShardBoardMetaData.xml) which have been added to the board files, which are instances of ASLBoard. These include the different types of rules: color mappings, overlays, and underlays. SSRFilter.loadRules() then matches the transformation rule(s) with those rules and creates a list of ‘mappings’ to be applied to board image file in memory. 

_Note: the ASLBoard.setTerrain() and following methods can be used to apply terrain transforms to overlays that have been added to a board file as well as to board itself._ 

ASLBoard.setTerrain() then calls ASLBoard.resetImage() to change the appearance of the board or overlay being transformed. The changes are managed by the ASLBoard.BoardOp.eval() method which calls SSRFilter.transform() to change to color of certain pixels in the board image file at the required places. These changes are not saved when the game is saved but are recreated every time a game is opened.
 
After the board transformation is completed and the TerrainSSR window is closed, clicking on Finish in the Boardpicker window will trigger ASLMap.buildVASLMap() and in turn VASLBoard.applyColorSSRRulesMap() which will handle the terrain and elevation changes to the LOSData.
 
_Note: It appears that the ASLMap.adjustLOStoOverlays() method as described under method (1) previously, which adjusts the LOS data for most terrain transformation overlays, excepting Board-Specific Overlays, is also being called for many of these transformations. This should be stopped where a LOSSSRule for the transformation exists. _

### (6)	Terrain transformations that only change LOS data
The last of the four code-based methods used to add a terrain transformation involves changing the LOS data when no visible change is required to the map image. 

To make specific terrain transformations, such as Multiple Wood Building hexes to Huts for example, the user selects the TerrainSSR button on the Boardpicker window. This opens the Terrain Transformations window (see method (1) previously for more detail on this window) from which the user selects one or more specific changes and then clicks on ‘Apply’. 

Clicking ‘Apply’ in the Terrain Transformations window, triggers ASLBoard.setTerrain() for each board involved. Since no visual changes are required, the code completes without making any changes. 

_Note: the ASLBoard.setTerrain() and following methods can be used to apply terrain transforms to overlays that have been added to a board file as well as to board itself. _

After the board transformation is completed and the TerrainSSR window is closed, clicking on Finish in the Boardpicker window will trigger ASLMap.buildVASLMap() and in turn VASLBoard.applyColorSSRRules() which will handle the terrain and elevation changes to the LOSData. 

_Note: It appears that the ASLMap.adjustLOStoOverlays() method as described under method (1) previously, which adjusts the LOS data for most terrain transformation overlays, excepting Board-Specific Overlays, is also being called for many of these transformations. This should be stopped where a LOSSSRule for the transformation exists._ 

## INFORMATION USED IN TERRAIN TRANSFORMATIONS: THE SHAREDBOARDMETADATA.XML FILE

Each of the six means of transforming terrain that are discussed above uses information stored in the SharedBoardMetadata.xml (SBMD) file built into VASL.

The SBMD file contains six elements: (1) colors; (2) overlaySSRules; (3) colorSSRules; (4) terrainTypes; (5) LOSSSRules; and (6) LOSCounterRules.

### (1)	Colors
The Colors element defines the colors (using RGB values) used to display individual terrain types in a board or overlay image file. Multiple colors can be used for a single terrain type, but each individual color should only be used for one terrain type. Many, but not all terrain types are differentiated by elevation as well as terrain feature and small variations in color are used in the image files. Thus, colors for grain at Level 0 will have different RGB values than for grain at Level 1. These differences are often very small and are indistinguishable when viewed on screen. 

### (2)	overlaySSRules
The overlaySSRules element defines each of the terrain pattern ‘.gif’ files to be used to create the overlay image when using the underlay method and also defines the colors used in the Board image that will be replaced by the pattern. Different overlaySSRules sub-elements (named underlaySSRule) can use the same terrain pattern ‘.gif’ file. For example, grain at level 0 and grain at level 1 can both be replaced by the Brush pattern. 

### (3)	colorSSRules
The colorSSRules element defines the ‘from’ and ‘to’ colors used to change the color value of individual pixels on a board or overlay image, associated with a particular terrain transformation. An individual colorSSR can include multiple color maps with a from-to pairing.  The names of the ‘from’ and ‘to’ colors should match color names in the Colors element.    

### (4)	terrainTypes
The terrainTypes element defines each terrainType whose typeCode value can be stored in the terrainGrid in the LOSData file found in bdXXs that support LOS checking. A variety of additional metadata about each terrainType is also defined and is accessed by the LOS code classes during a LOS check. 

### (5)	LOSSSRules
The LOSSSRules element defines the ‘from’ and ‘to’ mapping used to change the terrain value of individual board pixels in the terrainGrid and the elevation value of individual board pixels in the elevationGrid in the LOSData. These changes only take place while the board is in use during a game and are not stored in the LOSData file found in bdXXs. They have no impact on the visual appearance of a board; they only change the LOSData values. LOSSSRules can be of different types depending on the specific transformation. 

### (6)	LOSCounterRules
The LOSCounterRules element defines the LOS implications of various counters. The ‘name’ of each sub-element will usually match with the name of a counter in VASL; the sub-element will further specify LOS impacts associated with the counter. The LOSCounterRules themselves do not trigger changes to either the visual appearance of a board or the LOSData values of the board. 


## LOS DATA

While color mapping is at the heart of generating LOS data, the actual data stored in a LOSData file in each board file that supports LOS checking, does not use color values. Rather it is a stream of bits/bytes holding terrainType values from 0 – 512 and elevation values. At runtime these data points are extracted into two two-dimensional arrays known as terrainGrid and elevationGrid and corresponding in size to the dimensions of the board in pixels. 

These two arrays and other data points stored in LOSData are then used to create a number of other data objects that are used by the LOS code when doing a LOS check, in particular HexGrid, Hex, Location, and Terrain.  For more information on the structure of LOS data as held in the LOSData file and as created at runtime, see The LOS DATA MODEL (forthcoming). 
