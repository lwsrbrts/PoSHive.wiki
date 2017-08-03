# GetHolidayMode()
Gets information about the currently scheduled holiday mode configuration or advises that it is not enabled.

## Syntax
`string GetHolidayMode()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[string]`.<br/>
If Holiday mode is enabled and configured:<br/>
`Holiday mode is enabled from 01/08/2016 13:00:00 -> 14/08/2016 14:00:00 @ 13°C.`<br/>
If Holiday mode is not enabled.<br/>
`Holiday mode is not currently enabled.`

## Errors
If the holiday mode configuration cannot be determined, a `[string]` is returned<br/>
`Unable to determine the current settings of holiday mode.`

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get holiday mode and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetHolidayMode() # Holiday mode is enabled from 01/08/2016 13:00:00 -> 14/08/2016 14:00:00 @ 13°C.

$Hive.Logout()
```