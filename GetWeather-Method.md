# GetWeather()
Gets the simplified weather data used by the Hive website for the user's profile postcode location. An overload is available for this method allowing you to provide a `[string]` postcode to override the profile data postcode.

## Syntax
`psobject GetWeather()`

## State
You must be successfully logged in to use the `GetWeather()` method.<br/>
You do not need to be logged in to use the `GetWeather([string] $Postcode)` method.

## Parameters
This method accepts a `[string]` parameter to define the postcode of the location for which weather information is required. The postcode is not validated before being submitted to the API. An incorrect postcode will result in an error being returned from the API.

## Return
The `GetWeather()` method returns a `[psobject]` containing the weather information for the currently logged on users' profile postcode location.<br/>
The `GetWeather([string] $Postcode)` method returns a `[psobject]` containing the weather information for the postcode defined by the `$Postcode` variable.<br/>

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Examples
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get the weather data for the current user's profile postcode and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Weather = $Hive.GetWeather()

$Hive.Logout()
```

In this example, I use the [Hive] class to get the simplified weather data for a specific postcode. It is not necessary to log in.

```powershell
Import-Module -Name PoSHive

$Hive = [Hive]::new('void', 'void')

$Hive.GetWeather('SW1A0AA')
<# Returns:
description    temperature
-----------    -----------
Partly Cloudy  @{unit=C; value=8.0}
#>
```