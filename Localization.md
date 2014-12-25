**Windows**

Localization for WPF on Windows is done in XAML files.  The full details of how this works can be found here:
http://msdn.microsoft.com/en-us/library/ms788718(v=vs.110).aspx
http://msdn.microsoft.com/en-us/library/ms746621(v=vs.110).aspx#build_locbaml

The build automatically generates Uids on all XAML files in the project as a pre-build step (only in Release configuration).  This ensures that newly added XAML elements will be properly set up for localization.  In addition, a CSV file that can be sent to a localization team is generated automatically as a post-build step and will be output in the target directory with the name _LocalizationFile.csv_.

In short, the steps to localize the UI into a new language are as follows:

1. Send the LocalizationFile.csv file to a team to be localized into the target language.
2. The CSV column headers are defined in the second details link above.  Essentially, if the item isn't set to "None" in column C and has a value in the final column, it should be localized.  The final column is the value to localize.