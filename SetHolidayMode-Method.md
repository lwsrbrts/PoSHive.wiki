# SetHolidayMode([datetime] $StartDateTime, [datetime] $EndDateTime, [int] $Temperature)
Turns on holiday mode at the set temperature for the defined dates.

*It's important to check that the date time format and region settings are correct on your PC. The start date shown in the example below will be 1st August 2016 in UK format but 8th January in US format.*

The dates provided must be in the future. The end date time must be after the start date time. You will receive a warning if you set a temperature of 15°C or above.

## Syntax
`string SetHolidayMode([datetime] $StartDateTime, [datetime] $EndDateTime, [int] $Temperature)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts three parameters.
 * `[datetime] $StartDateTime` - defines the start date and time for holiday mode.
 * `[datetime] $EdnDateTime` - defines the end date and time for holiday mode.
 * `[int] $Temperature` - defines the temperature to maintain during holiday mode.

## Return
This method returns a `[string]`.<br/>
`Returns "Holiday mode activated from 01/08/2016 13:00:00 -> 14/08/2016 14:00:00 @ 13°C.`

## Errors
 * `Start date and time is in the past.` - if the start date is before the current date and time.
 * `End date and time is in the past.` - if the end date is before the current date and time.
 * `End date is before start date.` - if the end date and time is before the start date and time such as the parameters being provided out of sequence.
 * `Your chosen holiday mode temperature exceeds the acceptable range (1°C -> 32°C)` - if the temperature you provided is not in the range accepted by the thermostat.
 * WARNING: `Your chosen holiday temperature nn°C is quite warm. To change it, send the request again.` - if the temperature exceeds 14°C

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, set holiday mode between 1st August 2016 at 13:00 and 14th August 2016 at 14:00 and finally, log out.

NB: The date time settings of your computer may interfere with the date times you specify on the command line. It is important that your computer's date/time settings are UK as the below start dates would be parsed as 1st August 2016 in UK format but 8th January in US format, which is clearly incorrect and will result in an error being returned by the method.

```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Start = Get-Date "01-08-2016 13:00" # So long as the date time is parseable!
$End = Get-Date "14-08-2016 14:00" # So long as the date time is parseable!
$Hive.SetHolidayMode($Start, $End, 13) # Returns "Holiday mode activated from 01/08/2016 13:00:00 -> 14/08/2016 14:00:00 @ 13°C."

$Hive.Logout()
```