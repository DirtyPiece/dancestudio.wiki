Dance Studio contains a number of test projects that verify the functionality of the application.  This page details some information about each.

**General Test Project Info**
All test projects that are added to DanceStudio.sln should be added with the following in mind:
* All test projects must follow the naming convention of "*.tests.csproj".
* All test projects must have a Resources folder added on the file system next to the csproj file.
* All resources needed for a test project (test files, etc.) should be added into the Resources folder.

These two requirements allow for the DanceStudio.Targets file to properly copy test resources for the test run.

**DanceStudio.CodedUITests**

The coded UI tests are functional end-to-end tests that drive the UI of the application in Windows and verify that the UI elements perform operations as expected.  They are coded mostly through auto-gen using the coded UI test framework from Visual Studio 2013 Ultimate.

More details can be found here:

http://msdn.microsoft.com/en-us/library/dd286726.aspx

**DanceStudio.Core.UnitTests**

Contains C++ unit tests for testing the functionality of the DanceStudio.Core library.