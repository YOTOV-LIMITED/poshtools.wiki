<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-74475010-1', 'auto');
  ga('send', 'pageview');

</script>## Executing the Debugger

### Run from a PowerShell Project

With PowerShell Tools for Visual Studio, a couple new project templates are included. When working with a script that is part of a PowerShell project, you can execute the current script by simply starting debugging like you would with any other language inside Visual Studio. Pressing F5 or the Start Debugging button will allow you to execute and debug your script. 

To create a PowerShell Project, just navigate to File->New->Project and select one of the PowerShell project types. 

![](http://i.imgur.com/qs18jrM.png)

### Run a script from any project type

Scripts can also be run from any type of project using the context menu items or shortcut commands. Right clicking in a PowerShell script will show the option to run the script or the selection. 

![](http://i.imgur.com/Mq37jKU.png)

You can also run a script from the solution explorer. Just right click on the script and select Execute as Script.

![](http://i.imgur.com/kZohr6K.png)


