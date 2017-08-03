# SetBoostMode([BoostTime] $Duration)
Sets the heating system boost mode of the time period defined by the [BoostTime] $Duration variable. The parameter passed must be a value from the [BoostTime] enum: `HALF` | `ONE` | `TWO` | `THREE` | `FOUR` | `FIVE` | `SIX`  which define the time in hours that boost mode is activated for. Boost mode always sets the temperature to 22°C. You may alter the temperature after Boost mode is turned on.
In a multi-zone system, provide the name of the zone where you wish to enable the boost mode.

## Syntax
`string SetBoostMode([BoostTime] $Duration)`
`string SetBoostMode([string] $ZoneName, [BoostTime] $Duration)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a [BoostTime] enum value of
 * HALF
 * ONE
 * TWO
 * THREE
 * FOUR
 * FIVE
 * SIX

These values define the time period in hours that the boost is active for.

## Return
This method returns a `[string]`.<br/>
`"BOOST mode activated for 30 minutes at 22°C"`

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, set boost mode for half an hour and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetBoostMode('HALF')

$Hive.Logout()
```

In the following example, I import the class, set up username and password variables, instantiate the class, log in, set boost mode for the heating zone called `FirstFloor` for half an hour and finally, log out.
```powershell
Import-Module -Name PoSHive

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetBoostMode('FirstFloor', 'HALF')

$Hive.Logout()
```