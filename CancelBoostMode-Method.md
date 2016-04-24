# CancelBoostMode()
If the current heating mode is set to BOOST, turn it off. This reverts the system to its previous configuration using the previousConfiguration value stored for the Thermostat when BOOST was activated.

##Syntax
`string CancelBoostMode()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[string]` on successful cancellation of boost mode.<br/>
`Boost mode stopped.`

## Errors
If BOOST mode is not activate when this method is called, an error is returned.<br/>
`The current heating mode is not BOOST.`

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, cancel boost mode and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.CancelBoostMode()

$Hive.Logout()
```