StyleCop is used to validate that the C# code is compliant with our coding standards.

Here's some info on how StyleCop is used:
* It runs automatically as part of the build.
* Debug builds will show StyleCop violations as warnings.
* Release builds will show StyleCop violations as errors.
* Certain auto-generated files are excluded from being processed by StyleCop.
* In addition, there are words that are added to the StyleCop dictionary so that it won't mark them as misspellings.
* The custom configuration file for StyleCop is stored in the repository at _dancestudio/Source/Settings.StyleCop_.  It's stored at the root of the source because StyleCop's searching algorithm will start from each project and move up until it finds a settings file to apply.