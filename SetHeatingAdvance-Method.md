# SetHeatingAdvance()
Advances the heating system to the next event in the heating schedule. If there are no more events in the heating schedule for the current day, the next event is the first event that occurs on the day following the day on which the advance request is sent. Eg. The heating is set to frost protection mode at 23:00 on Monday and comes on to 20°C on Tuesday. If the SetHeatingAdvance() method is sent at 23:30 on Monday, the heating system is advanced to 20°C as that is the next event (on Tuesday morning).

The heating system must be in SCHEDULE mode.

This method supports multi-zone systems.

## Syntax
`string SetHeatingAdvance()`
`string SetHeatingAdvance([string] $ZoneName)`

## State
You must be successfully logged in to use this method and the heating system must be in SCHEDULE mode.

## Parameters
This method accepts no parameters.

## Return
This method returns a `[string]`.<br/>
`Advancing to 17.0°C...`
`Desired temperature 17°C set successfully.`

## Errors
 * `Heating mode is not currently SCHEDULE. Advancing is not possible.` - the heating system must be set to SCHEDULE mode.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, advance the heating to the next event in the schedule and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetHeatingAdvance()

$Hive.Logout()
```

In the following example, I import the class, set up username and password variables, instantiate the class, log in, advance the heating to the next event in the schedule for the `FirstFloor` zone and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetHeatingAdvance('FirstFloor')

$Hive.Logout()
```