# CancelHotWaterBoostMode()
Cancels an active hot water BOOST. This method will advise if a BOOST is not active.

## Syntax
`string CancelHotWaterBoostMode()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[string]`.<br/>
`Hot water BOOST cancelled.`

## Errors
Only default errors are returned from this method.

## Example
*All examples assume that the class has been installed from the PowerShell Gallery.*

In the following example, I import the class, set up username and password variables, instantiate the class, log in, cancel the hot water boost and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.CancelHotWaterBoostMode()

$Hive.Logout()
```