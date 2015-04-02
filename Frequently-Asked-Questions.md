### You receive the following error:

>Failed to initialize PowerShell Tools for Visual Studio.System.IO.FileNotFoundException: Could not load file or assembly 'System.Management.Automation, Version=3.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35' or one of its dependencies. The system cannot find the file specified.

If you are running Windows 7, you need to install [Windows Management Framework v3](http://www.microsoft.com/en-us/download/details.aspx?id=34595). 

### You do not see the PowerShell Interactive Console 

Navigate to View->Other Windows->PowerShell Debug Interactive.

### You are unable to install on Visual Studio Express Edition

Expression Edition only supports a very limited set of extensions. You can download [Visual Studio 2013 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx). It's completely free and supports this extension. 

### I cannot hit breakpoints while running Pester tests through the Test Explorer

Debugging through the test explorer is currently not supported. 