## The Idea

The idea behind this project is that IT infrastructure is a major cost for business and optimizing this cost is something we, as IT professionals, need to consider very seriously. 

The more physical and virtual servers we have the less visibility we have on their usage and, a lot of times, we are blind to the fact that something is no longer used or needed. 

Thus came the idea of designing the process that will find those unused resources so we can either deprecate them (VMware or AWS) to free up space for other resources (and stop paying for them) or re-use those resources (physical) so we do not have to buy additional hardware when the need comes. 

## Design and Major components

Design of this solution is pretty straight forward. We use collectl to gather CPU and Network statistics from Linux servers into Graphite and modified version of https://github.com/MattHodge/Graphite-PowerShell-Functions to collect the same information from Windows.

We also use custom scripts to collect the number of logins per day onto each server - bash for Linux and PowerShell for Windows.

The paths in Graphite server for the data we use look lie this:

`<Computer Name>.nettotals.kbout.*`  
`<Computer Name>.cputotals.user`  
`<Computer Name>.logins.count`  

We had to modify `Graphite-PowerShell-Functions` in order to send Windows CPU and network stats to the same path as Linux servers have (to simplify scripting of getting data from Graphite)

