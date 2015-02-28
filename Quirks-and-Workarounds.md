In order to make the development experience work or to ensure that the application can actually run, some quirky behaviors have been worked around in the codebase.  This page serves to document those quirks and the workarounds we took so you aren't scratching your head when perusing the codebase.

**WPF Designer Load Issues With Unmanaged DLLs**

The WPF designer is unable to display itself if there are any DLL dependencies missing when it attempts to load.  The designer works by copying all the managed DLLs to a temp folder for rendering.  However, it will miss unmanaged DLLs (C/C++) during this copy process and there's no way to tell it to copy them.  Without these files being there, the designer would not function which makes Windows UI development a pain.

More details here:

http://stackoverflow.com/questions/6036631/why-does-the-wpf-designer-fail-to-load-libraries-that-call-into-unmanaged-dlls

In order to work around this issue, we've added a Powershell Script at dancestudio/Build/Scripts\FixWpfDesigner.ps1 that will be called as a pre-build step when compiling.  It will check the development machine's PATH environment variable and modify it (if needed) to point at the unmanaged DLL locations we need so the designer can find them.