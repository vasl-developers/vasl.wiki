INTRO

This page describes the process for adding newly created (or updated) VASL boards to the VASL system, including the addition of LOSData to enable LOS checking. It includes all of the steps required to ensure that new boards can be accessed by the automatic board synchronization feature contained in VASL 6.3.x and higher. In addition, it describes the process for adding/updating boards on http://vasl.info/.
 
This page does not describe the process for creating new VASL maps using graphical tools. Instructions for doing so are found elsewhere.
 
AUTOMATIC BOARD SYNCING

The automatic board synchronization feature in VASL, introduced in version 6.3 uses the [GitHub VASL board repository](https://github.com/vasl-developers/vasl-boards-extensions/tree/master/boards) as the "source of truth" for the current version of the boards along with the [board version document](https://github.com/vasl-developers/vasl/blob/develop/boards/v5boardVersions.txt), located in the VASL code base, which maintains the active version of each board. These two vehicles need to be kept in synch when a board is created or updated. 

VASL BOARDS

VASL board files (or boardarchive files as they are often called) are .zip files with the extension .zip removed from the file name. (for example, bd20 is bd20.zip without the .zip extension). As such, a VASL board file is a collection of other files, including the map graphic, all of which are required for the board to function properly in VASL.

A VASL board must contain the following files:

1.	A .gif file which is the actual graphical image of the map (for example, bd20.gif). The name of the .gif file should follow the pattern “bd” & yourboardname & “.gif”.
2.	A file named boardmetadata.xml, which is an .xml file following a prescribed structure. See example for details.
3.	A file named data which is a .txt file with the .txt extension removed from the name. It follows a prescribed structure:

        Version x.x
        Comments, such as who created the board graphic or updated it can be added on a separate line and should be      proceed by “//”.

4.	Four additional txt files, all without the .txt extension in their name, named “colors”, “colorSSR”, “overlaySSR”, and “SSRControls”. These files are used to govern terrain transformations on the map when being used in VASL. They are all created during the map-making process, following the requirements set out for them. 

In addition, a VASL board may contain the following files:

5.	A number of additional .gif files representing overlay files specific to the board. The map-making process includes directions on creating and naming these files. 
6.	A file named LOSData, which contains the LOS data used by VASL when performing LOS checks on the board. This file is created from an initial version of the VASL board file as described below. 

CREATING OR UPDATING VASL BOARDS

Map elves create a VASL board file as the output of the map-making process. Having first created all of the mandatory and optional files required (with the exception of the LOSData file which is not created at this stage), a number of steps are necessary to create the board file and add it to the VASL system:

**# 1. Add/Update Board files to VASL Code Repository**
Map elves should first clone a copy of the VASL code repository. Instructions for doing so are included in the [GettingStartedWithVASLDevelopment.docx](https://github.com/vasl-developers/vasl/blob/develop/dev%20documentation/GettingStartedWithVASLDevelopment.docx) document found at github.com/vasl-developers/vasl/dev documentation/. For new board, create a folder named using the standard board name (i.e. bdXX) in the vasl/src directory of the cloned copy of the VASL code repository. Add all of the required files to this folder. If updating an existing board, use the cloned copy of the code repository to obtain the existing board files from the /src directory.  Using those files, map elves can make changes to the board. When updating an existing board, map elves should bump the board version number found in the boardmetadata.xml file in the board folder, in order to enable the auto-syncing functionality to work. 

In addition, map elves are asked to place the layered file (PSD/XCF) used in the map-making process into the folder in the /src directory along with the required files. This would include the matching layered file for each of the .gif files in the board.

For both new and updated boards, once all of the necessary files are in the board folder in the /src directory of the cloned copy of the VASL code repository, push the new/updated files up to GitHub, following the instructions found in [GettingStartedWithVASLDevelopment.docx](https://github.com/vasl-developers/vasl/blob/develop/dev%20documentation/GettingStartedWithVASLDevelopment.docx). 

**# 2. Create the VASL Board file**	
Compile/build (the terms are interchangeable), the board file by using BoardBuilder. See separate [instructions](https://github.com/vasl-developers/vasl/wiki/Using-BoardBuilder) on the Wiki for using Boardbuilder. Using BoardBuilder ensures that only the necessary files are included in the board archive file (bdXX) thus minimizing file size and improving performance for VASL users.  

**# 3. Copy the VASL Board file to support Automatic Board Synchronization**
Place a copy of the VASL Board file created in step 2 into the VASL board repository at  github.com/vasl-developers/vasl-boards-extensions/boards. This can be done by:
* 1. creating a branch of vasl-boards-extensions on GitHub
* 2. cloning the branch to a local directory using SourceTree
* 3. updating the local directory with the new/updated VASL Board file
* 4. pushing the update to GitHub using SourceTree
* 5. merging the branch of vasl-boards-extensions into master

Detailed instructions for the above steps are very similar to those for cloning/updating the VASL code repository referred to in step 1 and can be found in [GettingStartedWithVASLDevelopment.docx](https://github.com/vasl-developers/vasl/blob/develop/dev%20documentation/GettingStartedWithVASLDevelopment.docx).

After placing the VASL Board file in the VASL board repository on GitHub, update the board version document named “v5boardVersions.txt” file in the VASL code repository /boards directory to add the new version number of the board. This should be done in close succession to placing a copy of the VASL Board file into the VASL board repository.

**# 4. Add/Update the VASL Board file on the Vasl.info website**
Wrap the VASL Board file created in step 2 in a .zip file with the same name (i.e. bdXX.zip). Note, this is not the same as adding a .zip suffix to the VASL Board file name. You need to zip the VASL Board file into a .zip file. 

Place the bdXX.zip file into the vasl-website repository. This should be able to be done using the same process as outlined in step 3, using the vasl-website master as the starting point. After adding the bdXX.zip file to their cloned copy of vasl-website, map elves must update the vasl-website/boards/versions.json document to include the new board version number. If adding a new board, it is also necessary to edit the boards.htm file found in the vasl-website top level directory, by adding a reference to the new board using the existing board references as a template. 

Steps 1-4 above need to be completed in order for the new/updating board to available on the website and via automatic board synchronization. 

ADDING LOSDATA TO A BOARD 

Adding LOSData to a board begins with an already existing board archive file (bdXX) and involves the following steps, which are very similar to those in the proceeding section with one major addition covered by steps 2-4 below.
 
1. Obtain a VASL board archive file from the VASL board repository at github.com/vasl-developers/vasl-boards-extensions/boards. 
1. Open the VASL board archive file using the LOS-GUI program which is available from the VASL repository on GitHub.  
1. The LOS-GUI program uses the boardmetadata.xml file and the map .gif file contained in the VASL board archive file to automatically generate most of the LOS data required.  Add any missing data or correct errors by using the LOS-GUI functionality. 
1. Save the board archive file from within the LOS-GUI program. At this step a LOSData file is created and automatically added to the VASL board file.
1. Extract the LOSData file from the board archive file by: (1) renaming the board archive file to bdXX.zip and then using normal .zip extraction processes. 
1. Add the LOSData file  to the board folder file in the VASL code repository at github.com/vasl-developers/vasl/develop/boards/src, using the procedures for updating an existing board described above. To enable auto-syncing, be sure update the board version numbers in the boardmetadata.xml file as described above.  
1. Compile/build the board file by using BoardBuilder. See separate [instructions](https://github.com/vasl-developers/vasl/wiki/Using-BoardBuilder) on the Wiki for using Boardbuilder. 
1. Place a copy of the updated VASL board file into the VASL board repository at  github.com/vasl-developers/vasl-boards-extensions/boards.
1. Update the board version document named “v5boardVersions.txt” file in the VASL code repository /boards directory.
1. Step 7 must be completed before step 8 and the two should be done in close succession.
1. Place a copy of the updated VASL board file into the vasl-website repository, following the instructions above.

At this stage the process is complete. All of the source files are stored in the VASL code repository boards/src directory. The compiled VASL board archive file is in the VASL board repository /boards directory. VASL 6.3 and higher will use this repository to automatically check for updates of the board and download them when VASL users select the board for use in a scenario. Plus, the VASL board archive file is in the repository that feeds the vasl.info website, allowing gamers not using VASL 6.3 and higher to update to the latest version of the boards by downloading the boards from http://vasl.info.  