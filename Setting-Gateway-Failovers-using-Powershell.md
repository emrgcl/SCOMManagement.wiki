To set Gateway failovers u can use the following couple lines.
```PowerShell
$failoverMS = Get-SCOMManagementServer -Name 'Scomms02.contoso.local'
$GatewayServers= Get-SCOMManagementServer -Name'gw01.litware.local','gw02.litware.local'
Set-SCOMParentManagementServer -GatewayServer $GatewayServers -FailoverServer $failoverMS 
```