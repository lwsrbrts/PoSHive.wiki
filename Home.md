# Welcome to the PoSHive wiki!

A lot of this content is currently the same as the README.md on the project main page. I will continue to use that as the primary place to advise of additional functionality and basic usage but will use the Wiki to add a little more detail as to what the methods do, their syntax and why I've implemented them.

I've listed the methods and properties of the class below. Click the link to see more detail and how to use the method in a script or from the command line.

## Methods
* [CancelBoostMode](CancelBoostMode-Method)            Method     string CancelBoostMode()
* CancelHolidayMode          Method     string CancelHolidayMode()
* Equals                     Method     bool Equals(System.Object obj)
* GetClimate                 Method     psobject GetClimate()
* GetHashCode                Method     int GetHashCode()
* GetHolidayMode             Method     string GetHolidayMode()
* GetTemperature             Method     psobject GetTemperature(bool FormattedValue)
* GetType                    Method     type GetType()
* GetUser                    Method     psobject GetUser()
* GetWeather                 Method     psobject GetWeather(), psobject GetWeather(string Postcode)
* GetWeatherTemperature      Method     int GetWeatherTemperature()
* Login                      Method     void Login()
* Logout                     Method     psobject Logout()
* SaveHeatingScheduleToFile  Method     void SaveHeatingScheduleToFile(System.IO.DirectoryInfo DirectoryPath)
* SetBoostMode               Method     psobject SetBoostMode(BoostTime Duration)
* SetHeatingMode             Method     psobject SetHeatingMode(HeatingMode Mode)
* SetHeatingScheduleFromFile Method     string SetHeatingScheduleFromFile(System.IO.FileInfo FilePath)
* SetHolidayMode             Method     string SetHolidayMode(datetime StartDateTime, datetime EndDateTime, int Temperature)
* SetTemperature             Method     psobject SetTemperature(double targetTemperature)
* ToString                   Method     string ToString()

## Properties
* ApiSessionId               Property   string ApiSessionId {get;set;}
* ApiUrl                     Property   uri ApiUrl {get;set;}
* Nodes                      Property   psobject Nodes {get;set;}
* Password                   Property   string Password {get;set;}
* User                       Property   psobject User {get;set;}
* Username                   Property   string Username {get;set;}