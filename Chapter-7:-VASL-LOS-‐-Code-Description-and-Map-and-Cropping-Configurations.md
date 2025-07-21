## Introduction

**NOTE: As of July, 2025 this document is outdated and will be revised shortly to align with major code revisions currently under development.** 

This document describes how certain code variables are used in the code that handles LOS Checking in VASL. I wrote it to understand better (1) what I have done over time to handle different situations; (2) problems that arise from the current situation; (3) missing or incomplete structures that need to be changed. I am posting it so that anyone else trying to understand how the LOS code works can benefit from this information.

### Map and Cropping Configurations
LOS Checking in VASL uses three different two-dimensional arrays, stored in the LOSDATA files in the board archive zip files: hexGrid, elevationGrid and terrain Grid. ElevationGrid contains byte data holding the numerical Elevation value of each pixel in the board; and TerrainGrid contains char data holding the TerrainType value of each pixel in the board. Those values are read into memory when a board is open during the map creation process.
 
The HexGrid[][] is a two-dimensional array of Hex objects (which are defined and created by the LOS Checking code). The information stored in HexGrid is not held in the LOSDATA files in board archive zip files. The size and shape of the array, and the Hex objects that are stored in it, are created and populated during the map creation process using information from the ElevationGrid and TerrainGrid and also other data stored in the BoardMetaData.xml files found in each board archive file that works with LOSChecking. 

In particular the shape of the HexGrid (its columns and rows) is determined by the HexGridConfig attribute of the boardMetaData element in BoardMetaData.xml as modified by cropping and flipping applied to the board during the map creation process. The column and row values for all boards are stored as attributes of the boardMetaData element in the BoardMetaData.xml file.  The row value is always the number of rows in the first column of the map.

There are a number of possible values for HexGridConfig:

**“Normal”** 

This is the value of standard geo boards. This value will produce a HexGrid with 33 columns (numbered 0-32), which will alternate between 10 and 11 rows as the topmost and bottommost half-hexes in columns B, D, F, etc. each are created as hexes in the HexGrid. In this configuration the left and right edge hexes will all be full height and half width.

If the HexGridConfig attribute is not present in the boardMetaData element (true for older boards), then it will be set as “Normal” during the initial steps to create the map.

The a/b boards also use the same configuration but with different column (17) and row (20) values.  The same is true for Deluxe boards.  

**“FullHexEqualRowCount”**

This configuration is found on bdDaE (Decision at Elst). This value will produce a HexGrid in which each column has an equal number of rows.  And the first and last columns of the HexGrid will be created at full width using the A1CenterX and HexWidth attributes in the boardMetaData element in the BoardMetaData.xml file.

**"TopLeftHalfHeightEqualRowCount"**

This configuration is found on bdRO (Red October). This value will produce a HexGrid in which each column has an equal number of rows.  And the hex in the first row of the first column of the HexGrid will be created at half height and half width using the A1CenterX and A1CenterY attributes in the boardMetaData element in the BoardMetaData.xml file.

Many other HexGridConfig values are possible but these are the only ones in use at present.

In addition to the above, the cropping and flipping functionality of LOSChecking requires the use of a cropconfiguration variable. This variable is not stored in BoardMetaData.xml files but is created when the LOSChecking code creates the map at startup.
  
NOTE: The LOSChecking code sometimes uses a “mapConfiguration” or a cropconfiguration variable; either of which can be a standalone variable or one derived from combining the two together. This is a flaw in the code as it is often unclear which is which, what the variable represents, and how it was set. Code modification required!

The values currently used for cropconfiguration are:

**“FullHex”**

This is used for boards cropped using the “Crop to nearest full hex” option. If either the left and/or right side of the board is cropped, it will appear as a full width Hex and the HexGrid will create full width hexes in the first and last columns, using the HexWidth attribute from the boardMetaData.xml element of the BoardMetaData.xml file.  

**“FullHexHalfHeight”**

This is used for boards cropped using the “Crop to nearest full hex” option and where the hex in the top left of the map should be half hex in height. If either the left and/or right side of the board is cropped, it will appear as a full width Hex and the HexGrid will create full width hexes in the first and last columns, using the HexWidth attribute from the boardMetaData.xml element of the BoardMetaData.xml file.  A1CenterY will be set to zero. The top hex on the right side may be either full height or half height depending on the crop parameters selected in Boardpicker. 

**“TopLeftHalfHeight”**

This is used for boards cropped using the default “Crop to middle of hex row” option and where the hex in the top left of the map should be half hex in height because of the column chosen as one of the crop parameters in Boardpicker.

**“FullHexLeftHalf”**

This is used for boards cropped using the “Crop to nearest full hex” option and where the left side cannot be set to a full hex because it is the board edge (for example, column “A” or flipped column “GG”. In this case, the A1CenterX will equal “0” and the right edge hexes will be created at full width.
   
**“FullHexRightHalf”**

This is used for boards cropped using the “Crop to nearest full hex” option and where the right side cannot be set to a full hex because it is the board edge (for example, column “GG” or flipped column “A”. In this case, the A1CenterX will equal HexWidth/2 and the right edge hexes will be created at half width.   

**“HalfHeight”**

This is supposed to be used for boards cropped using the default “Crop to middle of hex row” option and where the hex in the top left of the map should be half hex in height because of the column chosen as one of the crop parameters in Boardpicker (such as “B”). 

It does not appear that this is being used as the VASL.LOS.Map.Map.crop(0) method is resetting the cropconfiguration. This needs to be further investigated and cleaned up.

**“Offset”**

This value is used when cropping a board where the center dot of the first column on the left is not either “0” for a half-hex width column, or “28.25” for a full-hex width column, or an explicitly tested value for those two configurations. It is used when cropping using the “Crop to middle of hex row” option. Boards RBv3 and RO are two boards that require this value, both for the visual crop of the board image and for the proper crop of the terrainGrid and elevationGrid data and the proper creation of the HexGrid. No other boards appear to use this value at present. 
It is not clear how this is being used as the VASL.LOS.Map.Map.crop(0) method is resetting the cropconfiguration. This needs to be further investigated and cleaned up.

**“FullHexOffset”**

This value is used when cropping a board where the center dot of the first column on the left is not either “0” for a half-hex width column, or “28.25” for a full-hex width column, or an explicitly tested value for those two configurations. It is used when cropping using the “Crop to nearest full hex” option. Boards RBv3 and RO are two boards that require this value, both for the visual crop of the board image and for the proper crop of the terrainGrid and elevationGrid data and the proper creation of the HexGrid. No other boards appear to use this value at present. 

It is not clear how this is being used as the VASL.LOS.Map.Map.crop(0) method is resetting the cropconfiguration. This needs to be further investigated and cleaned up.

**“ROadjustment”**

This is used to ensure the proper overlap of the RB and RO maps both visually and in terms of the LOSData. When the two maps are used together, there is a small overlap of the bottom row of RB and the top row of RO. This appears to be working as required. 
