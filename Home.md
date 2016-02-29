<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-74475010-1', 'auto');
  ga('send', 'pageview');

</script>## Installing PowerShell Tools for Visual Studio

Visual Studio 2013 or 2015 (any edition; including [Community](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)) needs to be installed. You can download the extension from either the Visual Studio Gallery or inside Visual Studio using the Extension Manager. 

### Install via Gallery

* Download the VSIX from the [Gallery](https://visualstudiogallery.msdn.microsoft.com/c9eb3ba8-0c59-4944-9a62-6eee37294597). 
* Open the VSIX file. This action requires administrative privileges. You should be prompted with the following dialog. Click the Install button to install to all applicable versions of Visual Studio. 

![](http://i.imgur.com/FDPzgB2.png)

* Restart any running version of Visual Studio and PowerShell Tools should now be available. 

### Install via the Extension Manager

* Inside Visual Studio, click Tools->Extension Manager
* Search for PowerShell Tools for Visual Studio
* Click Install and restart Visual Studio after installer. PowerShell Tools should now be available. 

### Creating a PowerShell Project

The PowerShell project types offer default templates for developing different types of PowerShell solutions. Currently, the project types only differ in the type of item templates that include. 

**Want to see something particular from the project system? Open an [Issue](https://github.com/adamdriscoll/poshtools/issues) about it.**

* Click File->New->Project 
* Select the PowerShell language 
* Create a new project 

![](http://i.imgur.com/q1Y5iKI.png)

**Project Types**

* Script Project - Contains a PS1 file. 
* Module Project - Contains a PSM1, PSD1 and Tests.PS1 file offering the skeleton for a module. 