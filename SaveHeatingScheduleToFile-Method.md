# SaveHeatingScheduleToFile(System.IO.DirectoryInfo DirectoryPath)
Saves the current heating schedule as defined in the users' profile to a JSON formatted file. File naming is handled automatically by the method, creating a file with the name format `HiveSchedule-yyyyMMdd-HHmm.json`.

This method supports multi-zone systems.

The purpose of this method is to enable saving of schedules such that they can be quickly restored or re-used on an annual basis instead of altering the schedule on the Hive website manually every few months.

## Syntax
`void SaveHeatingScheduleToFile(System.IO.DirectoryInfo DirectoryPath)`
`void SaveHeatingScheduleToFile(string ZoneName, System.IO.DirectoryInfo DirectoryPath)`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts a directory path parameter such as `C:\Users\lroberts\Desktop\` - this defines the location where the JSON file containing the heating schedule is to be saved. You cannot define the name of the file to save, this is generated automatically as outlined above.

## Return
This method returns nothing.

## Errors
An attempt to execute the method in quick succession (ie. saving the schedule to the same file name) will result in an error being raised since the method will not overwrite the previous file by default.

Standard communications errors that might occur when sending the request are returned.

If the method cannot save the file to disk, an error is raised with some additional detail. `An error occurred saving the file. $Exception`

## Example
In the following example, I import the class, set up username and password variables, instantiate the class, log in, save the currently configured heating schedule to D:\Temp\ and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SaveHeatingScheduleToFile('D:\Temp\') # Returns nothing, a file is saved to D:\Temp\ called HiveSchedule-20160424-2252.json

$Hive.Logout()
```

In the following example, I import the class, set up username and password variables, instantiate the class, log in, save the currently configured heating schedule for the `FirstFloor` zone to D:\Temp\ and finally, log out.
```powershell
Import-Module D:\PoSHive\PoSHive.ps1 -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.SaveHeatingScheduleToFile('FirstFloor', 'D:\Temp\') # Returns nothing, a file is saved to D:\Temp\ called HiveSchedule-20160424-2252.json

$Hive.Logout()
```