# GetHeatingHistory()

Retrieves historic daily average temperature trend data for up to 120 days in the past and returns data either as an object that can be exported or, using the overload, generates a static HTML file in your chosen directory with a Google Chart column chart so you can visualise the data immediately.

## Syntax

Two options.

`psobject GetHeatingHistory([datetime] $StartDate, [datetime] $EndDate, [string] $ZoneName)`

`psobject GetHeatingHistory([datetime] $StartDate, [datetime] $EndDate, [string] $ZoneName, [System.IO.DirectoryInfo] $DirectoryPath)`

## State

You must be successfully logged in to use this method.

## Parameters

This method accepts a `[datetime]` object which is used to identify the start date (oldest) from which historical data will be taken

This method accepts a `[datetime]` object which is used to identify the end (oldest) from which historical data will be taken.

This method accepts a `[string]` value which is used to identify the zone name from which to obtain the history.

This method accepts a `[System.IO.DirectoryInfo]` value as a local system path which is used in the overload function to output a static HTML file to. The directory must exist.

## Return

This method returns a `[psobject]` value or a `[string]`.

The `[psobject]` will contain the dates and average temperature readings as an object and is produced by the three parameter overload.

The `[string]` contains the directory location and name of the exported HTML file for the chart. You must manually open the HTML file with your chosen browser to see the chart.

## Errors

Only standard communications errors that might occur when sending the request are returned.

## Example 1 - Data Only

In the following example, I import the class, set up username and password variables, set up a time range with additional variables, instantiate the class, log in, get the historical data for the date range and finally, log out. Typically you would store the returned object in a variable and perhaps export it to CSV for your own use.

```powershell
Import-Module PoSHive -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Start = Get-Date 01/01/2018
$End = Get-Date # Today being 21/01/2018

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetHeatingHistory($Start, $End, 'Main')
<#
date                temperature
----                -----------
01/01/2018 00:00:00       16.16
02/01/2018 00:00:00        18.2
03/01/2018 00:00:00       18.64
04/01/2018 00:00:00       18.97
05/01/2018 00:00:00       18.53
06/01/2018 00:00:00       18.51
07/01/2018 00:00:00       18.48
08/01/2018 00:00:00       18.02
09/01/2018 00:00:00        18.3
10/01/2018 00:00:00       19.07
11/01/2018 00:00:00       18.78
12/01/2018 00:00:00       18.72
13/01/2018 00:00:00       19.04
14/01/2018 00:00:00       19.78
15/01/2018 00:00:00       19.49
16/01/2018 00:00:00       18.73
17/01/2018 00:00:00        18.3
18/01/2018 00:00:00        18.4
19/01/2018 00:00:00       18.23
20/01/2018 00:00:00       17.79
21/01/2018 00:00:00        18.4
#>

$Hive.Logout()
```

## Example 2 - Chart Export

In the following example, I import the class, set up username and password variables, set up a time range with additional variables, instantiate the class, log in, create an HTML file containing the historical data for the time range and finally, log out.

[Here is an example of the exported chart.](https://www.lewisroberts.com/HiveHeatingHistory-Main-20180101-20180121.htm) - note that the exported file requires Internet access to be viewed, since the drawing is done by Google Charts. Your data is embedded in the file. This is your data, it remains with Hive or in memory on your computer. Note that I'm not slapping some footer information on the file.

```powershell
Import-Module PoSHive -ErrorAction Stop

$HiveUsername = 'user@domain.com'
$HivePassword = 'myhivewebsitepassword'

$Start = Get-Date 01/01/2018
$End = Get-Date # Today being 21/01/2018

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

$Hive.GetHeatingHistory($Start, $End, 'Main')

#D:\Temp\HiveHeatingHistory-Main-20180101-20180121.htm

$Hive.Logout()
```
![Example chart](http://www.lewisroberts.com/wp-content/uploads/2018/01/poshive-chart.png)
