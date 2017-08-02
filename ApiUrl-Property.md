# ApiUrl
Defines the URL of the API - where requests are to be sent.

This is initially set to the global URL value (`https://beekeeper.hivehome.com/1.0/global/login`), where all login requests are sent. Once logged in, a new URL is provided by the API in its response to the login request and that URL is used as a target for the subsequent API commands. The URL provided is usually geographically closer.

This value may change if British Gas decide to move the API to another host but should typically not be altered after class instantiation.

## Before login
```powershell
<#
ApiUrl       : https://beekeeper.hivehome.com/1.0/global/login
#>
```
## After login
```powershell
<#
ApiUrl       : https://beekeeper-uk.hivehome.com/1.0
#>
```