# GetUser()
Gets the current user's profile information. This method is executed **_only once_** during login and stored in the `$h.User` class property. The data remains static throughout a PoSHive session. It is recommended to use the `$h.User` property instead of this method but it is left available should you wish to refresh the profile data during a PoSHive session.

## Syntax
`psobject GetUser()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[psobject]` containing the currently logged on users' Hive profile information.

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get profile information stored in the `$User` variable and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$User = $Hive.GetUser()

$Hive.Logout()
```