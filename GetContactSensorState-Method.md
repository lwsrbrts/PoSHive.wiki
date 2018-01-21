# GetContactSensorState([string] $SensorName, [bool] $IncludeTodaysEvents)
Gets the current state of the named contact sensor and, optionally, the history of events from the current date.

## Syntax
`psobject GetContactSensorState([string] $SensorName, [bool] $IncludeTodaysEvents)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a `[bool]` value which is used as a switch that, when enabled, includes today's events in the response object.

This method accepts a `[string]` value which is used to identify the name of the sensor from which to retrieve state.

## Return
This method returns a `[psobject]` value containing the current state of the contact sensor. The object changes depending on whether today's events were included in the request.
Eg.
```powershell
$h.GetContactSensorState('Win/Door Sensor 1', $true)
<#
Name                           Value
----                           -----
SensorStatus                   CLOSED
LatestEvent                    @{start=04/08/2017 20:21:31; end=04/08/2017 20:21:31; type=Closed}
TodaysEvents                   {@{start=04/08/2017 20:21:31; end=04/08/2017 20:21:31; type=Closed}, @{s....
#>
$h.GetContactSensorState('Win/Door Sensor 1', $false)
<#
Name                           Value
----                           -----
SensorStatus                   CLOSED
#>
```

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, get the state of the `Win/Door Sensor 1` sensor and include its event history then finally log out.
```powershell
Import-Module PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetContactSensorState('Win/Door Sensor 1', $true)
<#
Name                           Value
----                           -----
SensorStatus                   CLOSED
LatestEvent                    @{start=04/08/2017 20:21:31; end=04/08/2017 20:21:31; type=Closed}
TodaysEvents                   {@{start=04/08/2017 20:21:31; end=04/08/2017 20:21:31; type=Closed}, @{s....
#>

$Hive.Logout()
```