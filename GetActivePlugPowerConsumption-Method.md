# GetActivePlugPowerConsumption()

Retrieves the current power consumption of the device connected to the named Active Plug.

## Syntax

`psobject GetActivePlugPowerConsumption([string] $ActivePlugName)`

## State

You must be successfully logged in to use this method.

## Parameters

This method accepts a `[string]` value which is used to identify the name of the Active Plug from which to retrieve state.

## Return

This method returns an `[int]` value reading which correlates with the number of watts (ie. power) being consumed through the Active Plug by the attached device.

## Errors

Only standard communications errors that might occur when sending the request are returned.

## Example

In the following example, I import the class, set up username and password variables, instantiate the class, log in, get the power consumption of the Active Plug named `Dryer` and finally, log out.

```powershell
Import-Module PoSHive -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$ActivePlugPower = $Hive.GetActivePlugPowerConsumption('Dryer') # $ActivePlugPower stores an [int] value.

$Hive.Logout()
```