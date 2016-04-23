# Welcome to the PoSHive wiki!

A lot of this content is currently the same as the README.md on the project main page. I will continue to use that as the primary place to advise of additional functionality and basic usage but will use the Wiki to add a little more detail as to what the methods do, their syntax and why I've implemented them.

I've listed the methods and properties of the class below. Click the link to see more detail and how to use the method in a script or from the command line.

**I've not created all of the content yet so you may get some 404s!**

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
* [SetHeatingMode](SetHeatingMode-Method) `psobject SetHeatingMode(HeatingMode Mode)`
* [SetHeatingScheduleFromFile](SetHeatingScheduleFromFile-Method) `string SetHeatingScheduleFromFile(System.IO.FileInfo FilePath)`
* [SetHolidayMode](SetHolidayMode-Method) `string SetHolidayMode(datetime StartDateTime, datetime EndDateTime, int Temperature)`
* [SetTemperature](SetTemperature-Method) `psobject SetTemperature(double targetTemperature)`

## Properties
* ApiSessionId               Property   string ApiSessionId {get;set;}
* ApiUrl                     Property   uri ApiUrl {get;set;}
* Nodes                      Property   psobject Nodes {get;set;}
* Password                   Property   string Password {get;set;}
* User                       Property   psobject User {get;set;}
* Username                   Property   string Username {get;set;}