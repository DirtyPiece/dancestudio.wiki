**MSBuild**

The build for Dance Studio is customized to run various tools via a custom MSBuild target file.  This file is located at dancestudio/Targets/Build/DanceStudio.Targets.  All projects include this target file which allow for these tools to run against the project during build:

* StyleCop for coding guideline enforcement.
* Doxygen for document generation.