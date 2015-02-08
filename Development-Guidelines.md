This page contains guidelines when developing for the Dance Studio project.

1. When coding in WFP/C#, the coding standard is the default StyleCop 4.7 rules.  Release builds of the project will enforce this automatically.

2. When coding in C++ or Managed C++, the coding standard is the Google C++ Style Guide: http://google-styleguide.googlecode.com/svn/trunk/cppguide.html.

3. All code documentation is generated automatically using Doxygen.  As such, all code must have proper commenting to ensure meaningful generation (we use XML Style Comments for all languages including C#, C++, C, and Swift).

**C++**

For C++, there are some additional rules we adhere to when coding Dance Studio:
* All error handling should be done via exceptions.  Always throw exceptions using the Throw class in the DanceStudio.Core library so they can be properly logged.  This will also ensure that exception details are properly marshaled across languages (C++ to C#).  See https://limbioliong.wordpress.com/2011/10/13/using-structured-exception-handling-to-handle-exceptions-from-c-in-c/ for details.
* Always lean on the side of making the code more debuggable than compact.  For example, don't define macros for many lines of code - use methods.  This is especially true when working on the wrapping C layer between the C++ core project and Swift, since complex macros are not bridged in Swift.