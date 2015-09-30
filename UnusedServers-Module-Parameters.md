### Get-UnusedServers cmdlet parameters

`-Environment`: **Staging** or **UAT** or **Production**  
Environment where we want to find unused servers

`-DeprecateVMs`  
Switch parameter. Cmdlet will deprecate VMs and AWS instances if this switch is specified

`-Email`  
Switch parameter. If this switch is specified cmdlet will send email. Otherwise output will be send to console.

`-ListException`  
Switch parameter. Cmdlet will list all Zookeeper exceptions that we currently have in a particular environment.

`-AddException`: **Test_Server**  
Adds exception for the specified server name. _Case sensitive!_

`-Description`: **"Test Server"**  
Description for the server that we add to exceptions list

`-RemoveException`: **Test_Server**  
Removes specified server from exceptions list

`-ClaimServer`: **Server_app1**  
Run claim process for the specified server. Username and password specified in the configuration file will be used to login to the server so number of login in the past 29 days is more than 0. This will prevent server to be discovered by unused servers process for at least 29 days.

`-Quiet`  
Switch parameter. This will force cmdlet to not send any output to console and present result in the format that can be consumed by other scripts.