<script>
  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');

  ga('create', 'UA-74475010-1', 'auto');
  ga('send', 'pageview');

</script># Remote Debugging
Remote process debugging is now supported! You can use this feature to attach and debug any PowerShell host process, exactly the same as you would with a normal PowerShell console.
## Remote Attaching
### Difference between Remote Attaching and Remote Session

Remote Debugging is a totally new and separate feature from the already existing Remote Session feature. If you are wanting to debug an already running process that is say stuck in a loop or producing odd log data, then you can now Remote Debug it. By doing so, you are not required to actually stop the process. Remote Session on the other hand is simply starting/executing a script on a remote machine from Visual Studio.

### Remote Attaching Prerequisites
- Your local machine (the one running Visual Studio) must have PowerShell v4 or higher installed
- Your remote machine (the one running the remote process) must have PowerShell v5 or higher installed
- If your remote machine has a PowerShell version lower than 5.0.10240.0, then the remote process must be run as administrator. This is a bug with earlier versions of the PowerShell 5 preview.

### Attaching to a Remote Process

Before attaching to a remote process, you will need to know the name or address of your machine, such as:

>  some.machine.net

Next, you will need to know whether or not your machine requires you to connect with a secure (SSL) connection. If it does, you will need to install the SSL certificate of your remote machine before continuing (see Remote Attaching with Azure below for more information). Finally, you will need to know the port number your remote machine uses for PowerShell sessions. By default, PowerShell and PowerShell Tools attempt to connect to 5985 for non-SSL connections and 5986 for SSL connections. If your port is different you can simply add it to the end of your machine name/address as so:

> some.machine.net:5988

You can now open up Visual Studio and go to Debug -> Attach to Process, and then select the appropriate PowerShell Tools remote debugging transport from the transport dropdown. Which one you choose will depend on whether or not you need to use SSL. Once you have chosen a transport, enter in your machine name (and port if needed) as the qualifier and then hit refresh. You will now be prompted to login:

![](http://i.imgur.com/GafI5ui.png)
 
You’ll need to login with either a username@domain.com format or domain\username format. If your machine doesn’t have a domain, you can simply use MachineName\username to login. For example, if your machine name is poshtools and your username is Matthew:

![](http://i.imgur.com/8Ck4t8G.png)
 
 Once you have entered your credentials hit OK. Your window should now look something like this:
 
![](http://i.imgur.com/KgGvxTB.png)

If for some reason you don’t see your process, make sure you are running it as administrator if you have a PowerShell version lower than 5.0.10240.0. You may also not have the rights to debug the process depending on who started it.

If you do see your process, then go ahead and hit attach. The process you selected will now be attached to and the script that it was running copied over to your local machine.

![](http://i.imgur.com/xG3vJG6.png)
 
You have now successfully attached to the remote process. From here you can set and remove breakpoints, step into, step over, step out, view the call stack, the locals window, and execute commands in the PowerShell Tools Interactive Window (edit and continue, variable examination, etc.).

Once you have finished debugging, you may complete your session by hitting the Stop Debugging button.

A final few things to note about remote attaching:

- Stepping into external files is currently not supported.
- If you stop/detach while the script is running any set breakpoints may not be cleared from the remote program which could cause it to stop in the future.
- If you have a copy of the remote script open before you attach, set breakpoints and then attach, those breakpoints will not be transferred over to the remote program.
- Issuing debugging cmdlets in the interactive window while attached to a process is not fully supported.
- You should not be using remote attaching to debug a local process. You should use local attaching to attach to a local process (see below).

### Remote Attaching with Azure

Attaching to a remote process running on Azure is just as easy as attaching to a process running on any other machine. The first thing you will need to do is install the SSL certificate from your Azure machine onto your local computer. You can follow the first half of [this MSDN blog post](http://blogs.msdn.com/b/sriharsha/archive/2013/10/26/remote-powershell-in-azure-iaas-virtual-machines.aspx) for instructions on how to do so. Once you have installed the certificate, simply follow the steps above on how to remote attach. Remember, if you have configured your machine to have a SSL port other than 5986 you will need to specify it in your qualifier.

## Local Debugging

### Local Debugging Prerequisites

- Your machine must have PowerShell v5 or higher installed 

### Attaching to a Local Process

To attach to a local process, go to Debug -> Attach to Process, and then make sure that the Default transport option is selected. You will then need to make sure that the “Attach to:” type is only PowerShell code:

![](http://i.imgur.com/4gX5LmE.png)
 
You may then scroll down the list of running processes to find the one you want to attach to. In most cases, you will probably be looking for powershell.exe, but other processes are attachable. Once you find it, select it and hit attach.

![](http://i.imgur.com/kK178UU.png)
 
If you are unsure as to whether or not you can attach to a process, simply look for the PowerShell Debug Engine in the Type column of the process. 

![](http://i.imgur.com/LvHNA24.png)
 
You will now be attached to the selected program and the running script opened in Visual Studio. Similar to remote attaching, you can set and remove breakpoints, step into, step over, step out, view the call stack, the locals window, and execute commands in the PowerShell Tools Interactive Window (edit and continue, variable examination, etc.). Once you have finished debugging, you may complete your session by hitting the Stop Debugging button. 

 A final few things to note about remote debugging:

- If you stop/detach while the script is running, any set breakpoints may not be cleared from the remote program which could cause it to stop in the future.
- If you have a copy of the script open before you attach, set breakpoints and then attach, those breakpoints will not be transferred over to the remote program.
- Issuing debugging cmdlets in the interactive window while attached to a process might produce negative behavior.
- Attaching directly to the PowerShell Tools Host process is not fully supported.
- If you are running PowerShell tools in 32 bit mode, the ability to attach to a 64 bit process is not yet supported
