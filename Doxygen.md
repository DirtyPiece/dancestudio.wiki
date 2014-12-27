Doxygen is used to generate source code documentation pages for the codebase.

Here are some details about how we use it:
* Doxygen runs automatically as part of the build process.
* The configuration file used by Doxygen is stored in the repository at _dancestudio/Build/Tools/Doxygen/Doxyfile_.
* All doxygen comments should be entered for classes, methods, etc. using C# style comments (///).  GhostDoc is capable of easily generating these comment blocks in other languages besides C#.

Since the doxygen run only needs to happen once, the option to run it has been added to the _DanceStudio_ WPF project file in the form of an MSBuild property named _DanceStudioShouldRunDoxygen_.  This property is set to true on the _DanceStudio_ project and no other so that it only runs once during the build.  The _DanceStudio.Targets_ file looks for this property and runs doxygen document generation if the property is true.