# Configuration File Parameters

### `Parameter Name`: **Sample Value**
---
`Sensitivity`: **Low** or **High**  
This parameter controls whether we use _averageBelow_ or_ maximumBelow_ Graphite functions. _averageBelow_ will provide more results but is prone to more false positives (we started using this function only after we determined that in **our** environment it provides reliable results)  

`Thresholds.Network`: **3.0**  
Average (or maximum) traffic for all network cards on the server should be below this value

`Thresholds.CPU`: **2.0**  
Average (or maximum) user CPU time % on the server should be below this value

`Thresholds.Logins`: **0.001**  
Maximum number of logins should be below this value

`TimeForAnalysys.DaysBack`: **29**  
Days to analyze to determine if server is being unused

`ServersToAnalyze.Number`: **600**  
How many servers to request from Graphite for analysis. Specify lower number if you just starting to avoid having too many false positives

`Logging.DebugOut`: **True** or **False**  
Display debug information during script run. Helpful when troubleshooting the script

`SaltMaster.<Environment>Alias`  
DNS Alias of Salt master in a particular environment. Provide server DNS name if you do not use DNS alias

`SaltMaster.<Environment>Name`  
Server name of salt master in a particular environment. Should match DNS alias name if you do not use DNS aliases

`Graphite.<Environment>Alias`  
DNS Alias of Graphite server in a particular environment. Provide server DNS name if you do not use DNS alias

`Graphite.<Environment>Name`  
Server name of Graphite server in a particular environment. Should match DNS alias name if you do not use DNS aliases

`Zoom.<Environment>Name`  
Server name or DNS alias for your Zoom server. _This portion will most likely need to be modified/remvoed in your environment_

`Email.From` ; 	`Email.To` ; `Email.CC`  
Email addresses to use when sending email report

`Email.SMTP`  
Email server name to use to send email report

`LinuxRegEx.kernel`: **2.6.32-358.el6.x86_64|2.6.32-504.el6.x86_64**  
Linux kernel versions that are supported in your environment

`LinuxRegEx.OS`: **6.4|6.6**  
Linux OS versions that are supported in your environment

`WindowsRegEx.kernel`: **6**  
Windows kernel versions that are supported in your environment

`WindowsRegEx.OS`: **2008|2012**  
Windows OS versions that are supported in your environment

`UseSaltCache`: **True** or **False**  
Specifies whether to use Salt cache or not. Salt Cache will be open sourced soon. It significantly speeds up getting Salt grains from the servers

`SaltCacheName`  
Salt Cache server name or DNS alias

`DomainName`: **test.com**  
Windows AD domain name

`ClaimUserName`: **claim_user**  
Use this user name when claiming the server. This user will log in to the server thus making 0 login per server threshold invalid. This will effectively prevent server to be deemed as unused for at least 29 days

`ClaimPassword`: **Test111**  
Password of the user to be used for claiming servers

`vCenter.<Environment>`  
DNS alias or name of VMware vCenter server in a particular environment

`Zookeeper.<Environment>`: **Zoo1, Zoo2, Zoo3, Zoo4, Zoo5**  
Comma separated list of Zookeeper servers in a particular environment

`Exhibitor.Auth`: **Basic dGVzdDoxMjM0NTY=**  
Exhibitor username and password in base64 format (use `username:password` to encode)

`AWS.AccessKey`  
AWS Access Key value. You need this to be able to connect to your AWS EC2 environment

`AWS.SecretKey`  
AWS secret key value. You need this to be able to connect to your AWS EC2 environment

`AWS.Region`  
AWS region where you host your instances

