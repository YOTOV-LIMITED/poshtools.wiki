<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-74475010-1', 'auto');
  ga('send', 'pageview');

</script>### Why am I receiving this error? 

>Failed to initialize PowerShell Tools for Visual Studio.System.IO.FileNotFoundException: Could not load file or assembly 'System.Management.Automation, Version=3.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35' or one of its dependencies. The system cannot find the file specified.

If you are running Windows 7, you need to install [Windows Management Framework v3](http://www.microsoft.com/en-us/download/details.aspx?id=34595). 

### Where is the PowerShell Console?

Navigate to View->Other Windows->PowerShell Debug Interactive.

### Why can't I install in Visual Studio Express Edition? 

Expression Edition only supports a very limited set of extensions. You can download [Visual Studio 2013 Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx). It's completely free and supports this extension. 

### Why can't I hit breakpoints while running Pester tests through the Test Explorer?

Debugging through the test explorer is currently not supported. 

### Why do I have two version of PoshTools installed in Visual Studio 2015? 

Around the time VS2015 was released we changed the VSIX ID which caused this issue. It's been fixed in more recent versions. 

You will need to uninstall your previous version of PoshTools to install this version. To remove the "Get PowerShell Tools for Visual Studio" item inside VS2015, run the following command: "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\VSIXInstaller.exe" /admin /uninstall:58dce676-42b0-4dd6-9ee4-afbc8e582b8a
