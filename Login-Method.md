# Login()
Logs the user in using the username and password passed to the class object during instantiation. Obtains an ApiSessionId which is stored in the `$h.ApiSessionId` property and used on all subsequent requests as an authorisation token.

## Syntax
`void Login()`

## State
You should not be currently logged in when using this method.

## Parameters
This method accepts no parameters but uses the `$h.Username` and `$h.Password` class properties for authentication purposes.

## Return
This method returns nothing on success.

## Errors
Standard communications errors and authorisation failures when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login() # Returns nothing or Error on failure.

$Hive.Logout()
```