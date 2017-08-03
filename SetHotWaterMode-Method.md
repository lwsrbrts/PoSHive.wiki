# SetHotWaterMode([HeatingMode] $Mode)
Sets the hot water mode of the system.

 * `SCHEDULE` - the heating schedule is used to control the system.
 * `MANUAL` - the heating is manually controlled by the configured temperature.
 * `OFF` - the heating system is turned off.

## Syntax
`psobject SetHotWaterMode([HeatingMode] Mode)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a [HeatingMode] enum value of
 * `MANUAL`
 * `SCHEDULE`
 * `OFF`

These values define the mode of operation for the hot water.

 * MANUAL - Hot water is ON constant.
 * SCHEDULE - Hot water follows the configured schedule.
 * OFF - Hot water is OFF.

## Return
This method returns a `[string]`.<br/>
`Hot water mode set to SCHEDULE successfully.`

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, set the hot water mode to SCHEDULE and finally, log out.
```powershell
Import-Module PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetHotWaterMode('SCHEDULE')

$Hive.Logout()
```

