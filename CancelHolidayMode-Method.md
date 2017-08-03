# CancelHolidayMode()
Cancels a currently scheduled holiday mode configuration.

## Syntax
`string CancelHolidayMode()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[string]`.<br/>
`Holiday mode cancelled.`

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, cancel holiday mode and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.CancelHolidayMode()

$Hive.Logout()
```