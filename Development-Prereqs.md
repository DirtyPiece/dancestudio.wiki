In order to set up your developer machine to code for Dance Studio, follow the prerequisite steps below.

**Windows Development**

* Install everything in the dancestudio/Prerequisites folder of the source tree on your machine.
* Open an x86 version of the Powershell command prompt in Administrator mode and enter "Set-ExecutionPolicy Unrestricted -Force".  This is required to run Powershell scripts during the build (Powershell build scripts are at dancestudio/Build/Scripts).
* You'll need to run Visual Studio in Administrator mode due to some scripts it runs that access the registry (for setting PATH environment variable values on the system).
