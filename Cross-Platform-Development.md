We've created a C++ project called DanceStudio.Core in the _dancestudio/Source/Common_ folder.  This project contains the core functionality used by all platforms and contains a C public interface for that functionality.  The C interface can be found at _dancestudio/Source/Common/DanceStudio.Core/DanceStudio.Core.h_.  All functionality that needs to be surfaced to multiple platforms should go through this header file.

The languages/projects used for each OS can be visualized like so:

WPF (Windows) <- C++/CLI (Windows) <- C/C++ (Cross Platform) -> Swift (Mac)

We create the extra C++/CLI wrapper on Windows to avoid PInvoking directly into C#, which requires a lot of marshaling code that is more easy to code in a C++/CLI project.  Calling C directly from Swift is pretty straightforward so there's no need for an Objective-C wrapper on Mac.

The projects that form this chain are as follows:
* WPF - _dancestudio/Source/Windows/DanceStudio/DanceStudio/DanceStudio.csproj_
* C++/CLI - _dancestudio/Source/Windows/DanceStudio/DanceStudio.Core.Cli/DanceStudio.Core.Cli.vcxproj_
* C/C++ (Windows) - _dancestudio/Source/Common/DanceStudio.Core/DanceStudio.Core.vcxproj_
* C/C++ (Mac) - _dancestudio/Source/Common/DanceStudio.Core/DanceStudio.Core.C.xcodeproj_
* Swift - _dancestudio/Source/Mac/DanceStudio/DanceStudio.xcodeproj_

In addition, since Mac and Windows have different support for C++ and C functions, we have disabled errors about deprecated functions on Windows builds, since Mac often doesn't have the safe equivalents.  The DanceStudio.Core project defines the _CRT_SECURE_NO_WARNINGS preprocessor definition to remove the errors when building on Windows.