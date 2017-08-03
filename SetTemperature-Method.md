# SetTemperature([double] $targetTemperature)
Sets the temperature of the heating system to the provided value. The value provided can be a whole number or a decimal value. Any decimal values are always rounded to the nearest half degree; 21.8 is rounded to 22, 21.3 is rounded to 21.5.

This method supports multi-zone systems.

## Syntax
`psobject SetTemperature([double] $targetTemperature)`
`psobject SetTemperature([string] $ZoneName, [double] $targetTemperature)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a [double] value for the defined temperature. The value must be within the range accepted by the thermostat - usually 1°C -> 32°C

## Return
This method returns a `[string]`.<br/>
`Desired temperature 21.5°C set successfully.`

## Errors
 * `Submitted temperature value (33°C) exceeds the permitted range (1 -> 32)` - if the desired temperature exceeds the range accepted by the system.
 * `Heating mode is currently OFF. Set to MANUAL or SCHEDULE first.` - if the current heating mode of the system is OFF. *Why? You may want the schedule to take effect at the next period, thereby using this method as an "Advance" like setting. Equally you may want the value to be a manual setting that ignores the schedule periods. The ambiguity therein enforces the requirement to set your heating mode first if the heating is currently OFF.*

## Example
*All examples assume that the class has been installed from the PowerShell Gallery.*

In the following example, I import the class, set up username and password variables, instantiate the class, log in, set the temperature of the thermostat to 21.5°C and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetTemperature(21.5)

$Hive.Logout()
```

In the following example, I import the class, set up username and password variables, instantiate the class, log in, set the temperature of the thermostat to 21.5°C for the `FirstFloor` zone and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetTemperature('FirstFloor', 21.5)

$Hive.Logout()
```