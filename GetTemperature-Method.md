# GetTemperature([bool] $FormattedValue)
Gets information about the current temperature reported by the primary (first selected) thermostat.
The method additionally supports multi-zone by providing the name of the zone.

## Syntax
`psobject GetTemperature([bool] $FormattedValue)`
`psobject GetTemperature([string] ZoneName, [bool] $FormattedValue)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a `[bool]` value which is used as a switch to produce formatted output (with symbol and temperature type), or just numbers.
This method accepts a `[string]` value which is used to target a specific zone in a multi-zone system.

## Return
This method returns a `[string]` value for formatted (`.GetTemperature($true)`) or a `[decimal]` value for non-formatted (`.GetTemperature($false)`)

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get the temperature formatted with symbols, get the temperature unformatted and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetTemperature($true) # Returns "21.1°C"
$Hive.GetTemperature($false) # Returns "21.1"

$Hive.Logout()
```

In the following example, I import the class, set up username and password variables, instantiate the class, log in, get the temperature from a zone named `FirstFloor` formatted with symbols, get the temperature unformatted and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetTemperature('FirstFloor', $true) # Returns "21.1°C"
$Hive.GetTemperature('FirstFloor', $false) # Returns "21.1"

$Hive.Logout()
```