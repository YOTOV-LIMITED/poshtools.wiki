This page is for software developers building and improving the PowerShell Tools for Visual Studio source code.

## Prerequisites
### Required
+ **Microsoft Windows PowerShell 3.0**, which is pre-installed on Windows 8 / Windows Server 2012.   
For Windows 7 / Windows Server 2008, install the [Windows Management Framework 3.0]
(http://www.microsoft.com/en-us/download/details.aspx?id=34595) 

+ **Microsoft Visual Studio 2012** [download](http://www.microsoft.com/en-us/download/details.aspx?id=30678) 
 
+ **Microsoft Visual Studio 2012 SDK** [download](http://www.microsoft.com/en-us/download/details.aspx?id=30668)   
This should only be required for building the package, but as of the 0.1 prerelease, that seems to be only way to 
install it.  See [Getting Started with the Visual Studio SDK](http://msdn.microsoft.com/en-US/library/bb166030.aspx).

### Recommended

+ [NuGet Package Manager](http://visualstudiogallery.msdn.microsoft.com/27077b70-9dad-4c64-adcf-c7cf6bc9970c) 

+ [Git Source Control Provider](http://visualstudiogallery.msdn.microsoft.com/63a7e40d-4d71-4fbb-a23b-d262124b8f4c)

## Developer setup

Development of Visual Studio extensions usually works best if you launch Visual Studio as an with administrator 
privilidges.   It may be possible to use the /RANU options to avoid this, but so far I've not tried it.  Once open, 
use File / Open / Project/Solution... to open PowerShellTools.sln solution you downloaded from github.

Installation of the Visual Studio SDK may leave one important DLL unregistered.   To can resolve this choose open the NuGet package manager console (Tools | Library Package Manager | Package Manager Console) and paste in the following commands, and press the ENTER key.

    $regasm = join-path $env:SystemRoot Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe
    $interopA = join-path $env:VSSDK110Install VisualStudioIntegration\Common\Assemblies\v2.0\Microsoft.VisualStudio.Debugger.InteropA.dll
    &$regasm /TLB $interopA


## Running the Tests

## Debugging the package
See http://stackoverflow.com/questions/9281662/how-to-debug-visual-studio-extensions

## Troubleshooting Initial Problems