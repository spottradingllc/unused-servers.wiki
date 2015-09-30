The most easiest and safe method to get the result is to just run Get-UnusedServers with one parameter `-Environment`:

`Get-UnusedServers -Environment Staging`

This will display result in PowerShell console without doing any deprecation. This will allow you to review the result, add servers to exceptions list etc. Basically this is Read-only mode for the script.

If you prefer to get email, run the script with `-Email` parameter:

`Get-UnusedServers -Environment Staging -Email`  

---

If you need to add particular server to exceptions list run the script with `-AddException` and `-Description`:

`Get-UnusedServers -Environment Staging -AddException TestServer -Description "Delete after test is done"`  

---