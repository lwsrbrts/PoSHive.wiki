# GetClimate()
Retrieves all current settings for devices in the Hive system associated with the logged in account.

This is a helper method only and used frequently throughout the class to ensure that the `$h.Nodes` property is kept fresh. Although you can use GetClimate() as you wish, I'd recommend instead using the `$h.Nodes` property as it will contain the same data.

## Syntax
`psobject GetClimate()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[psobject]` containing data associated with the Hive system of the currently logged in user.

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get climate/node data and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Climate = $Hive.GetClimate() # $Climate stores a [psobject]

$Hive.Logout()
```