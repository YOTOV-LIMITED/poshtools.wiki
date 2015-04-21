### Why am I receiving this error? 

>Failed to initialize PowerShell Tools for Visual Studio.System.IO.FileNotFoundException: Could not load file or assembly 'System.Management.Automation, Version=3.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35' or one of its dependencies. The system cannot find the file specified.

If you are running Windows 7, you need to install [Windows Management Framework v3](http://www.microsoft.com/en-us/download/details.aspx?id=34595). 

### Where is the PowerShell Console?

Navigate to View->Other Windows->PowerShell Debug Interactive.

### Why can't I install in Visual Studio Express Edition? 

Expression Edition only supports a very limited set of extensions. You can download [Visual Studio 2013 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx). It's completely free and supports this extension. 

### Why can't I hit breakpoints while running Pester tests through the Test Explorer?

Debugging through the test explorer is currently not supported. 

### Why can't I run Workflows, DSC or load the SharePoint snapin? 

All of these items require x64 bit support and the PowerShell host is currently running in Visual Studio, which is x86. This support is nearly here and if you are brave, check out a dev build: [aka.ms/Get-PoshTools](http://aka.ms/Get-PoshTools).