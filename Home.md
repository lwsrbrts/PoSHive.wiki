# Welcome to the PoSHive wiki

A lot of this content is currently the same as the README.md on the project main page however that is getting a little long to be able absorb easily and see what the methods are - you should still refer to that for the getting started type information. I'll use the Wiki to add a little more detail for the methods as to what they do, their syntax and why I've implemented them.

I've listed the methods and properties of the class below. Click the links to see more detail and how to use the methods in a script or from the command line. In come cases, I may not have completed a page so feel free to ask me if you need more information and I'll get it sorted.

## Installing PoSHive

You can install PoSHive from the PowerShell Gallery **_or_** you can download it from the releases page.

```powershell
# Install from the PowerShell Gallery in PowerShell 5.0 or PowerShell Core 6.0
Install-Module -Name PoSHive -Scope CurrentUser
```

## Methods

* [CancelBoostMode](CancelBoostMode-Method) `string CancelBoostMode()`
* [CancelHolidayMode](CancelHolidayMode-Method) `string CancelHolidayMode()`
* [CancelHotWaterBoostMode](CancelHotWaterBoostMode-Method) `string CancelHotWaterBoostMode()`
* [GetActivePlugPowerConsumption](GetActivePlugPowerConsumption-Method) `int GetActivePlugPowerConsumption(string Name)`
* [GetActivePlugState](GetActivePlugState-Method) `bool GetActivePlugState(string Name)`
* [GetColourBulb](GetColourBulb-Method) `psobject GetColourBulb(string Name)`
* [GetColourBulbConfig](GetColourBulbConfig-Method) `psobject GetColourBulbConfig(string Name)`
* [GetContactSensorState](GetContactSensorState-Method) `psobject GetContactSensorState(string SensorName, bool IncludeTodaysEvents)`
* [GetDevices](GetDevices-Method) `psobject GetDevices()`
* [GetHeatingHistory](GetHeatingHistory-Method) `psobject GetHeatingHistory(datetime StartDate, datetime EndDate, string ZoneName), psobject [GetHeatingHistory(datetime StartDate, datetime EndDate, string ZoneName, System.IO.DirectoryInfo DirectoryPath)`
* [GetHeatingState](GetHeatingState-Method) `bool GetHeatingState(string ZoneName)`
* [GetHolidayMode](GetHolidayMode-Method) `string GetHolidayMode()`
* [GetMotionSensorState](GetMotionSensorState-Method) `psobject GetMotionSensorState(string SensorName, bool IncludeTodaysEvents)`
* [GetProducts](GetProducts-Method) `psobject GetProducts()`
* [GetTemperature](GetTemperature-Method) `psobject GetTemperature(bool FormattedValue)`
* [GetWeather](GetWeather-Method) `psobject GetWeather(), psobject GetWeather(string Postcode)`
* [GetWeatherTemperature](GetWeatherTemperature-Method) `int GetWeatherTemperature()`
* [Login](Login-Method) `void Login()`
* [Logout](Logout-Method) `psobject Logout()`
* [SaveActivePlugScheduleToFile](SaveActivePlugScheduleToFile-Method) `void SaveActivePlugScheduleToFile(System.IO.DirectoryInfo DirectoryPath, string Name)`
* [SaveHeatingScheduleToFile](SaveHeatingScheduleToFile-Method) `void SaveHeatingScheduleToFile(System.IO.DirectoryInfo DirectoryPath)`
* [SaveHotWaterScheduleToFile](SaveHotWaterScheduleToFile-Method) `void SaveHotWaterScheduleToFile(System.IO.DirectoryInfo DirectoryPath)`
* [SetActivePlugMode](SetActivePlugMode-Method) `string SetActivePlugMode(DeviceMode Mode, string Name)`
* [SetActivePlugScheduleFromFile](SetActivePlugScheduleFromFile-Method) `string SetActivePlugScheduleFromFile(System.IO.FileInfo FilePath, string Name)`
* [SetActivePlugState](SetActivePlugState-Method) `string SetActivePlugState(bool State, string Name)`
* [SetBoostMode](SetBoostMode-Method) `psobject SetBoostMode(BoostTime Duration)`
* [SetColourBulbColour](SetColourBulbColour-Method) `psobject SetColourBulbColour(string Name, int Hue, int Saturation, int Brightness)`
* [SetColourBulbMode](SetColourBulbMode-Method) `string SetColourBulbMode(DeviceMode Mode, string Name)`
* [SetColourBulbState](SetColourBulbState-Method) `string SetColourBulbState(bool State, string Name)`
* [SetColourBulbWhite](SetColourBulbWhite-Method) `psobject SetColourBulbWhite(string Name, int Temperature, int Brightness)`
* [SetHeatingAdvance](SetHeatingAdvance-Method) `string SetHeatingAdvance()`
* [SetHeatingMode](SetHeatingMode-Method) `psobject SetHeatingMode(HeatingMode Mode)`
* [SetHeatingScheduleFromFile](SetHeatingScheduleFromFile-Method) `string SetHeatingScheduleFromFile(System.IO.FileInfo FilePath)`
* [SetHolidayMode](SetHolidayMode-Method) `string SetHolidayMode(datetime StartDateTime, datetime EndDateTime, int Temperature)`
* [SetHotWaterBoostMode](SetHotWaterBoostMode-Method) `psobject SetHotWaterBoostMode(BoostTime Duration)`
* [SetHotWaterMode](SetHotWaterMode-Method) `psobject SetHotWaterMode(HeatingMode Mode)`
* [SetHotWaterScheduleFromFile](SetHotWaterScheduleFromFile-Method) `string SetHotWaterScheduleFromFile(System.IO.FileInfo FilePath)`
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