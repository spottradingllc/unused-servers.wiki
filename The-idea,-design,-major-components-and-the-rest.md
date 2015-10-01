## The Idea

The idea behind this project is that IT infrastructure is a major cost for business and optimizing this cost is something we, as IT professionals, need to consider very seriously. 

The more physical and virtual servers we have the less visibility we have on their usage and, a lot of times, we are blind to the fact that something is no longer used or needed. 

Thus came the idea of designing the process that will find those unused resources so we can either deprecate them (VMware or AWS) to free up space for other resources (and stop paying for them) or re-use those resources (physical) so we do not have to buy additional hardware when the need comes. 

## Design and Major components

Design of this solution is pretty straight forward. We use collectl to gather CPU and Network statistics from Linux servers into `Graphite` and modified version of [Graphite-PowerShell-Functions](https://github.com/MattHodge/Graphite-PowerShell-Functions) to collect the same information from Windows.

We also use [custom scripts](https://github.com/spottradingllc/get-logins-to-graphite) to collect the number of logins per day onto each server - bash for Linux and PowerShell for Windows.

The paths in Graphite server for the data we use look like this:

`<Computer Name>.nettotals.kbout.*`  
`<Computer Name>.cputotals.user`  
`<Computer Name>.logins.count`  

We had to modify [Graphite-PowerShell-Functions](https://github.com/MattHodge/Graphite-PowerShell-Functions) in order to send Windows CPU and network stats to the same path as Linux servers have (to simplify scripting of getting data from Graphite)

We distribute all scripts with [Salt](http://saltstack.com/) - our preferred open source management solution. 

Once we collect this information for 29 days (something we decided was a safe number in our environment) we analyze it based on the following criteria:

1. There should be `0 logins` to a server, for the exceptions of `root` in Linux and `LOCAL SERVICE`, `NETWORK SERVICE`, `SYSTEM`, `Administrator` and a couple of service account in Windows. We use service accounts for software we run so running it under any of the above accounts is not supported (for security and manageability reasons).
2. CPU user time should be below `2.0%`
3. Network kbout for all network cards should be below `3.0`

**If computer satisfies all three requirements it is deemed as unused.**

Obviously we have exceptions for the rules. For this we created exception list that we keep in Zookeeper (you can modify it to keep it in any database or text file if you wish). So our process checks that exclusion list and *never touches* computers listed there.

Once we determine that computer is not being used we start collecting data about this computer by using SaltStack, VMware, AWS, Zoom and Configuration Manager (our proprietary software configuration solution). 

`This is where most likely you would need to modify the module:`
To be more specific - we collect grains from SaltStack (model of the server, serial number, CPU, OS etc.), notes from VMware (to provide more visibility into deprecated VM), Application tag from AWS instances (we require this tag to be created when we build AWS instances), information about applications deployed that we have in `Zoom` and Configuration Manager. 
If computer is VMware virtual machine or AWS instance we shut it down and rename so another process can delete them completely after two weeks (again something we decided was safe in our environment). For all this we create Jira tickets to provide visibility to the entire company. 

We only display information about physical servers - we do not shut them down - for mere reasons that by doing this we lose any visibility into the server (it disappears from everything that monitors it). 

We currently are building Web based solution code name `Sledgehammer` that will provide more options on how to deal with virtual or physical servers and will have an API that we hope to start using during our software deployments. This will be open sourced once we have initial release.

## Data Display

There are two way to see data - on the PowerShell console or as an email report. 

We separate data by `Offline servers`, servers with an `old unsupported OS`, `deprecated` servers and servers that are ready to be `re-used`.

`Offline servers` are servers that were deprecated previously and we need to delete Graphite data for it so it does not take space on our server. Based on the parameters provides we either delete Graphite data or just display them.

`Unsupported OS` servers need to be rebuild with OS that we currently support. We want to make sure we do not re-use servers that have version of Linux or Windows that we no longer supporting.

`Deprecated` servers will only be displayed if we provided `-DeprecateVMs` parameter. As name suggest we display all servers that were shutdown in VMware or AWS environments.

`Unused` servers will display all servers that are ready to be re-used. The list will include physical and virtual servers if `-DeprecateVMs` parameter is not specified. It will only show physical computers if `-DeprectaeVMs`parameter was specified.

Sample console output:

![](https://github.com/spottradingllc/unused-servers/wiki/assets/console_output.png)

Sample email output:

![](https://github.com/spottradingllc/unused-servers/wiki/assets/email_output.png)