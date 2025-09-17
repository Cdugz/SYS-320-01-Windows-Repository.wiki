**1.** Get login and logoff records from Windows Events

- Get-EventLog System -source Microsoft-Windows-Winlogon

**2. **We will create an empty array. Loop over each log returned by Get-EventLog and process the records one by one to form a new custom return object.

- # Get login and logoff records from Windows Events and save to a variable.
- # Get the last 14 days
- $loginouts = Get-EventLog -LogName System -source Microsoft-Windows-Logon | Where-Object TimeGenerated -gt (Get-Date).AddDays(-14)

- $loginoutsTable = @() # Empty array to fill customly
- for($i=0; $i -lt $loginouts.Count; $i++){

    - # Creating event property value
    - $event = ""
    - if ($loginouts[$i].InstanceId -eq 7001) { $event = "Logon" }
    - if ($loginouts[$i].InstanceId -eq 7002) { $event = "Logoff" }
    
    - # Creating user property value
    - $user = $loginouts[$i].ReplacementStrings[1]
    
    - # Adding each new line (custom object) to our array 
    - $loginoutsTable += [PSCustomObject]@{
        - "Time" = $loginouts[$i].TimeGenerated
        - "Id" = $loginouts[$i].InstanceId
        - "Event" = $event
        - "User" = $user

**3. **Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property.

- # Get login and logoff records from Windows Events and save to a variable.
- # Get the last 14 days
- $loginouts = Get-EventLog -LogName System -source Microsoft-Windows-Logon | Where-Object TimeGenerated -gt (Get-Date).AddDays(-14)

- $loginoutsTable = @() # Empty array to fill customly
- for($i=0; $i -lt $loginouts.Count; $i++){

    - # Creating event property value
    - $event = ""
    - if ($loginouts[$i].InstanceId -eq 7001) { $event = "Logon" }
    - if ($loginouts[$i].InstanceId -eq 7002) { $event = "Logoff" }
    
    - # Creating user property value
    - $sid = $;pgompits[$i].ReplacementStrings[1]
    - try {
        - $user = (New-Object System.Security.Principal.SecurityIdentifier($sid)).Translate([System.Security.Principal.NTAccount]).Value
    - } catch {
        - $user = $sid
    - }


    - # Adding each new line (custom object) to our array 
    - $loginoutsTable += [PSCustomObject]@{
        - "Time" = $loginouts[$i].TimeGenerated
        - "Id" = $loginouts[$i].InstanceId
        - "Event" = $event
        - "User" = $user

**4.**

- function Get-LogonLogoffTable {
   - param (
       - [int]$DaysBack
   - )
   - # Get login and logoff records from Windows Events and save to a variable.
   - # Get the last 14 days
   - $loginouts = Get-EventLog -LogName System -source Microsoft-Windows-Logon | Where-Object TimeGenerated -gt (Get-Date).AddDays(-14)

   - $loginoutsTable = @() # Empty array to fill customly
   - for($i=0; $i -lt $loginouts.Count; $i++){

       - # Creating event property value
       - $event = ""
       - if ($loginouts[$i].InstanceId -eq 7001) { $event = "Logon" }
       - if ($loginouts[$i].InstanceId -eq 7002) { $event = "Logoff" }
    
       - # Creating user property value
       - $sid = $;pgompits[$i].ReplacementStrings[1]
       - try {
           - $user = (New-Object System.Security.Principal.SecurityIdentifier($sid)).Translate([System.Security.Principal.NTAccount]).Value
       - } catch {
           - $user = $sid
       - }


       - # Adding each new line (custom object) to our array 
       - $loginoutsTable += [PSCustomObject]@{
           - "Time" = $loginouts[$i].TimeGenerated
           - "Id" = $loginouts[$i].InstanceId
           - "Event" = $event
           - "User" = $user
       - }
   - }

   - return $loginoutsTable
- }

**5.**

- function Get-StartShutdownTable {
    - param (
        - [int]$DaysBack
    - )
    
    - Get-EventLog -LogName System -InstanceId 6005,6006 | Where-Object { TimeGenerated -gt (Get-Date).AddDays(-$DaysBack) } | Select-Object @{n="Time";e={TimeGenerated}}, @{n="Id";e={EventID}}, @{n="Event";e={switch (EventID) {6005 {"Startup"}; 6006 {"Shutdown"}}}}, @{n="User";e={"System"}}

**6.**

- . (Join-Path $PSScriptRoot "Untitled2.ps1")

- clear
- # Get logins and logouts from last 15 days
- $loginoutsTable = Get-LogonLogoffTable - Days(15)
- $loginoutsTable

- # Get Shutdowns and Starts from the last 25 days
- $shutdownstartTable = Get-StartShutdownTable - Days(25)
- $shutdownstartTable

