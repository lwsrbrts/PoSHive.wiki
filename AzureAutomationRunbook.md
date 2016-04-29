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