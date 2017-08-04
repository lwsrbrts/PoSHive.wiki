# GetMotionSensorState([string] $SensorName, [bool] $IncludeTodaysEvents)
Gets the current state of the named motion sensor and, optionally, the history of events from the current date.

## Syntax
`psobject GetMotionSensorState([string] $SensorName, [bool] $IncludeTodaysEvents)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a `[bool]` value which is used as a switch that, when enabled, includes today's events in the response object.
This method accepts a `[string]` value which is used to identify the sensor from which to retrieve state.

## Return
This method returns a `[psobject]` value containing the current state of the motion sensor. Eg.
```powershell
<#
Name                           Value
----                           -----
Online                         True
MotionDetected                 False
StartTime                      02/08/2017 08:41:00
EndTime                        02/08/2017 08:36:19
LatestEvent
TodaysEvents                   {}
#>
```
Note that the StartTime and EndTime values seem to be the wrong way round since something cannot start after it as ended. I assume this is a possible bug in the API - it is not a bug in PoSHive and I'm not providing a workaround since, if they fix it, PoSHive then has a bug.

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get the state of the `Motion Sensor 1` sensor and include its event history (even though there isn't any) then finally log out.
```powershell
Import-Module PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetMotionSensorState('Motion Sensor 1', $true)
<#
Name                           Value
----                           -----
Online                         True
MotionDetected                 False
StartTime                      02/08/2017 08:41:00
EndTime                        02/08/2017 08:36:19
LatestEvent
TodaysEvents                   {}
#>

$Hive.Logout()
```