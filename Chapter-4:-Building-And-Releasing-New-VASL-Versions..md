### Creating New VASL Versions WorkFlow process

These steps apply whether creating an official release or beta version.

The following steps a required to trigger the workflow process on Github which is used to 

1. run a number of tests on the source code prior to building, 
2. build the module
3. publish the module on Github
4. in the future, publish the module on VASL.info

Once any local changes have been pushed to Github:

1.	Merge all branches and commits that should be incorporated in the release in develop branch
2.	Create a new temporary branch from develop to prepare for the release.  This branch is where the release number (in the POM and buildFile) and release information/number (in release-notes.md) should be checked and updated if not already done. Once ready, attempt to merge this temporary branch into production. This will trigger the workflow and run some tests. 
Most likely some tests will fail. Click the link and see what failed and fix what needs fixing. To make changes to the code, do so in the dev environment and push/pull the changes through to develop and then into the temp branch. There is no need to delete the temp branch. Once all the necessary changes are in the temp branch, pull it into production.  That will retrigger the workflow and rerun all the tests. It may take several iterations before all tests are passed. 
3.	Once the PR passes all tests, proceed with the merge into production which should then generate your new release. It takes a few minutes for the new release to show up on the Github VASL Releases page.  The release will appear on the releases page as a draft and the entry needs to be edited to confirm it as a pre-release or published version and then published. 

