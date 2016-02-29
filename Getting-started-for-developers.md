<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-74475010-1', 'auto');
  ga('send', 'pageview');

</script>This page is for software developers building and improving the PowerShell Tools for Visual Studio source code.

## Prerequisites
### Required
+ **Microsoft Windows PowerShell 3.0**, which is pre-installed on Windows 8 / Windows Server 2012.   
For Windows 7 / Windows Server 2008, install the [Windows Management Framework 3.0]
(http://www.microsoft.com/en-us/download/details.aspx?id=34595) 

+ **Microsoft Visual Studio 2012** [download](http://www.microsoft.com/en-us/download/details.aspx?id=30678) 
 
+ **Microsoft Visual Studio 2012 SDK** [download](http://www.microsoft.com/en-us/download/details.aspx?id=30668)   See [Getting Started with the Visual Studio SDK](http://msdn.microsoft.com/en-US/library/bb166030.aspx).

### Recommended

+ [NuGet Package Manager](http://visualstudiogallery.msdn.microsoft.com/27077b70-9dad-4c64-adcf-c7cf6bc9970c) 

+ [Git Source Control Provider](http://visualstudiogallery.msdn.microsoft.com/63a7e40d-4d71-4fbb-a23b-d262124b8f4c)

### Included
PowerShell Tools for Visual Studio has dependencies on the following third party packages, but you don't need to do anything to use them because they are checked into source control, but if you're planning on contributing to this project, you should probably understand them:

+ [log4net](http://logging.apache.org/log4net/) logging abstraction layer.   Currently its a checked in binary.  Should we switch to a NuGet package?

+ [Moq](http://code.google.com/p/moq) mocking library.   This is used in the test project only.   Looks like this one has already been included using the NuGet manager.

## Developer setup

Installation of the Visual Studio SDK may leave one important DLL unregistered.   To can resolve this choose open the NuGet package manager console (Tools | Library Package Manager | Package Manager Console) and paste in the following commands, and press the ENTER key.

    $regasm = join-path $env:SystemRoot Microsoft.NET\Framework64\v4.0.30319\RegAsm.exe
    $interopA = join-path $env:VSSDK110Install VisualStudioIntegration\Common\Assemblies\v2.0\Microsoft.VisualStudio.Debugger.InteropA.dll
    &$regasm /TLB $interopA

This should only be needed once on a machine.

## Running the Tests

Tests use the built-in MSTest framework. 

## Debugging the package
See http://stackoverflow.com/questions/9281662/how-to-debug-visual-studio-extensions

## Debugging the PowerShell Unit Test Adapter

Following the above instructions will not allow you to debug the unit test adapter included with PowerShell Tools for Visual Studio. Instead, you will need to attach to the process "vstest.discoveryengine.(x86|x64).exe" and "vstest.executionengine.(x86|x64).exe".

## Troubleshooting Initial Problems