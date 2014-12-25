**Windows**

Localization for WPF on Windows is done in XAML files.  The full details of how this works can be found here:
http://msdn.microsoft.com/en-us/library/ms788718(v=vs.110).aspx

The build automatically generates Uids on all XAML files in the project as a pre-build step (only in Release configuration).  This ensures that newly added XAML elements will be properly set up for localization.

In short, the steps to localize the UI into a new language are as follows:
1. Open a command window and navigate to the dancestudio/Tools/Localization folder.
2. Run the LocalBaml program with the following inputs: LocalBaml.exe 