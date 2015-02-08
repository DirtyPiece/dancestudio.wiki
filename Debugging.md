This page contains useful information when debugging the Dance Studio projects.

**Windows**

When debugging on Windows, it's easiest if you debug in mixed mode.  This will allow you to debug, step, and set breakpoints in both managed and native code in a single debug session.  Note that this only works when building with the x86 target architecture.

You can do this by going to _Tools->Options->Debugging->General_ and checking the Use Managed Compatibility Mode checkbox.  The Dance Studio XAML project is already configured to do native debugging in the _Properties->Debug->Enable native code debugging_ checkbox.

In addition, if you're debugging a release build or a version of the tool on a user's box, the easiest way to determine what happened is to check the trace logs which are output at the _C:\Users\<username>\AppData\Local\DanceStudio\logs_ folder.