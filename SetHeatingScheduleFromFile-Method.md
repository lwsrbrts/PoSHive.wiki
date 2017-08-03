# SetHeatingScheduleFromFile([System.IO.FileInfo] $FilePath)
Upload a heating schedule from a previously saved file. The method will parse the JSON structure to ensure it's valid and also check that there are 7 days worth of events in the schedule. It cannot however ensure that you are properly following all syntax. The best solution for creating your file is simply to set the schedule on the Hive website using the GUI and then use `SaveHeatingScheduleToFile()` to save it. Repeat for all the profiles you want. If you want to edit the JSON, use any text editor but I recommend Notepad++ with the JSTool plugin.

This method is provided to simplify the process of altering schedules as the seasons change throughout the year to avoid the need to change the schedule manually every few months. Alterations to your schedule can be made on the Hive website and saved to a file using the `SaveHeatingScheduleToFile()` method. The saved schedule file is a JSON formatted text file which can be manually edited if required and uploaded as desired, such as in Autumn or Winter.

This method supports multi-zone systems.

## Syntax
`string SetHeatingScheduleFromFile([System.IO.FileInfo] $FilePath)`
`string SetHeatingScheduleFromFile([string] $ZoneName, [System.IO.FileInfo] $FilePath)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a file path parameter such as `'D:\Temp\winter-schedule.json'`

## Return
This method returns a `[string]`.<br/>
`Schedule set successfully from D:\Temp\winter-schedule.json`

## Errors
Only standard communications errors that might occur when sending the request are returned.

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, upload the JSON heating schedule file `winter-schedule.json` and finally, log out.
```powershell
Import-Module PoSHive -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetHeatingScheduleFromFile('D:\Temp\winter-schedule.json')

$Hive.Logout()
```

In the following example, I import the class, set up username and password variables, instantiate the class, log in, upload the JSON heating schedule file `winter-schedule.json` to the `FirstFloor` zone and finally, log out.
```powershell
Import-Module PoSHive -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SetHeatingScheduleFromFile('FirstFloor', 'D:\Temp\winter-schedule.json')

$Hive.Logout()
```