The most easiest and safe method to get the result is to just run Get-UnusedServers with one parameter `-Environment`:

`Get-UnusedServers -Environment Staging`

This will display result in PowerShell console without doing any deprecation. This will allow you to review the result, add servers to exceptions list etc. Basically this is Read-only mode for the script.

If you prefer to get email, run the script with `-Email` parameter:

`Get-UnusedServers -Environment Staging -Email`  

---

Run the script with `-AddException` and `-Description` if you need to add particular server to exceptions list :

`Get-UnusedServers -Environment Staging -AddException TestServer -Description "Delete after test is done"`  

---

Run the script with `-ListExceptions` parameter if you want to see all exceptions in a particular environment: 

`Get-UnusedServers -Environment Production -ListExceptions`

![](https://github.com/spottradingllc/unused-servers/wiki/assets/zookeeper_exceptions.png)

---

Run the script with `-RemoveException` if you want to remove particular server from exceptions list:

`Get-UnusedServers -Environment Production -RemoveException TestServer`

---