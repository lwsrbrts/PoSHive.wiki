The class/module can be deployed to Azure Automation accounts and, so long as you store your Hive credentials in a Credential object, you can execute PowerShell scripts against your Hive account within your Azure Automation account.

An example script is shown below. I'll add more detail to this section if necessary.

```powershell
Import-Module -Name PoSHive

$Credentials = Get-AutomationPSCredential -Name 'Hive'
	
$HiveUsername = $Credentials.UserName
$HivePassword = $Credentials.GetNetworkCredential().Password

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

Write-Output "$($Hive.GetTemperature($true))"

$Hive.Logout() | Out-Null
```

In the example script below, I use PoSHive to monitor the power consumption of an Active Plug attached to a clothes dryer. Once the power consumption drops below 100 watts, I can assume the dryer has done its job and can now be turned off. There's logic to avoid misfires and an email is sent once the script completes. Since this is an active method of monitoring, you want to avoid hammering the Hive API with requests for updates. Power consumption is only updated once every couple of minutes so there's no need to get updates every few seconds.

```powershell
Write-Output "$(Get-Date -Format "dd/MM/yyyy HH:mm"): Beginning..."

Import-Module -Name PoSHive

$Attempts = 2 # The number of consecutive times power consumption must fall below the Watts value to consider the device to be on "standby" or idling.
$Watts = 100 # The value, in "watts" that the device must fall below to consider it to be in standby mode.
$Triggered = 0 # The initial value of trigger counts.
$PlugName = 'Dryer' # The name of the plug to monitor.
$DelaySeconds = 120 # Must be lower than the API timeout value of ~ 10 minutes (600 seconds)
$Triggered = 0

# Variables to use when sending email.
$Sender = "<user@domain.com>"
$Recipient = "<user@domain.com>"
$Subject = "Dryer has finished!"
$Port = "25"
$Server = "smtp.sendgrid.net"

$SMTPCredentials = Get-AutomationPSCredential -Name 'Sendgrid' # Stored in a credential object in the automation account
$Credentials = Get-AutomationPSCredential -Name 'Hive' # Stored in a credential object in the automation account
	
$HiveUsername = $Credentials.UserName
$HivePassword = $Credentials.GetNetworkCredential().Password

$Hive = [Hive]::new($HiveUsername, $HivePassword)

$Hive.Login()

If ($Hive.GetActivePlugState($PlugName) -eq $false) {
    Write-Output "$(Get-Date -Format "dd/MM/yyyy HH:mm"): $PlugName is not currently turned on."
    $Hive.Logout()
    Write-Output "$(Get-Date -Format "dd/MM/yyyy HH:mm"): Complete."
    Break
}

Do {
    If (($PowerConsumption = $Hive.GetActivePlugPowerConsumption($PlugName)) -lt $Watts) {
        Write-Output "$(Get-Date -Format "dd/MM/yyyy HH:mm"): Power consumption ($PowerConsumption W) is below $Watts watts."
        $Triggered++
    }
    Else {
        $Triggered = 0
        Write-Output "$(Get-Date -Format "dd/MM/yyyy HH:mm"): Usage is $($PowerConsumption)W"
    } # Reset the trigger count. Previous results might have been temporary.
    Start-Sleep -Seconds $DelaySeconds
}
Until ($Triggered -ge $Attempts)

$Hive.SetActivePlugState($false, $PlugName)
$Hive.Logout()

Send-MailMessage -From $Sender -Subject $Subject -To $Recipient -Body 'Dryer has finished' -Port $Port -SmtpServer $Server -Credential $SMTPCredentials -Priority High -ErrorAction Stop

Write-Output "$(Get-Date -Format "dd/MM/yyyy HH:mm"): Complete."
```