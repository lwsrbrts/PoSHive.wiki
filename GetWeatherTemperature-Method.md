# GetWeatherTemperature()
Gets the current outdoor temperature of the users' profile postcode location. This method is essentially an extension of the `GetWeather()` method to return only an `[int]` value indicating the outdoor temperature in °C.

## Syntax
`psobject GetWeatherTemperature()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[int]` value indicating the outdoor temperature of the currently logged on users' profile postcode location.

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get the outdoor temperature for the currently logged on user's postcode location and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetWeatherTemperature() # Returns eg. "8"

$Hive.Logout()
```