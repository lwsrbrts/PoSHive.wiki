# Welcome to the PoSHive wiki!

A lot of this content is currently the same as the README.md on the project main page. I will continue to use that as the primary place to advise of additional functionality and basic usage but will use the Wiki to add a little more detail as to what the methods do, their syntax and why I've implemented them.

I've listed the methods and properties of the class below. Click the links to see more detail and how to use the methods in a script or from the command line.

## Installing PoSHive
You can install PoSHive from the PowerShell Gallery **_or_** you can download it from the releases page.
```powershell
# Install from the PowerShell Gallery in PowerShell 5.0
Install-Module -Name PoSHive
```

## Methods
* [CancelBoostMode](CancelBoostMode-Method) `string CancelBoostMode()`
* [CancelHolidayMode](CancelHolidayMode-Method) `string CancelHolidayMode()`
* [GetClimate](GetClimate-Method) `psobject GetClimate()`
* [GetHolidayMode](GetHolidayMode-Method) `string GetHolidayMode()`
* [GetTemperature](GetTemperature-Method) `psobject GetTemperature(bool FormattedValue)`
* [GetUser](GetUser-Method) `psobject GetUser()`
* [GetWeather](GetWeather-Method) `psobject GetWeather(), psobject GetWeather(string Postcode)`
* [GetWeatherTemperature](GetWeatherTemperature-Method) `int GetWeatherTemperature()`
* [Login](Login-Method) `void Login()`
* [Logout](Logout-Method) `psobject Logout()`
* [SaveHeatingScheduleToFile](SaveHeatingScheduleToFile-Method) `void SaveHeatingScheduleToFile(System.IO.DirectoryInfo DirectoryPath)`
* [SetBoostMode](SetBoostMode-Method) `psobject SetBoostMode(BoostTime Duration)`
* [SetHeatingAdvance](SetHeatingAdvance-Method) `string SetHeatingAdvance()`
* [SetHeatingMode](SetHeatingMode-Method) `psobject SetHeatingMode(HeatingMode Mode)`
* [SetHeatingScheduleFromFile](SetHeatingScheduleFromFile-Method) `string SetHeatingScheduleFromFile(System.IO.FileInfo FilePath)`
* [SetHolidayMode](SetHolidayMode-Method) `string SetHolidayMode(datetime StartDateTime, datetime EndDateTime, int Temperature)`
* [SetTemperature](SetTemperature-Method) `psobject SetTemperature(double targetTemperature)`
* [CancelHotWaterBoostMode](CancelHotWaterBoostMode-Method) `string CancelHotWaterBoostMode()`
* [SetHotWaterBoostMode](SetHotWaterBoostMode-Method) `psobject SetHotWaterBoostMode(BoostTime Duration)`
* [SetHotWaterMode](SetHotWaterMode-Method) `psobject SetHotWaterMode(HeatingMode Mode)`
* [SetHotWaterScheduleFromFile](SetHotWaterScheduleFromFile-Method) `string SetHotWaterScheduleFromFile(System.IO.FileInfo FilePath)`
* [SaveHotWaterScheduleToFile](SaveHotWaterScheduleToFile-Method) `void SaveHotWaterScheduleToFile(System.IO.DirectoryInfo DirectoryPath)`
* [GetContactSensorState](GetContactSensorState-Method) `psobject GetContactSensorState(string SensorName, bool IncludeTodaysEvents)`
* [GetMotionSensorState](GetMotionSensorState-Method) `psobject GetMotionSensorState(string SensorName, bool IncludeTodaysEvents)`

## Properties
* [ApiSessionId](ApiSessionId-Property) `string`
* [ApiUrl](ApiUrl-Property) `uri`
* [Nodes](Nodes-Property) `psobject` - Deprecated
* [Devices](Devices-Property) `psobject`
* [Products](Products-Property) `psobject`
* [Password](Password-Property) `securestring`
* [User](User-Property) `psobject`
* [Username](Username-Property) `string`