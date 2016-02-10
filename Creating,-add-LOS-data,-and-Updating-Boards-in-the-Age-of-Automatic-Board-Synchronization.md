The automatic board synchronization feature in VASL uses the [GitHub VASL board repository](https://github.com/vasl-developers/vasl-boards-extensions/tree/master/boards) as the "source of truth" for the current version of the boards along with the [board version document](https://github.com/vasl-developers/vasl/blob/develop/boards/v5boardVersions.txt), located in the VASL code base, which maintains the active version of each board. These two vehicles need to be kept in synch when a board is created or updated. 

To update a board the board author needs to: 

 1. Clone the [VASL code respository](https://github.com/vasl-developers/vasl). 
 
 2. Clone the [VASL board repository](https://github.com/vasl-developers/vasl-boards-extensions). 
 
 3. Make changes to the board, updating the board files in the VASL code repository as appropriate. Build the boards locally using the [Board Builder program](https://github.com/vasl-developers/vasl/blob/develop/src/VASL/BoardBuilder.java) and test.
 
 4. Bump the board version number in the [board version document](https://github.com/vasl-developers/vasl/blob/develop/boards/v5boardVersions.txt).
 
 5. Check the updated board into the VASL board repository. 
 
 6. Check the updated board files, including the update board version document, into the VASL code repository. 

Steps 5 must be completed before step 6 and should be done in close succession. 